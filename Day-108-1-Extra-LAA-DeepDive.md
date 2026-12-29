# Day 108 Extra: LoopAccessAnalysis — Deep Dive

Companion to [Day-108-0-LoopAccessAnalysis.md](Day-108-0-LoopAccessAnalysis.md). Examples: [Day-108-2-Extra-LAA-Examples.md](Day-108-2-Extra-LAA-Examples.md).

## Diagram

```text
  LoopAccessInfo (data structure sketch)

  +--------------------------------------+
  | LoopAccessInfo                       |
  |  - Accesses[]  (load/store + SCEV)   |
  |  - Dependences / unsafe pairs        |
  |  - RuntimePointerChecking            |
  |       +-- checks[]  (ptr, size,...)  |
  |  - SymbolicStrides map               |
  |  - CanVecMem / report helpers        |
  +------------------+-------------------+
                     |
                     | queried by
         +-----------+-----------+
         v           v           v
   LoopVectorize  LoopVersioning  LoopLoadElimination
```

This deep-dive diagram is the **data structure** view: `LoopAccessInfo` is a bundle of access records, dependence conclusions, and a runtime check set. Clients do not each re-implement SCEV dependence; they ask LAA whether memory is safe and what checks to emit. When LV logs “LAA: …” it is printing pieces of this object.

## 1. Construction

Analysis runs on a loop nest candidate, typically needing LoopSimplify form and ScalarEvolution. Header [LoopAccessAnalysis.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/LoopAccessAnalysis.h) lists the public API—prefer the header over guessing method names.

## 2. RuntimePointerChecking

Holds pairs or groups of pointers that need `icmp` separation tests. Codegen/LV inserts a preheader check block branching to vector vs scalar versions.

## 3. Dependence kinds

Forward / backward / unknown distances interact with VF. A dependence distance of 1 may forbid certain interleaving but allow others—LV interprets LAA’s report with its own legality layer.

## 4. Invariant addresses

Uniform loads (same address each iteration) are profitable and legal patterns; LAA marks invariance so LV can broadcast.

## 5. Symbolic strides

When stride is a loop-invariant but non-constant symbol, checks or predicates may still enable versioning; totally unknown strides often bail out.

## 6. Printer / debug reality

New-PM printer names change. Safe teaching approach:

```bash
opt -passes=loop-vectorize -debug-only=loop-accesses -S f.ll
```

If `print<access-info>` exists in your build, use it; do not invent a stable name when unsure.

## 7. Forked loop versioning

LoopVersioning can apply LAA checks outside full LV for other transforms that need no-overlap assumptions.

## 8. Reading order

1. LoopAccessAnalysis.h public methods.
2. Runtime check emission sites in LoopVectorize (search memcheck).
3. One `llvm/test` under LoopVectorize with checks.
4. Examples.

## 9. Failure modes

- Insufficient SCEV (opaque calls in bound).
- May-alias everything → heavy checks or give up.
- Multiple dimensions / linearized complex GEPs.

## 10. Relation to AA

LAA uses SCEV + AA/MustAlias helpers; it is not “just BasicAA.” Pointers from different mallocs may still get runtime checks if not proven.

## 11. Check yourself (deep)

**Q1.** What object caches LAA results for a loop?  
**A1.** `LoopAccessInfo`.

**Q2.** Who inserts the actual `icmp` checks into IR?  
**A2.** Clients such as LoopVectorize / LoopVersioning using LAA’s check info.

**Q3.** Why mention printer name uncertainty?  
**A3.** New-PM printer IDs evolve; debug-only logs remain the reliable study tool.

Continue with [Examples](Day-108-2-Extra-LAA-Examples.md).

## 12. Dependence distance vs VF

A dependence of distance 4 may be safe for VF=2 but unsafe for VF=8. LAA reports facts; LV decides VF with that information. Reading only LAA logs without LV’s VF choice misses the full legality story.

## 13. Stride versioning

When stride is symbolic, runtime checks can specialize a version assuming stride == 1 (unit stride)—a common performance path. Look for versioning conditional on stride in LV output.

## 14. Practice

For `a[i] = a[i] + b[i]`, list every pointer pair LAA might check. Then add `restrict` and list again.

## 15. API browsing guide

In the header, skim for:

- Runtime check accessors
- Dependence / unsafe queries
- Symbolic stride maps
- Invariant helpers

Call them from a toy analysis pass if you want muscle memory—or just read LV’s uses.

## 16. Interleave groups note

LV builds interleave groups on top of access info. LAA does not itself emit vector IR; it answers memory questions.

## 17. Summary paragraph

LoopAccessAnalysis is the shared memory-legality brain for loop vectorization and related opts. Its lasting artifacts in IR are usually the runtime memchecks clients insert, not a transform of its own.

## Appendix: LAA study scenarios

### Scenario A — may-alias trio

`c[i]=a[i]+b[i]` without restrict. Collect memcheck-related IR/log lines after LV.

### Scenario B — restrict trio

Same with restrict/noalias. Diff checks against Scenario A.

### Scenario C — dependence distance 1

`a[i]=a[i-1]+1`. Confirm vectorization refusal or special handling in logs.

### Scenario D — invariant broadcast

Multiply by `*p` invariant. Confirm uniform/invariant remarks if present.

### Scenario E — printer uncertainty

Try `print<access-info>` once; if unknown, fall back to `-debug-only=loop-accesses` and record what your build supports.

### Extra drill line

Repeat the scenario with a second similar function and compare IR.

### Extra drill line

Repeat the scenario with a second similar function and compare IR.
