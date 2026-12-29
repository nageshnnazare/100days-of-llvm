# Day 108 Extra: LoopAccessAnalysis — Examples

See [Day-108-0-LoopAccessAnalysis.md](Day-108-0-LoopAccessAnalysis.md). Deep dive: [Day-108-1-Extra-LAA-DeepDive.md](Day-108-1-Extra-LAA-DeepDive.md).

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes='loop-simplify,loop-vectorize' -debug-only=loop-accesses -S file.ll -o file.out.ll 2>laa.log
```

## Diagram

```text
BEFORE vectorization (scalar loop, no checks):

  for i in 0..n-1:
      c[i] = a[i] + b[i]

AFTER LV with LAA memchecks (shape):

  if (runtime_no_overlap(a,b,c,n,VF))
      vector_loop
  else
      scalar_loop
```

Before/after is about **control-shape around the loop**, not the arithmetic. LAA supplies the predicates that become the `runtime_no_overlap` test. With `restrict`/noalias, the before shape may vectorize without that diamond.

---

## Example 1: Three arrays, may alias

### Input

```c
void add(float *a, float *b, float *c, int n) {
  for (int i = 0; i < n; ++i)
    c[i] = a[i] + b[i];
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes add.c -o add.ll
opt -passes='loop-simplify,loop-vectorize' -debug-only=loop-accesses -S add.ll -o add.out.ll 2>add.log
grep -i check add.log | head
```

### Expected result

Log mentions pointer checks / dependencies among `a`,`b`,`c`; IR may show a vector version guarded by icmp checks.

### Why

Without noalias, overlap is possible.

### Counterexample

`float * restrict a` (and friends)—checks often reduced/removed.

---

## Example 2: restrict pointers

### Input

```c
void add_r(float * restrict a, float * restrict b, float * restrict c, int n) {
  for (int i = 0; i < n; ++i)
    c[i] = a[i] + b[i];
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes add_r.c -o add_r.ll
# look for noalias on params
opt -passes='loop-simplify,loop-vectorize' -debug-only=loop-accesses -S add_r.ll -o add_r.out.ll 2>add_r.log
```

### Expected result

Fewer runtime memchecks; easier vectorization.

### Why

`noalias` answers overlap queries at compile time.

### Counterexample

Drop `restrict`—back to Example 1.

---

## Example 3: Loop-carried dependence

### Input

```c
void dep(float *a, int n) {
  for (int i = 1; i < n; ++i)
    a[i] = a[i - 1] + 1;
}
```

### Commands

```bash
opt -passes='loop-simplify,loop-vectorize' -debug-only=loop-accesses -S dep.ll -o dep.out.ll 2>dep.log
```

### Expected result

Unsafe dependence distance 1; typically no ordinary wide vectorization (or special handling fails).

### Why

Each iteration reads the previous store.

### Counterexample

`a[i] = b[i-1] + 1` with `a`/`b` noalias—different dependence story.

---

## Example 4: Invariant load

### Input

```c
float inv(float *a, float *p, int n) {
  float s = 0;
  for (int i = 0; i < n; ++i)
    s += a[i] * (*p);
  return s;
}
```

### Commands

```bash
opt -passes='loop-simplify,loop-vectorize' -debug-only=loop-accesses -S inv.ll 2>inv.log
```

### Expected result

`*p` treated as invariant/uniform; can be broadcast in a vector loop.

### Why

Address of `*p` does not depend on induction variable.

### Counterexample

`s += a[i] * p[i]`—strided second load.

---

## Example 5: Symbolic trip, still checkable

### Input

```c
void mid(float *a, float *b, int n) {
  for (int i = 0; i < n; ++i)
    a[i] = b[i];
}
```

### Commands

```bash
opt -passes='loop-simplify,loop-vectorize' -debug-only=loop-accesses -S mid.ll 2>mid.log
```

### Expected result

Runtime checks involving `n` and bases of `a`/`b` when aliasing unknown.

### Why

SCEV knows affine accesses; overlap still runtime.

### Counterexample

Indirect `a[idx[i]]`—harder/bail out.

---

## Example 6: Consumer beyond LV (conceptual)

### Input

Same as Example 1 IR.

### Commands

```bash
# LoopLoadElimination also uses LAA in the pipeline; study with:
opt -passes='loop-simplify,loop-load-elim' -S add.ll -o lle.ll
```

### Expected result

May forward loads when LAA proves safety; otherwise leave IR alone.

### Why

LAA is shared analysis infrastructure.

### Counterexample

Assuming only LoopVectorize links to LAA—false.

---

## Pitfalls

- Need `loop-simplify` for clean experiments.
- Debug strings differ by version—read the log you have.
- Opaque `ptr` in hand IR.
