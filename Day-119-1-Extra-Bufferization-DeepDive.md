# Day 119 Extra: One-shot bufferization analysis

Main note: [Day-119-0-MLIR-Bufferization.md](Day-119-0-MLIR-Bufferization.md). Examples: [Day-119-2-Extra-Bufferization-Examples.md](Day-119-2-Extra-Bufferization-Examples.md).

One-shot bufferization is a whole-function coordination framework for turning
tensor semantics into explicit memory semantics.  The analysis has to preserve
the illusion that tensor values are immutable even when several results reuse
one physical buffer.

## Implementation map

Documentation: [`mlir/docs/Bufferization.md`](https://github.com/llvm/llvm-project/blob/main/mlir/docs/Bufferization.md).

Implementation root:
[`mlir/lib/Dialect/Bufferization`](https://github.com/llvm/llvm-project/tree/main/mlir/lib/Dialect/Bufferization).

The implementation includes the pass, analysis state, dialect operations, and
rewriting utilities.

Bufferizable operations provide interfaces that describe their reads, writes,
aliases, and bufferization behavior.

The analysis and rewrite phases are related but conceptually distinct.

## Diagram

```text
        tensor use graph
   %a ---------> read
    \              ^
     \             |
      +--> update -+
             |
             v
      candidate buffer
       /           \
  safe reuse      conflict
      |              |
      v              v
   store        alloc + copy
```

The use graph records that an update and a later read may share a logical
value.  Safe reuse maps the update to a store in an existing buffer.  A
conflict means the old contents must survive, so a new allocation and copy
preserve the tensor-level result.  The analysis decides this before rewriting
the operation.  This separation prevents the rewrite from silently changing
value semantics.

## Bufferizable operation interface

A dialect operation must explain how its tensor operands and results relate.

The interface can describe whether an operand is read.

It can describe whether a result aliases an operand.

It can provide a bufferization method that emits memref-level operations.

Destination-style operations expose a natural output buffer.

Pure operations may need a new allocation or a producer-specific strategy.

An operation with hidden effects is difficult to bufferize safely.

The interface is the contract between generic one-shot analysis and dialect
semantics.

## Analysis state

The analysis builds equivalence and alias information.

Equivalent values are candidates for the same buffer under the right conditions.

Alias information records possible sharing.

Read/write information is queried at relevant uses.

Liveness tells whether an old value remains needed after a proposed write.

The analysis also considers control-flow regions and nested operations.

A conservative answer can force a copy even when a human sees a special-case
optimization.

The conservative result is preferable to violating tensor semantics.

## In-place decision

Consider a result `r` associated with an operand or destination `d`.

First establish that the operation's result may alias `d`.

Then ask whether writing `d` would change a value still visible through another
tensor use.

A read-before-write can be compatible with in-place update if the operation
semantics preserve the required ordering.

A read-after-write of the old value is a conflict.

Aliasing through another view can turn an apparent independent use into a
conflict.

If all conditions are safe, the result and destination share a buffer.

Otherwise the rewrite creates a copy or a fresh allocation.

## Destination-passing style

Destination-passing style gives a producer an explicit place to put its result.

This avoids returning an abstract newly allocated tensor at every operation.

The destination can be reused when no live read requires its previous contents.

The tensor result remains logically distinct even if the physical buffer is
shared.

DPS is therefore an interface to optimization, not permission to mutate
arbitrarily.

Operations that are naturally DPS often bufferize more efficiently.

## Regions and control flow

A bufferization decision must remain valid across branches and loops.

A buffer allocated in one branch may need a merge or ownership strategy.

A tensor yielded from a region can correspond to a buffer with different
aliasing possibilities.

Loop-carried tensor values require careful treatment of the carried buffer.

Copies may be inserted at region boundaries when a single in-place choice
cannot satisfy all paths.

The operation interface describes which regions read or yield values.

## Rewriting

After analysis, tensor types are converted to memref types or other bufferized
forms.

Tensor-producing operations are replaced by memory operations or allocations.

Tensor extracts become memref loads.

Tensor inserts become memref stores when legal.

Tensor-to-memref and memref-to-tensor boundaries are materialized where
required.

Function signatures and returns can change according to bufferization options.

The rewrite must preserve locations and diagnostics as far as practical.

## Copies and ownership

A copy preserves old contents before a destructive write.

The copy operation's layout and element type must be compatible.

After bufferization, allocations need a lifetime policy.

Ownership-based deallocation is a subsequent concern, not an excuse to omit
correct copies.

Repeated copies may indicate a missing DPS pattern, weak alias information, or
an inherently conflicting use graph.

## Inspecting the source

Read `mlir/docs/Bufferization.md` before diving into individual files.

Find the pass entry and options for one-shot bufferization.

Find the analysis state and queries for alias, equivalence, reads, and writes.

Find the bufferizable operation interface.

Then inspect the Bufferization dialect's operations for alloc, copy, and
materialization semantics.

Search tests by operation name rather than source line.

## Experiment strategy

Start with a single producer and a single result.

Add a later use of the original operand.

Add an aliasing view.

Add a branch or loop-carried value.

Compare allocations and copies at each step.

Use MLIR verification after each transformation.

If the pass refuses an operation, check interface registration and dialect
options before blaming the analysis.

## Common misunderstandings

“One-shot” does not mean one allocation.

“In place” does not mean the tensor abstraction becomes mutable.

“No copy in the output” does not prove no alias conflict existed; an operation
may have been lowered through a different legal mechanism.

“Memref” does not mean raw pointer; it still carries shape and layout metadata.

Final LLVM lowering uses opaque `ptr` values where pointer values are exposed.

## Review checklist

Verify that a new bufferizable operation states all reads and writes.

Verify that aliasing results are described conservatively.

Test a live old-value use that should force a copy.

Test a dead old-value use that should permit reuse.

Test dynamic shapes and nontrivial layouts when supported.

Test region and loop behavior.

Check generated ownership and deallocation expectations.

## Summary

One-shot bufferization coordinates alias and liveness decisions across a
function.

Interfaces tell generic analysis what each operation means.

DPS exposes safe destinations, while conflicts require copies or allocations.

The rewrite must preserve immutable tensor semantics even when storage is
reused.

