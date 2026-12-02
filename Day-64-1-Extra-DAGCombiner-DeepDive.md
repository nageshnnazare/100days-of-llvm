# Day 64 Extra: DAGCombiner deep dive

## Diagram

```text
   DAGCombiner worklist

   (add x, 0)        ->  x
   (shl x, 1)        ->  (add x, x)     if that is cheaper
   (store (load p))  ->  (memcpy-like)  only when the
                                         chain says nothing
                                         aliases in between

        load
         |
        add 0          visit the add,
         |             replace it with the load,
        store          put the store back
                       on the worklist
```

DAGCombiner is InstCombine's counterpart on the SelectionDAG. It runs between legalization stages, so a pattern that appears only after a type is split can still fold. Combiners must respect the chain: a load and a store do not fold together if a chain edge says another memory operation sits between them.

## 1. Worklist mechanics

The combiner treats the DAG as a graph to rewrite in place. When a node changes, users are re-queued. Nodes with multiple results must update all result numbers’ users. Chains make “unused” side-effect nodes still live via chain roots—do not DCE stores just because the value result has no data users.

## 2. Level flags

Internally, combiners track something equivalent to:

- Before any legalize: free to create weird types/ops (within reason).
- After legalize types: `isTypeLegal` must hold for new nodes.
- After legalize ops: also `isOperationLegal` / LegalOperations.

Read `DAGCombiner::combine` and the calls from SelectionDAGISel for the exact enum/flags in your tree.

## 3. Demand-driven known bits

Similar to InstComputeKnownBits, DAG combiner uses `computeKnownBits` / `SignBitIsZero` / `MaskedValueIsZero` on SDValues to fold truncs and masks. Vector known-bits are harder; many folds are scalar-only.

## 4. Target combine examples (x86)

Typical families (search PerformDAGCombine):

- Convert mul/add trees toward LEA-friendly shapes.
- Fold bitcasts between int and FP vectors.
- Canonicalize shift+mask patterns.
- Simplify vector shuffles before ISel shuffle matching.

## 5. Interaction with memory

Combining loads requires alias analysis / chain reasoning. The combiner is conservative: it will not float loads across may-alias stores. `TokenFactor` reassociation is carefully constrained.

## 6. Why folds look like InstCombine

Historically many rules were ported from IR combines because the DAG sees post-ABI, post-legalize shapes IR never had (paired i32 for i64, soft-float libcalls already injected, etc.). Some folds only make sense post-legalize.

## 7. Debugging a missed fold

1. `-debug-only=dagcombiner` and find your node.
2. Check stage: maybe LegalOperations rejected the fold.
3. See if X86 PerformDAGCombine got a look-in.
4. Confirm ISel patterns didn’t expect a different canonical form.

## 8. Performance

DAGCombiner can be compile-time hot. Huge basic blocks (after unrolling) stress the worklist. This is one reason FastISel/GlobalISel exist for -O0.

## 9. Related: DAGCombine vs peephole after RA

MachineInstr peepholes and peephole SD optimizations are different. Post-RA folds cannot rely on vregs freely. Keep levels straight.

## 10. Reading assignment

Read all of `visitADD` once—it is long but teaches the style for every other `visit*`.

<!-- expanded -->

## 11. CombineTo and RAUW helpers

Prefer high-level combiner APIs (`CombineTo`, `WorklistRemover`, etc.) over raw `ReplaceAllUsesWith` when learning—helpers update the worklist. Forgetting to re-queue users means a dependent fold never sees the new shape until a later stage (or never).

## 12. Demanded bits vs known bits

- **Known bits:** “these bits are 0/1 regardless of demand.”
- **Demanded bits:** “only these bits affect users” (trunc, and-mask, store of i8, etc.).

Many trunc/and folds are demanded-bits driven. Vector demanded bits are lane-aware only where implemented—expect scalar bias in older rules.

## 13. Floating-point folds and FMF

FP combines must respect fast-math flags (`nnan`, `ninf`, `nsz`, `arcp`, `contract`, …). A fold legal under `fast` may be illegal under default strict IEEE IR. When a fold seems “obvious” but missing, check FMF on the SDNode.

## 14. Shuffle combines

Vector shuffles have their own universe of identities (concat, blend, permute). X86 PerformDAGCombine + generic combiner share the work. Bad shuffle combines cause domain-crossing penalties (int vs FP pipelines)—targets encode preferences.

## 15. Why post-legalize combines matter

After Expand, you get verbose sequences (software CTPOP, soft div prep). Post-legalize combine simplifies within **legal** ops only—e.g. folding masks in the CTPOP expand. Without a post pass, ISel patterns would need to match huge trees.

## 16. Negatives: what combiner must not do

- Remove ordered atomics’ loads
- Speculate loads past may-write calls without proof
- Create cycles in the DAG
- Violate glue adjacency requirements for call sequences

## 17. Instruments for study

```bash
# see combine only
llc f.ll -debug-only=dagcombiner -mtriple=x86_64-unknown-linux-gnu -o /dev/null
# see legalize then think about what combine cleaned
llc f.ll -debug-only=legalize-dag -mtriple=x86_64-unknown-linux-gnu -o /dev/null
```

Compare IR samples from Day 63 expands before/after mentally imagining combine.

## 18. GISel combiner parallel

GlobalISel has Combiner / CSE of GMIR (`CSEMIRBuilder`). Same scientific problem (graph rewrite with legality), different IR. Skills transfer: worklist, legality levels, target hooks.

## 19. Reading assignment (concrete)

1. Skim `DAGCombiner::visitADD` structure (early returns, pattern matches).
2. Pick one fold; write the IR that triggers it; confirm with debug.
3. Find one `return SDValue()` path and explain the failed predicate.
4. Open X86 `PerformDAGCombine` and count cases roughly—appreciate volume.

## 20. Links

- [DAGCombiner.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp)
- [X86ISelLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86ISelLowering.cpp) (`PerformDAGCombine`)

## 21. Checklist

- [ ] Named three combine stages around legalize
- [ ] Explained LegalOperations
- [ ] Triggered add-zero fold in a dump
- [ ] Showed volatile negative example
- [ ] Found PerformDAGCombine entry

## 22. Extended Q&A

**Q:** Is DAGCombiner an IR ModulePass?  
**A:** No—it runs inside codegen’s SelectionDAG pipeline.

**Q:** Can it run before types are legal?  
**A:** Yes—early stage.

**Q:** Who calls it?  
**A:** SelectionDAGISel (combine rounds).


## 23. End-to-end narrative for mul-by-3

1. IR `mul x, 3`.
2. DAG `ISD::MUL`.
3. Early combine may turn into `add x, shl x,1` form.
4. Types/ops legal on i32.
5. X86 PerformDAGCombine / ISel → `LEA` with scale 2 + base.

## 24. Extra drills

- Break a fold by inserting `volatile` on a related load—observe conservatism.
- Compare `debug-only=dagcombiner` banners count on -O0 -fast-isel=0 vs -O2.

## 25. Mini checklist

- [ ] visitADD skimmed
- [ ] LegalOperations explained
- [ ] Volatile counterexample run
- [ ] PerformDAGCombine located


## 26. TokenFactor caution (one more time)

Reassociating TokenFactors can look like a free compile-time win and still be wrong if it reorders relative to a dependent store chain. When reviewing a memory-related combine, draw the chain edges first, data edges second.

## 27. One-liner

Always ask which combine *stage* you are in before declaring a fold “broken.”
