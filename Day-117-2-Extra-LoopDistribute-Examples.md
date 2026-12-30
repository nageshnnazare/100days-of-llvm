# Day 117 Extra: Loop transformation examples

Main note: [Day-117-0-LoopDistribute-Fuse.md](Day-117-0-LoopDistribute-Fuse.md). Deep dive: [Day-117-1-Extra-LoopDistribute-DeepDive.md](Day-117-1-Extra-LoopDistribute-DeepDive.md).

The examples use the same IR recipe:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
```

Passes are allowed to decline a transform.  Inspect the output rather than
using a changed block name as the test oracle.

## Diagram

```text
 before:                         after a legal split:
 +-----------------------+      +------------------+
 | for i                  |      | for i: map      |
 |   map[i]               | ---> +------------------+
 |   recurrence[i]        |      +------------------+
 +-----------------------+      | for i: recurrence|
                                +------------------+
```

Before distribution, both statements share one loop body.  After a legal split,
the map loop and recurrence loop execute in the required order.  The first loop
may be vectorizable while the second retains its carried dependence.  If any
alias or side effect invalidates that order, LLVM can leave the original loop
unchanged.  Fusion and jamming have different output shapes even though they
use the same dependence reasoning.

## Example 1: A map plus recurrence

### Input

```c
void prefix(int *out, int *p, const int *in, int n) {
  for (int i = 1; i < n; ++i) {
    out[i] = in[i] * 2;
    p[i] = p[i - 1] + out[i];
  }
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes prefix.c -o prefix.ll
opt -passes=loop-distribute -S prefix.ll -o prefix.distributed.ll
opt -passes='print<loops>' -disable-output prefix.distributed.ll
```

### Expected result

The output may contain two ordered loops, with the recurrence kept sequential.

### Why

The first statement is a regular map and the second has a loop-carried read.

### Counterexample

If `out` and `p` may alias in a way that changes the required order, the pass
may keep one loop.

## Example 2: Two adjacent independent loops

### Input

```c
void adjacent(float *a, float *b, const float *x, int n) {
  for (int i = 0; i < n; ++i)
    a[i] = x[i] + 1.0f;
  for (int i = 0; i < n; ++i)
    b[i] = a[i] * 3.0f;
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes adjacent.c -o adjacent.ll
opt -passes=loop-fusion -S adjacent.ll -o adjacent.fused.ll
opt -passes='print<loops>' -disable-output adjacent.fused.ll
```

### Expected result

When alias facts and cost heuristics permit it, the two loops can become one
loop containing the producer and consumer in each iteration.

### Why

The loops have matching bounds and the second loop consumes values produced by
the first.

### Counterexample

If the first loop has a side effect that must finish before every second-loop
iteration, fusion may be illegal or unprofitable.

## Example 3: Fusion with a mismatched bound

### Input

```c
void different_bounds(int *a, int *b, int n, int m) {
  for (int i = 0; i < n; ++i)
    a[i] = i;
  for (int i = 0; i < m; ++i)
    b[i] = a[i] + 1;
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes different_bounds.c -o different_bounds.ll
opt -passes=loop-fusion -S different_bounds.ll -o different_bounds.fused.ll
```

### Expected result

The loops may remain separate because their iteration domains are not known to
match safely.

### Why

Fusing requires a correct combined bound and correct behavior for every
iteration of both original loops.

### Counterexample

If the caller contract proves `m == n` and the IR exposes that fact, a
compatible fusion candidate may become available.

## Example 4: Nested work for unroll-and-jam

### Input

```c
void scale_rows(float *a, const float *x, int rows, int cols) {
  for (int r = 0; r < rows; ++r)
    for (int c = 0; c < cols; ++c)
      a[r * cols + c] += x[c];
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes rows.c -o rows.ll
opt -passes=loop-unroll-and-jam -S rows.ll -o rows.jammed.ll
opt -passes='print<loops>' -disable-output rows.jammed.ll
```

### Expected result

If enabled and profitable, several row iterations can be represented in one
inner traversal, reusing `x[c]`.

### Why

The inner loop has a common read indexed by `c`, and adjacent outer iterations
can expose reuse.

### Counterexample

Very small `cols`, unknown aliasing, or high register pressure can make the
pass reject the transformation.

## Example 5: A carried dependence blocks jamming

### Input

```c
void dependent_rows(int *a, int rows, int cols) {
  for (int r = 1; r < rows; ++r)
    for (int c = 0; c < cols; ++c)
      a[r * cols + c] += a[(r - 1) * cols + c];
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes dependent_rows.c -o dependent_rows.ll
opt -passes=loop-unroll-and-jam -S dependent_rows.ll -o dependent_rows.jammed.ll
```

### Expected result

The pass can decline jamming or choose a conservative factor because each row
depends on the preceding row.

### Why

The outer-loop dependence crosses the proposed replicated iterations.

### Counterexample

Replacing the recurrence with an independent input array removes that specific
dependence, although alias analysis and cost still decide the result.

## Comparing output

Use `diff -u` on the input and output IR.

```bash
diff -u prefix.ll prefix.distributed.ll
```

Look for new loop headers, changed PHIs, and separate exit paths.

Use `-passes='print<loops>' -disable-output` to check loop recognition.

Do not require a particular generated block suffix.

Check that zero-trip and one-trip cases still reach the same exits.

## Check yourself

1. Why can distribution help vectorization?

   Answer: it can isolate a legal regular component from a statement with a
   loop-carried dependence.

2. Why might adjacent loops not fuse?

   Answer: bounds, effects, aliases, control flow, or profitability may prevent
   a safe combined loop.

3. What does jamming combine?

   Answer: inner-loop work from multiple unrolled outer iterations.

4. Is unchanged IR evidence of a bug?

   Answer: no; a legal transform can still be rejected by the cost model or
   unsupported input shape.

5. Which IR pointer spelling should these notes use?

   Answer: opaque `ptr`, with pointee types carried by load and store
   instructions.

