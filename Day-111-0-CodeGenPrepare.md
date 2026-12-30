# Day 111: CodeGenPrepare

Extra notes: [Deep dive](Day-111-1-Extra-CGP-DeepDive.md) · [Examples](Day-111-2-Extra-CGP-Examples.md)

## Why

`CodeGenPrepare` is the late middle-end pass that makes IR easier for instruction
selection without pretending to be the instruction selector.
It runs after most target-independent optimization and before SelectionDAG or
GlobalISel turns IR into target instructions.
The pass looks for computations that are legal in IR but awkward to match as a
machine addressing mode or awkward to schedule around a use.
It is therefore a bridge between canonical LLVM IR and the constraints exposed
by a target's backend.

The pass is not a general-purpose optimizer.
It accepts some extra live range or duplication when that exposes a cheap target
instruction, but it avoids transformations that would substantially increase
register pressure or code size.
Several transformations are conditional on target hooks, so the same IR can
produce different prepared IR for different CPUs.
The useful question is not “does this expression look simpler?” but “will the
next backend stage recognize and fold this expression?”

## Diagram

```text
  entry                         load block
  +------------------+          +----------------------+
  | %i = phi ...     |          | %v = load i32, ptr %p|
  +--------+---------+          +----------^-----------+
           |                               |
           v                               |
  +------------------+                     |
  | %q = gep %base,  |---------------------+
  |      %i, 4        |       use is far away
  +------------------+

                 CodeGenPrepare sinks the address

  entry                         load block
  +------------------+          +----------------------+
  | %i = phi ...     |          | %q = gep ptr %base,  |
  +------------------+          |      i64 %i, i64 4   |
                                | %v = load i32, ptr %q|
                                +----------+-----------+
                                           |
                                           v
                              x86-style [base + index*4]
```

The first shape computes a GEP in a block where it has no immediate memory use.
The transformed shape computes it beside the load that can consume its address.
Instruction selection can then fold the GEP into an x86-like base-plus-index
addressing mode instead of materializing a separate address instruction.
The exact machine result is target-dependent, but the preparation exposes the
def-use relationship that a matcher needs.

## The idea

The central idea is to move or rewrite address-related IR while preserving
observable behavior and the optimizer's legality rules.
For a memory instruction, CGP asks whether its pointer expression can be
represented by a target addressing mode.
If yes, it may sink the expression, split a block, or rewrite equivalent
arithmetic so the eventual selector sees a foldable form.
The pass also handles several non-addressing cases that improve late code
generation, including cheap extension placement and critical-edge preparation.

“Sinking” means moving a computation toward its use, usually into a successor
block where the use is guaranteed to execute.
It can lengthen the computation's distance from its original definition but can
shorten the live range of the result.
“Hoisting” or extension promotion has the opposite tradeoff: a cheap extend may
be performed earlier so multiple users share it.
The target cost model decides which tradeoff is acceptable.

CGP works with opaque pointers.
The pointer operand of a load is `ptr`; element-size information comes from the
GEP's source element type and index arithmetic, not from a typed pointer such as
`i32*`.
This distinction matters when reading examples: an `i32` load still has an
`align` and a byte offset, while its address operand is simply `ptr`.

## Where in the pipeline

The pass name used by the new pass manager is `codegenprepare`.
The implementation is in
[`llvm/lib/CodeGen/CodeGenPrepare.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/CodeGenPrepare.cpp).
It is normally scheduled late in the per-function optimization pipeline, after
IR optimizations have exposed useful expressions and before instruction
selection.
The exact surrounding passes vary with the selected backend and pipeline.

The recipe in this series is useful for producing stable, pre-optimization IR:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes input.c -o input.ll
```

That recipe does not run CGP.
Run the pass explicitly when inspecting its result:

```bash
opt -passes=codegenprepare input.ll -S -o prepared.ll
```

For target-sensitive behavior, pass an appropriate target triple, data layout,
and CPU options to the tools.
An IR-only experiment without target information may not exercise the same
addressing-mode decisions as a real backend pipeline.

## Core concepts

### Addressing modes

An addressing mode describes a target-recognizable address such as base plus
scaled index plus displacement.
The common x86 mental model is `[base + index * scale + offset]`, but each
target has different legal scales, widths, and combinations.
CGP tries to make the IR expression match one of those forms.

### GEP normalization

`getelementptr` computes an address using the data layout and source element
types.
CGP can fold constant offsets, combine nested GEPs, and arrange arithmetic so a
memory use sees one useful address expression.
It must preserve inbounds semantics and the rules for pointer arithmetic.
With opaque pointers, inspect the GEP's source type rather than expecting the
pointer SSA type to carry an element type.

### Sinking

Sinking a computation into a successor is profitable when the expression is
cheap, its use is localized, and the move exposes a folded memory operand.
The pass must prove the expression is available and safe at the new location.
It also considers whether duplication across successors is better than keeping a
shared value live.

### Extension promotion

A narrow value may be extended earlier when the extension is cheap and doing so
lets later operations use a target-friendly width.
This can extend a live range, so CGP uses target information and use patterns.
Do not confuse this with arbitrary integer widening: the transform must preserve
the original value and the semantics of signed or zero extension.

### Critical-edge splitting

Some instruction-selection patterns need a block between a predecessor and a
successor.
A critical edge has a predecessor with multiple successors and a successor with
multiple predecessors.
CGP can split such an edge when a local lowering opportunity requires an
insertion point, while preserving PHI semantics.

### Debug and lifetime bookkeeping

Moving an instruction also affects debug locations and value lifetimes.
CGP contains handling for debug intrinsics and uses LLVM's instruction utilities
to keep the IR structurally valid.
Debug information is valuable but is not a reason to reject every legal codegen
preparation.

## Algorithm or walk

At a high level, the function pass follows this walk:

1. Initialize analyses and target information for the function.
2. Visit blocks and instructions in an order that makes local uses visible.
3. For memory operations, inspect the pointer expression and collect a possible
   addressing mode.
4. Ask target hooks whether the transformation should be considered and whether
   the mode is legal or profitable.
5. Rewrite, sink, split, or leave the expression in place.
6. Revisit affected users when a transformation exposes a new opportunity.
7. Clean up redundant instructions and preserve CFG and PHI correctness.

The address matcher is deliberately conservative.
It does not turn every integer expression into a target address because doing so
could create extra instructions, overflow a legal offset, or increase register
pressure.
A mode that is representable is not automatically profitable.
The target's instruction costs and register constraints remain relevant.

For a GEP feeding a load, a useful mental trace is:

1. Find the load and its `ptr` operand.
2. Walk through GEPs, casts, and eligible arithmetic feeding that operand.
3. Fold constants into a displacement and identify a base and scaled index.
4. Check dominance, alignment, legality, and target preferences.
5. Move or rewrite the expression close to the load.
6. Leave a form that SelectionDAG or GlobalISel can fold.

The pass may split a critical edge before inserting a target-oriented expression.
That is a CFG transform, not merely a local instruction reorder.
When an address computation has multiple uses, it may be better to retain one
shared computation than to duplicate it for every load.
This is why reading only the final textual order can hide the profitability
reason for a decision.

## Code map

| Concern | Useful symbol or file |
| --- | --- |
| Main implementation | [`CodeGenPrepare.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/CodeGenPrepare.cpp) |
| Function pass entry | `CodeGenPreparePass::run` and the `CodeGenPrepare` implementation |
| Address matching | `AddressingModeMatcher` and its addressing-mode helpers |
| Memory optimization | `OptimizeMemoryInst` and related pointer optimization helpers |
| Instruction optimization | `OptimizeInst` and local rewrite helpers |
| Extension handling | `PromoteExts` and extension-promotion helpers |
| Target interface | [`TargetTransformInfo.h`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/TargetTransformInfo.h) |
| Pass registration | CodeGenPrepare pass registration in `CodeGenPrepare.cpp` |

Names and helper boundaries evolve.
Use the class and function names as search anchors rather than relying on source
line numbers.
The pass also calls common IR utilities, AliasAnalysis-related reasoning, and
target information supplied through the pass manager.

## Worked example

Consider this source:

```c
int read_at(int *base, long i) {
  int *p = base + i;
  return *p;
}
```

A representative opaque-pointer shape is:

```llvm
define i32 @read_at(ptr %base, i64 %i) {
entry:
  %p = getelementptr i32, ptr %base, i64 %i
  %v = load i32, ptr %p, align 4
  ret i32 %v
}
```

This already has the ideal local shape.
An earlier transform might instead leave the GEP in a predecessor because the
address is shared with another path.
CGP evaluates whether moving the GEP next to the load reduces a materialized
address and remains profitable.
On a target with scaled-index addressing, the selector may fold `%p` into the
load; on another target it may keep a separate address instruction.

Observe both sides with:

```bash
opt -passes=codegenprepare read_at.ll -S -o read_at.prepared.ll
llc -mtriple=x86_64 -O2 read_at.ll -o read_at.s
llc -mtriple=x86_64 -O2 read_at.prepared.ll -o prepared.s
```

The assembly is evidence of the eventual fold, but it is not a universal
promise: the backend pipeline may run other transformations before selection.

## Hands-on

1. Put the source above in `read_at.c`.
2. Generate baseline IR with the series recipe.
3. Run `opt -passes=codegenprepare` and diff the IR.
4. Add a second load using the same pointer and see whether sharing changes the
   result.
5. Put the load in a successor block and make the address computation available
   in the predecessor.
6. Compile with `llc` for x86-64 and AArch64 and compare address formation.
7. Use `-debug-only=codegenprepare` on an assertions build to inspect decisions.
8. Check that `ptr` remains opaque in every hand-written test.

A useful experiment is to introduce a constant byte offset:

```llvm
%q = getelementptr i8, ptr %base, i64 12
%v = load i32, ptr %q, align 4
```

The target may fold the displacement, but alignment and legal offset range still
matter.
Change the offset to a variable index and observe whether a scaled index can be
formed.

## Pitfalls

- CGP is not instruction selection; successful preparation does not guarantee a
  particular assembly mnemonic.
- `-O1` plus `-disable-llvm-passes` does not run CGP; invoke the pass explicitly.
- Opaque pointers do not remove GEP element-size information.
- A legal address mode can lose to a shared expression because of register
  pressure or code-size cost.
- Sinking into a block with a conditional use can change execution frequency and
  is not automatically profitable.
- Critical-edge splitting changes the CFG and can affect later block layout.
- Debug locations may move with instructions; that is separate from semantic
  correctness.
- Different triples, CPUs, and data layouts make textual diffs incomparable.

## Neighbors

`InstCombine` and `SimplifyCFG` often expose the arithmetic that CGP later
prepares.
`LoopStrengthReduce` and scalar evolution can reshape induction-based addresses.
`AtomicExpand` is the next day and lowers atomics for targets before selection.
SelectionDAG and GlobalISel consume the prepared IR.
The register allocator sees the live ranges that CGP's choices helped create.

## Check yourself (with answers)

**Q1. Why does CGP run late?**  
**A1.** Late IR still contains enough semantic structure to transform, while the
target and its instruction-selection constraints are available.

**Q2. What is the main address-mode goal?**  
**A2.** Arrange a pointer expression so the selector can fold it into a memory
instruction when the target supports that form.

**Q3. What does opaque `ptr` change in the example?**  
**A3.** The pointer SSA type is `ptr`; GEP source types and the data layout still
determine element scaling and offsets.

**Q4. Why might CGP leave a legal GEP alone?**  
**A4.** Folding may be unprofitable, may increase pressure, may duplicate work,
or may not match the target's legal addressing modes.

**Q5. Why split a critical edge?**  
**A5.** To create a safe insertion block for a code-generation transform while
preserving predecessor and successor control-flow semantics.

**Q6. Name one target-sensitive hook or interface.**  
**A6.** `TargetTransformInfo::shouldConsiderAddressTypePromotion` is one hook;
addressing-mode matching also consults target legality and cost information.
