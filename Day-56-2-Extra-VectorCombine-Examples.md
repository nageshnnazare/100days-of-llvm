# Day 56 Extra: VectorCombine Examples

Companion to [Day-56-0-VectorCombine.md](Day-56-0-VectorCombine.md). Deep dive: [Day-56-1-Extra-VectorCombine-DeepDive.md](Day-56-1-Extra-VectorCombine-DeepDive.md).

```bash
opt -passes=vector-combine -mcpu=skylake t.ll -S -o out.ll
opt -passes=vector-combine -debug-only=vector-combine t.ll -S
```

---

## Diagram

```text
   %v = load <4 x i32>, ptr %p
   %e = extractelement <4 x i32> %v, i32 0
   %s = add i32 %e, 1
   %w = insertelement <4 x i32> poison, i32 %s, i32 0

   VectorCombine folds the scalar
   op back into the vector, or
   shrinks a shuffle that only
   moves one lane:

   a cheaper shuffle / a scalar load
   when the other lanes are unused
```

VectorCombine cleans up vector IR after the vectorizers and after InstCombine have left awkward extract/insert pairs. It can turn a scalar operation on one lane back into a vector operation, or the other way when a scalar is cheaper. It is a peephole on vector idioms, not a vectorizer: it does not discover a new loop to widen.

## Example 1: Scalarize single demanded lane

**Input:**

```llvm
define i32 @e0(<4 x i32> %a, <4 x i32> %b) {
  %t = add <4 x i32> %a, %b
  %r = extractelement <4 x i32> %t, i32 0
  ret i32 %r
}
```

**Commands:** `vector-combine -mcpu=skylake`

**Expected result:** Scalar adds/extracts of lane 0 only (when profitable).

**Why:** Only one lane demanded.

**Counterexample:** Also extract lane 1—vector add more likely kept.

---

## Example 2: All lanes used — keep vector

**Input:**

```llvm
define <4 x i32> @all(<4 x i32> %a, <4 x i32> %b) {
  %t = add <4 x i32> %a, %b
  ret <4 x i32> %t
}
```

**Commands:** vector-combine.

**Expected result:** Unchanged add.

**Why:** Full demand; already canonical.

**Counterexample:** Example 1.

---

## Example 3: Shuffle cleanup (hand-written)

**Input:** redundant shuffle identity or shuffle of splat patterns (write a shuffle that reorders then another that undoes).

**Commands:** vector-combine + diff.

**Expected result:** Shuffles cancel or simplify.

**Why:** Canonicalization / peephole.

**Counterexample:** Single necessary permute for a real layout conversion—must remain.

---

## Example 4: Target dependence

**Input:** Example 1.

**Commands:** run with and without `-mcpu=skylake` (and another CPU if available).

**Expected result:** Different keep/scalarize decisions possible.

**Why:** TTI.

**Counterexample:** Identity fold that doesn’t need TTI—rarely, some clear IR cleanups.

---

## Example 5: After SLP

**Input:** SLP output that still has awkward extracts.

**Commands:**

```bash
opt -passes='slp-vectorizer,vector-combine' -mcpu=skylake t.ll -S
```

**Expected result:** Extra extract/shuffle noise reduced vs SLP alone.

**Why:** Cleanup pipeline role.

**Counterexample:** SLP alone already perfect—no further change.

---

## Example 6: Not a vectorizer

**Input:** four scalar adds (Day 54 Example 1 without running SLP).

**Commands:** `vector-combine` only.

**Expected result:** No `<4 x i32>` created.

**Why:** Peephole, not SLP.

**Counterexample:** Run `slp-vectorizer` first—vectors appear, then VectorCombine may tweak them.
