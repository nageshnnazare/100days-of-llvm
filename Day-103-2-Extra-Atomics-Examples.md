# Day 103 Extra: Atomics — Examples

See [Day-103-0-Atomics.md](Day-103-0-Atomics.md). Deep dive: [Day-103-1-Extra-Atomics-DeepDive.md](Day-103-1-Extra-Atomics-DeepDive.md).

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes=instcombine -S file.ll -o file.out.ll
```

## Diagram

```text
BEFORE (racy non-atomic flag):

  Thread A:  store i32 1, ptr %flag
  Thread B:  load i32, ptr %flag
       (no release/acquire labels on ops)

AFTER (corrected publish flag):

  Thread A:  store atomic i32 1, ptr %flag release
  Thread B:  load atomic i32, ptr %flag acquire
       (happens-before edge possible)
```

The before/after IR shape is the smallest concurrency fix: same addresses, same values, different instruction kinds and orderings. Optimizers and hardware may treat the before program as UB under race; the after program is the usual flag handshake. Payload data still needs the “writes before release / reads after acquire” discipline.

---

## Example 1: C11 release store

### Input

```c
#include <stdatomic.h>
void set(atomic_int *p) {
  atomic_store_explicit(p, 1, memory_order_release);
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes set.c -o set.ll
grep atomic set.ll
```

### Expected result

`store atomic i32 1, ptr %p release` (type widths may vary by platform headers).

### Why

Release matches `memory_order_release`.

### Counterexample

`memory_order_relaxed` → `store atomic … monotonic` (no release sync).

---

## Example 2: Acquire load spin

### Input

```c
#include <stdatomic.h>
int wait(atomic_int *p) {
  while (atomic_load_explicit(p, memory_order_acquire) == 0)
    ;
  return 1;
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes wait.c -o wait.ll
grep -E 'atomic|br' wait.ll
```

### Expected result

Loop with `load atomic … acquire` and a compare/branch.

### Why

Acquire load can sync with a release store on `%p`.

### Counterexample

Non-atomic `int *p` load in a loop—race UB vs a concurrent writer.

---

## Example 3: atomicrmw add

### Input

```llvm
define i32 @inc(ptr %p) {
  %old = atomicrmw add ptr %p, i32 1 monotonic
  ret i32 %old
}
```

### Commands

```bash
opt -passes=verify -disable-output inc.ll
opt -passes=instcombine -S inc.ll -o inc.out.ll
```

### Expected result

Valid RMW; returns previous value. InstCombine usually leaves it alone.

### Why

RMW is a single atomic read-modify-write.

### Counterexample

```llvm
%v = load i32, ptr %p
%n = add i32 %v, 1
store i32 %n, ptr %p
```
—not atomic; races with other writers.

---

## Example 4: cmpxchg

### Input

```llvm
define i1 @cas(ptr %p, i32 %exp, i32 %new) {
  %pair = cmpxchg ptr %p, i32 %exp, i32 %new seq_cst seq_cst
  %ok = extractvalue { i32, i1 } %pair, 1
  ret i1 %ok
}
```

### Commands

```bash
opt -passes=verify -disable-output cas.ll
```

### Expected result

Verifier accepts; `%ok` is success bit.

### Why

Classic compare-exchange IR shape.

### Counterexample

Failure ordering stronger than success—invalid IR (rejected by verifier / LangRef).

---

## Example 5: fence

### Input

```llvm
define void @bar() {
  fence release
  ret void
}
```

### Commands

```bash
opt -passes=verify -disable-output fence.ll
```

### Expected result

Valid standalone fence.

### Why

Ordering without a memory location.

### Counterexample

Expecting a fence alone to make two racy non-atomic accesses on another thread defined without any atomic synchronizes-with partner—model does not work that way.

---

## Example 6: volatile ≠ atomic

### Input

```c
void v(volatile int *p, int x) { *p = x; }
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes v.c -o v.ll
grep store v.ll
```

### Expected result

`store volatile` **without** `atomic` / ordering.

### Why

Volatile is a different IR bit.

### Counterexample

`atomic_store` / `_Atomic`—emits atomic store with an ordering.

---

## Pitfalls

- Platform headers may use libcalls for wide atomics—still study the IR you get.
- Opaque pointers: `ptr` only in hand-written samples.
- Do not invent source line numbers in `!dbg` metadata for notes.
