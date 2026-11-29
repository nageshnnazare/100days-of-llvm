# Day 58: Interleaved Access

Extra notes: [DeepDive](Day-58-1-Extra-Interleaved-DeepDive.md) · [Examples](Day-58-2-Extra-Interleaved-Examples.md)

## Why

Struct-of-arrays vs array-of-structs shows up as **strided** accesses: `a[2*i]`, `a[2*i+1]`. Naive vectorization would gather/scatter. Better: load a wide contiguous chunk once, then **deinterleave** lanes with shuffles (or target `ld2`/`ld3`/`ld4`). LLVM splits this into **formation** (loop vectorizer) and **lowering** (CodeGen `InterleavedAccessPass`).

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

## The idea — two layers

### 1) Formation (mid-level / LV)

`InterleavedAccessInfo` (in the LoopVectorize family of analyses/code) groups strided loads/stores into an **interleave group** with factor 2,3,4,…

LV then emits:

- A wide load/store covering the group, plus **shuffles** to extract/insert named lanes, and/or
- Portable **interleave / deinterleave** vector intrinsics documented in LangRef (names have evolved—`llvm.vector.deinterleave2`, `llvm.experimental.vector.interleave2`, etc.). Prefer describing the **concept** and looking up the current spelling in LangRef under vector interleave/deinterleave rather than memorizing a frozen intrinsic name.

### 2) Lowering (CodeGen)

[`llvm/lib/CodeGen/InterleavedAccessPass.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/InterleavedAccessPass.cpp) matches shuffle/interleave patterns and rewrites them to **target intrinsics** when legal:

- AArch64: `ld2`/`ld3`/`ld4` (and stores `stN`)
- ARM: `vldN` / `vstN`

Target hook: `isLegalInterleavedAccess` (TTI / TargetLowering family—cite file when reading, not invented lines).

## Pipeline position and `opt -passes=` name

Formation: part of `loop-vectorize` (not a separate day-to-day pass).

Lowering:

```bash
# Often in the codegen pipeline; may be available as:
opt -passes=interleaved-access t.ll -S
# confirm:
opt -print-passes | grep -i interleave
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes='loop-simplify,lcssa,loop-vectorize' -force-vector-width=4 -mcpu=generic t.ll -S
# For AArch64 ld2 visibility, use an AArch64 llc/clang target triple in a full compile.
```

## Core concepts

### AoS vs SoA

- **AoS**: `struct { float x,y; } a[N]` → accesses like `a[i].x`, `a[i].y` are interleaved in memory.
- **SoA**: separate `x[N]`, `y[N]` → contiguous vector loads per field; no interleave group needed.

### Factor

Factor `k` means `k` strided streams packed together (`x0 y0 x1 y1 …` for k=2).

### Gaps and reverse groups

Groups may allow gaps or reversed order with extra shuffles—profitability via TTI decides if LV forms them.

### Profitability

Even if formable, TTI may say shuffles are too expensive vs scalar—LV may skip the group.

## Algorithm (formation sketch)

1. Collect strided accesses with matching stride/base.
2. Build maximal interleave groups (factor 2–4 typically emphasized).
3. Cost the wide load + shuffles vs alternatives.
4. Emit wide memory + deinterleave shuffles/intrinsics in the vector body (via VPlan interleave recipes—Day 53).

## Algorithm (lowering sketch)

1. Scan for shuffle patterns / interleave intrinsics matching ldN/stN shapes.
2. Query target legality.
3. Replace with target intrinsic / masked variants when present.

## Code map

| Layer | Link |
| --- | --- |
| LV / InterleavedAccessInfo | [`LoopVectorize.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/LoopVectorize.cpp) (and related) |
| VPlan interleave | [`VPlanRecipes.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanRecipes.cpp) |
| CodeGen pass | [`InterleavedAccessPass.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/InterleavedAccessPass.cpp) |
| LangRef | search interleave/deinterleave in [`LangRef.rst`](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.rst) |

## Worked example (C)

```c
typedef struct { float x, y; } P;
void scale(P *a, int n) {
  for (int i = 0; i < n; i++) {
    a[i].x *= 2.0f;
    a[i].y *= 3.0f;
  }
}
```

Memory layout: `x y x y x y …`. LV may load `<8 x float>` for VF=4 (4 points × 2 fields), shuffle xs and ys, multiply, re-interleave, store.

On AArch64 CodeGen, shuffles may become `ld2`/`st2`.

## Reading order

1. LangRef interleave/deinterleave concept.
2. Interleave group comments near LV / VPlan interleave recipe.
3. `InterleavedAccessPass.cpp` target rewrite.
4. [DeepDive](Day-58-1-Extra-Interleaved-DeepDive.md).

## Hands-on

1. AoS loop + `loop-vectorize -force-vector-width=4`; look for shuffles.
2. SoA equivalent—no deinterleave needed.
3. Factor-3 RGB-like struct.
4. Compile for AArch64 and look for `ld2` in asm.
5. `opt -print-passes | grep -i interleave`.

## Pitfalls

- Freezing exact intrinsic names across LLVM versions.
- Expecting x86 to always have ld2-like ops (often stays shuffles).
- Confusing LSV adjacent merge (Day 55) with stride-2 interleave.
- Gaps that look interleaved but aren’t profitable.

## Neighbors

- **Day 51–53** — legality, cost, VPlan interleave recipes.
- **Day 55** — contiguous BB merging only.
- **Day 56** — shuffle peeps before CodeGen.

## Shuffle picture (factor 2)

Wide load: `[x0 y0 x1 y1 x2 y2 x3 y3]`  
Deinterleave x: `[x0 x1 x2 x3]`  
Deinterleave y: `[y0 y1 y2 y3]`

That picture is the whole mid-level idea; targets then pick the best instruction.

## Check yourself

**Q1.** Name the two layers.  
**A1.** Formation in LV/VPlan; lowering in `InterleavedAccessPass` (CodeGen).

**Q2.** What does factor 2 mean?  
**A2.** Two interleaved fields/streams (e.g. x,y,x,y,…).

**Q3.** AoS vs SoA for vectorization ease?  
**A3.** SoA is naturally contiguous per field; AoS needs interleave groups.

**Q4.** Where do AArch64 `ld2` ops get introduced?  
**A4.** Typically CodeGen interleaved-access lowering, not Clang frontend.

**Q5.** Are intrinsic names stable forever?  
**A5.** They have changed—check LangRef for your version; the concept is stable.

## Factor-2 picture in IR

For `struct { float x, y; } a[i]` at VF=4, memory is `x0 y0 x1 y1 x2 y2 x3 y3`. Formation (LV / `InterleavedAccessInfo`, executed via `VPInterleaveRecipe`) loads a wide vector and separates lanes:

```llvm
%wide = load <8 x float>, ptr %p, align 4
%x = shufflevector <8 x float> %wide, <8 x float> poison, <4 x i32> <i32 0, i32 2, i32 4, i32 6>
%y = shufflevector <8 x float> %wide, <8 x float> poison, <4 x i32> <i32 1, i32 3, i32 5, i32 7>
```

The exact mask and whether LV emits shuffles or `llvm.vector.deinterleave2` / an interleave intrinsic depends on the version. LangRef’s vector interleave/deinterleave section is the spelling source. The stable idea is wide memory plus a lane split.

## Lowering is a second pass

[`InterleavedAccessPass.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/InterleavedAccessPass.cpp) matches those shuffles (or intrinsics) and, when `isLegalInterleavedAccess` says yes, replaces them with target operations. On AArch64 that is `ld2`/`ld3`/`ld4` and the store twins. On many x86 targets the shuffles remain, because there is no `ld2`. Seeing shuffles in `opt` IR and `ld2` only in `clang --target=aarch64 -O2 -S` is the expected split.

## Gaps, reverses, and profitability

A group can include an unused field (a gap) or a reversed order. Both add shuffles. TTI may reject the group even though the accesses are strided and analyzable. Factor 2, 3, and 4 are the ones hardware `ldN` usually cares about; higher factors are less often profitable.

## SoA does not need this machinery

```c
void soa(float *restrict x, float *restrict y, int n) {
  for (int i = 0; i < n; i++) { x[i] *= 2.f; y[i] *= 3.f; }
}
```

Each pointer is contiguous. LV emits two ordinary vector loads. The AoS form (`struct { float x, y; }`) is what creates factor 2. If remarks say an interleave group was not profitable, the accesses may still be legal as gathers or as scalar code; profitability is TTI, not a correctness failure.

## Reverse groups and gaps

A loop that walks `x` and `y` backwards, or that loads three fields and uses two, can still be an interleave group. Reverse order needs an extra shuffle. A gap means the wide load contains a lane the program ignores. `isLegalInterleavedAccess` on the target may reject the lowered form even when LV formed the group, in which case CodeGen keeps the shuffles. Check both layers before concluding the optimization is absent.

## Two commands, two layers

```bash
opt -passes='loop-simplify,lcssa,loop-vectorize' -force-vector-width=4 aos.ll -S -o aos.lv.ll
clang --target=aarch64-linux-gnu -O2 -S aos.c -o - | grep -E 'ld2|st2'
```

The first shows formation: wide loads and shuffles or deinterleave intrinsics inside the vector body. The second shows lowering: [`InterleavedAccessPass.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/InterleavedAccessPass.cpp) matched a pattern and the AArch64 backend emitted `ld2`/`st2` because `isLegalInterleavedAccess` returned true. An x86 compile of the same C can stop at the first layer. Factor 3 and 4 follow the same path with `ld3`/`ld4` when the struct has three or four fields and the cost model accepts the group.

## VPlan’s role

The group is not only a comment in LV. `VPInterleaveRecipe` in [`VPlanRecipes.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanRecipes.cpp) is what `execute` turns into the wide memory operation and the lane shuffles. If the VPlan dump has no interleave recipe, formation did not happen, and CodeGen will not invent `ld2` from scalar loads.
