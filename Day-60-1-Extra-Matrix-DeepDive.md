# Day 60 Extra: Matrix intrinsics deep dive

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

## 1. Shape is data on the intrinsic

Unlike `shufflevector` masks alone, matrix multiply’s trailing integer arguments encode **M**, **K**, **N** (rows of LHS / shared dimension / cols of RHS—confirm operand order in LangRef for your revision). The pass trusts these constants for tiling math. Shape propagation also reconstructs shapes through transpose and through some intervening casts/shuffles when analysis succeeds.

If shape info is incomplete, lowering falls back to more conservative expansion (still correct, less fused).

## 2. Column-major flattening

For rows=R, cols=C, element `(r,c)` sits at vector index `c*R + r` in column-major layout. Clang’s `matrix_type` and the column-major load/store intrinsics agree on this when using the default layout.

Row-major (`-matrix-default-layout=row-major`) flips the indexing formula; only use it when the whole pipeline agrees (frontend + loads + stores).

## 3. Multiply lowering sketch

Pseudocode for a small non-loop fused multiply:

```
for each output tile (i, j):
  acc = 0
  for k in tiles along K:
    load/broadcast A tile (i, k)
    load/broadcast B tile (k, j)
    acc += A_tile * B_tile   // vector outer/inner product form
  write C tile (i, j)
```

Implementation uses `shufflevector` to extract columns/rows as vectors, `fmul`/`fadd` lanes, and rebuilds the flattened result with inserts/shuffles. With `-matrix-allow-contract`, `getFastMathFlags` in the pass ORs in contract so multiply-add can become FMA.

Tile size `fuse-matrix-tile-size` (square tiles; comments in-tree note non-square as TODO historically) trades register pressure vs ILP.

## 4. Fusion of matrix expression trees

`-fuse-matrix` (default true) lets the pass see a tree of matrix ops and emit a combined tiled loop nest or straight-line tile sequence instead of materializing every intermediate full matrix in registers. `-force-fuse-matrix` overrides profitability heuristics.

For large op counts, a loops-threshold style option decides whether to emit actual loop IR versus fully unrolled straight-line tiles—read the current `cl::opt` names at the top of LowerMatrixIntrinsics.cpp (they have changed across releases).

## 5. Transpose

`llvm.matrix.transpose` becomes a permutation of the flattened vector (shuffles) or, for large shapes, memory-based sequences. Transpose can swap shape metadata (R×C → C×R) for downstream multiplies.

## 6. Column-major load / store

```llvm
%v = call <4 x float> @llvm.matrix.column.major.load(
    ptr %p, i64 %stride, i1 false, i32 2, i32 2)
call void @llvm.matrix.column.major.store(
    <4 x float> %v, ptr %p, i64 %stride, i1 false, i32 2, i32 2)
```

Stride is in elements between columns (column-major). Volatile bit must be honored—no inventing speculative loads. Lowering emits GEPs per column (or vectorized loads when stride and alignment allow).

## 7. Interaction with later passes

After lowering:

- **InstCombine** folds obvious shuffles and FMAs.
- **VectorCombine / SLP** may re-pack scalars.
- **Codegen** legalizes whatever vector widths remain (Day 59).

Remarks/optimization remarks may print matrix lowering remarks when enabled—search the pass for `ORE` / remark emission.

## 8. Clang surface

```c
// C
typedef float m2 __attribute__((matrix_type(2, 2)));
```

```bash
clang -fenable-matrix -O2 ...
```

Without `-fenable-matrix`, the attribute is rejected. At `-O0`, intrinsics may remain until an opt pipeline runs `lower-matrix-intrinsics`; clang’s O0 pipeline may still lower them depending on version—check with `clang -fenable-matrix -O0 -S -emit-llvm` and grep for `llvm.matrix`.

## 9. Verifier and common failure modes

- Vector element count ≠ rows*cols.
- Non-constant shape operands (must be constants for these intrinsics).
- Element type not a supported matrix element (typically float/double/integer—see LangRef).

## 10. Reading the source efficiently

1. Top-of-file `cl::opt`s.
2. `run` / visitor that switches on intrinsic ID.
3. Multiply lowering + tile helpers.
4. One load/store lowering path.
5. In-tree tests under `llvm/test/Transforms/LowerMatrixIntrinsics/` for FileCheck patterns of shuffle/FMA shape.

<!-- expanded -->

## 11. Shape propagation graph

Internally the pass builds a map from values to matrix shapes. Multiply defines an output shape from LHS/RHS shapes; transpose swaps; column-major load/store contribute shapes from their constant row/col args. When an intervening `shufflevector` or bitcast appears, propagation may stop—fusion then treats matrices as separate islands. That is why “clean” Clang matrix IR fuses better than heavily hand-shuffled IR.

Teaching experiment: insert a dead shuffle that still uses the matrix value as input but produces an unknown-shape result used by multiply—observe whether fusion breaks. Prefer reading the shape analysis helpers near the top of LowerMatrixIntrinsics.cpp over guessing.

## 12. Tile iteration and register pressure

Square tiles of size `T` (`-fuse-matrix-tile-size`) mean each MAC step holds `T×T` worth of accumulators in vector registers. On x86_64 with AVX2, `T=4` of `float` is one `ymm` accumulator per output tile lane-group—comfortable. Pushing `T` higher increases live values between K-iterations and can spill; lowering `T` increases shuffle overhead. There is no single best `T` across AArch64 NEON vs x86 AVX-512—tile size is a compile-time knob for experiments, not a runtime adaptive system.

## 13. Remark and debug strategy

```bash
opt -passes=lower-matrix-intrinsics -debug-only=lower-matrix-intrinsics -S m.ll -o /dev/null
```

Debug type spelling can match the pass’s `DEBUG_TYPE` macro—confirm in-tree (`grep DEBUG_TYPE LowerMatrixIntrinsics.cpp`). When debug is noisy, reduce to a single function with `llvm.opt.module.flags` / `opt -passes=...` on a one-function module.

Optimization remarks (when implemented for a given rewrite) help CI detect that matrix lowering ran. Do not rely on remarks for correctness—FileCheck the absence of `llvm.matrix` and presence of expected arithmetic.

## 14. Interaction with FMA contraction pipelines

After `-matrix-allow-contract`, later InstCombine may form `llvm.fmuladd.*`, and codegen may select `vfmadd*` on AVX. The chain is:

```
matrix multiply intrinsic
  → tiled fmul/fadd with contract FMF
    → fmuladd (InstCombine)
      → X86ISD FMA / machine vfmadd (ISel)
```

If contraction is off, you still get correct mul-then-add; you simply will not see FMA opcodes unless another pass adds contract FMF.

## 15. Strided loads vs flatten-in-memory

Two common storage idioms:

1. **Tight column-major buffer** — stride equals rows; matrix load can use contiguous column vectors.
2. **Padded / pitched buffer** — stride > rows; must use the stride operand.

People sometimes `memcpy` a matrix into a flat `<N x float>` alloca then use ordinary vector loads—that skips matrix load intrinsics entirely. That is valid but loses shape-aware fusion with later multiplies unless you reintroduce matrix multiply intrinsics on the flat vectors.

## 16. Clang CodeGen sketch

Frontend matrix expressions lower through Clang CodeGen using MatrixBuilder-like emission: `*` on matrix types → `llvm.matrix.multiply`, `+` → elementwise binop on the flattened vector type, indexing may use GEP math matching layout. Reading Clang’s matrix CodeGen (search `EmitMatrix` / `matrix_type` in clang/lib/CodeGen) shows why opt sees already-flattened vectors.

## 17. Common miscompile patterns (what to audit)

| Mistake | Symptom |
|---------|---------|
| Swapped M/K/N immediates | Wrong tiles, silent bad math |
| Row-major data + column-major intrinsic | Transposed-looking results |
| Ignoring volatile on load | Incorrect deferral / deletion by later opts |
| Assuming FMA-safe | Divergent golden files |

## 18. Study checklist

- Draw column-major indices for a 2×3 matrix on paper; match a shuffle mask from a test.
- Lower one multiply with and without `-matrix-allow-contract`; diff IR.
- Read one FileCheck test for transpose and one for multiply.
- Explain why this pass is *not* LoopVectorize.
- Name the four LangRef matrix intrinsics families (multiply, transpose, column-major load/store).

## 19. Extended Q&A

**Q:** Can shape args be `i32 %dynamic`?  
**A:** No—must be constants for these intrinsics.

**Q:** Who legalizes `<16 x float>` after a big matrix lower?  
**A:** Ordinary codegen vector type legalization (Day 59/62), not the matrix pass.

**Q:** Is `-fuse-matrix` related to loop fusion in LoopPasses?  
**A:** No—it means fusing matrix op trees during intrinsic lowering.
