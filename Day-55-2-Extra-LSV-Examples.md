# Day 55 Extra: Load-Store Vectorizer Examples

Companion to [Day-55-0-LoadStoreVectorizer.md](Day-55-0-LoadStoreVectorizer.md). Deep dive: [Day-55-1-Extra-LSV-DeepDive.md](Day-55-1-Extra-LSV-DeepDive.md).

```bash
opt -passes=load-store-vectorizer t.ll -S -o out.ll
opt -passes=load-store-vectorizer -debug-only=load-store-vectorizer t.ll -S
```

---

## Diagram

```text
   %v0 = load i32, ptr %p
   %v1 = load i32, ptr %p1     ; %p1 = %p + 4
   %v2 = load i32, ptr %p2     ; %p2 = %p + 8
   %v3 = load i32, ptr %p3

   no other memory op between them
   that may alias

   LoadStoreVectorizer:

   %v = load <4 x i32>, ptr %p
   ; then extractelements if the
   ; four scalars are still needed
```

The load/store vectorizer groups consecutive loads or stores in one block into a single wider access. It does not search for arithmetic to widen; SLP does that. A call or a possible aliasing store between the loads blocks the group. The pass is aimed at targets, such as GPUs, where a wide load is much cheaper than four narrow ones.

## Example 1: Adjacent i32 loads

**Input:**

```llvm
define <2 x i32> @ld2(ptr align 8 %p) {
  %a = load i32, ptr %p, align 8
  %p1 = getelementptr i8, ptr %p, i64 4
  %b = load i32, ptr %p1, align 4
  %v0 = insertelement <2 x i32> poison, i32 %a, i32 0
  %v1 = insertelement <2 x i32> %v0, i32 %b, i32 1
  ret <2 x i32> %v1
}
```

**Commands:** `load-store-vectorizer`

**Expected result:** Single wide load feeding the return (possibly simplifying inserts).

**Why:** Adjacent chain, good align.

**Counterexample:** Put a `store` to `%p` between the loads—chain breaks.

---

## Example 2: Adjacent stores

**Input:**

```llvm
define void @st2(ptr align 8 %p, i32 %a, i32 %b) {
  store i32 %a, ptr %p, align 8
  %p1 = getelementptr i8, ptr %p, i64 4
  store i32 %b, ptr %p1, align 4
  ret void
}
```

**Commands:** LSV.

**Expected result:** One `<2 x i32>` (or i64) store.

**Why:** Adjacent stores.

**Counterexample:** Store `%b` first then `%a` with intervening unknown call—may refuse.

---

## Example 3: Stride ≠ element size

**Input:** loads at offsets 0 and 8 for i32 (stride 8).

**Commands:** LSV.

**Expected result:** No merge into a packed `<2 x i32>` adjacent vector (gap).

**Why:** Not consecutive elements.

**Counterexample:** Offsets 0 and 4—merge candidate.

---

## Example 4: Cross-BB chain fails

**Input:** load in BB1, load adjacent in BB2 after a branch.

**Commands:** LSV.

**Expected result:** No merge.

**Why:** Same-BB requirement.

**Counterexample:** Sink both loads into one BB first—then LSV can fire.

---

## Example 5: LSV vs SLP

**Input:** four adjacent loads + four scalar adds + four stores.

**Commands:**

```bash
opt -passes=load-store-vectorizer t.ll -S -o lsv.ll
opt -passes=slp-vectorizer -mcpu=skylake t.ll -S -o slp.ll
```

**Expected result:** LSV widens memory, leaves adds scalar; SLP may widen memory **and** adds.

**Why:** Scope difference.

**Counterexample:** Memory-only function—both may look similar on loads/stores.

---

## Example 6: Alignment refusal

**Input:** adjacent i32 loads all `align 1`.

**Commands:** LSV on a target picky about alignment.

**Expected result:** May not form wide load; debug explains.

**Why:** Wide align rules.

**Counterexample:** `align 16` base pointer—merge succeeds.
