# Day 119 Extra: One-shot bufferization examples

Main note: [Day-119-0-MLIR-Bufferization.md](Day-119-0-MLIR-Bufferization.md). Deep dive: [Day-119-1-Extra-Bufferization-DeepDive.md](Day-119-1-Extra-Bufferization-DeepDive.md).

Run these commands with an `mlir-opt` build containing the relevant dialects
and one-shot bufferization pass.  Output details can vary with MLIR revisions
and command-line options.

## Diagram

```text
 before: tensor value graph          after: explicit storage
 %a ---> %updated                    %buf = alloc
  \        |                         copy %a -> %buf
   +-> read old                       store %v -> %buf
                                      %result aliases %buf
```

The tensor graph allows an update to produce a new logical value.  If the old
value is still read, a bufferized implementation must first preserve it.
That preservation appears as an allocation and copy.  If the old value is
dead, the same update may become a direct store.  The output should be judged
by semantics and alias safety, not only by whether an allocation is visible.

## Example 1: A tensor identity

### Input

```mlir
func.func @identity(%arg0: tensor<4xf32>) -> tensor<4xf32> {
  return %arg0 : tensor<4xf32>
}
```

### Commands

```bash
mlir-opt -one-shot-bufferize identity.mlir -o identity.bufferized.mlir
```

### Expected result

The argument can commonly be represented as a memref-like buffer at the
function boundary, depending on bufferization options.

### Why

No update needs to allocate a second logical value.

### Counterexample

A function boundary or option that preserves tensor signatures can retain a
tensor-to-buffer materialization instead of changing the signature.

## Example 2: A destination-style update

### Input

```mlir
func.func @update(%arg0: tensor<4xf32>, %v: f32) -> tensor<4xf32> {
  %idx = arith.constant 0 : index
  %r = tensor.insert %v into %arg0[%idx] : tensor<4xf32>
  return %r : tensor<4xf32>
}
```

### Commands

```bash
mlir-opt -one-shot-bufferize update.mlir -o update.bufferized.mlir
```

### Expected result

The insert can become a store into a buffer when the operation and options
permit in-place bufferization.

### Why

The result is naturally described as updating a destination at one index.

### Counterexample

If `%arg0` remains live through a conflicting read, the pass may allocate and
copy before storing.

## Example 3: Keeping the old value live

### Input

```mlir
func.func @keep_old(%arg0: tensor<4xf32>, %v: f32) -> f32 {
  %idx = arith.constant 0 : index
  %r = tensor.insert %v into %arg0[%idx] : tensor<4xf32>
  %old = tensor.extract %arg0[%idx] : tensor<4xf32>
  return %old : f32
}
```

### Commands

```bash
mlir-opt -one-shot-bufferize keep_old.mlir -o keep_old.bufferized.mlir
```

### Expected result

The output should preserve the old element for the extract; a copy or another
legal preservation strategy may appear.

### Why

Mutating the only buffer before the extract would change the tensor program.

### Counterexample

If the old extract is removed and no other old-value use remains, reuse may be
legal.

## Example 4: Dynamic shape

### Input

```mlir
func.func @dynamic(%arg0: tensor<?xf32>) -> tensor<?xf32> {
  return %arg0 : tensor<?xf32>
}
```

### Commands

```bash
mlir-opt -one-shot-bufferize dynamic.mlir -o dynamic.bufferized.mlir
```

### Expected result

The bufferized form must retain or derive the runtime dimension information
needed by the dynamic memref.

### Why

A dynamic tensor shape cannot be represented by a fixed-size storage type
without carrying its runtime extent.

### Counterexample

A statically shaped `tensor<4xf32>` does not need a runtime dimension for that
axis.

## Example 5: Inspecting copies

### Input

Use a tensor update with a later old-value read from Example 3.

### Commands

```bash
mlir-opt -one-shot-bufferize keep_old.mlir -o - | mlir-opt -verify-diagnostics
```

### Expected result

Verification should succeed, and the textual output can be searched for
bufferization copy or allocation operations supported by the selected options.

### Why

A copy is the visible evidence that the analysis preserved a live old value.

### Counterexample

Searching only for a particular operation spelling is brittle; a different
legal materialization can preserve the same semantics.

## Practical comparison

Save the input and output rather than relying on terminal scrolling.

```bash
diff -u identity.mlir identity.bufferized.mlir
diff -u update.mlir update.bufferized.mlir
```

Check tensor and memref types.

Check where allocations and copies appear.

Check stores and loads corresponding to inserts and extracts.

Check function arguments and returns.

Run MLIR verification after hand-editing experiments.

## Check yourself

1. Why can an insert become a store?

   Answer: its destination buffer can be reused when no live read needs the old
   contents and the operation interface supports that rewrite.

2. Why can an insert require a copy?

   Answer: a later read may still need the old tensor value.

3. Does dynamic shape imply dynamic allocation in every output?

   Answer: no; it requires runtime shape information, but allocation strategy
   depends on the chosen lowering.

4. What should be trusted over a block name?

   Answer: verified types, operations, alias-safe semantics, and the documented
   bufferization contract.

