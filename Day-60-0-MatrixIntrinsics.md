# Day 60: Matrix intrinsics (`lower-matrix-intrinsics`)

LLVM models small dense matrices as flattened vectors plus intrinsics that know rows/cols. The mid-level pass `lower-matrix-intrinsics` turns `llvm.matrix.*` into ordinary vector/scalar IR (often FMA-friendly tiles) before codegen. Extras: [Day-60-1-Extra-Matrix-DeepDive.md](Day-60-1-Extra-Matrix-DeepDive.md), [Day-60-2-Extra-Matrix-Examples.md](Day-60-2-Extra-Matrix-Examples.md).

## Why this exists

Matrix multiply and transpose are tedious and easy to mis-optimize when written only as nested loops or raw shuffles. Intrinsics carry **shape** (rows, columns) so a dedicated pass can:

- Emit tiled multiplies with good vectorization shape.
- Respect column-major (default) or row-major layout.
- Optionally contract multiply-adds into FMAs (`-matrix-allow-contract`).
- Lower column-major loads/stores with correct strides.

Clang exposes matrix types via `__attribute__((matrix_type(rows, cols)))` (and the C++ matrix attribute) when compiling with `-fenable-matrix`.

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

## The idea

Operands are **flattened column-major vectors** by default. A 2×2 `float` matrix is a `<4 x float>` where index `col*rows + row` (column-major) holds element `(row, col)`.

```
  llvm.matrix.multiply(%A, %B, Mr, Mc/Kc, Nc)
       │
       ▼ lower-matrix-intrinsics
  shufflevector / fmul / fadd (or fmuladd) tiles
       │
       ▼ normal vector codegen
  SSE/AVX / NEON instructions
```

Shape lives in the **intrinsic arguments** (constant row/column counts), not only in the vector length—vector length must match `rows*cols`.

## Where in the pipeline

This is an **IR pass**, not a codegen pass. It runs in the opt pipeline when matrix intrinsics are present (also invoked from clang’s optimization pipeline when matrices are enabled).

| Item | Value |
|------|--------|
| Pass name | `lower-matrix-intrinsics` |
| Implementation | [LowerMatrixIntrinsics.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LowerMatrixIntrinsics.cpp) |
| Flags (cl::opt in that file) | `-matrix-default-layout`, `-fuse-matrix`, `-fuse-matrix-tile-size`, `-matrix-allow-contract`, `-force-fuse-matrix` (and related tile/loop threshold opts—verify in-tree) |

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fenable-matrix file.c -o file.ll
opt -passes=lower-matrix-intrinsics -S file.ll -o lowered.ll
```

Codegen afterward is normal SelectionDAG/GlobalISel; there is no matrix-specific `llc` stop point.

## Core concepts

### Intrinsics

| Intrinsic | Role |
|-----------|------|
| `llvm.matrix.multiply` | Matrix product; shape args encode dimensions |
| `llvm.matrix.transpose` | Transpose flattened matrix |
| `llvm.matrix.column.major.load` | Load with column stride |
| `llvm.matrix.column.major.store` | Store with column stride |

Exact overload signatures are in [MatrixBuilder.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/MatrixBuilder.h) / LangRef; always match LangRef for operand order.

### Layout

`-matrix-default-layout=column-major` (default) or `row-major`. Column-major matches Fortran-style and Clang’s matrix_type lowering convention unless configured otherwise.

### Tiling and fusion

With fusion enabled (`-fuse-matrix`, default true historically), multiply lowering emits tiled computation. `-fuse-matrix-tile-size=N` sets the square tile dimension (default has been 4). Large kernels may use loop nests based on a threshold cl::opt in the same file (name has evolved—read the `cl::opt` block at the top of LowerMatrixIntrinsics.cpp).

### Contraction / FMA

`-matrix-allow-contract` allows the pass to set contract-style fast-math on emitted ops so InstCombine/codegen can form `llvm.fmuladd` / hardware FMA. This can change rounding; it is opt-in via the flag (or existing contract FMF on the intrinsic).

## Algorithm

Simplified flow inside the pass:

1. Collect matrix intrinsics; track shape metadata / shape propagation through transpose and multiply.
2. Optionally fuse chains of matrix ops into larger tiled regions.
3. Lower multiply: iterate tiles; for each output tile, accumulate dot-products along the K dimension using vector shuffles/splats and `fmul`/`fadd` (or contracted FMA).
4. Lower transpose to shuffles or store/load sequences.
5. Lower column-major load/store to GEPs + vector or element memory ops using the stride operand.
6. Delete intrinsics; leave standard IR for later vector opts and codegen.

## Code map

1. [LowerMatrixIntrinsics.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LowerMatrixIntrinsics.cpp) — pass, cl::opts, tiling.
2. [MatrixBuilder.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/MatrixBuilder.h) — IRBuilder helpers to emit intrinsics.
3. Clang matrix types: search clang Sema/CodeGen for `matrix_type` / `-fenable-matrix` (frontend emits the intrinsics).
4. Tests: `llvm/test/Transforms/LowerMatrixIntrinsics/`.

## Worked example: 2×2 multiply

Conceptual IR (column-major `<4 x float>`):

```llvm
define <4 x float> @mmul(<4 x float> %a, <4 x float> %b) {
  %c = call <4 x float> @llvm.matrix.multiply.v4f32.v4f32.v4f32(
      <4 x float> %a, <4 x float> %b, i32 2, i32 2, i32 2)
  ret <4 x float> %c
}
declare <4 x float> @llvm.matrix.multiply.v4f32.v4f32.v4f32(
    <4 x float>, <4 x float>, i32, i32, i32)
```

```bash
opt -passes=lower-matrix-intrinsics -S mmul.ll -o mmul.lower.ll
opt -passes=lower-matrix-intrinsics -matrix-allow-contract -S mmul.ll -o mmul.fma.ll
```

**Expected without contract:** a handful of `shufflevector` / `fmul` / `fadd` (or vector equivalents) computing four dot products—no `llvm.matrix.multiply` left.

**With `-matrix-allow-contract`:** look for `fmuladd` or FMF `contract` on the math, enabling later FMA formation.

## Reading order

1. LangRef section on matrix intrinsics (online docs).
2. cl::opt block + multiply lowering in LowerMatrixIntrinsics.cpp.
3. Day 60 extras.
4. Continue to Day 61 (SelectionDAG)—lowered matrix IR becomes ordinary vector DAG nodes.

## Hands-on

```bash
cat > m.c <<'EOF'
typedef float m2 __attribute__((matrix_type(2, 2)));
m2 mul(m2 a, m2 b) { return a * b; }
EOF
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fenable-matrix m.c -o m.ll
grep matrix m.ll
opt -passes=lower-matrix-intrinsics -S m.ll -o m.lower.ll
grep -E 'matrix|fmul|fadd|fmuladd|shufflevector' m.lower.ll
```

## Pitfalls

- **Forgetting `-fenable-matrix`:** Clang will not accept matrix_type.
- **Wrong vector length vs shape args:** intrinsic verifier rejects mismatches.
- **Assuming row-major:** default layout is column-major unless you pass `-matrix-default-layout=row-major`.
- **Expecting codegen magic:** after lowering, only normal vector ISel applies.
- **FMA numerics:** `-matrix-allow-contract` can change results; don’t enable blindly for strict IEEE needs.

## Neighbors

- **InstCombine / VectorCombine** — clean up after lowering.
- **SLP / Loop vectorize** — different vector entry points; matrices are explicit shape.
- **Day 59 vector legalization** — lowered `<4 x float>` ops still need legal MVTs.
- **Day 61+ codegen** — ordinary pipeline.

## Check yourself

1. **Q:** Opt pass name?  
   **A:** `lower-matrix-intrinsics`.

2. **Q:** How is a 2×2 float stored in IR?  
   **A:** Flattened vector `<4 x float>`, column-major by default.

3. **Q:** Which flag allows FMAs?  
   **A:** `-matrix-allow-contract`.

4. **Q:** Where is tiling configured?  
   **A:** `-fuse-matrix-tile-size` (and related fuse/threshold opts in LowerMatrixIntrinsics.cpp).

5. **Q:** Name two matrix memory intrinsics.  
   **A:** `llvm.matrix.column.major.load` and `.store`.

6. **Q:** Is this a SelectionDAG pass?  
   **A:** No—mid-level IR transform before codegen.

<!-- expanded -->

## Shape arguments and LangRef contract

The multiply intrinsic’s trailing `i32` immediates are not “hints”—they are the only place the mid-level IR records matrix geometry once the value is a flat vector. LangRef requires them to be constants; the verifier checks that `rows * cols` equals the vector element count for each matrix operand. When reading tests under `llvm/test/Transforms/LowerMatrixIntrinsics/`, watch how FileCheck binds both the shuffle masks and the shape constants together: a wrong mask with the right shape is still a wrong program.

Transpose takes `(rows, cols)` of the *input* layout. After transpose, a subsequent multiply must use the swapped dimensions. The lowering pass tracks this with an internal shape map; if you hand-edit IR and leave inconsistent shapes, expect asserts or miscompiled tiles—prefer regenerating from Clang with `-fenable-matrix`.

Useful entry points:

- [LowerMatrixIntrinsics.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LowerMatrixIntrinsics.cpp)
- [MatrixBuilder.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/MatrixBuilder.h)

## Column-major load/store lowering in practice

Column-major load with stride `S` for an `R×C` matrix loads column `c` from base + `c*S`, packing `R` elements into the flattened vector at indices `c*R .. c*R+R-1`. When `S == R` and alignment cooperates, the pass may emit wider vector loads; when `S` is dynamic or larger than `R` (padded rows in a framebuffer), expect per-column GEPs and scalar/vector loads of length `R`.

```llvm
define <6 x float> @load3x2(ptr %p, i64 %stride) {
  %v = call <6 x float> @llvm.matrix.column.major.load.v6f32.p0(
      ptr %p, i64 %stride, i1 false, i32 3, i32 2)
  ret <6 x float> %v
}
declare <6 x float> @llvm.matrix.column.major.load.v6f32.p0(
    ptr, i64, i1, i32, i32)
```

```bash
opt -passes=lower-matrix-intrinsics -S load3x2.ll -o load3x2.lower.ll
grep -E 'getelementptr|load|matrix' load3x2.lower.ll
```

**Expected:** no `llvm.matrix` left; GEPs using `%stride` between columns; loads of three floats (or a `<3 x float>`) per column for the 3×2 case.

Volatile (`i1 true`) must survive as volatile loads/stores—InstCombine must not delete them.

## Fusion profitability and straight-line vs loops

For tiny shapes (2×2, 3×3, 4×4) the fused tile emitter usually produces straight-line shuffles and arithmetic—ideal for later SLP/codegen. Larger expression trees or bigger matrices may cross a loop-generation threshold (`cl::opt` near the top of LowerMatrixIntrinsics.cpp; names evolve). When loops appear, you still get ordinary IR loops over tiles; LICM/vectorize may kick in afterward, but the matrix pass’s job is shape-correct tiling, not full polyhedral scheduling.

`-force-fuse-matrix` is a teaching switch: enable it when a heuristic skipped fusion and you want to see the fused form in a reproducer. Prefer documenting the default heuristic outcome in notes over assuming force is production policy.

## Numerics: contract, FMF, and reproducibility

Matrix multiply is a sum of products. Enabling `-matrix-allow-contract` (or contract FMF already on the intrinsic) lets the compiler form FMAs, which change the rounding of intermediate `a*b+c` relative to separate `fmul`+`fadd`. For graphics / ML prototypes this is often desirable; for bitwise-reproducible scientific code, leave contraction off and audit FMF on the Clang-emitted intrinsic.

Also watch flush-to-zero / denormal modes: they are target codegen concerns after lowering, not special-cased inside the matrix pass.

## Opaque pointers and matrix memory ops

All modern matrix load/store intrinsics take `ptr` (opaque). Element type is recovered from the vector result/value type of the intrinsic, not from a typed pointer. When migrating old typed-pointer test IR, replace `float*` with `ptr` and keep the vector type on the call.

## Pipeline placement checklist

1. Clang `-fenable-matrix` emits `llvm.matrix.*` (and sometimes plain vector ops for `+`).
2. `lower-matrix-intrinsics` runs in the opt / clang pipeline.
3. InstCombine / VectorCombine clean shuffles.
4. Codegen sees only standard vector ISD nodes—no matrix-specific SelectionDAG opcodes.

```bash
clang -fenable-matrix -O2 -Rpass=lower-matrix -S -emit-llvm m.c -o /dev/null
# remark spelling varies; if silent, use opt -passes=lower-matrix-intrinsics -pass-remarks=.* 
```

## Extended pitfalls

- **Mixing layouts:** loading with column-major intrinsic into a pipeline configured `-matrix-default-layout=row-major` without converting is a silent logic bug.
- **Non-square multiply shapes:** `A` is M×K, `B` is K×N, result M×N; vector lengths are `M*K`, `K*N`, `M*N`—triple-check before writing IR by hand.
- **Integer matrices:** supported for some ops; lowering uses `mul`/`add` not `fmul`/`fadd`. Confirm LangRef for your element type.
- **Aliasing stores:** fused lowering that writes temporaries must respect noalias; the pass emits ordinary stores—AA later matters for LICM.

## Extended check yourself

7. **Q:** Index of element `(r,c)` in column-major flatten of R rows?  
   **A:** `c*R + r`.

8. **Q:** What does a 3×2 float matrix look like as a vector?  
   **A:** `<6 x float>`.

9. **Q:** Does SelectionDAG have `ISD::MATRIX_MULTIPLY`?  
   **A:** No—matrices are lowered in IR first.

10. **Q:** Why might `add` on `matrix_type` show no matrix intrinsic?  
    **A:** Elementwise `+` can lower directly to vector `fadd`.

11. **Q:** Where are in-tree FileCheck tests?  
    **A:** `llvm/test/Transforms/LowerMatrixIntrinsics/`.
