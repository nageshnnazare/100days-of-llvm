# Bridge 4 extra: Pass execution, worklists, and legality

Companion to [Bridge 4](Day-00-0-Foundation-Bridge-04-0-Anatomy-of-an-Optimization-Pass.md). Examples: [pass anatomy examples](Day-00-0-Foundation-Bridge-04-2-Extra-Pass-Anatomy-Examples.md).

## Diagram

```text
  Worklist loop (InstCombine / SCCP / ADCE pattern):

     seed worklist with all instructions in F
        |
        v
     pop Instruction *I <--------------------------------+
        |                                                |
        +--> try fold / simplify / combine(I)            |
        |       |                                        |
        |       +-- changed?                             |
        |              |                                 |
        |              v                                 |
        |        push I's users & operands to worklist --+
        |        RAUW(NewVal) + erase(I)
        v
     worklist empty -> return PreservedAnalyses
```

Read the loop. When `I` changes, its **users** might now match new patterns (e.g., `mul %I, 4` when `%I` became `5`), and its **operands** might now have zero uses (dead). Pushing them back onto the worklist reaches a fixed point without rescanning the whole function.

## 1. `skipFunction(F)` and optimization remarks

Every `FunctionPass` in `llvm/lib/Transforms/` starts its `run(Function &F, FunctionAnalysisManager &FAM)` with:

```cpp
if (skipFunction(F))
  return PreservedAnalyses::all();
```

`skipFunction` checks two things:
1. Does `F` have the `optnone` attribute? (The `-O0` trap!)
2. Is `opt-bisect-limit` exceeded? (Used for bisecting miscompiles pass-by-pass.)

## 2. How `AnalysisManager` caches and invalidates results

In `llvm/include/llvm/IR/PassManager.h`:
- Calling `FAM.getResult<DominatorTreeAnalysis>(F)` returns a cached `DominatorTree &` if it's already computed and still valid; otherwise it runs `DominatorTreeAnalysis::run(F, FAM)` once and caches it.
- When your pass returns `PreservedAnalyses`:
  - `PreservedAnalyses::all()`: Everything stays cached.
  - `PA.preserve<DominatorTreeAnalysis>()` / `PA.preserveSet<CFGAnalyses>()`: Only listed analyses (and CFG-dependent ones) stay cached.
  - `PreservedAnalyses::none()`: `AnalysisManager` invalidates all cached analyses for `F` so the next pass gets fresh ones.

## 3. Legality: UB, `poison`, and flags (`nsw`, `nuw`, `exact`)

LLVM optimizations rely heavily on **undefined behavior / poison semantics** (covered in depth in Days 101–102):
- **`add nsw i32 %x, 1`**: `nsw` (*no signed wrap*) means signed overflow produces `poison` instead of wrapping. Because `poison` is UB if used in a branch or return, passes can assume `%x + 1 > %x` is true—**only when `nsw` is present**.
- **`sdiv exact i32 %x, 4`**: `exact` means `%x` is a multiple of `4`, so `(x / 4) * 4` can fold back to `x`.
- **When a pass drops flags:** If a pass hoists an `add nsw` out of a conditional block where overflow wasn't guaranteed not to happen, it **must drop `nsw`** (`I->setHasNoSignedWrap(false)`) to avoid introducing new UB!

## 4. `make_early_inc_range` vs. worklist erasure

If a pass iterates over a `BasicBlock` without a worklist and erases instructions:

```cpp
for (Instruction &I : llvm::make_early_inc_range(BB)) {
  if (isInstructionTriviallyDead(&I, TLI))
    I.eraseFromParent();
}
```

`make_early_inc_range` advances the iterator to the next node *before* the loop body runs, preventing use-after-free on `I`.

## Check yourself

1. Why does a worklist pass push both `I`'s users and `I`'s operands when `I` is simplified?
2. What happens if a pass hoists an `add nsw` across a branch without dropping `nsw`?
3. Why must a pass use `make_early_inc_range` (or a worklist) when erasing instructions during iteration?

**Answers.** (1) Users may now fold or simplify further with the new value, and operands may now have zero uses and become dead. (2) Speculating `nsw` onto a path where it overflows could turn a valid execution into `poison`/UB, causing a miscompile. (3) Erasing an instruction from an `ilist` invalidates the current iterator.
