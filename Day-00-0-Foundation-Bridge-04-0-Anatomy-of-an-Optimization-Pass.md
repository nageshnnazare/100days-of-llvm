# Bridge 4: Common Anatomy of an LLVM Optimization Pass

Whether you are reading `ConstantFolding` (Day 1), `InstCombine` (Day 2), `Mem2Reg` (Day 5), `GVN` (Day 11), `LICM` (Day 23), or `LoopVectorize` (Day 54), almost every LLVM pass is built out of the same six building blocks. Learning them once makes every pass in the rest of the repository much easier to read.

Deep dive: [pass execution, worklists, and legality](Day-00-0-Foundation-Bridge-04-1-Extra-Pass-Anatomy-DeepDive.md). Examples: [pass anatomy examples](Day-00-0-Foundation-Bridge-04-2-Extra-Pass-Anatomy-Examples.md).

## Diagram

```text
  Pass::run(IRUnit &U, AnalysisManager &AM)
     |
     +---> 1. skipFunction(F)?  (checks `optnone` -> bail out early)
     |
     +---> 2. Query Analyses via AM.getResult<...>(U)
     |        DominatorTree, LoopInfo, AliasAnalysis, SCEV, MemorySSA, TTI
     |
     +---> 3. Worklist / Walk IR (looking for patterns or facts)
     |        Check legality: types, dominance, aliasing, UB/poison flags (nsw, noundef)
     |
     +---> 4. Mutate IR safely
     |        IRBuilder (creates new) -> RAUW (rewires uses) -> eraseFromParent()
     |
     +---> 5. Return PreservedAnalyses
              all() if unchanged, or specific preserved set / none()
```

Read top to bottom. Every pass follows this contract with the Pass Manager (Day 0) and operates on the in-memory `Value`/`User` graph (Bridge 2).

## 1. Querying `AnalysisManager` instead of recomputing

Most passes do not walk the whole function from scratch to figure out control flow or aliasing. They ask the `AnalysisManager`:

```cpp
auto &DT  = FAM.getResult<DominatorTreeAnalysis>(F);
auto &LI  = FAM.getResult<LoopAnalysis>(F);
auto &AA  = FAM.getResult<AAManager>(F);
auto &TTI = FAM.getResult<TargetIRAnalysis>(F);
```

Common analyses you will see across the 100 days:
- **`DominatorTree` (`DT`, Day 4):** Tells whether instruction `A` always executes before `B` (required for `Mem2Reg`, `GVN`, `EarlyCSE`, `LICM`).
- **`LoopInfo` (`LI`, Day 21) & `ScalarEvolution` (`SCEV`, Day 22):** Describes loops, trip counts, and induction variables.
- **`AliasAnalysis` (`AA`, Day 33) & `MemorySSA` (Day 36):** Answers *"can this `store` overwrite what that `load` reads?"* (required for `GVN`, `DSE`, `LICM`).
- **`TargetTransformInfo` (`TTI`) & `TargetLibraryInfo` (`TLI`):** Cost models (e.g., *"is vectorizing profitable on this CPU?"*) and known library calls (`malloc`, `memcpy`, `sin`).

## 2. Canonicalization vs. Simplification vs. Lowering

Passes generally fall into three roles:
- **Canonicalization passes** (`InstCombine`, `Reassociate`, `LoopSimplify`, `LCSSA`): Rewrite equivalent forms into **one standard shape** (e.g., always put constants on the right of `add`, turn `x * 2` into `x << 1`, or ensure a loop has a preheader). They may not reduce instruction count themselves, so that *later* passes only have to match one pattern.
- **Simplification / Elimination passes** (`ConstantFolding`, `DCE`, `EarlyCSE`, `GVN`, `SCCP`): Delete redundant work, fold constants, and remove unreachable code.
- **Lowering / Target-aware passes** (`LoopVectorize`, `CodeGenPrepare`, `SelectionDAG`): Reshape IR toward what the hardware executes efficiently.

## 3. Worklists and fixed-point iteration

Changing one instruction often creates an opportunity on its users:
- Replacing `%a = add i32 2, 3` with `5` turns `%b = mul i32 %a, 4` into `mul i32 5, 4`, which can now fold to `20`.
- Deleting a dead instruction can make its operands dead too.

Instead of rescanning the entire function repeatedly, passes like `InstCombine`, `SCCP`, `ADCE`, and `SROA` push modified instructions (and their users/operands) onto a **`SmallVector` worklist** and loop until the worklist is empty.

## 4. Mutating IR safely (`IRBuilder`, `RAUW`, `eraseFromParent`)

When a pass rewrites an instruction `I`:
1. **Create replacement** (if needed) using `IRBuilder<> Builder(I)` (sets insertion point right before `I`, automatically inheriting debug location). Note that `IRBuilder`'s `ConstantFolder` may fold the new instruction on the fly!
2. **Rewire uses:** `I->replaceAllUsesWith(NewVal);`
3. **Delete the old instruction:** `I->eraseFromParent();` (or push to a dead-list if iterating, so you don't invalidate the loop iterator).

## 5. Legality: UB, Poison, `nsw`/`nuw`, and Attributes

A pass is only allowed to transform IR if it preserves behavior for **all defined executions**. You will constantly see passes check IR flags and attributes:
- **`nsw` / `nuw`** (*no signed/unsigned wrap*): Lets `InstCombine` and `SCEV` treat `x + 1 > x` as true or turn `(x + 1) - 1` into `x` without overflow worries.
- **`exact`**: On `sdiv`/`udiv`/`ashr`/`lshr`, means no remainder/bits shifted out.
- **`noundef`** (Foundation 8): Guarantees a value is not `undef`/`poison`, unlocking speculative execution and branch folding.
- **`readonly` / `memory(...)` / `nocapture`**: Tells `GVN`, `LICM`, and `DSE` what memory a `call` can touch.

## 6. `PreservedAnalyses`: keeping caches valid

At the end of `run(...)`, the pass reports what it broke:
- If `Changed == false`: return `PreservedAnalyses::all()`.
- If it didn't change the CFG (only modified instructions inside blocks): `PA.preserveSet<CFGAnalyses>()` so `DominatorTree` and `LoopInfo` don't have to be recomputed.
- If it rewrote control flow without updating analyses: `PreservedAnalyses::none()`.

## Hands-on

Pick any two passes and watch them query analyses and preserve/invalidate caches:

```bash
opt -passes='sroa,instcombine,licm' -debug-pass-manager -S -xc - -o /dev/null << 'EOF'
define i32 @f(i32 %n, ptr %p) {
entry:
  %s = alloca i32
  store i32 0, ptr %s
  br label %loop
loop:
  %i = phi i32 [ 0, %entry ], [ %next, %loop ]
  %v = load i32, ptr %p
  %cur = load i32, ptr %s
  %sum = add i32 %cur, %v
  store i32 %sum, ptr %s
  %next = add i32 %i, 1
  %c = icmp slt i32 %next, %n
  br i1 %c, label %loop, label %exit
exit:
  %res = load i32, ptr %s
  ret i32 %res
}
EOF
```

In the `-debug-pass-manager` trace, notice:
1. Which analyses (`DominatorTreeAnalysis`, `LoopAnalysis`, `AAManager`, `MemorySSAAnalysis`) are computed on demand.
2. How `InstCombinePass` preserves CFG analyses while `SROA` / `LICM` update or invalidate them.

## Pitfalls

- **Erasing an instruction while iterating over `BasicBlock` with a range-for loop.** Deleting the current instruction invalidates the iterator; passes use `llvm::make_early_inc_range` or a worklist.
- **Forgetting `skipFunction(F)`.** Every function pass must respect `optnone` unless it is a mandatory lowering pass.
- **Ignoring `nsw`/`nuw` or `poison` rules.** An algebraic identity that is true in math (or in C with signed overflow UB) may be illegal in IR if the flags aren't present or preserved.

## Check yourself

1. Why do `InstCombine` and `Reassociate` canonicalize IR even when it doesn't immediately shrink the code?
2. What three steps does a pass take to replace an existing instruction `I` with `NewVal`?
3. Why does `PreservedAnalyses` matter for compile-time performance?

**Answers.** (1) So downstream passes (like `GVN`, `LICM`, and `SelectionDAG`) only have to match one standard pattern instead of every equivalent permutation. (2) Create `NewVal` (if needed), call `I->replaceAllUsesWith(NewVal)`, and call `I->eraseFromParent()`. (3) It lets the `AnalysisManager` reuse cached `DominatorTree`, `LoopInfo`, and `AliasAnalysis` results across passes instead of recomputing them.
