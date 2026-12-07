# Bridge 3 extra: Pipeline stages and canonicalization passes

Companion to [Bridge 3](Day-00-0-Foundation-Bridge-03-0-IR-State-Before-Optimizations.md). Examples: [IR state progression examples](Day-00-0-Foundation-Bridge-03-2-Extra-IR-State-Examples.md).

## Diagram

```text
  PassBuilderPipelines.cpp (-O2):

  buildModuleSimplificationPipeline()
     |-- Early module cleanup (Annotation2Metadata, ForceFunctionAttrs, InferFunctionAttrs)
     |-- buildModuleInlinerWrapperPipeline()
     |      |-- ModuleInliner / CGSCCPassManager (bottom-up over call graph):
     |      |      |-- InlinerPass
     |      |      |-- PostOrderFunctionAttrsPass
     |      |      \-- buildFunctionSimplificationPipeline()  <-- runs per function!
     |      |             |-- SROA -> EarlyCSE -> SimplifyCFG -> InstCombine
     |      |             |-- LibCallsShrinkWrap -> TailCallElim -> JumpThreading
     |      |             |-- Reassociate -> LoopSimplify -> LCSSA -> LICM
     |      |             \-- GVN -> SCCP -> BDCE -> InstCombine -> DSE -> ADCE
  buildModuleOptimizationPipeline()
     \-- LoopVectorize -> SLPVectorizer -> InstCombine -> SimplifyCFG -> GlobalDCE
```

Read top to bottom. Notice two key architectural facts in `llvm/lib/Passes/PassBuilderPipelines.cpp`:
1. The **function simplification pipeline runs inside the CGSCC loop**, so every time `InlinerPass` inlines a callee, the caller immediately gets `SROA`, `InstCombine`, `GVN`, and `LICM` again.
2. **Vectorization (`LoopVectorize`, `SLPVectorizer`) runs late**, in `buildModuleOptimizationPipeline`, *after* scalar cleanup, inlining, and loop canonicalization have already simplified the IR.

## 1. Why `SROA` replaces `Mem2Reg` in `-O1`/`-O2`/`-O3`

`Mem2Reg` (`llvm/lib/Transforms/Utils/PromoteMemoryToRegister.cpp`) only promotes **scalar** `alloca`s whose address never escapes.
- In real C code, structs and small arrays (`struct Point p = {1, 2};`) are a single aggregate `alloca`.
- `SROA` (`llvm/lib/Transforms/Scalar/SROA.cpp`) first slices aggregate `alloca`s into scalar pieces based on how they are accessed, and then calls the exact same `PromoteMemToReg` utility to turn them into SSA registers and `phi` nodes.

## 2. Why `LoopSimplify` and `LCSSA` exist before loop passes

Look at `llvm/lib/Transforms/Utils/LoopSimplify.cpp` and `LCSSA.cpp`:
- **`LoopSimplify`** guarantees:
  1. A **preheader**: a single block with a single successor (the loop header), giving `LICM` a safe place to hoist loop-invariant instructions.
  2. A **single backedge** (if multiple latches exist, they are merged into one).
  3. **Dedicated exits**: exit blocks have predecessors *only* from inside the loop.
- **`LCSSA`** inserts single-incoming `phi` nodes in exit blocks for any value defined inside the loop and used outside. This keeps loop passes from having to scan the entire function when rewriting a loop's uses.

## 3. Canonicalization passes vs. profit passes

Many passes in Stage 1 and Stage 3 exist purely to normalize IR shape:
- **`InstCombine`**: Turns `x * 2` -> `x << 1`, moves constants to the RHS of commutative ops, canonicalizes `icmp` predicates.
- **`Reassociate`**: Reorders `(a + 1) + 2` into `a + (1 + 2)` so `InstCombine` / `ConstantFolding` can fold `1 + 2`.
- **`SimplifyCFG`**: Merges blocks, eliminates dead branches, turns small `if-else` diamonds into `select`.

## Check yourself

1. Where in `PassBuilderPipelines.cpp` does `buildFunctionSimplificationPipeline` run relative to `InlinerPass`?
2. What does `SROA` do that `Mem2Reg` alone cannot?
3. Why does `LoopVectorize` run in `buildModuleOptimizationPipeline` rather than before `InlinerPass`?

**Answers.** (1) Inside the CGSCC pipeline, right after `InlinerPass` and `PostOrderFunctionAttrsPass` so newly inlined code is immediately simplified. (2) `SROA` splits aggregate (struct/array) `alloca`s into scalars before promoting them to SSA. (3) Vectorization needs clean SSA loops, inlined helpers, and canonicalized induction variables first.
