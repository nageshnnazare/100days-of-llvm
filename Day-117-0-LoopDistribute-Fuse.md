# Day 117: Loop distribute, fuse, and unroll-and-jam

Extras: [deep dive](Day-117-1-Extra-LoopDistribute-DeepDive.md) · [examples](Day-117-2-Extra-LoopDistribute-Examples.md)

These three transformations change loop structure, but they do not get to ignore
dependences.  Distribution separates statements, fusion joins loops, and
unroll-and-jam copies outer iterations into one inner loop.  Their legality
questions are related because each transformation changes the relative order
in which memory operations execute.

## Why

Loops often contain a mixture of useful work.

One statement may be easy to vectorize.

Another statement may carry a true dependence from one iteration to the next.

Keeping both statements in one loop can make the whole loop unattractive to
the vectorizer.

Loop distribution can split the loop at a dependence boundary.

Loop fusion can remove repeated loop-control overhead and expose producer/
consumer locality when adjacent loops are compatible.

Unroll-and-jam can expose reuse between outer iterations while retaining one
inner-loop body.

These are profitability-sensitive transformations, not merely pretty-printing
operations.

## Diagram

```text
        one loop: i = 0..N
  +----------------------------------+
  | A[i] = input[i] * 2              |
  | B[i] = B[i-1] + A[i]  (carried) |
  +----------------------------------+
                  |
                  | dependence legality
                  v
       +----------------------+     +----------------------+
       | loop A: A[i]         | --> | loop B: B[i] = ...   |
       | vectorizer-friendly  |     | preserves order      |
       +----------------------+     +----------------------+
```

The original loop contains a vectorizable statement and a carried dependence.
Distribution creates two loops while preserving the dependence-respecting order
between them.  The first loop can now be analyzed independently by the
vectorizer.  The second loop remains sequential where its recurrence requires
that ordering.  A legal split is still subject to cost-model decisions.

## The idea

`loop-distribute` searches for a profitable partition of a loop body.

It uses dependence information to avoid reversing a flow, anti, or output
dependence.

The pass is not promising that every statement becomes a separate loop.

It may keep strongly connected statements together.

`loop-fusion` considers adjacent loops with compatible control-flow shape.

Fusion must preserve the order of memory effects from the two original loops.

It can be a producer-consumer optimization when the first loop writes values
that the second loop consumes.

`loop-unroll-and-jam` unrolls an outer loop and fuses the resulting inner-loop
instances.

The jam is useful when the inner loop has reuse across neighboring outer
iterations.

All three passes may decline a transformation for legality, profitability, or
unsupported control flow.

## Where in the pipeline

| Transformation | Pass name | Main implementation |
|---|---|---|
| Distribution | `loop-distribute` | [`llvm/lib/Transforms/Scalar/LoopDistribute.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LoopDistribute.cpp) |
| Fusion | `loop-fusion` | [`llvm/lib/Transforms/Scalar/LoopFuse.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LoopFuse.cpp) |
| Unroll-and-jam | `loop-unroll-and-jam` | [`llvm/lib/Transforms/Scalar/LoopUnrollAndJam.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LoopUnrollAndJam.cpp) |

The exact default pipeline and enablement vary by optimization level and target.

Use explicit `opt` pipelines when studying one transformation.

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes=loop-distribute -S file.ll -o distributed.ll
opt -passes=loop-fusion -S file.ll -o fused.ll
opt -passes=loop-unroll-and-jam -S file.ll -o jammed.ll
```

The input recipe gives unoptimized LLVM IR while retaining Clang's lowering.

## Core concepts

### Dependence legality

A dependence is a required ordering between memory operations or other effects.

The direction and distance of a dependence matter when iterations are reordered.

A transformation must preserve observable behavior, not just SSA use-def edges.

### Strongly connected components

Statements in a cyclic dependence component cannot be freely separated.

Distribution generally treats such a component as one unit.

### Adjacent loops

Fusion usually needs loops that are adjacent in the relevant control-flow sense.

Different bounds, side exits, calls, and memory effects can prevent fusion.

### Unroll factor and jam

Unrolling makes several outer iterations visible at once.

Jamming combines their inner loops so one inner traversal handles those copies.

Remainder handling and trip-count knowledge affect profitability.

### Scalar evolution

ScalarEvolution can describe induction variables and trip counts.

Those facts help legality checks and help choose profitable factors.

## Algorithm or walk

For distribution, first identify candidate memory and scalar statements.

Build or query a dependence graph for the loop.

Partition the graph into legal components.

Reject a partition if a dependence would cross the proposed loop order wrongly.

Check whether the resulting loops have enough benefit to justify new control
flow and possible cache effects.

Clone or move instructions into new loop regions.

Repair PHIs, exits, analyses, and loop metadata.

For fusion, find loop pairs and compare their canonical induction and exit
structure.

Check cross-loop dependences, including values and memory.

Merge compatible bodies and rewrite the second loop's induction and exits.

For unroll-and-jam, select an outer loop and factor.

Clone the inner-loop body for each unrolled outer iteration.

Place the clones in one inner loop when dependences allow it.

Generate a cleanup path when the outer trip count is not a multiple of the
factor.

Each walk can bail out without changing IR.

## Code map

The distribution pass is implemented in
[`LoopDistribute.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LoopDistribute.cpp).

Look for the pass class and its dependence-analysis helpers by function and
class name rather than relying on unstable line positions.

The fusion pass lives in
[`LoopFuse.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LoopFuse.cpp).

Its loop-pair candidate logic and legality checks explain why two visually
adjacent loops may remain separate.

The unroll-and-jam pass lives in
[`LoopUnrollAndJam.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LoopUnrollAndJam.cpp).

Search for the pass entry and the routines that clone, unroll, and jam loops.

Related utilities include LoopUtils, LoopInfo, DominatorTree, ScalarEvolution,
and dependence-analysis code.

The loop transformation tests under `llvm/test/Transforms` show supported
shapes and diagnostic remarks.

## Worked example

Consider this C-like loop:

```c
for (int i = 1; i < n; ++i) {
  out[i] = in[i] * 2;
  prefix[i] = prefix[i - 1] + out[i];
}
```

The `out` statement is a regular map operation.

The `prefix` statement reads the previous iteration's `prefix` value.

The dependence graph therefore contains a carried recurrence for `prefix`.

A legal distribution can produce one loop for `out` and one loop for `prefix`,
provided the ordering between the resulting loops preserves all required uses.

The first loop may become a vectorization candidate.

Changing the order of the two loops is not automatically legal for arbitrary
programs: inspect aliases and all effects.

For two loops with no cross-loop dependence, fusion may instead combine them.

For a matrix kernel, unroll-and-jam may compute several rows inside one column
loop, improving reuse of the column data.

## Hands-on

Create a small input file with arrays and a recurrence.

```bash
cat > distribute.c <<'EOF'
void f(int *out, int *prefix, const int *in, int n) {
  for (int i = 1; i < n; ++i) {
    out[i] = in[i] * 2;
    prefix[i] = prefix[i - 1] + out[i];
  }
}
EOF
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes distribute.c -o distribute.ll
opt -passes=loop-distribute -S distribute.ll -o distribute.out.ll
```

Read the resulting CFG and compare loop headers and exits.

Use `-passes='print<loops>' -disable-output` to inspect recognized loops.

Try `opt -passes='loop-distribute,loop-vectorize'` and inspect vector loop
remarks on a build that includes the relevant diagnostics.

Then remove the recurrence and see whether the profitability decision changes.

For fusion, write two adjacent loops over the same range and run
`opt -passes=loop-fusion`.

For unroll-and-jam, use a nested loop and run
`opt -passes=loop-unroll-and-jam`.

Always inspect the transformed IR rather than assuming a pass must fire.

## Pitfalls

Do not equate a loop-carried SSA recurrence with the complete memory
dependence picture.

Opaque pointers make pointer element types unavailable in IR; use load/store
types and alias analyses instead.

`noalias` or `restrict` promises can change legality, but only use them when
the source contract is true.

A transformation can be legal but unprofitable because it adds loop overhead.

Fusion can worsen locality when the combined working set becomes larger.

Distribution can create extra passes over memory.

Unroll-and-jam can increase register pressure and code size.

Debug output and block names are implementation details, not API contracts.

## Neighbors

LoopSimplify provides canonical preheaders and latches that many loop passes
expect.

LCSSA makes values crossing loop exits explicit.

LoopRotate changes the presentation of loop control flow.

LoopVectorize benefits from a distributed vectorizable loop but performs its
own legality and profitability work.

LoopUnroll is related to unroll-and-jam but does not necessarily fuse inner
loops from multiple outer iterations.

MemorySSA and alias analysis inform memory-effect reasoning.

The target cost model decides whether a legal transformation is worthwhile.

## Check yourself (with answers)

1. Why can one carried dependence prevent distribution?

   Answer: splitting at the wrong boundary can reverse or remove the required
   cross-iteration ordering, so the pass must keep dependent statements
   together or choose a legal ordered arrangement.

2. What does fusion need beyond adjacent source text?

   Answer: compatible CFG and induction structure plus dependence legality for
   all relevant effects.

3. What is the “jam” in unroll-and-jam?

   Answer: cloned inner-loop bodies for multiple unrolled outer iterations are
   combined into one inner traversal.

4. Does legal mean profitable?

   Answer: no; code size, cache behavior, register pressure, and loop overhead
   still affect the cost model.

5. Which command gives the requested study input recipe?

   Answer: `clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll`.

