# Day 111 extra: CodeGenPrepare deep dive

Main note: [CodeGenPrepare](Day-111-0-CodeGenPrepare.md) ·
Examples: [CGP examples](Day-111-2-Extra-CGP-Examples.md)

## Why this deserves a deep dive

CGP is easy to summarize as “sink GEPs,” but its real job is a negotiation
between SSA form, control flow, target addressing modes, and live ranges.
The same expression can be cheap to compute in one block and expensive to keep
live across several successors.
This note follows the decision points that make the transform safe and useful.

## Diagram

```text
                         %addr
                           |
                 +---------+----------+
                 |                    |
                 v                    v
       +-------------------+  +-------------------+
       | hot: load %addr   |  | cold: call helper  |
       +---------+---------+  +---------+---------+
                 |                      |
                 +----------+-----------+
                            v
                    +---------------+
                    | merge / phi   |
                    +---------------+

  keep shared addr: one computation, long live range
  duplicate/sink:   shorter hot live range, possibly two computations
  CGP weighs target cost, frequency, and legality.
```

The diagram shows why a single-use rule is not enough.
Keeping `%addr` shared avoids duplicate arithmetic but can keep a register live
through a cold or structurally large region.
Sinking or duplicating can improve the hot path but adds code.
CGP must balance these effects instead of applying a purely local rewrite.

## Addressing-mode matching

An addressing-mode matcher decomposes a pointer expression into pieces such as
base, index, scale, and displacement.
It recognizes eligible casts, GEPs, constant expressions, and integer arithmetic
without assuming that every algebraically equivalent form is target-legal.
The matcher also has to account for the size of the memory operation.
A scale of four is useful for an `i32` load on x86, while a target may have
different scale or offset rules.

The useful abstraction is not “GEP versus add.”
It is “can this complete expression become the address operand of this memory
instruction?”
That is why a GEP can be rewritten or sunk even when its textual form already
looks canonical.
Selection needs the expression in the right use context.

For opaque pointers, the matcher cannot infer an element type from `ptr`.
It follows the GEP's source element type and index widths, then uses the data
layout to calculate byte offsets.
A pointer cast changes the expression graph but does not make the pointer typed.
Hand-written tests should use forms such as
`getelementptr i32, ptr %base, i64 %index`.

## Dominance and safety

A sunk instruction must dominate the use or be placed in a block where its
operands are available.
If an operand is defined only on one predecessor, moving the address to a
different successor may be invalid.
PHIs and edge-specific values are why critical-edge handling is part of CGP.
The pass uses standard IR invariants rather than relying on source-level
intuition.

Memory safety is not created by code preparation.
CGP does not turn an arbitrary speculative load into a safe load merely because
an address expression is cheap.
It primarily changes computation placement around an existing memory operation,
subject to the instruction's execution path and dependencies.
Volatile and atomic memory operations impose additional restrictions and are not
ordinary address-folding opportunities.

## Extension promotion

Address calculations frequently mix narrow indices with pointer-sized arithmetic.
An extend can be performed at several points, and a target may prefer one width
for addressing or arithmetic.
`shouldConsiderAddressTypePromotion` is a target transform preference, not a
license to change signedness.
The pass must preserve whether an index was sign-extended or zero-extended.

Promoting an extension can make a later machine pattern obvious, but it can also
lengthen a value's live range.
If two users need the promoted value, sharing may win.
If only one hot memory operation needs it, sinking can win.
The cost is therefore connected to use count, block frequency, and target
instruction forms.

## Critical-edge preparation

A critical edge cannot receive an instruction without either changing one
endpoint or splitting the edge.
For code generation, an edge split supplies a block in which an address
computation or other preparation can be inserted unambiguously.
PHI incoming blocks must then be updated to name the new split block.
LLVM's CFG utilities perform the mechanical updates.

Edge splitting can affect later branch layout and block frequency reasoning.
It is not free, even when the inserted block contains one instruction.
CGP therefore performs it for a concrete lowering opportunity rather than as a
general CFG normalization pass.

## A decision trace

Suppose a load uses:

```llvm
%wide = zext i32 %i to i64
%addr = getelementptr i32, ptr %base, i64 %wide
%v = load i32, ptr %addr, align 4
```

A useful trace is:

1. Identify `%v` as the memory user.
2. Walk `%addr` and find the GEP index `%wide`.
3. Ask whether the extension and index can participate in an addressing mode.
4. Fold the element scale into the mode if the target permits it.
5. Compare keeping `%wide` and `%addr` where they are with sinking them.
6. Apply the change only if dominance, memory, debug, and target checks pass.

The result might retain the `zext`, sink only the GEP, or leave both untouched.
The result is not required to contain an explicit machine-like address.
It only needs to make the selector's existing match easier.

## Reading the implementation

Start at [`CodeGenPrepare.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/CodeGenPrepare.cpp)
and find the pass entry and the `CodeGenPrepare` implementation.
Then search for `OptimizeMemoryInst`, `AddressingModeMatcher`, and
`PromoteExts`.
Read the callers before reading every helper: they reveal which transforms are
attempted for each instruction kind.

Useful neighboring interfaces include
[`TargetTransformInfo.h`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/TargetTransformInfo.h)
and target lowering interfaces used by the selected backend.
Search by symbol names such as `shouldConsiderAddressTypePromotion` and
`isLegalAddressingMode`.
Avoid making conclusions from an old blog post's line numbers because this pass
changes as new instruction selectors and targets evolve.

## Cost and frequency

The best prepared form is not always the shortest IR.
An extra GEP in a cold block may be harmless, while the same duplication in a
hot loop can be expensive.
Conversely, a shared address can force a register to stay live across calls or
branches.
Block frequency and target cost information make those alternatives visible.

This explains why an experiment can show no transform after an apparently
obvious opportunity.
The target may lack a matching addressing mode, the expression may have several
uses, or the live-range cost may dominate.
Use debug output and generated assembly together, rather than treating a missed
rewrite as an implementation bug.

## Verification checklist

- Confirm the pass is actually run with `opt -passes=codegenprepare`.
- Check the target triple and data layout in the input module.
- Compare pointer operands as opaque `ptr`.
- Inspect every use before and after a proposed sink.
- Check whether a critical edge was split.
- Compile both inputs with `llc` for the same target.
- Test a shared-use case, not only a single-use case.
- Try a volatile or atomic load as a boundary case.

## Questions

**Why can address matching duplicate work?**  
Because a shorter hot live range or a foldable use can be more valuable than one
shared computation, subject to the target's cost model.

**Does a GEP always become an addressing mode?**  
No. The target may not support the scale, offset, width, or combination.

**Why is an opaque pointer not a loss of type information?**  
The pointer SSA type is opaque, but GEP source types and load/store types still
carry the information needed for element scaling and access size.

**What is the backend-facing contract?**  
Produce legal, target-aware IR shapes that make instruction selection easier;
do not emit machine instructions or promise a specific assembly sequence.
