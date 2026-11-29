# Day 51 Extra: LV Legality Deep Dive

Companion to [Day-51-0-LV-Legality.md](Day-51-0-LV-Legality.md). Examples: [Day-51-2-Extra-LV-Legality-Examples.md](Day-51-2-Extra-LV-Legality-Examples.md).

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

## 1. Where legality sits in LV

Within [`LoopVectorize.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/LoopVectorize.cpp):

```
find loops
  → LoopVectorizationLegality.canVectorize(...)
       → if false: remark + skip
  → cost model picks VF/UF   (Day 52)
  → build/optimize VPlan     (Day 53)
  → execute VPlan → IR
```

Legality is the gate. Cost may still choose VF=1 (no vectorization) even when legal.

## 2. LoopAccessInfo responsibilities

[`LoopAccessAnalysis.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/LoopAccessAnalysis.cpp) builds `LoopAccessInfo` for a loop:

- Dependence distance analysis between memory ops.
- Whether vectorization needs **runtime pointer checks**.
- Instruction sets that require checks / predicates.
- Report hooks for remarks.

Runtime checks compare base pointers / SCEV bounds so that if regions don’t overlap, the vector loop is safe; otherwise fall back to scalar.

## 3. Reductions

LV looks for phi patterns:

```
s = 0
for i:
  s = s + a[i]
```

Supported ops include integer add/mul/and/or/xor, min/max families, and FP reductions when fast-math flags allow reassociation. Without `reassoc` on `fadd`, FP reduction vectorization may be illegal/refused.

## 4. Inductions and FOR

- **Induction**: `i = i + step` primary IV; secondary inductions like `p += 4`.
- **First-order recurrence**: values that pass from iteration i−1 to i in a lane-shuffle style when vectorized (`a[i] = a[i-1] op …` in allowable form).

These become special recipes later in VPlan (`VPHeaderPHIRecipe`, recurrence shuffles).

## 5. Calls

A call is allowed only if:

- It is an intrinsic LV knows how to widen, or
- It has a suitable vector variant / VFABI mapping, or
- It is uniform and side-effect free in a way LV accepts,

otherwise legality fails. `printf` in a loop is the classic “no.”

## 6. Control flow

If-converted / predicated loops can be legal when every path’s memory ops can be masked. Complex CFG may fail legality or fail cost later. `switch` and multiple exits complicate things—early exits sometimes allowed with predication support depending on version.

## 7. Remarks you should collect

```bash
opt -passes=loop-vectorize -force-vector-width=4 \
  -pass-remarks=loop-vectorize \
  -pass-remarks-missed=loop-vectorize \
  -pass-remarks-analysis=loop-vectorize \
  t.ll -S 2>r.txt
```

Analysis remarks often state the exact illegal construct (“control flow”, “cannot identify array bounds”, “unsafe dependent memory”).

## 8. Force flags vs legality

| Flag | Effect |
| --- | --- |
| `-force-vector-width=N` | Choose VF=N if legal |
| `-force-vector-interleave=N` | UF choice |
| Neither | Cost model decides; may pick VF=1 |

Neither flag repairs an illegal dependence.

## 9. Prerequisites passes

Before LV in real pipelines: loop rotate, simplify, LCSSA, maybe IndVarSimplify. When experimenting with raw Clang `-disable-llvm-passes` IR, manually add:

```bash
opt -passes='mem2reg,loop-simplify,lcssa,loop-vectorize' ...
```

as needed for your test.

## 10. Source landmarks

Search in `LoopVectorize.cpp`:

- `LoopVectorizationLegality`
- `canVectorizeMemory`
- `addReduction`
- `isUniform`

In LAA: `runtimePointerChecks`, dependence distance.

## 11. Relation to interleaved access (Day 58)

Legality also decides whether strided groups can form **interleave groups**. That is still legality/analysis; lowering of shuffles to `ldN` is CodeGen (Day 58).

## 12. Takeaway

Legality = **semantic permission**. Learn to read LAA + remarks before tweaking cost flags.
