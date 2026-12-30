# Day 119: MLIR one-shot bufferization

Extras: [deep dive](Day-119-1-Extra-Bufferization-DeepDive.md) · [examples](Day-119-2-Extra-Bufferization-Examples.md)

Bufferization converts tensor-based SSA programs into programs that operate on
explicit memory.  In MLIR, tensors are immutable values while memrefs describe
memory-shaped views and their accesses.  The one-shot bufferization framework
performs the conversion globally enough to make in-place decisions rather than
bufferizing each operation in isolation.  Main documentation:
[`mlir/docs/Bufferization.md`](https://github.com/llvm/llvm-project/blob/main/mlir/docs/Bufferization.md).

## Why

Tensor IR is convenient for functional transformations.

An operation can return a new tensor value without exposing allocation details.

Lower-level targets need storage, addresses, and explicit reads and writes.

Naively allocating a new buffer for every tensor result is correct but often
slow.

Naively updating an existing buffer can overwrite data still needed by another
tensor value.

Bufferization chooses when a tensor result can reuse storage.

It inserts copies when aliasing or read-after-write behavior makes reuse
unsafe.

One-shot bufferization makes these decisions with whole-function analysis.

Destination-passing style gives an operation an explicit destination that can
often be written in place.

The result is still subject to legality, alias, and dialect-interface rules.

## Diagram

```text
 tensor SSA values                         bufferized memory
 +---------+     +----------------+       +----------------------+
 | %t0     | --> | tensor.insert  |  -->  | memref.store %v, %buf|
 +---------+     +----------------+       +----------+-----------+
      |                  |                           |
      | later read       | destination reuse         |
      v                  v                           v
 +---------+     +----------------+       +----------------------+
 | %read   |     | no conflict    |       | one allocated buffer |
 +---------+     +----------------+       +----------------------+

 conflicting read-after-write:
 %old read --------------------+
                                v
                         [copy %old -> %new]
```

The tensor program names immutable values, while the bufferized program names a
storage object and its writes.  A destination-style insert can become a store
when no live read requires the old contents.  If a tensor is read after a write
that cannot update in place safely, one-shot bufferization inserts a copy.
Alias analysis determines which tensor values may refer to the same storage.
The framework therefore trades allocations against proven preservation of
observable tensor semantics.

## The idea

A tensor value is a logical, immutable aggregate.

A memref is a view of memory with shape, layout, and element type information.

Bufferization maps tensor-producing operations to memory effects.

The mapping can return an existing buffer, allocate a new buffer, or copy data.

One-shot means the function is analyzed and bufferized in one coordinated
decision rather than repeatedly making local decisions.

In-place bufferization mutates a destination buffer while preserving the
source tensor semantics through alias and liveness reasoning.

A copy is required when the destination may overwrite a value that remains
needed.

Destination-passing style represents an operation as writing into a supplied
destination.

This form exposes in-place opportunities to the analysis.

Tensor constants and materializations may need allocations or special
lowerings.

## Where in the pipeline

The user-facing documentation is
[`mlir/docs/Bufferization.md`](https://github.com/llvm/llvm-project/blob/main/mlir/docs/Bufferization.md).

The implementation is under
[`mlir/lib/Dialect/Bufferization`](https://github.com/llvm/llvm-project/tree/main/mlir/lib/Dialect/Bufferization).

The common pass is commonly invoked with:

```bash
mlir-opt -one-shot-bufferize input.mlir -o output.mlir
```

Exact command-line options depend on the MLIR build and enabled dialects.

Bufferization is usually followed by lowering of memref operations, allocation
handling, and eventual conversion toward LLVM IR or another target.

When LLVM IR is involved, use opaque pointers (`ptr`) rather than typed pointer
spellings.

One-shot bufferization needs dialect interfaces describing tensor semantics,
memory effects, and bufferizable operations.

## Core concepts

### Tensor versus memref

Tensor SSA values are immutable and have value semantics.

Memrefs identify storage and support reads, writes, views, and layout maps.

The two types describe different abstraction levels.

### Alias

Two tensor values may be mapped to the same buffer.

The analysis must know whether that sharing is safe for their uses.

### Read-after-write

A write to a buffer is unsafe when a later read still expects the old value.

This is a central reason for inserting a copy.

### In-place

An operation is bufferized in place when its result reuses an operand's buffer.

In-place does not mean “always mutate”; the source tensor abstraction remains
semantically immutable.

### Destination-passing style

An operation receives or can be associated with a destination buffer.

Its result can then be modeled as writes into that destination.

### Allocation

When no safe existing buffer is available, bufferization allocates one.

Allocation strategy and ownership are later lowering concerns as well.

## Algorithm or walk

Collect bufferizable operations and their dialect interfaces.

Build a tensor-level use and alias view of the function.

Analyze reads, writes, and equivalence relations.

Process operations in a coordinated order.

For each result, ask whether an operand or destination buffer can be reused.

Check conflicts caused by reads that occur before or after the candidate write.

If reuse is safe, bufferize the operation in place.

If reuse is unsafe, allocate or copy into a fresh buffer.

Rewrite tensor operands and results to memref operands and results where the
interface permits.

Materialize tensor-to-memref or memref-to-tensor boundaries when required.

Update control flow, regions, and function signatures according to the chosen
bufferization mode.

Verify that no unsupported tensor operations remain.

## Code map

Start with the documentation and pass registration in the Bufferization
dialect.

Explore the one-shot bufferize implementation and analysis state.

Find the interfaces that dialect operations implement to describe bufferizable
behavior.

Look for functions that answer read, write, alias, and in-place questions.

The Bufferization dialect contains operations and utilities for allocations,
copies, and materializations.

The implementation is split across files, so search by class and method names.

Tests under `mlir/test/Dialect/Bufferization` show expected transformations.

Tests in producer dialects show how `tensor` operations are converted.

Avoid relying on source line numbers; use operation names and class names.

## Worked example

Consider a destination-style tensor update:

```mlir
%t1 = tensor.insert %v into %t0[%i] : tensor<?xf32>
```

At the tensor level, `%t1` is a new value and `%t0` remains immutable.

If `%t0` has no conflicting live read, bufferization can map both values to one
memref and emit a store at `%i`.

If another operation still needs the old `%t0` contents after the store, reuse
would change observable behavior.

The framework can allocate `%buf1`, copy `%t0` into it, and store `%v` into the
copy.

The final choice is determined by analysis, not by the spelling of the source
operation alone.

This is why one-shot analysis can avoid both needless copies and incorrect
in-place updates.

## Hands-on

Create a small MLIR input using a bufferizable tensor operation supported by
your build:

```bash
cat > bufferize.mlir <<'EOF'
func.func @identity(%arg0: tensor<4xf32>) -> tensor<4xf32> {
  return %arg0 : tensor<4xf32>
}
EOF
mlir-opt -one-shot-bufferize bufferize.mlir -o bufferized.mlir
```

The exact output depends on the registered dialects and options.

Try a tensor update example from the MLIR bufferization tests.

Inspect whether the result becomes a memref, an allocation, a copy, or a
materialization.

Add a use that keeps the original value live and compare the copy behavior.

Use `mlir-opt` verification after each change.

## Pitfalls

One-shot bufferization is not a general-purpose escape from alias analysis.

Unsupported operations may require interfaces or remain tensor operations.

A destination-passing operation is not automatically safe to bufferize in place.

Read-after-write conflicts are semantic, not merely performance concerns.

Memref layout maps and nontrivial views affect alias reasoning.

Function boundaries can force copies or ownership decisions.

Unranked or dynamic shapes add runtime information requirements.

Do not confuse a tensor value with a pointer; tensor semantics are immutable
until explicitly lowered.

When lowering onward to LLVM IR, use opaque `ptr` values.

## Neighbors

Destination-passing style is a key producer of in-place opportunities.

Tensor canonicalization can simplify producers before bufferization.

Memref dialect lowering makes storage operations explicit.

Ownership-based buffer deallocation handles lifetime after allocations appear.

The LLVM dialect and conversion infrastructure lower further toward LLVM IR.

Alias analysis and liveness determine whether a copy is necessary.

## Check yourself (with answers)

1. What is the central distinction between tensor and memref?

   Answer: a tensor is an immutable SSA value, while a memref describes
   explicitly addressable storage and views.

2. Why does one-shot bufferization insert a copy?

   Answer: reuse could overwrite data that a later read still needs, or an alias
   conflict prevents proving in-place safety.

3. What is destination-passing style useful for?

   Answer: it exposes a destination buffer that an operation may safely update
   in place.

4. Does one-shot mean every operation is bufferized in place?

   Answer: no; it means decisions are coordinated across the function.

5. What pointer convention applies after lowering to LLVM IR?

   Answer: opaque pointers, written `ptr`.

