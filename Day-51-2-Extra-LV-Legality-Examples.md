# Day 51 Extra: LV Legality Examples

Companion to [Day-51-0-LV-Legality.md](Day-51-0-LV-Legality.md). Deep dive: [Day-51-1-Extra-LV-Legality-DeepDive.md](Day-51-1-Extra-LV-Legality-DeepDive.md).

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes f.c -o f.ll
opt -passes='loop-simplify,lcssa,loop-vectorize' -force-vector-width=4 \
  -pass-remarks-analysis=loop-vectorize f.ll -S -o f.out.ll
```

---

## Diagram

```text
   for (i = 0; i < n; ++i)
     a[i] = b[i] + c[i];

   legality checklist:
     [x] loop is in simplified form
     [x] trip count is affine (SCEV)
     [x] no loop-carried dependence on a, b, c
     [x] types have a legal vector equivalent
     [ ] a call in the body is vectorizable?  if not, stop

   if every box passes, the loop may be
   vectorized at some VF. Cost is a later day.
```

Legality is the yes-or-no before any cost comparison. The loop vectorizer asks LoopAccessAnalysis whether the memory operations are independent at the chosen vector width, asks SCEV for a trip count, and rejects loops with irreducible control or with calls it cannot vectorize. A legal loop can still be unprofitable. That decision is the cost model.

## Example 1: Trivial map loop

**Input:**

```c
void add(float * restrict a, float * restrict b, float * restrict c, int n) {
  for (int i = 0; i < n; ++i)
    c[i] = a[i] + b[i];
}
```

**Commands:** as above with `-force-vector-width=4`.

**Expected result:** Vector body with `<4 x float>` load/fadd/store (or VPlan-executed equivalent).

**Why:** No carried dependence; noalias helps.

**Counterexample:** Remove `restrict` and use overlapping pointers at runtime—checks may guard; forced overlap falls back scalar.

---

## Example 2: Integer reduction

**Input:**

```c
int sum(int * restrict a, int n) {
  int s = 0;
  for (int i = 0; i < n; ++i) s += a[i];
  return s;
}
```

**Commands:** force VF=4 + remarks.

**Expected result:** Vectorized reduction (horizontal reduce at end).

**Why:** Allowed add reduction.

**Counterexample:** `s += a[i] + s` weird forms / non-reduction phis—may fail recognition.

---

## Example 3: Call blocks legality

**Input:**

```c
#include <stdio.h>
void dump(int *a, int n) {
  for (int i = 0; i < n; ++i)
    printf("%d\n", a[i]);
}
```

**Commands:** `loop-vectorize` + remarks-missed.

**Expected result:** Not vectorized; remark about call.

**Why:** `printf` not widenable.

**Counterexample:** Replace with `a[i] = a[i] + 1`—legal.

---

## Example 4: FP reduction needs FMF

**Input:**

```c
float fsum(float * restrict a, int n) {
  float s = 0;
  for (int i = 0; i < n; ++i) s += a[i];
  return s;
}
```

**Commands:** compare default IR vs compiling with `-ffast-math` (or add `reassoc` on `fadd` in IR).

**Expected result:** Without reassoc, LV may refuse FP reduction; with fast-math flags, may vectorize.

**Why:** Vector FP reduction reorders adds.

**Counterexample:** Explicit `fadd reassoc contract` on the reduction op in IR—legal for LV’s rules.

---

## Example 5: Runtime checks without noalias

**Input:**

```c
void add(float *a, float *b, float *c, int n) {
  for (int i = 0; i < n; ++i)
    c[i] = a[i] + b[i];
}
```

**Commands:** vectorize and look for bound-check / memcheck blocks before the vector loop.

**Expected result:** Vector loop present but **predicated on runtime no-overlap checks**; scalar fallback exists.

**Why:** LAA cannot prove disjointness statically.

**Counterexample:** `restrict` on all pointers—checks often disappear.

---

## Example 6: Force width cannot save illegal loops

**Input:** Example 3 (`printf` loop).

**Commands:** `-force-vector-width=16 -force-vector-interleave=4`

**Expected result:** Still not vectorized.

**Why:** Flags select VF/UF among **legal** options; they don’t bypass legality.

**Counterexample:** Example 1 with the same flags—vectorizes at VF 16 if target/TTI allows (or still legal then cost/TTI limited).
