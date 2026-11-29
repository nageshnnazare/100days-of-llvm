# Day 51: Loop Vectorizer Legality

Extra notes: [DeepDive](Day-51-1-Extra-LV-Legality-DeepDive.md) · [Examples](Day-51-2-Extra-LV-Legality-Examples.md)

## Why

The loop vectorizer (LV) can turn a scalar loop into a vector loop—but only when doing so **preserves semantics**. **Legality** answers: “Is there *any* VF for which this loop can be vectorized?” Cost (Day 52) answers: “Is it profitable?” VPlan (Day 53) answers: “What vector IR do we emit?”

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

## The idea

Class **`LoopVectorizationLegality`** inside [`LoopVectorize.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/LoopVectorize.cpp) uses:

- Loop structure (simplified form, single latch, …)
- SCEV trip counts
- **`LoopAccessInfo`** from [`LoopAccessAnalysis.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/LoopAccessAnalysis.cpp) for dependences and runtime pointer checks
- Recognition of reductions, inductions, first-order recurrences, uniform ops, predication needs

If legality fails, LV bails (remarks explain why). If it passes with runtime checks, LV may emit a vector loop guarded by overlap tests.

## Pipeline position and `opt -passes=` name

```bash
opt -passes=loop-vectorize -force-vector-width=4 input.ll -S -o out.ll
opt -passes=loop-vectorize -force-vector-width=4 -pass-remarks-analysis=loop-vectorize input.ll -S
opt -passes=loop-vectorize -debug-only=loop-vectorize input.ll -S
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
# Usually also need loop-simplify / lcssa / maybe rotate for real loops:
opt -passes='loop-simplify,lcssa,loop-vectorize' ...
```

Forcing width separates legality from cost: `-force-vector-width=4` still requires legality.

## Core concepts

### Structural requirements

- Loop in **simplified form** (one preheader, latch understanding).
- Typically **single latch**.
- Computable trip count or a runtime trip count LV can handle.
- Innermost-loop focus for classic LV (outer-loop vectorization is a separate/native path).

### Memory dependences

Loop-carried dependences that a chosen VF would violate block vectorization—unless:

- Distance is large enough for that VF, or
- **Runtime checks** prove pointers don’t overlap (`LAA` memory dependence + runtime pointer check generation).

### Allowed idioms

- **Reductions**: add, mul, and, or, xor, min, max; `fadd`/`fmul` with reassoc/contract FMF as required.
- **Inductions**: primary IV and secondary inductions.
- **First-order recurrences**: `x[i] = x[i-1] + …` patterns LV knows.
- **Uniforms**: values same across lanes.
- **Predicated blocks**: if/else in loop when masking/predication cost allows (legality + later cost).

### Disallowed (typical)

- Arbitrary calls (unless vectorizable / vector ABI / mapped intrinsic).
- Throwing instructions.
- Divergent unknown memory (unanalyzable pointers).
- Loop-variant stride that isn’t representable as vectorizable access.

## Algorithm (legality phase)

1. Check loop form + early exits.
2. Collect loads/stores; run LAA.
3. Identify induction/reduction/FOR candidates.
4. Reject unsafe ops (bad calls, etc.).
5. Determine if runtime checks are required/possible.
6. Hand results to cost model / VPlan build.

## Code map

| Piece | Link |
| --- | --- |
| LV + legality | [`LoopVectorize.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/LoopVectorize.cpp) |
| LAA | [`LoopAccessAnalysis.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/LoopAccessAnalysis.cpp) |
| Docs | [`llvm/docs/VectorizationPlan.rst`](https://github.com/llvm/llvm-project/blob/main/llvm/docs/VectorizationPlan.rst) (context) |

## Worked example — legal

```c
void add(float * restrict a, float * restrict b, float * restrict c, int n) {
  for (int i = 0; i < n; i++)
    c[i] = a[i] + b[i];
}
```

`restrict` (noalias) helps avoid runtime checks; without it, LAA may emit checks. With `-force-vector-width=4`, expect `<4 x float>` ops when legal.

## Worked example — illegal dependence

```c
void dep(float *a, int n) {
  for (int i = 1; i < n; i++)
    a[i] = a[i-1] + 1; /* distance 1 store→load */
}
```

Forwarding recurrence may be handled as first-order recurrence in some forms; classic overlapping store-load with short distance often **limits VF** or fails. Use remarks to see the classification.

## Reading order

1. `LoopVectorizationLegality` methods in `LoopVectorize.cpp`.
2. `LoopAccessInfo` API in LAA.
3. Remarks strings (search `reportVectorizationFailure`).
4. [DeepDive](Day-51-1-Extra-LV-Legality-DeepDive.md).

## Hands-on

1. Simple add loop + `-force-vector-width=4`.
2. Same without `restrict`—look for runtime checks.
3. Loop with `printf`—illegal call.
4. `-Rpass-analysis=loop-vectorize` / `-pass-remarks-analysis=loop-vectorize`.
5. `-debug-only=loop-vectorize`.

## Pitfalls

- Forcing width does not override legality failures.
- Unsimplified loops fail early—run loop-simplify.
- Floating reductions need FMF for reassoc.
- Confusing legality miss with cost miss (Day 52).

## Neighbors

- **Day 52** — cost / VF / UF.
- **Day 53** — VPlan.
- **Day 58** — interleaved access groups inside LV.

## IR sketch of a legal loop (opaque ptr)

```llvm
define void @add(ptr noalias %a, ptr noalias %b, ptr noalias %c, i64 %n) {
entry:
  br label %loop
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %pa = getelementptr float, ptr %a, i64 %i
  %pb = getelementptr float, ptr %b, i64 %i
  %pc = getelementptr float, ptr %c, i64 %i
  %va = load float, ptr %pa
  %vb = load float, ptr %pb
  %sum = fadd float %va, %vb
  store float %sum, ptr %pc
  %i.next = add nuw nsw i64 %i, 1
  %cond = icmp eq i64 %i.next, %n
  br i1 %cond, label %exit, label %loop
exit:
  ret void
}
```

## Check yourself

**Q1.** Which class decides legality?  
**A1.** `LoopVectorizationLegality` (in `LoopVectorize.cpp`).

**Q2.** Which analysis handles dependences / runtime checks?  
**A2.** `LoopAccessAnalysis` / `LoopAccessInfo`.

**Q3.** Name three allowed idioms.  
**A3.** Reductions, inductions, first-order recurrences (also uniforms, predicated blocks).

**Q4.** Remarks flag?  
**A4.** `-Rpass-analysis=loop-vectorize` / `-pass-remarks-analysis=loop-vectorize`.

**Q5.** Does `-force-vector-width=4` skip legality?  
**A5.** No—only overrides cost choice of VF.

## Remarks that mean “illegal,” not “expensive”

```bash
opt -passes='loop-simplify,lcssa,loop-vectorize' -force-vector-width=4 \
  -pass-remarks-missed=loop-vectorize \
  -pass-remarks-analysis=loop-vectorize t.ll -S
```

Phrases about unsafe dependent memory, unvectorizable calls, or uncomputable bounds are legality. Phrases about cost or “not beneficial” belong to Day 52. `-force-vector-width=4` does not silence the first class.

## A dependence that caps VF

A store to `A[i]` and a load from `A[i-1]` has a short carried distance. LAA may still allow a first-order recurrence, or it may cap the maximum safe VF, or it may reject the loop. The right study habit is to read the analysis remark rather than to guess which of those three the current LV chose. Runtime pointer checks are a different mechanism: they prove two *different* objects do not overlap, they do not fix a true carried dependence inside one array.

## Floating reductions

```llvm
%s.next = fadd float %s, %v
```

Without `reassoc` (and often `contract`), reordering the adds into a vector reduction is not allowed. Compiling the same C with `-ffast-math` adds those flags and can flip legality. Integer `add` reductions do not need fast-math.

## Structural checklist before you blame LAA

LV wants a simplified loop: a preheader, a single latch, and LCSSA form for values used outside. `clang -O1 -Xclang -disable-llvm-passes` often does not produce that. Prefix the pipeline:

```bash
opt -passes='loop-simplify,lcssa,loop-vectorize' -force-vector-width=4 t.ll -S
```

A remark about loop structure is not a dependence failure. Fix the pipeline, then re-read LAA remarks.

## Calls, throws, and uniform values

A call is legal only when LV knows a vector mapping (an intrinsic it can widen, or a vector ABI variant). `printf` fails that test. An instruction that may throw fails. A value that is the same in every lane is *uniform*; it can be computed once and splatted, which is legal, but it is not by itself a reason to vectorize.

## Reductions and first-order recurrences are named patterns

An add reduction is a phi that is only updated by `add` of itself and a loop-variant value, with the phi used outside after the loop. LV recognizes `add`, `mul`, `and`, `or`, `xor`, integer min/max, and FP add/mul when the flags allow reassociation. A first-order recurrence is a phi whose value in this iteration is a function of the previous iteration’s phi (the classic `a[i] = a[i-1] + b[i]` shape when the dependence distance is one). Both are legal only as those patterns. An arbitrary phi cycle is not a reduction and not a recurrence, and it fails legality.

## Runtime checks are explicit IR

When LAA cannot prove two pointers are disjoint, LV can emit a check in the preheader and a scalar loop as the failure path. The vector loop is then only reached when the check passes. `restrict` / `noalias` removes the need for that check. The check does not make a loop-carried dependence on a single object safe.
