# Day 53: VPlan

Extra notes: [DeepDive](Day-53-1-Extra-VPlan-DeepDive.md) · [Examples](Day-53-2-Extra-VPlan-Examples.md)

## Why

Historically, loop vectorizer **legality, cost, and IR mutation** were tangled: decisions and rewrites shared one huge code path. **VPlan** is an explicit hierarchical CFG of **recipes** describing the planned vector program *before* (and while) LLVM IR is rewritten. That separation makes transforms testable and enables outer-loop / predication evolution.

## Diagram

```text
   VPlan for VF=4

   +----------------------+
   | vector preheader     |  compute trip, maybe peel
   +----------------------+
              |
   +----------------------+
   | vector body          |
   |  WIDEN load  b[i:i+4]|
   |  WIDEN load  c[i:i+4]|
   |  WIDEN add           |
   |  WIDEN store a[...]  |
   +----------------------+
              |
   +----------------------+
   | middle block         |  branch to scalar remainder
   +----------------------+
              |
   +----------------------+
   | scalar epilogue      |  iterations n % 4
   +----------------------+
```

A VPlan is the vectorizer's own IR for one candidate vectorization. Recipes such as "widen this load" are operations in that plan, not LLVM instructions yet. The planner can try a plan with a predicated tail and a plan with a scalar epilogue, cost both, and only then expand the winner into real IR. Changing the plan is cheaper than rewriting the function and rolling back.

## The idea

- **Recipe**: a planned vector operation (widen load, replicate scalar, reduction, mask branch, …).
- **VPBasicBlock / VPRegion**: H-CFG containers (hierarchical CFG).
- **VPlan**: the whole plan for a loop at a given VF/UF.
- **VP2VP transforms**: optimize the plan (`VPlanTransforms.cpp`)—sink scalars, optimize inductions, truncate, etc.
- **`VPlan::execute`**: materialize vector IR.

Code: [`VPlan.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlan.cpp), [`VPlan.h`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlan.h), [`VPlanRecipes.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanRecipes.cpp), [`VPlanTransforms.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanTransforms.cpp).

## Pipeline position and `opt -passes=` name

VPlan is **not** a standalone user pass you normally run. It is internal to `loop-vectorize`.

Printing (asserts/dump-enabled builds)—prefer these over inventing a `print<vplan>` pass name:

```bash
opt -passes=loop-vectorize -force-vector-width=4 -debug-only=loop-vectorize t.ll -S
# Newer hidden flags (when present in your build):
opt -passes=loop-vectorize -force-vector-width=4 -vplan-print-after-all t.ll -disable-output
opt -passes=loop-vectorize -force-vector-width=4 -vplan-print-after=optimize t.ll -disable-output
```

## Core concepts — common recipes

| Recipe | Role |
| --- | --- |
| `VPWidenRecipe` | Widen a scalar op to vector |
| `VPReplicateRecipe` | Keep scalar per-lane / uniform scalarize |
| `VPWidenMemoryInstructionRecipe` | Vector load/store |
| `VPReductionRecipe` | Reduction combine |
| `VPHeaderPHIRecipe` | Header phis / inductions |
| `VPInstruction` | Explicit VP-level opcodes (including branch-on-mask style) |
| `VPInterleaveRecipe` | Interleaved memory groups |

Predication recipes support tail folding / masked loops.

## Algorithm

1. Legalize + choose VF/UF (Days 51–52).
2. Build initial VPlan from scalar loop.
3. Run VP2VP transforms.
4. (Cost may consult plans.)
5. `execute` → vector loop IR + scalar remainder / epilogue as planned.

## Code map

| File | Link |
| --- | --- |
| Core | [`VPlan.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlan.cpp) / [`VPlan.h`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlan.h) |
| Recipes | [`VPlanRecipes.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanRecipes.cpp) |
| Transforms | [`VPlanTransforms.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanTransforms.cpp) |
| Docs | [`VectorizationPlan.rst`](https://github.com/llvm/llvm-project/blob/main/llvm/docs/VectorizationPlan.rst) |

## Worked example

For a simple add loop with `-force-vector-width=4 -debug-only=loop-vectorize`, debug output prints a VPlan resembling:

```
VPlan ...
  widen phi
  widen load
  widen load
  widen fadd
  widen store
  ...
```

(Exact printer syntax varies.) After execution, IR contains `<4 x float>` ops.

## Reading order

1. `VectorizationPlan.rst`.
2. Recipe class list in `VPlan.h` / `VPlanRecipes.cpp`.
3. One VP2VP transform in `VPlanTransforms.cpp`.
4. `VPlan::execute`.
5. [DeepDive](Day-53-1-Extra-VPlan-DeepDive.md).

## Hands-on

1. Force VF=4; dump VPlan via debug / `-vplan-print-after-all`.
2. Compare plans before/after a named transform with `-vplan-print-after=...`.
3. Tail-folded loop—look for mask recipes.
4. Interleaved access—`VPInterleaveRecipe`.
5. Verify final IR matches the plan’s widenings.

## Pitfalls

- Looking for a stable `print<vplan>` pass—use debug/`-vplan-print-*`.
- Release builds without dump support—flags may no-op.
- Editing IR by hand expecting VPlan printers without running LV.

## Neighbors

- **Days 51–52** — inputs to planning.
- **Day 57** — VP intrinsics / predication related to masked plans.
- **Day 58** — interleave recipes ↔ CodeGen interleaved access.

## Why VPlan exists (one paragraph)

Before VPlan, adding a new vectorization shape meant threading special cases through legality, cost, and codegen simultaneously. With VPlan, you add/optimize recipes and transforms on an explicit IR-like structure, then execute once. That is the architectural point—not a new user-facing pass.

## Check yourself

**Q1.** Is VPlan an `opt -passes=` name?  
**A1.** No—internal to `loop-vectorize`.

**Q2.** What is a recipe?  
**A2.** A node describing a planned vector/scalar operation in the H-CFG.

**Q3.** Name three recipe kinds.  
**A3.** e.g. `VPWidenRecipe`, `VPWidenMemoryInstructionRecipe`, `VPReductionRecipe`.

**Q4.** How do you print VPlans reliably?  
**A4.** `-debug-only=loop-vectorize` and/or `-vplan-print-after-all` / `-vplan-print-after=` on dump-enabled builds.

**Q5.** What does `VPlan::execute` do?  
**A5.** Lowers the plan into concrete LLVM IR for the vector loop.

## A plan is not the IR yet

Until `VPlan::execute`, the vector loop does not exist as instructions. Debug dumps show recipes (`VPWidenRecipe`, `VPWidenMemoryInstructionRecipe`, `VPReductionRecipe`, `VPHeaderPHIRecipe`, `VPInterleaveRecipe`, `VPReplicateRecipe`, `VPInstruction`). After execute, those become `<N x ty>` operations, extracts, and the scalar remainder CFG.

Printers that exist in current trees (dump/asserts builds):

```bash
opt -passes=loop-vectorize -force-vector-width=4 -debug-only=loop-vectorize t.ll -disable-output
opt -passes=loop-vectorize -force-vector-width=4 -vplan-print-after-all t.ll -disable-output
opt -passes=loop-vectorize -force-vector-width=4 -vplan-print-after='optimize' t.ll -disable-output
```

There is no need to memorize a `print<vplan>` pass name. If a flag is missing, it is absent from your `LoopVectorize.cpp` / `VPlanTransforms.h`; use `-debug-only=loop-vectorize`.

## Why a separate H-CFG

Legality used to decide, cost used to imagine, and codegen used to mutate the same C++ objects. Changing predication meant editing all three. VPlan makes the planned program a data structure: VP2VP transforms in [`VPlanTransforms.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanTransforms.cpp) rewrite recipes, and only the winning plan is executed. Failed plans are discarded without rolling back half-rewritten IR.

## Tail-folded plans

When the cost model chooses tail folding, the plan gains mask recipes and masked memory recipes (branch-on-mask style control). A scalar-remainder plan has a vector region without those masks and a separate scalar loop. Comparing the two dumps is the fastest way to see predication without reading all of `LoopVectorize.cpp`.

## Recipe cheat sheet tied to IR

| Scalar IR | Typical recipe |
| --- | --- |
| `add`/`fadd` on loop values | `VPWidenRecipe` |
| `load`/`store` contiguous | `VPWidenMemoryInstructionRecipe` |
| reduction phi | `VPReductionRecipe` / header phi |
| induction phi | `VPHeaderPHIRecipe` |
| call that cannot widen | `VPReplicateRecipe` |
| `a[2*i]`, `a[2*i+1]` group | `VPInterleaveRecipe` |
| mask branch for tail folding | `VPInstruction` / branch-on-mask |

`VPlanTransforms.cpp` then rewrites the plan: sink scalar ops, simplify inductions, truncate redundant casts. Those are VP2VP passes. They run before execute, which is why `-vplan-print-after-all` shows several plans for one loop.

## Files, not a pass name

- [`VPlan.h`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlan.h)
- [`VPlan.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlan.cpp) (`VPlan::execute`)
- [`VPlanRecipes.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanRecipes.cpp)
- [`VPlanTransforms.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanTransforms.cpp)

The background document is [`llvm/docs/VectorizationPlan.rst`](https://github.com/llvm/llvm-project/blob/main/llvm/docs/VectorizationPlan.rst).

## Execute builds the CFG you already know from LV tests

A typical executed plan produces a vector preheader, a vector body, a middle block that checks for a remainder, and a scalar remainder loop. Those basic blocks are not recipes; they are the IR `execute` created from the plan’s regions. If you only look at `-S` output you see that CFG. If you only look at `-vplan-print-after-all` you see the recipes that led to it. Matching one widen-load recipe to one `<4 x float>` load is the exercise that makes the split concrete.

## VP2VP is where the plan stops looking like a naive widening

The initial plan widens almost instruction by instruction. Later transforms sink a scalar that only feeds a replicated use, fold induction arithmetic, and drop casts that became redundant at the chosen VF. Printing after a regex such as `optimize` shows the plan after that cleanup and before execute. The flag is `-vplan-print-after=`; it is not a separate pass in `opt -passes=`.
