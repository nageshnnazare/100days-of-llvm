# Day 56 Extra: VectorCombine Deep Dive

Companion to [Day-56-0-VectorCombine.md](Day-56-0-VectorCombine.md). Examples: [Day-56-2-Extra-VectorCombine-Examples.md](Day-56-2-Extra-VectorCombine-Examples.md).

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

## 1. Design niche

InstCombine already folds many vector patterns, but VectorCombine exists for folds that:

- Need deeper TTI profitability checks, or
- Are easier to maintain in a vector-focused pass, or
- Interact with extract/insert demand analysis more aggressively.

Read [`VectorCombine.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VectorCombine.cpp) as “InstCombine’s vector cousin,” not as a vectorizer.

## 2. Demand analysis

A key idea: track which lanes of a vector value are **demanded** by users (extracts, selective shuffles). If only lane 0 is demanded:

- A vector binop can become a scalar binop on lane 0 inputs.
- A wide load might not be introduced here (that’s another pass)—but computed vectors can shrink.

This is analogous to BDCE/InstCombine demanded-bits, but lane-wise.

## 3. Shuffle + binop folding

Pattern families (illustrative):

```
shuf (binop (shuf a), (shuf b)) → binop/shuf collapsed forms
```

Goal: fewer shuffles, or shuffles that match target permute instructions.

## 4. Bitcast build_vector

Frontends and SLP sometimes emit:

```llvm
%v = bitcast i32 %x to <1 x i32>  ; or build via inserts then bitcast
```

Folds canonicalize toward cleaner vector forms or scalars.

## 5. Narrowing

If a `<8 x i16>` op only feeds something that only needs 4 lanes, narrow when legal. Reduces register pressure and can enable better CodeGen.

## 6. Cost model discipline

Nearly every rewrite:

```
if (TTI cost(new) < cost(old)) apply;
```

Never assume a fold always fires—document CPU used in bug reports.

## 7. Pipeline placement

Typically after vectorizers and around InstCombine iterations. Running it alone on scalar IR ≈ no-op. Running it on LV output is the intended lab.

## 8. Debugging

```bash
opt -passes=vector-combine -debug-only=vector-combine -mcpu=skylake t.ll -S 2>vc.log
```

## 9. Failure / non-goals

- Does not analyze loop dependences.
- Does not form interleave groups from scalar loops.
- Does not replace the need for SLP.

## 10. Source navigation

Search fold* / scalarize* / shuffle* function names; skim TTI calls next to each.

## 11. Relation to VP / masking

Predicated vector IR with masks can limit scalarization (lane demand is dynamic). VectorCombine must be careful with passthru/mask semantics—another reason folds are gated.

## 12. Takeaway

VectorCombine = **TTI-guided vector peepholes + lane demand scalarization**, a cleanup pass, not a vectorizer.
