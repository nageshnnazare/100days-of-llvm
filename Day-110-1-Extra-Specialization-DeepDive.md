# Day 110 Extra: Specialization & splitting — Deep Dive

Companion to [Day-110-0-Specialization-and-Splitting.md](Day-110-0-Specialization-and-Splitting.md). Examples: [Day-110-2-Extra-Specialization-Examples.md](Day-110-2-Extra-Specialization-Examples.md).

## Diagram

```text
  Three IPO entries (call-flow contrast)

  FunctionSpecialization.cpp
       |
       v
  find CallBase with const arg --> clone Function --> RAUW call to clone
       |
       v
  IPSCCP / InstCombine see constants inside clone

  PartialInlining.cpp
       |
       v
  outline cold region of callee --> try Inline hot stub into callers

  HotColdSplitting.cpp
       |
       v
  scan BB coldness --> extract cold CFG --> create @f.cold.* -->
  leave call in hot @f  (section/cold attr)
```

This deep-dive diagram is **three parallel call flows**, not one pipeline. They sit in the same IPO folder and all shrink or specialize code shapes, but the triggers differ: constant arguments, cold regions for inlining policy, and cold blocks for locality. When an IR dump shows `@foo.cold.`, you are in hot-cold territory; when you see `@foo.specialized.1` (naming varies), specialization; when the callee is reshaped then inlined, partial inlining.

## 1. Function specialization details

[FunctionSpecialization.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/FunctionSpecialization.cpp) scores candidate arguments (integer/pointer constants, sometimes more). It must avoid specializing forever (recursive specialization caps / cost models). The clone usually gets a distinctive name; call sites with that constant are retargeted.

Specialization is most valuable when the constant unlocks:

- Dead branch elimination
- Known GEPs / memory sizes
- Further IPSCCP lattices

## 2. Interaction with IPSCCP

Think of specialization as enabling a *per-call-site* constant that IPSCCP could not assume globally. After cloning, standard constprop folds the body.

## 3. Partial inlining strategy

[PartialInlining.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/PartialInlining.cpp) identifies regions that should not be inlined (cold, large). Outlining them makes the residual function small enough for the ordinary inliner heuristics to accept into hot callers.

## 4. HotColdSplitting thresholds

[HotColdSplitting.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/HotColdSplitting.cpp) looks at:

- `cold` / `noreturn` calls
- Unlikely branches (weights)
- PGO cold regions
- Size of outlined region vs benefit

Outlined functions are marked cold so later layout/section placement can move them out of hot text.

## 5. EH / debug / tokens

Outlining across EH pads or token-carrying edges is restricted—same family of constraints as other outline helpers. If hotcoldsplit no-ops on a “cold” catch path, funclet/landingpad constraints may be why (Day 104).

## 6. Pipeline placement

These runs are mid/late IPO. Running them without Module-level visibility (single function extract) limits benefit. For study, multi-function `.ll` files matter.

## 7. Debugging

```bash
opt -passes=hotcoldsplit -debug-only=hotcoldsplit -S m.ll
opt -passes=function-specialization -debug-only=function-specialization -S m.ll
```

Verify `DEBUG_TYPE` in each file; names differ.

## 8. Reading order

1. HotColdSplitting.cpp file comment.
2. FunctionSpecialization cost/benefit helpers.
3. PartialInlining outline + inline sequence.
4. In-tree tests for each.
5. Examples.

## 9. Code size vs speed

All three can increase code size (clones / stubs). The bet is improved hot-path locality or better constant folding. Without profile, heuristics use static coldness.

## 10. Naming in dumps

Do not memorize exact suffix strings—LLVM versions rename clones. Identify by:

- Extra function with constant-substituted body (spec)
- Cold section / `cold` attribute on outlined fn (hcs)
- Outlined region + inlined stub at call sites (partial)

## 11. Check yourself (deep)

**Q1.** Which pass retargets call sites to a clone with a folded argument?  
**A1.** Function specialization.

**Q2.** Which pass primarily improves I-cache by moving rare blocks out?  
**A2.** Hot-cold splitting.

**Q3.** Partial inliner’s distinctive move before inlining?  
**A3.** Outline the cold part of the callee.

Continue with [Examples](Day-110-2-Extra-Specialization-Examples.md).

## 12. Cost model sketch

Specialization benefit ≈ (calls to clone) × (savings in clone body). Cost ≈ size(clone). If savings are only a single compare, many call sites may be required before the clone pays off.

## 13. Cold section placement

After hotcoldsplit, the linker/section scheme can place cold functions far from hot text. That is a big part of the win beyond just “smaller function” in IR.

## 14. Practice

Identify in a large opt `-O3` dump one of: `*.cold.*`, a specialized clone, or a partial-inliner outlined stub—label which pass produced it using the deep-dive diagram.

## 15. Clone hygiene

Specialized clones should not receive calls with the wrong constant. Call-graph updates matter for later IPO. Dead general functions may be removed by globaldce if all sites specialized—rare but possible.

## 16. Outlining vs extractStatic

HotColdSplitting uses outlining utilities shared in spirit with other extractors. Constraints on non-duplicable markers (EH, certain intrinsics) apply.

## 17. Summary paragraph

Function specialization, partial inlining, and hot-cold splitting are three IPO tools for reshaping functions around constants and cold code. Learn their IR shapes so `-O3` dumps stop looking like random clones.

## Appendix: IPO reshape lab

### Lab steps

1. `opt -passes=help` and record exact names.
2. Build a constant-arg callee/caller pair; try specialization.
3. Build a cold-attributed error path; try hotcoldsplit.
4. Open one PartialInlining lit test; run it with `opt` as the test does.
5. In a large `-O3` IR dump, find one cold outlined function and explain why it is cold.

### Extra drill line

Repeat the scenario with a second similar function and compare IR.

### Extra drill line

Repeat the scenario with a second similar function and compare IR.
