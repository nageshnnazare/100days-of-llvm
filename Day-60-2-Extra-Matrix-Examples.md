# Day 60 Extra: Matrix intrinsics examples

## Diagram

```text
   C source:  a row-major matrix multiply
              written with the matrix type
              or with clang's matrix builtins

   IR:
     %c = call <9 x float> @llvm.matrix.multiply(
            <9 x float> %a, <9 x float> %b,
            i32 3, i32 3, i32 3)

   lower-matrix-intrinsics:
     expands into a nest of scalar or
     vector FMULs and FADDs, tiled to
     the target's vector width
```

The matrix intrinsics keep a matrix operation as one call so the optimizer does not have to rediscover it from a mess of extracts. Lowering expands that call into ordinary arithmetic, choosing tile sizes from TTI. After lowering, the ordinary vectorizer and DAG combiner see normal IR. The intrinsic is not a machine instruction.

## Example 1: Lower a handwritten 2×2 multiply

```llvm
; mmul.ll
define <4 x float> @mmul(<4 x float> %a, <4 x float> %b) {
  %c = call <4 x float> @llvm.matrix.multiply.v4f32.v4f32.v4f32(
      <4 x float> %a, <4 x float> %b, i32 2, i32 2, i32 2)
  ret <4 x float> %c
}
declare <4 x float> @llvm.matrix.multiply.v4f32.v4f32.v4f32(
    <4 x float>, <4 x float>, i32, i32, i32)
```

```bash
opt -passes=lower-matrix-intrinsics -S mmul.ll | tee mmul.lower.ll
grep matrix mmul.lower.ll || echo "no matrix intrinsics left"
```

**Expected:** No `llvm.matrix.multiply` remains. Body contains `shufflevector` / `fmul` / `fadd` (names may vary). Four scalar results worth of math for 2×2×2 MACs.

## Example 2: Contract toward FMA

```bash
opt -passes=lower-matrix-intrinsics -matrix-allow-contract -S mmul.ll -o mmul.contract.ll
grep -E 'fmuladd|contract' mmul.contract.ll
```

**Expected:** Either `llvm.fmuladd.*` or arithmetic with contract-related FMF. Without the flag, ordinary `fmul`+`fadd` is typical.

## Example 3: Transpose then multiply (shape)

```llvm
define <4 x float> @tmul(<4 x float> %a, <4 x float> %b) {
  %t = call <4 x float> @llvm.matrix.transpose.v4f32(<4 x float> %a, i32 2, i32 2)
  %c = call <4 x float> @llvm.matrix.multiply.v4f32.v4f32.v4f32(
      <4 x float> %t, <4 x float> %b, i32 2, i32 2, i32 2)
  ret <4 x float> %c
}
declare <4 x float> @llvm.matrix.transpose.v4f32(<4 x float>, i32, i32)
declare <4 x float> @llvm.matrix.multiply.v4f32.v4f32.v4f32(
    <4 x float>, <4 x float>, i32, i32, i32)
```

```bash
opt -passes=lower-matrix-intrinsics -S tmul.ll -o tmul.lower.ll
```

**Expected:** Both intrinsics gone; shuffles implement transpose-equivalent permutation plus multiply arithmetic. With fusion enabled, intermediates may not appear as a full temporary matrix store.

## Example 4: Clang matrix_type round-trip

```c
typedef float m2 __attribute__((matrix_type(2, 2)));
m2 add(m2 a, m2 b) { return a + b; }
m2 mul(m2 a, m2 b) { return a * b; }
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fenable-matrix m.c -o m.ll
grep -E 'matrix|fadd|fmul' m.ll
opt -passes=lower-matrix-intrinsics -S m.ll -o m.opt.ll
```

**Expected:** `mul` shows `llvm.matrix.multiply` before the pass; after, vector/scalar math. Elementwise `+` may already be ordinary `fadd <4 x float>` without a matrix intrinsic—compare `add` vs `mul`.

## Example 5 (counterexample): Pass is a no-op without matrix ops

```llvm
define <4 x float> @plain(<4 x float> %a, <4 x float> %b) {
  %r = fadd <4 x float> %a, %b
  ret <4 x float> %r
}
```

```bash
opt -passes=lower-matrix-intrinsics -S plain.ll | diff -u plain.ll -
```

**Expected:** No meaningful change (diff empty aside from possible trivial module noise). The pass does not invent matrix structure from plain vectors—**counterexample** to “any `<4 x float>` is a matrix.”

<!-- expanded -->

## Example 6: Column-major load with non-unit pitch

```llvm
define <4 x float> @load_pitch(ptr %p) {
  ; 2x2 matrix, stride 8 floats between columns (padded)
  %v = call <4 x float> @llvm.matrix.column.major.load.v4f32.p0(
      ptr %p, i64 8, i1 false, i32 2, i32 2)
  ret <4 x float> %v
}
declare <4 x float> @llvm.matrix.column.major.load.v4f32.p0(
    ptr, i64, i1, i32, i32)
```

```bash
opt -passes=lower-matrix-intrinsics -S load_pitch.ll | tee load_pitch.lower.ll
grep -E 'getelementptr|load i32|load float|load <' load_pitch.lower.ll
```

**Expected:** Column 0 at `%p`, column 1 at `%p + 8` elements (GEP index 8), each contributing two floats into the `<4 x float>` flatten. Contrast with stride `2` (tight pack) where GEPs stay adjacent.

### Counterexample twin

Stride `2` with the same shape should allow denser loads; if you keep stride `8` but treat memory as tight in a handwritten kernel, results disagree—layout discipline matters.

---

## Example 7: Non-square multiply 2×3 · 3×2

```llvm
define <4 x float> @mmul_ns(<6 x float> %a, <6 x float> %b) {
  ; A is 2x3, B is 3x2, C is 2x2
  %c = call <4 x float> @llvm.matrix.multiply.v4f32.v6f32.v6f32(
      <6 x float> %a, <6 x float> %b, i32 2, i32 3, i32 2)
  ret <4 x float> %c
}
declare <4 x float> @llvm.matrix.multiply.v4f32.v6f32.v6f32(
    <6 x float>, <6 x float>, i32, i32, i32)
```

```bash
opt -passes=lower-matrix-intrinsics -S mmul_ns.ll -o mmul_ns.lower.ll
grep matrix mmul_ns.lower.ll || echo OK
```

**Expected:** Intrinsic removed; more MACs than 2×2×2 (K=3). Vector length of inputs is 6, output 4—FileCheck-friendly shape.

### Why it fires

Shape immediates `(2,3,2)` drive the K loop of the tile emitter.

---

## Example 8: Store then reload round-trip

```llvm
define <4 x float> @roundtrip(ptr %p, <4 x float> %v) {
  call void @llvm.matrix.column.major.store.v4f32.p0(
      <4 x float> %v, ptr %p, i64 2, i1 false, i32 2, i32 2)
  %r = call <4 x float> @llvm.matrix.column.major.load.v4f32.p0(
      ptr %p, i64 2, i1 false, i32 2, i32 2)
  ret <4 x float> %r
}
declare void @llvm.matrix.column.major.store.v4f32.p0(
    <4 x float>, ptr, i64, i1, i32, i32)
declare <4 x float> @llvm.matrix.column.major.load.v4f32.p0(
    ptr, i64, i1, i32, i32)
```

```bash
opt -passes=lower-matrix-intrinsics -S roundtrip.ll -o roundtrip.lower.ll
```

**Expected:** Ordinary stores/loads; with InstCombine afterward, the reload may fold to `%v` if AA proves noalias/same bytes—run a second pass to see:

```bash
opt -passes='lower-matrix-intrinsics,instcombine' -S roundtrip.ll
```

---

## Example 9: Tile-size knobs

```bash
opt -passes=lower-matrix-intrinsics -fuse-matrix-tile-size=2 -S mmul.ll -o t2.ll
opt -passes=lower-matrix-intrinsics -fuse-matrix-tile-size=4 -S mmul.ll -o t4.ll
diff -u t2.ll t4.ll | head
```

**Expected:** For 2×2, both should be correct; IR shape (shuffle grouping) may differ. Use this to see that tile size is real, not documentary.

---

## Example 10 (counterexample): Mismatched vector length vs shape

```llvm
define <4 x float> @bad(<4 x float> %a, <4 x float> %b) {
  ; claims 3x3 multiply but vectors are length 4 — invalid
  %c = call <4 x float> @llvm.matrix.multiply.v4f32.v4f32.v4f32(
      <4 x float> %a, <4 x float> %b, i32 3, i32 3, i32 3)
  ret <4 x float> %c
}
declare <4 x float> @llvm.matrix.multiply.v4f32.v4f32.v4f32(
    <4 x float>, <4 x float>, i32, i32, i32)
```

```bash
opt -passes=lower-matrix-intrinsics -S bad.ll
```

**Expected:** Verifier / pass failure (error), not a “best effort” lower. **Counterexample** to “shape args are soft documentation.”

---

## Quick command card

| Goal | Command |
|------|---------|
| Lower only | `opt -passes=lower-matrix-intrinsics -S f.ll` |
| Allow FMA path | add `-matrix-allow-contract` |
| From Clang | `clang -fenable-matrix -S -emit-llvm …` |
| Prove no intrinsic left | `grep llvm.matrix out.ll` → empty |
