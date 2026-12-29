# Day 109 Extra: Loop predication / IRCE — Examples

See [Day-109-0-LoopPredication-IRCE.md](Day-109-0-LoopPredication-IRCE.md). Deep dive: [Day-109-1-Extra-IRCE-DeepDive.md](Day-109-1-Extra-IRCE-DeepDive.md).

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes='loop-simplify,lcssa,irce' -S file.ll -o file.irce.ll
opt -passes='loop-simplify,lcssa,loop-predication' -S file.ll -o file.lp.ll
```

## Diagram

```text
BEFORE (one loop + check):

  for (i=0; i<n; ++i)
      if (i < len) use(i)

AFTER IRCE (shape):

  for (i=0; i<pre_end; ++i)   if (i < len) use(i)   // pre
  for (; i<main_end; ++i)      use(i)                // main, no check
  for (; i<n; ++i)             if (i < len) use(i)   // post
```

Before/after IR shape for IRCE: one loop becomes up to three. Exact bounds are SCEV-driven (`min`/`max` of `n` and `len`). If your build does not fire on a C sample, lower a closer IR pattern from `llvm/test/Transforms/IRCE` and re-run—the diagram still names the intended structure.

---

## Example 1: Classic IRCE candidate

### Input

```c
void f(int *a, int n, int len) {
  for (int i = 0; i < n; ++i)
    if (i < len)
      a[i]++;
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes f.c -o f.ll
opt -passes='loop-simplify,lcssa,irce' -debug-only=irce -S f.ll -o f.irce.ll 2>irce.log
```

### Expected result

When IRCE applies: multiple loops / eliminated check in the main range. If it no-ops, the log explains (trip/check form).

### Why

Affine `i < len` inside counted loop.

### Counterexample

`if (a[i] < len)`—not an IV range check.

---

## Example 2: Non-affine refusal

### Input

```c
void g(int *a, int n) {
  for (int i = 0; i < n; ++i)
    if (i * i < n)
      a[i]++;
}
```

### Commands

```bash
opt -passes='loop-simplify,lcssa,irce' -S g.ll -o g.irce.ll
```

### Expected result

Generally **no** IRCE split (non-affine).

### Why

`i*i` breaks inductive linear range solving.

### Counterexample

`if (i < n)` with same loop—candidate shape.

---

## Example 3: loop-predication alone

### Input

IR with `llvm.experimental.guard` or the forms LoopPredication recognizes (prefer a test from `llvm/test/Transforms/LoopPredication/`).

### Commands

```bash
opt -passes='loop-simplify,lcssa,loop-predication' -debug-only=loop-predication -S test.ll -o test.lp.ll
```

### Expected result

Guards/checks widened to loop-invariant predicates when legal.

### Why

That is the pass’s job—different from IRCE cloning.

### Counterexample

Expecting pre/main/post loops from predication—wrong pass.

---

## Example 4: Need LoopSimplify

### Input

Messy loop without preheader (hand-mangled IR).

### Commands

```bash
opt -passes=irce -S messy.ll -o messy.out.ll
opt -passes='loop-simplify,lcssa,irce' -S messy.ll -o messy.ok.ll
```

### Expected result

Second pipeline much more likely to succeed.

### Why

Both passes assume canonical loop form.

### Counterexample

Assuming IRCE inserts its own preheaders for all cases—still run `loop-simplify`.

---

## Example 5: Full trip already safe

### Input

```c
void h(int *a, int n) {
  for (int i = 0; i < n; ++i)
    if (i < n)
      a[i]++;
}
```

### Commands

```bash
opt -passes='loop-simplify,lcssa,instcombine,irce' -S h.ll -o h.out.ll
```

### Expected result

Check may fold as always true (`i < n` in a `i < n` loop) even before IRCE; IRCE may be unnecessary.

### Why

SCEV/InstCombine prove redundancy.

### Counterexample

`if (i < m)` with unrelated `m`—real IRCE/predication territory.

---

## Example 6: Compare the two passes on one file

### Input

Example 1’s `f.ll`.

### Commands

```bash
opt -passes='loop-simplify,lcssa,irce' -S f.ll -o f.irce.ll
opt -passes='loop-simplify,lcssa,loop-predication' -S f.ll -o f.lp.ll
diff -u f.irce.ll f.lp.ll | head
```

### Expected result

Different shapes when both fire; often only one fires on a given IR dialect.

### Why

Different algorithms (split vs widen).

### Counterexample

Claiming the pass names are aliases—false.

---

## Pitfalls

- Tests in-tree are more reliable than random C for seeing a fire.
- Opaque `ptr` in hand IR.
- Do not invent source line numbers.
