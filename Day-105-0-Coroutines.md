# Day 105: Coroutines

LLVM coroutines lower via intrinsics (`llvm.coro.id`, `coro.begin`, `coro.suspend`, `coro.end`, `coro.save`) and passes **`coro-early`**, **`coro-split`**, **`coro-elide`**, **`coro-cleanup`**. **CoroSplit** builds a **frame** plus **ramp** / **resume** (and destroy) functions. **CoroElide** can stack-allocate the frame when the coroutine does not escape. Clang C++20 `co_await` targets this representation. Deep dive: [Day-105-1-Extra-Coro-DeepDive.md](Day-105-1-Extra-Coro-DeepDive.md). Examples: [Day-105-2-Extra-Coro-Examples.md](Day-105-2-Extra-Coro-Examples.md).

## Why

Coroutines suspend mid-function and resume later. Encoding that as a state machine by hand in every frontend is painful; LLVM provides a shared SSA-friendly “presplit” form, then splits into CPS-like resume functions and a heap/stack frame for live values across suspends.

## Diagram

```text
PRESCRIPT (presplit) coroutine:

  +---------------------------+
  | ramp / coro body          |
  |  coro.id / coro.begin     |
  |  ... code ...             |
  |  coro.suspend  ----+      |
  |  ... code ...      |      |
  |  coro.suspend  ----+------+--> suspend points
  |  coro.end             |
  +---------------------------+

AFTER CoroSplit:

  +-------------+     +------------------+
  | Frame object|     | @foo (ramp)      |
  |  state /    |<----|  alloc frame     |
  |  spilled    |     |  call resume?    |
  |  values     |     +------------------+
  +------+------+
         ^
         | uses frame
         v
  +------------------+     +------------------+
  | @foo.resume      |     | @foo.destroy     |
  |  switch(state)   |     |  free / cleanup  |
  |  continue chunks |     +------------------+
  +------------------+
```

Before split, the function looks almost like a normal SSA function with coroutine intrinsics marking suspend points. After `coro-split`, live values across suspends become slots in a frame type; control restarts in `resume` by switching on a suspend index. The ramp function is what callers invoke to create/start the coroutine. CoroElide may replace heap allocation with a stack frame in the caller when the handle does not escape.

## The idea

1. Frontend emits coro intrinsics + `coroutine` attributes.
2. `coro-early` does early setup / shape.
3. `coro-split` builds frame + resume/destroy; outline suspended continuations.
4. `coro-elide` heap elision when safe.
5. `coro-cleanup` removes residual coro junk.

## Pipeline position and opt pass name

| Pass | Name |
|------|------|
| CoroEarly | `coro-early` |
| CoroSplit | `coro-split` |
| CoroElide | `coro-elide` |
| CoroCleanup | `coro-cleanup` |

Docs: [Coroutines.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/Coroutines.rst). Code: [CoroSplit.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Coroutines/CoroSplit.cpp), [CoroElide.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Coroutines/CoroElide.cpp).

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -std=c++20 file.cpp -o file.ll
opt -passes='coro-early,coro-split,coro-elide,coro-cleanup' -S file.ll -o file.coro.ll
```

## Core concepts

### Intrinsics

- `llvm.coro.id` — identity / promise info
- `llvm.coro.begin` — frame pointer
- `llvm.coro.save` / `llvm.coro.suspend` — suspend sequence
- `llvm.coro.end` — completion

### Frame

Struct of spilled SSA values + suspend index / promise as needed.

### Ramp vs resume

Caller calls ramp; resume continues after suspend.

### Elision

If the coroutine handle does not escape the caller, allocate frame on caller stack (no heap).

## Algorithm

CoroSplit (conceptual):

1. Find coro.begin / suspends.
2. Compute values live across suspends → frame fields.
3. Create resume/destroy functions with a switch on suspend point.
4. Rewrite body to spill/reload via frame.
5. Ramp allocates (or receives) frame and starts.

CoroElide: analyze callers; replace allocation with alloca when safe.

## Code map

| Piece | Link |
|-------|------|
| Coroutines.rst | [llvm/docs/Coroutines.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/Coroutines.rst) |
| CoroSplit | [llvm/lib/Transforms/Coroutines/CoroSplit.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Coroutines/CoroSplit.cpp) |
| CoroElide | [llvm/lib/Transforms/Coroutines/CoroElide.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Coroutines/CoroElide.cpp) |

## Worked example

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

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -std=c++20 t.cpp -o t.ll
grep llvm.coro t.ll
opt -passes='coro-early,coro-split' -S t.ll -o t.split.ll
```

Expect coro intrinsics pre-split; after split, frame types and `@f.resume`-style functions (names vary).

## Hands-on

1. Dump IR before any coro pass; list intrinsics.
2. Run `coro-split` only; inspect new functions.
3. Build a case where handle escapes → elide fails.
4. Read Coroutines.rst “coroutine structure” section.

## Pitfalls

- Running late opts before coro-split on incomplete coro IR.
- Expecting elision always—escapes kill it.
- Confusing C++ promise codegen with LLVM frame layout.
- Mixing async runtime schedules with IR suspend semantics.

## Neighbors

- **Day 104 EH** — coro + exceptions interaction is delicate.
- **Inlining** — affects elision.
- **Heap optimizers** — allocation of frames.
- **Clang Sema coroutines** — frontend.

## Check yourself

**Q1.** Pass that builds the frame?  
**A1.** `coro-split` (CoroSplit).

**Q2.** Pass for heap elision?  
**A2.** `coro-elide`.

**Q3.** Intrinsic for suspend?  
**A3.** `llvm.coro.suspend` (with `coro.save`).

**Q4.** Docs file?  
**A4.** `llvm/docs/Coroutines.rst`.

**Q5.** What is the ramp function?  
**A5.** The callable entry that creates/starts the coroutine.

**Q6.** When can CoroElide stack-allocate?  
**A6.** When the coroutine handle/frame does not escape the caller.

**Q7.** Early pass name?  
**A7.** `coro-early`.

**Q8.** Cleanup pass?  
**A8.** `coro-cleanup`.

Extras: [DeepDive](Day-105-1-Extra-Coro-DeepDive.md) · [Examples](Day-105-2-Extra-Coro-Examples.md).

## Extra study notes (length)

### Pass order mnemonic

**Early → Split → Elide → Cleanup.** Skipping Split before Elide is the most common self-inflicted failure when building a custom pipeline.

### What belongs in the frame

Anything a resume function must see after a suspend: values, allocas that survive, promise storage as lowered by the frontend. Values that are dead at suspend need not spill.

### Practice drill

Take a C++20 coroutine with one `co_await`, dump presplit IR, list each `llvm.coro.*` call, then run split and map each suspend index to a resume switch case.

## Intrinsic map (study sheet)

| Intrinsic | Role |
|-----------|------|
| `llvm.coro.id` | Coroutine identity / promise ptr info |
| `llvm.coro.begin` | Returns frame / handle base |
| `llvm.coro.save` | Prepare to suspend |
| `llvm.coro.suspend` | Suspend point (returns code) |
| `llvm.coro.end` | Final suspend / end |
| `llvm.coro.free` / alloc family | Allocation hooks (see docs) |

Exact sibling intrinsics evolve—Coroutines.rst is authoritative.

### Ramp responsibilities

1. Allocate or receive frame
2. Initialize promise / state
3. Start running until first suspend or completion
4. Return a language-level handle/object

Resume continues; destroy cleans up; do not confuse the three.
