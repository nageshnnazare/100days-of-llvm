# Day 109 Extra: IRCE / Predication — Deep Dive

Companion to [Day-109-0-LoopPredication-IRCE.md](Day-109-0-LoopPredication-IRCE.md). Examples: [Day-109-2-Extra-IRCE-Examples.md](Day-109-2-Extra-IRCE-Examples.md). Primary focus: IRCE mechanics; predication contrasted.

## Diagram

```text
  IRCE call flow (InductiveRangeCheckElimination.cpp)

  run on loop
       |
       v
  +---------------------------+
  | find inductive range      |
  | checks (SCEV parse)       |
  +-------------+-------------+
                |
                v
  +---------------------------+
  | compute safe IV interval  |
  | intersect with BTC        |
  +-------------+-------------+
                |
                v
  +---------------------------+
  | clone/split CFG            |
  |  pre | main | post         |
  +-------------+-------------+
                |
                v
  +---------------------------+
  | delete check in main      |
  | update PHI / LCSSA        |
  +---------------------------+

  LoopPredication.cpp (contrast):

  find check/guard --> SCEV widen --> invariant predicate
       (no pre/main/post split required)
```

This deep-dive diagram is **algorithm call flow**. IRCE is structural CFG cloning; LoopPredication is logical widening of a predicate. Confusing the two when reading logs leads to searching for preloops after predication (they may not exist) or searching for a single hoisted guard after IRCE (you may see three loops instead).

## 1. What “inductive” means here

A check `IV < Len` that stays true once true for increasing IV (or dual for decreasing) over a contiguous region. SCEV expresses IV as `{start,+,step}` and solves for the iteration where the predicate flips.

## 2. Intersection with trip count

Safe region might be `IV in [0, min(N, Len))`. Preloop covers `[0, min)` if needed; post covers the tail. Exact splitting depends on increasing/decreasing IV and check direction—read the pass comments for the cases implemented.

## 3. Profitability and options

IRCE may no-op without profitable safe range, without known BTC, or when cloning cost is high. Some behaviors interact with profile metadata / options—check the file for cl::opt flags when experimenting.

## 4. LoopPredication and guards

Predication often targets checks represented as guards that deopt / side-exit when failing. Widening means: prove that if the invariant holds, every iteration’s check holds; then one guard covers the loop. This is powerful for speculative JITs and for some LLVM guard idioms.

## 5. SCEV prerequisites

Both passes lean on:

- Canonical IV
- LoopSimplify + LCSSA
- AddRec expressions for IVs

IndVars beforehand can help.

## 6. Correctness pitfalls

- Off-by-one when splitting intervals.
- NSW/NUW on IV updates affecting SCEV ranges (Day 101).
- Side effects in the check’s failing path that must remain reachable for unsafe iterations.

## 7. Debugging

```bash
opt -passes='loop-simplify,lcssa,irce' -debug-only=irce -S f.ll
opt -passes='loop-simplify,lcssa,loop-predication' -debug-only=loop-predication -S f.ll
```

Confirm `DEBUG_TYPE` strings in each cpp file.

## 8. Reading order

1. Header comments in both cpp files.
2. IRCE safe-range computation functions.
3. Predication widen logic.
4. Tests under `llvm/test/Transforms/IRCE/` and LoopPredication tests.
5. Examples.

## 9. Interaction with vectorizer

Removing the in-loop branch in main (IRCE) or proving safety via guards (predication) can enable LV. Sometimes IRCE creates multiple loops—only the main one may vectorize.

## 10. When to choose which (mental model)

| Goal | Prefer |
|------|--------|
| Physical split of iteration space | IRCE |
| Single invariant guard | loop-predication |
| JIT deopt on rare failure | predication/guards |

## 11. Check yourself (deep)

**Q1.** Does IRCE always create three loops?  
**A1.** No—pre or post may be empty/absent when the safe region covers the whole trip.

**Q2.** Does predication clone the loop body into pre/post?  
**A2.** Not as its defining move; it widens predicates.

**Q3.** Shared analysis backbone?  
**A3.** SCEV.

Continue with [Examples](Day-109-2-Extra-IRCE-Examples.md).

## 12. Pre/post emptiness

If `Len >= N` for an increasing `i < Len` check inside `i < N`, the entire trip may be safe—IRCE can drop the check without a preloop. Conversely, if the safe set is empty, IRCE should not build a useless main.

## 13. Guard widening vs IRCE cloning cost

Predication may be cheaper in code size (one loop remains). IRCE may be better when you want a check-free main that vectorizes cleanly. There is no universal winner—measure with the actual IR.

## 14. Practice

From SCEV, compute the safe IV range for `for (i=0;i<n;++i) if (i<m) a[i]++;` in terms of `n` and `m`.

## 15. Cloning and PHIs

IRCE must fix SSA: values defined in one split loop and used later need PHIs/LCSSA updates. When reading IRCE output, start from the IV PHIs in each loop header.

## 16. Range check forms

Look for ICMP against IV or against an affine function of IV. Checks buried behind complex selects may not match the recognizer—simplify IR first (InstCombine/IndVars).

## 17. Summary paragraph

IRCE physically partitions iteration space; loop predication logically widens checks. Both are SCEV clients aimed at removing per-iteration range branches so later opts see straighter loops.

## Appendix: IRCE vs predication lab

### Lab steps

1. Take an affine `if (i < m)` inside `for (i < n)`.
2. Run `irce` with debug; note pre/main/post or no-op reason.
3. Run `loop-predication` on the same IR; note absence of three-loop shape.
4. Change check to `i*i < m`; confirm both refuse.
5. Write one paragraph explaining which pass you would want before vectorizing a bounds-checked loop in a JIT.
