# Day 105 Extra: Coroutines — Examples

See [Day-105-0-Coroutines.md](Day-105-0-Coroutines.md). Deep dive: [Day-105-1-Extra-Coro-DeepDive.md](Day-105-1-Extra-Coro-DeepDive.md).

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -std=c++20 file.cpp -o file.ll
opt -passes='coro-early,coro-split,coro-elide,coro-cleanup' -S file.ll -o file.out.ll
```

## Diagram

```text
BEFORE CoroSplit (intrinsics in one function):

  define @f() {
    coro.id / begin
    ...
    coro.suspend
    ...
    coro.end
  }

AFTER CoroSplit (shape):

  %f.Frame = type { ... }
  define @f()          ; ramp
  define @f.resume()   ; continuation
  define @f.destroy()  ; cleanup
```

The before/after IR shape is the exam answer for “what does coro-split do?” One function becomes a family of functions plus a frame type. Exact names vary by Clang/LLVM version; judge by role (ramp/resume/destroy/frame), not a fixed string.

---

## Example 1: Minimal C++20 coroutine IR

### Input

```cpp
#include <coroutine>
struct Task {
  struct promise_type {
    Task get_return_object() { return {}; }
    std::suspend_never initial_suspend() { return {}; }
    std::suspend_never final_suspend() noexcept { return {}; }
    void return_void() {}
    void unhandled_exception() {}
  };
};
Task f() { co_return; }
```

### Commands

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -std=c++20 e1.cpp -o e1.ll
grep llvm.coro e1.ll
```

### Expected result

Presplit IR containing `llvm.coro.*` intrinsics.

### Why

Clang lowers `co_return` to the LLVM coro protocol.

### Counterexample

Same function without `co_return` / coroutine signature—no coro intrinsics.

---

## Example 2: Run coro-split

### Input

Example 1’s `e1.ll`.

### Commands

```bash
opt -passes='coro-early,coro-split' -S e1.ll -o e1.split.ll
grep -E 'define|Frame' e1.split.ll | head
```

### Expected result

Additional resume/destroy-style functions and a frame type.

### Why

CoroSplit outlines continuations and materializes the frame.

### Counterexample

Running `instcombine` alone on presplit coro IR—does not produce the split function family.

---

## Example 3: Suspend point with `co_await`

### Input

```cpp
#include <coroutine>
struct Await {
  bool await_ready() { return true; }
  void await_suspend(std::coroutine_handle<>) {}
  void await_resume() {}
};
struct Task {
  struct promise_type {
    Task get_return_object() { return {}; }
    std::suspend_never initial_suspend() { return {}; }
    std::suspend_never final_suspend() noexcept { return {}; }
    void return_void() {}
    void unhandled_exception() {}
  };
};
Task g() { co_await Await{}; co_return; }
```

### Commands

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -std=c++20 e3.cpp -o e3.ll
grep coro.suspend e3.ll
```

### Expected result

One or more `llvm.coro.suspend` sites (depending on await_ready path).

### Why

`co_await` lowers through suspend protocol.

### Counterexample

`await_ready` always true may optimize differently after passes—but presplit still shows coro structure from Clang.

---

## Example 4: CoroElide when handle does not escape

### Input

A caller that immediately consumes a coroutine locally (pattern-dependent). Use Clang + full coro pipeline and compare allocation:

```bash
opt -passes='coro-early,coro-split,coro-elide,coro-cleanup' -S e1.ll -o e1.elide.ll
grep -E 'alloc|malloc|coro.begin' e1.elide.ll
```

### Expected result

In favorable cases, heap allocation for the frame disappears / becomes alloca (highly example-sensitive).

### Why

CoroElide proves the frame does not escape.

### Counterexample

Store `std::coroutine_handle` into a global—elision should not apply.

---

## Example 5: Pipeline order matters

### Input

Presplit `e1.ll`.

### Commands

```bash
opt -passes='coro-elide' -S e1.ll -o e1.bad.ll
# vs
opt -passes='coro-early,coro-split,coro-elide' -S e1.ll -o e1.good.ll
```

### Expected result

Elide alone on presplit IR does not replicate the full split+elide result.

### Why

Elide depends on split allocation patterns.

### Counterexample

Assuming any single coro pass is sufficient for C++20 lowering—false.

---

## Example 6: Cleanup removes coro noise

### Input

`e1.split.ll` after split.

### Commands

```bash
opt -passes='coro-cleanup' -S e1.split.ll -o e1.clean.ll
grep llvm.coro e1.clean.ll || true
```

### Expected result

Fewer/zero residual coro intrinsics after cleanup (depending on what split left).

### Why

`coro-cleanup` is the janitor pass.

### Counterexample

Expecting cleanup to split frames—wrong pass.

---

## Pitfalls

- C++ headers and `-std=c++20` required for these samples.
- Opaque pointers only if you hand-write IR around coro.
- Names of resume functions differ; match by structure.
