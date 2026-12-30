# Day 117 Extra: Dependence-aware loop transformations

Main note: [Day-117-0-LoopDistribute-Fuse.md](Day-117-0-LoopDistribute-Fuse.md). Examples: [Day-117-2-Extra-LoopDistribute-Examples.md](Day-117-2-Extra-LoopDistribute-Examples.md).

This deep dive follows the legality boundary shared by loop distribution,
fusion, and unroll-and-jam.  The implementation details are intentionally
described by stable pass, class, and function names.  LLVM may refactor helper
names or block naming without changing the underlying contract.

## Entry points and contracts

The distribution pass is registered as `loop-distribute`.

Its implementation is
[`llvm/lib/Transforms/Scalar/LoopDistribute.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LoopDistribute.cpp).

The fusion pass is registered as `loop-fusion`.

Its implementation is
[`llvm/lib/Transforms/Scalar/LoopFuse.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LoopFuse.cpp).

The unroll-and-jam pass is registered as `loop-unroll-and-jam`.

Its implementation is
[`llvm/lib/Transforms/Scalar/LoopUnrollAndJam.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LoopUnrollAndJam.cpp).

These are loop transforms over LLVM IR, so they must update CFG and SSA
structures consistently.

LoopInfo, DominatorTree, ScalarEvolution, MemorySSA, and dependence analyses
may all be relevant.

## Diagram

```text
  dependence graph              legal partition / schedule

  [S0: load A[i]]                       [component 0]
          |                                  |
          v                                  v
  [S1: store B[i]]  -----> [S2: load B[i-1]]  [component 1]
          |                         |
          +-------------------------+
                    carried edge

  distribution: keep edges ordered
  fusion:      concatenate compatible components
  jam:         replicate outer context, preserve inner schedule
```

This graph shows that legality is a graph-ordering problem rather than a source
text problem.  The carried edge means a later iteration observes an earlier
iteration's effect.  A partition is valid only if every edge still has an
allowed execution order.  Fusion and jamming use the same information while
changing the opposite aspect of loop structure.  The final profitability check
can reject a legal schedule.

## Dependence representation

A memory dependence describes an ordering between accesses.

Flow dependence is a write followed by a later read of the written value.

Anti-dependence is a read that must precede a later write.

Output dependence orders writes to the same location.

Input dependences are read/read relationships and normally do not require
ordering by themselves.

The important distinction is between same-iteration and loop-carried
dependences.

An access function can be expressed in terms of induction variables.

ScalarEvolution helps reason about those expressions and trip counts.

Alias analysis is necessary when two pointer expressions may refer to the same
memory even if their subscripts look different.

Opaque pointers do not remove access types from loads and stores; they remove
the element type from pointer SSA values.

## Distribution walk

Start with a loop shape that the pass can analyze.

Identify memory instructions and relevant scalar instructions in the body.

Construct dependence information for candidate statements.

Group statements that must remain in one component.

Treat cycles as strongly connected components.

Order the components according to the original execution order.

Look for a cut that creates useful loop bodies.

Check that values used across a cut can be represented with legal SSA or memory
communication.

Check exits, side effects, calls, and exceptional control flow.

Ask the cost model whether the split is useful.

Only then rewrite the loop into multiple loops.

The rewrite must preserve induction values and loop metadata where valid.

The pass must also keep analyses usable or invalidate them accurately.

## Fusion walk

Fusion begins with candidate loops that are adjacent in control flow.

The loops need compatible preheaders, exits, and induction behavior.

The pass checks whether the first loop's later effects conflict with the second
loop's earlier effects.

A loop-carried dependence may make a fusion direction illegal.

A value produced in the first loop and consumed in the second can be a reason
to fuse, but it does not override memory legality.

When legal, the pass combines the loop bodies and updates the control flow.

It must repair PHIs and replace the second loop's induction mechanism.

It may preserve or update loop metadata and analyses depending on the rewrite.

The absence of a transformation is a normal result, not necessarily an error.

## Unroll-and-jam walk

Select an outer loop and an inner loop in its body.

Determine a factor, subject to explicit options and target profitability.

Clone outer-loop work for several consecutive outer iterations.

Place multiple copies of the inner work in one inner loop body.

This can expose reuse of a loaded column, tile, or invariant value.

The transformation must preserve dependences between copies.

It must account for inner-loop exits and outer-loop cleanup.

The epilogue handles a trip count that is not divisible by the factor.

Scalar evolution and loop utilities help build those control-flow paths.

Large factors can make the body too large or create excessive register
pressure, so the pass can stop before cloning.

## CFG and SSA repair

Loop transformations create or delete basic blocks.

When an edge is split, branch targets and PHI incoming blocks must be updated.

When a loop is cloned, each cloned instruction needs a mapped value.

Values defined in one generated loop and used in another may need PHIs or
explicit stores and loads.

LCSSA form is useful when values leave loops.

LoopInfo must recognize the new loop nesting.

DominatorTree must reflect the new reachability relationships.

MemorySSA needs updates if the pass maintains it; otherwise its invalidation
must be honest.

Analysis preservation is part of the transform's correctness contract.

## Inspecting implementation behavior

Read the pass registration and `run` method first.

Then follow the candidate collection routine.

Find the legality check before reading the rewrite code.

Search for dependence graph types and for calls into loop transformation
utilities.

For fusion, inspect candidate-loop filtering before the merge operation.

For unroll-and-jam, inspect factor selection and cleanup generation.

Use tests under `llvm/test/Transforms/LoopDistribute`,
`llvm/test/Transforms/LoopFusion`, and related loop directories as executable
documentation when names differ across revisions.

Do not cite imagined source line numbers because the files evolve.

## Diagnostics and experimentation

Use the prescribed IR recipe to isolate Clang lowering from later optimizer
passes.

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes input.c -o input.ll
opt -passes=loop-distribute -S input.ll -o /tmp/distribute.ll
opt -passes='print<loops>' -disable-output /tmp/distribute.ll
```

Repeat with `loop-fusion` and `loop-unroll-and-jam`.

Compare CFGs with `opt -passes=view-cfg` only when an interactive viewer is
available.

Use optimization remarks when the build and pass expose them.

Remember that a no-op can mean the input was already optimal, the legality
proof was insufficient, or the cost model rejected the change.

## Three recurring legality traps

First, source-level array syntax does not prove non-aliasing.

Second, a loop that looks independent can contain a call with unknown memory
effects.

Third, changing loop nesting can change the order of volatile, atomic, or
convergent operations.

Such operations often require conservative handling.

Exception edges and irreducible control flow also reduce transformability.

The implementation's explicit rejection checks are more authoritative than a
small hand-written example.

## Relationship between the passes

Distribution can expose a clean loop for vectorization.

Fusion can undo a split only when the two loops are again legal and profitable
to combine.

Unroll-and-jam is a structured combination of unrolling and fusion.

Pass ordering therefore matters.

Running all three in a different order can produce different, but still valid,
IR.

The target's vector and cache characteristics influence which order wins.

## Review checklist

Ask whether every moved memory operation retains its required order.

Ask whether a new loop has correct bounds for zero and small trip counts.

Ask whether cleanup code covers non-multiple trip counts.

Ask whether PHIs and loop metadata describe the new CFG.

Ask whether the cost model prevents pathological code growth.

Ask whether diagnostics explain a rejection well enough for a user to act.

## Summary

Loop distribution cuts a dependence graph into ordered loop components.

Loop fusion joins compatible adjacent loops without violating cross-loop order.

Unroll-and-jam replicates outer context and fuses inner work.

All three are analyses plus CFG/SSA rewrites, not textual loop rearrangements.

Their strongest common invariant is preservation of observable dependence order.

