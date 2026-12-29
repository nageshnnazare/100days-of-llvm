# Day 106 Extra: DSE — Deep Dive

Companion to [Day-106-0-DSE.md](Day-106-0-DSE.md). Examples: [Day-106-2-Extra-DSE-Examples.md](Day-106-2-Extra-DSE-Examples.md). Source: [DeadStoreElimination.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp).

## Diagram

```text
  MemorySSA view of kill:

  entry:
    ; MemoryDef(liveOnEntry)  store A to %p
    ; MemoryDef(A)            store B to %p   << killer
    ; no MemoryUse between A and B on %p bytes

         MemoryDef_A
              |
              |  (no MemoryUse of loc)
              v
         MemoryDef_B  ---- kills ---->  delete store A

  If a load appears:

         MemoryDef_A
              |
              v
         MemoryUse_load  ---- blocks kill ----
              |
              v
         MemoryDef_B
```

This diagram is the **MemorySSA data structure** picture behind DSE. Textual “store; store;” is not enough—MemorySSA inserts MemoryDefs/MemoryUses (and MemoryPhis at merges) so DSE can walk the memory def-use chain. A MemoryUse between two defs is exactly the load-between counterexample from the main notes, expressed in analysis IR.

## 1. Pass entry

`DSEPass::run` obtains MemorySSA, AABuilder results, and DominatorTree as needed, then eliminates dead stores and updates MemorySSA. Prefer reading the file’s `DEBUG_TYPE` (“dse”) and the top-level eliminate function names as they appear in tree.

## 2. Kill strength

A later write kills an earlier store only for the **overlap bytes**. Exact overlap → candidate for full delete. Overlap of a prefix/suffix → shortening. No overlap → unrelated.

## 3. Strength of AA

DSE queries AA to decide whether two pointer arguments may alias. `NoAlias` enables independent treatment; `MustAlias`/`PartialAlias` drive kill/shorten logic. Conservative `MayAlias` often blocks deletion.

## 4. Calls as uses

A call that may read memory is a MemoryUse (or worse). `readonly`/`readnone` attributes matter. Incorrect attributes ⇒ miscompile via over-eager DSE.

## 5. Lifetimes and free

`lifetime.end` and `free`-like ops can make prior stores dead because the object dies. DSE includes paths for these killers—important for stack slot reuse patterns.

## 6. Atomic and volatile

The pass explicitly conservatively leaves them alone. Even if overwritten, concurrency/volatile rules make deletion unsafe in general.

## 7. Multiblock DSE

MemoryPhis allow reasoning across CFG merges. A store is dead only if *all* paths’ later behavior kills it without reads—cross-block logic is harder; debug with MemorySSA dumps when surprised.

## 8. Debugging

```bash
opt -passes='print<memoryssa>,dse' -S f.ll
opt -passes=dse -debug-only=dse -S f.ll -o /dev/null
```

Compare MemorySSA before/after.

## 9. Shortening example (conceptual)

Store of `i32` killed in the low byte by a later `i8` store may become a smaller store of the remaining bytes (implementation details evolve—observe IR rather than memorizing one transform).

## 10. Reading order

1. File header comment in DeadStoreElimination.cpp.
2. MemorySSA docs / printer.
3. One overwrite test in `llvm/test/Transforms/DeadStoreElimination/`.
4. Examples file.

## 11. Interaction with MemCpyOpt

MemCpyOpt may introduce memcpy/memset that DSE later kills—or DSE may clear stores that enable memcpy formation. Pipeline order in -O2 is chosen with that interplay in mind.

## 12. Common pitfalls for pass authors

- Deleting stores across may-throw calls that could observe memory.
- Ignoring dependent memory locations (GEPs into the same object).
- Forgetting to update MemorySSA after erasure.

## 13. Check yourself (deep)

**Q1.** What blocks a kill between two MemoryDefs?  
**A1.** An intervening MemoryUse of the overlapping location (or AA uncertainty).

**Q2.** Why is MayAlias a problem?  
**A2.** Cannot prove the later store overwrites the earlier one’s bytes.

**Q3.** Debug only flag?  
**A3.** `-debug-only=dse`.

Continue with [Examples](Day-106-2-Extra-DSE-Examples.md).

## 14. Cross-block example (thought)

```text
  store A
  br cond, X, Y
X: store B (kill)      Y: load  (use)
```

A is not dead—path Y reads it. MemoryPhi at merges makes this visible. Textual “there is a later store” is insufficient.

## 15. Free as killer

After `free(%p)`, stores to `%p` that are not read before the free can be dead (with the usual language caveats). DSE encodes variants of this for local objects and lifetime ends.

## 16. Practice

Dump MemorySSA for a two-store kill and for a load-between case; label Def/Use nodes to match the deep-dive diagram.

## 17. May-throw calls

A call that may unwind might still observe memory on the unwind edge if EH is present—another reason EH and memory opts intertwine. For non-EH IR, `willreturn`/`nounwind` attributes sharpen MemorySSA.

## 18. MemIntrinsic stores

Memset/memcpy are stores too. DSE can kill them when overwritten or dead; MemCpyOpt may form them first. Order in the pipeline matters for what you see in a single `opt` invocation.

## 19. Summary paragraph

DSE is MemorySSA-powered elimination of stores that cannot affect future reads. Full kills, partial shortens, lifetime/free killers, and hard exclusions for volatile/atomics are the pillars to remember.

## Appendix: DSE study scenarios

### Scenario A — killed store

Two stores, same pointer, full size, no load between. Expect deletion of the first. Verify with a single-pass `opt -passes=dse` on IR from the disabled-passes recipe.

### Scenario B — observed store

Insert a load or an escaping call between stores. Expect retention. If DSE still deletes, your call attributes may claim `readnone` incorrectly.

### Scenario C — partial overlap

Wide store followed by narrow store at the same base. Inspect whether shortening occurred. Document the remaining bytes in a personal table.

### Scenario D — volatile/atomic

Repeat Scenario A with volatile or atomic stores. Expect no deletion. This scenario exists to burn the exclusion into memory.

### Scenario E — dead alloca

Local alloca, stores only, no escape. Expect stores gone. Add `escape(&x)` and watch them return.
