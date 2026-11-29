# Day 58 Extra: Interleaved Access Deep Dive

Companion to [Day-58-0-InterleavedAccess.md](Day-58-0-InterleavedAccess.md). Examples: [Day-58-2-Extra-Interleaved-Examples.md](Day-58-2-Extra-Interleaved-Examples.md).

## Diagram

```text
   struct { int a; int b; } A[n];

   for i:  s += A[i].a;

   the loads of `.a` are 8 bytes apart
   (a, b, a, b, ...), not a contiguous
   <4 x i32> load.

   Loop vectorizer forms an interleave
   group: factor 2, index 0.

   InterleavedAccessPass then lowers it
   to a wide load plus a shuffle that
   keeps every other lane:

   load <8 x i32>        ; a0 b0 a1 b1 a2 b2 a3 b3
   shuffle               ; a0 a1 a2 a3
```

Interleaved access is how the vectorizer handles a strided field in an array of structs. The group is formed during loop vectorization. A later CodeGen pass lowers the group intrinsic into a wide load and a shuffle, or into several loads, whichever the target prefers. A stride that is not a small constant factor never becomes a group.

## 1. Why interleave groups exist

Strided access `load a[i*2]` at VF=4 wants elements `a[0],a[2],a[4],a[6]`. Gathering four scalars is expensive. Loading `a[0..7]` once and shuffling even/odd lanes is often cheaper—and on ARM/AArch64 maps to one instruction.

## 2. InterleavedAccessInfo (formation)

Lived with LV: analyzes candidates with identical stride and related base pointers. Builds groups with:

- Factor `k`
- Insert/extract positions for each member
- Alignment of the wide access
- Direction (load group vs store group)
- Possible reverse / gap attributes

Profitability uses TTI costs for the wide op + required shuffles.

## 3. VPlan representation

`VPInterleaveRecipe` (see [`VPlanRecipes.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanRecipes.cpp)) executes as wide memory + lane shuffles/intrinsics. This keeps formation in the plan, not as ad-hoc IR mutators sprinkled through LV.

## 4. Portable IR shapes

Mid-level IR may show:

```llvm
%wide = load <8 x float>, ptr %p
%x = shufflevector <8 x float> %wide, ... ; even lanes
%y = shufflevector <8 x float> %wide, ... ; odd lanes
```

or interleave/deinterleave intrinsics—**spellings change**. Always grep LangRef for `interleave` / `deinterleave` on your tree.

## 5. InterleavedAccessPass (lowering)

[`InterleavedAccessPass.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/InterleavedAccessPass.cpp) runs late:

1. Identify shuffle trees matching ldN/stN patterns.
2. Ask the target if factor/type/align is legal (`isLegalInterleavedAccess` hooks).
3. Replace with target intrinsics (AArch64 `llvm.aarch64.neon.ld2`, etc.—exact intrinsic names are target-specific; read the pass).

On x86, many patterns remain shuffles because there is no direct `ld2` analog for arbitrary types.

## 6. Factors 2,3,4

NEON famously focuses on 2–4. Higher factors may be split or rejected. RGB (3) and RGBA (4) are classic.

## 7. Gaps and reverses

A group with a hole (unused field) may still wide-load and discard lanes. Reverse order may need an extra shuffle. Cost model decides.

## 8. Masked interleaved

Predicated loops complicate ldN lowering (masked ld2 variants). Support is target- and version-specific—verify before teaching a guaranteed transform.

## 9. Debugging formation vs lowering

```bash
# Formation: look at LV IR
opt -passes=loop-vectorize -force-vector-width=4 -S aos.ll | grep -E 'shufflevector|interleave|deinterleave'
# Lowering: AArch64 codegen
clang --target=aarch64-linux-gnu -O2 -S aos.c -o - | grep -E 'ld2|ld3|st2'
```

## 10. Source reading order

1. Search `InterleavedAccessInfo` in the Vectorize library.
2. `VPInterleaveRecipe`.
3. `InterleavedAccessPass.cpp` pattern match.
4. AArch64 target hooks for legality.

## 11. Common confusions

| Confused with | Difference |
| --- | --- |
| LSV (Day 55) | Adjacent scalar ops in one BB, no stride-across-iter concept |
| SLP | May shuffle too, but not LV interleave groups |
| Manual SoA refactor | Source change; interleave opts preserve AoS layout |

## 12. Takeaway

Interleaved access = **group strided AoS memory in LV**, express as wide+shuffle/deinterleave, **lower to ldN/stN** when the target has them.
