# Day 55 Extra: Load-Store Vectorizer Deep Dive

Companion to [Day-55-0-LoadStoreVectorizer.md](Day-55-0-LoadStoreVectorizer.md). Examples: [Day-55-2-Extra-LSV-Examples.md](Day-55-2-Extra-LSV-Examples.md).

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

## 1. Problem statement

Scalar IR after Clang often looks like:

```llvm
%0 = load i32, ptr %p
%1 = load i32, ptr %p+4
%2 = load i32, ptr %p+8
%3 = load i32, ptr %p+12
```

On AMDGPU, four scalar loads can be far worse than one `dwordx4` load. LSV rewrites the chain into a wide load before CodeGen selection.

## 2. Chain rules

From [`LoadStoreVectorizer.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp):

- Instructions in the **same BB**.
- Constant distance = size of element.
- Same access type sizes (homogeneous chain).
- Not volatile (generally); atomics excluded.
- Alignment adequate for the wide access per target.
- No interfering memory ops breaking the chain per AA.
- No address wraparound that would make adjacency false.

## 3. AA’s role

Between the first and last access, another store that may-alias the region can break vectorization of loads (might miss the new store). LSV queries AA to ensure the chain is uninterrupted.

## 4. Rewriting users

After a wide load, scalar users need lane values:

- `extractelement` from a vector, or
- bitcast wide integer + shifts/truncs (some targets prefer i128 etc.).

Stores reverse the pattern: insertelements / bitcast then wide store.

## 5. Target customization

The pass consults TTI / target-specific limits for maximum factor (2,4,8,16) and legal wide types. AMDGPU hooks historically pushed hard for this pass in the pipeline.

## 6. Vs SLP

SLP might also merge these loads **if** it vectorizes the whole compute tree. LSV runs even when arithmetic stays scalar—important when compute is divergent but memory is contiguous.

Order: both may appear; idempotent-ish if one already widened memory.

## 7. Vs LV interleaved

LV interleave groups handle `a[2*i], a[2*i+1]` **across loop iterations**. LSV handles **static adjacent** ops in one BB. Different analyses.

## 8. Debugging

```bash
opt -passes=load-store-vectorizer -debug-only=load-store-vectorizer t.ll -S 2>lsv.log
```

Confirm `DEBUG_TYPE` string in the source if the flag no-ops.

## 9. Failure modes

| Symptom | Cause |
| --- | --- |
| No merge | Different BBs / phi in between |
| No merge | align too low |
| No merge | intervening may-alias store |
| No merge | target max width 1 for type |

## 10. Source landmarks

Chain collection, `isConsecutiveAccess`, vectorize load/store helpers, TTI queries.

## 11. Study tip

Write IR by hand with perfect adjacency first; only then try C—Clang may already emit wide ops at higher opt, hiding LSV.

## 12. Takeaway

LSV = **BB-local adjacent memory merging**, GPU-motivated, arithmetic-agnostic.
