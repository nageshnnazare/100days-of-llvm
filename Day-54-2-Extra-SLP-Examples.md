# Day 54 Extra: SLP Examples

Companion to [Day-54-0-SLP.md](Day-54-0-SLP.md). Deep dive: [Day-54-1-Extra-SLP-DeepDive.md](Day-54-1-Extra-SLP-DeepDive.md).

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes f.c -o f.ll
opt -passes=slp-vectorizer -mcpu=skylake f.ll -S -o f.out.ll
opt -passes=slp-vectorizer -debug-only=SLP f.ll -S
```

---

## Diagram

```text
   scalar straight-line code:

     %a0 = load i32, ptr %p0
     %b0 = load i32, ptr %q0
     %c0 = add i32 %a0, %b0
     store i32 %c0, ptr %r0
     %a1 = load i32, ptr %p1      ; adjacent address
     %b1 = load i32, ptr %q1
     %c1 = add i32 %a1, %b1
     store i32 %c1, ptr %r1

   SLP bundles the pairs:

     %a = load <2 x i32>, ptr %p0
     %b = load <2 x i32>, ptr %q0
     %c = add <2 x i32> %a, %b
     store <2 x i32> %c, ptr %r0
```

SLP vectorizes straight-line code, not a loop. It looks for isomorphic instruction chains whose operands are adjacent in memory or are already vectors, and packs them into one vector instruction. A chain that is profitable as a bundle of two might be unprofitable as a bundle of four if the inputs have to be gathered. There is no trip count; the savings are inside one basic block.

## Example 1: Four adjacent adds + stores

**Input:**

```c
void f(int *p, int *a, int *b) {
  p[0] = a[0] + b[0];
  p[1] = a[1] + b[1];
  p[2] = a[2] + b[2];
  p[3] = a[3] + b[3];
}
```

**Commands:** SLP with `-mcpu=skylake`.

**Expected result:** Vector load/add/store of `<4 x i32>` (possibly after load combining).

**Why:** Perfect isomorphic consecutive store seed.

**Counterexample:** Store to `p[0], p[2], p[4], p[6]` only—strided; SLP may fail or need gather (often unprofitable).

---

## Example 2: External scalar use → extract

**Input:**

```c
int f(int *p, int *a, int *b) {
  int t0 = a[0] + b[0];
  int t1 = a[1] + b[1];
  int t2 = a[2] + b[2];
  int t3 = a[3] + b[3];
  p[0]=t0; p[1]=t1; p[2]=t2; p[3]=t3;
  return t0; /* external use of lane 0 */
}
```

**Commands:** SLP + inspect IR for `extractelement`.

**Expected result:** Vectorized body; `extractelement` for the return.

**Why:** External use of one lane.

**Counterexample:** Don’t return `t0`—no extract for that use.

---

## Example 3: Not profitable on generic CPU

**Input:** Example 1.

**Commands:** SLP **without** `-mcpu` vs with skylake.

**Expected result:** Generic may keep scalars; skylake vectorizes.

**Why:** TTI cost.

**Counterexample:** Force nothing—SLP has limited force flags compared to LV; CPU selection is the main lever.

---

## Example 4: Horizontal reduction

**Input:**

```c
int h(int a, int b, int c, int d) {
  return a + b + c + d;
}
```

**Commands:** `opt -passes=slp-vectorizer -mcpu=skylake`

**Expected result:** May build a vector and `llvm.vector.reduce.add` (or shuffle tree)—profitability-dependent for only four scalars.

**Why:** Reduction seeding.

**Counterexample:** `a + b + x()` where `x()` is a call with side effects—blocks reassociation/bundle.

---

## Example 5: PHI seed (basic block args)

**Input:** diamond CFG producing four similar values then storing consecutively (hand-written IR).

**Commands:** SLP debug.

**Expected result:** Sometimes PHIs seed a tree across the merge.

**Why:** PHI seeds exist.

**Counterexample:** Dissimilar PHI incomings—no tree.

---

## Example 6: SLP vs LV on a loop

**Input:** simple counted map loop.

**Commands:**

```bash
opt -passes=loop-vectorize -force-vector-width=4 t.ll -S -o lv.ll
opt -passes=slp-vectorizer t.ll -S -o slp.ll
```

**Expected result:** LV vectorizes the loop; SLP alone usually does **not** turn the whole loop into a vector loop (it may vectorize in-loop straight-line ops if unrolled manually).

**Why:** Different problems.

**Counterexample:** Fully unrolled 4-iteration loop body as straight-line stores—SLP can vectorize that body.
