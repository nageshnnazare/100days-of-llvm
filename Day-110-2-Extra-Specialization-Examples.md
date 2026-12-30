# Day 110 Extra: Specialization & splitting — Examples

See [Day-110-0-Specialization-and-Splitting.md](Day-110-0-Specialization-and-Splitting.md). Deep dive: [Day-110-1-Extra-Specialization-DeepDive.md](Day-110-1-Extra-Specialization-DeepDive.md).

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes=help | grep -iE 'special|hotcold|partial'
```

## Diagram

```text
BEFORE specialization:

  define @callee(i32 %x) { ... uses %x ... }
  call @callee(i32 1)
  call @callee(i32 %v)

AFTER specialization (shape):

  define @callee(i32 %x) { ... }
  define @callee.spec(i32 /* const 1 folded */) { ... }
  call @callee.spec()        ; or call with const absorbed
  call @callee(i32 %v)
```

Before/after IR shape for function specialization: a new clone appears; constant call sites retarget; general call sites keep the original. Hot-cold’s diagram lives in the main notes—use this one when reading specialization dumps.

---

## Example 1: Constant-arg specialization candidate

### Input

```c
__attribute__((noinline))
int calc(int mode, int x) {
  if (mode == 1)
    return x + 1;
  return x - 1;
}
int hot(int x) { return calc(1, x); }
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes spec.c -o spec.ll
opt -passes=function-specialization -S spec.ll -o spec.out.ll
# try func-specialization if that is the registered name
grep -E 'define|call' spec.out.ll
```

### Expected result

When the pass fires: a specialized `calc` clone with `mode == 1` folded; `hot` calls the clone.

### Why

Constant `1` unlocks branch fold in the clone.

### Counterexample

Only call is `calc(mode, x)` with unknown `mode`—no specialization.

---

## Example 2: Hot-cold with cold attribute

### Input

```c
__attribute__((cold, noinline))
void error_path(int e);
int work(int x) {
  if (x == 0) {
    error_path(x);
    return -1;
  }
  return x;
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes hc.c -o hc.ll
opt -passes=hotcoldsplit -S hc.ll -o hc.out.ll
grep -E 'define|cold' hc.out.ll
```

### Expected result

May outline cold region into a `*.cold.*` function (threshold-dependent). Even if outlining skips, `cold` on `error_path` remains a static hint.

### Why

Cold attribute marks unlikely path for splitting heuristics.

### Counterexample

Same code without `cold` and without profile—less likely to split.

---

## Example 3: Pass name discovery

### Input

None—toolchain query.

### Commands

```bash
opt -passes=help 2>&1 | grep -iE 'special|hotcold|partial-inlin'
```

### Expected result

Lists the registered new-PM names for your LLVM build.

### Why

Facts use `func-specialization` / `hotcoldsplit`; registered strings can differ by version.

### Counterexample

Hardcoding an old pass manager flag (`-hotcoldsplit` alone as legacy) without checking help.

---

## Example 4: Partial inliner motivation IR

### Input

Prefer an in-tree test under `llvm/test/Transforms/PartialInlining/` (patterns evolve). Conceptually:

```c
__attribute__((noinline))
int big(int x) {
  if (x < 0) { /* large cold cleanup */ return -1; }
  return x + 1; /* tiny hot */
}
int caller(int x) { return big(x); }
```

### Commands

```bash
opt -passes=partial-inliner -S big.ll -o big.pi.ll
```

### Expected result

Cold region outlined; hot stub may be inlined into `caller` when profitable.

### Why

Partial inliner avoids inlining the huge cold cleanup.

### Counterexample

Full `-passes=inline` may refuse the whole `big` on size, leaving a call—or inline everything if thresholds allow (different policy).

---

## Example 5: Specialization vs inline

### Input

Example 1 IR.

### Commands

```bash
opt -passes=inline -S spec.ll -o spec.inline.ll
opt -passes=function-specialization -S spec.ll -o spec.spec.ll
```

### Expected result

Inlining may absorb `calc` into `hot` entirely; specialization keeps a cloned function shared among constant call sites.

### Why

Different code-size tradeoffs.

### Counterexample

Treating specialization as “just inlining”—false.

---

## Example 6: Multiple call sites, mixed constants

### Input

```c
__attribute__((noinline))
int calc(int mode, int x) {
  if (mode == 1) return x + 1;
  if (mode == 2) return x + 2;
  return x;
}
int a(int x) { return calc(1, x); }
int b(int x) { return calc(2, x); }
int c(int x, int m) { return calc(m, x); }
```

### Commands

```bash
opt -passes=function-specialization -S mix.ll -o mix.out.ll
```

### Expected result

Possible clones for `1` and `2`; `c` still calls general `calc`.

### Why

Only constant sites specialize.

### Counterexample

Forcing one clone for all modes—cannot fold both `1` and `2` in one body.

---

## Pitfalls

- Confirm pass names with `opt -passes=help`.
- Opaque `ptr` if you hand-write memory examples.
- Thresholds mean “did nothing” is a valid outcome—use lit tests for guaranteed fires.
- Do not invent source line numbers.
