# Day 59: Target-specific vector lowering

Vector types and vector operations in SelectionDAG are legalized against what the target actually has: SSE/AVX register widths, NEON lanes, and so on. Odd widths such as `<3 x i32>` or `<3 x float>` are almost never native on x86; they must be widened, split, scalarized, or custom-lowered before instruction selection. Extra detail: [Day-59-1-Extra-LegalizeVectorOps-DeepDive.md](Day-59-1-Extra-LegalizeVectorOps-DeepDive.md), examples: [Day-59-2-Extra-LegalizeVectorOps-Examples.md](Day-59-2-Extra-LegalizeVectorOps-Examples.md).

## Why this exists

Frontends and IR opts freely invent vector types that match the source math (`v3f32` for RGB, `v5i32` for a small loop remainder). Hardware does not. Without a dedicated legalization pass, SelectionDAG ISel would try to match `ISD::ADD` on an illegal `v3i32` and fail with `CannotYetSelect`, or emit wrong code.

Two related layers share the work:

- **Type legalization** ([LegalizeVectorTypes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorTypes.cpp)) rewrites *types* (widen `v3i32` → `v4i32`, split `v8i32` → two `v4i32`, promote `v8i8` → `v8i16`, scalarize `v1i64`).
- **Operation legalization** ([LegalizeVectorOps.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorOps.cpp) plus the general [LegalizeDAG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeDAG.cpp)) rewrites *ops* whose type is legal but whose opcode is not (expand `ISD::SDIV` on vectors, custom-lower shuffles, etc.).

Targets declare policy through `TargetLoweringBase` (`getTypeAction`, `getOperationAction`). GlobalISel has a parallel legalizer (Days 67–68); this day is the SelectionDAG path.

## The idea

For every SDNode result type and every operand type, ask the target: is this MVT legal? If not, apply a type action. Then, for every opcode on a now-legal type, ask: is this operation legal, custom, expand, or libcall?

## Diagram

```
  IR:  %r = add <3 x i32> %a, %b
         │
         ▼
  DAG:   ADD v3i32, v3i32 → v3i32     (illegal type on x86)
         │
         ▼ LegalizeTypes (widen)
  DAG:   ADD v4i32, v4i32 → v4i32     (pad unused lane; maybe undef)
         │
         ▼ ISel
  MIR:   PADDD / VPADDD ...
```

`<3 x float>` is similarly not a legal x86 MVT; expect widen to `v4f32` (SSE) or further handling depending on features.

## Where in the codegen pipeline

Exact order is target-dependent via [TargetPassConfig.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetPassConfig.cpp). Simplified SelectionDAG path after IR opts:

1. SelectionDAGBuilder (IR → DAG)
2. LegalizeTypes (includes vector type legalization)
3. DAGCombine
4. LegalizeDAG (includes vector op legalization / `LegalizeVectorOps`)
5. DAGCombine
6. Instruction Selection → Finalize ISel
7. Then machine passes (TwoAddress, coalescer, scheduler, RA, …)

| Item | Value |
|------|--------|
| Debug types | `legalize-types`, `legalize-dag` |
| Stop point | `llc -stop-before=finalize-isel` or `-stop-after=finalize-isel` to inspect post-ISel MIR |
| Typical triple | `llc -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake` |

```bash
llc input.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=legalize-types -o /dev/null
llc input.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=legalize-dag -o /dev/null
```

## Core concepts

### Type actions (`TargetLoweringBase::getTypeAction`)

| Action | Meaning | Example |
|--------|---------|---------|
| Legal | Native MVT | `v4i32` on SSE2+ |
| Promote | Same element count, wider elements | `v8i8` → `v8i16` when needed |
| WidenVector | Pad lanes to next legal width | `v3i32` → `v4i32` |
| SplitVector | Cut into two halves | `v8i32` → two `v4i32` (or recursively) |
| Scalarize | `v1` → scalar | `v1i64` → `i64` |
| SoftenFloat / ExpandInteger | Non-vector scalar cases (related infrastructure) | — |

Vector-specific helpers live in LegalizeVectorTypes.cpp (`WidenVectorResult`, `SplitVectorResult`, `ScalarizeVectorResult`, `PromoteVectorResult`).

### Op actions (`getOperationAction`)

| Action | Meaning |
|--------|---------|
| Legal | Match with a TableGen pattern / native ISD |
| Custom | Target `LowerOperation` / custom handlers |
| Expand | Generic expand in LegalizeDAG / LegalizeVectorOps |
| Libcall | Call a runtime helper |
| Promote | Do the op in a promoted type |

Vector ops often Expand into element-wise scalar sequences or into shuffles + legal vector ops when the type is legal but the opcode is not (e.g. some integer divides).

### Why vectors are special

Scalar legalization expands `i64` on i386 into a pair. Vector legalization must also preserve lane correspondence, undef/poison in padding lanes, and memory layout for loads/stores of non-power-of-two vectors (often load/store as smaller pieces or as a widened legal vector with careful masks).

## Algorithm

High-level SelectionDAG legalization loop (conceptual):

1. Build initial DAG with target-independent ISD nodes and IR types mapped to MVTs (possibly illegal).
2. **LegalizeTypes:** walk nodes; for each illegal result/operand type, apply the type action and replace uses. Vectors go through LegalizeVectorTypes.cpp.
3. **DAGCombine** cleans up widen/split artifacts (e.g. shuffle of undef lanes).
4. **LegalizeDAG / LegalizeVectorOps:** for each remaining illegal *operation* on legal types, Expand / Custom / Libcall.
5. Another **DAGCombine**, then **Select**.

`LegalizeVectorOps` focuses on vector-specific expands (unrolling lanes, building from scalars, shuffle legalization helpers) once types are closer to legal.

## Code map

1. [LegalizeVectorOps.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorOps.cpp) — vector operation legalization.
2. [LegalizeVectorTypes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorTypes.cpp) — widen / split / scalarize / promote vectors.
3. [LegalizeTypes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeTypes.cpp) — driver for type legalization.
4. [LegalizeDAG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeDAG.cpp) — operation legalization driver.
5. [TargetLowering.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/TargetLowering.h) / TargetLoweringBase — `getTypeAction`, `getOperationAction`, `isTypeLegal`.
6. X86 policy: [X86ISelLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86ISelLowering.cpp) (setOperationAction / setTypeAction style setup in the X86 lowering constructor area).

## Worked example: `<3 x i32>` add on x86-64

```llvm
define <3 x i32> @add3(<3 x i32> %a, <3 x i32> %b) {
  %r = add <3 x i32> %a, %b
  ret <3 x i32> %r
}
```

```bash
llc add3.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=legalize-types -o /dev/null 2>&1 | less
llc add3.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o - | less
```

**Expected shape:** type legalizer widens to a 128-bit integer vector (`v4i32`). The add becomes a legal vector add; the fourth lane is undef or passthrough junk that callers must ignore per ABI/IR rules for non-power-of-two vectors. Assembly typically shows `paddd` / `vpaddd` on xmm/ymm-class regs after ISel, not three scalar `addl`s (unless something forced scalarization).

For `<3 x float>`, expect widen toward `v4f32` and `addps`/`vaddps`-family ops similarly.

## Reading order

1. This note’s type-action table.
2. Skim LegalizeVectorTypes.cpp for `WidenVectorResult` / `SplitVectorResult`.
3. Skim LegalizeVectorOps.cpp entry points and a few Expand paths.
4. Day 59 extras, then Day 62 (LegalizeTypes) and Day 63 (LegalizeDAG) for the full scalar+vector story.
5. Days 67–68 for the GlobalISel legalizer counterpart.

## Hands-on

```bash
cat > v3add.ll <<'EOF'
define <3 x i32> @add3(<3 x i32> %a, <3 x i32> %b) {
  %r = add <3 x i32> %a, %b
  ret <3 x i32> %r
}
define <3 x float> @add3f(<3 x float> %a, <3 x float> %b) {
  %r = fadd <3 x float> %a, %b
  ret <3 x float> %r
}
EOF
llc v3add.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=legalize-types -o /dev/null
llc v3add.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

Compare with `-mcpu=i386` style triples or `-mattr=-sse` only if you know your llc build accepts feature stripping; without SSE, x86 may scalarize more aggressively.

## Pitfalls

- **Confusing type vs op legalization:** widening `v3i32` is types; expanding vector `sdiv` is ops.
- **Assuming `<3 x T>` is “almost `v4`” in IR:** IR still has three elements; padding is a codegen invention.
- **Ignoring GlobalISel:** at `-O0` on AArch64 (and when `-global-isel` is on), LegalizeVectorOps.cpp may not run; the GISel Legalizer does analogous work on GMIR.
- **Inventing MVTs:** always check what `llc -debug-only=legalize-types` actually prints for your triple/CPU.

## Neighbors

- **Day 61 SelectionDAG** — DAG nodes this legalization rewrites.
- **Day 62 LegalizeTypes / Day 63 LegalizeDAG** — full legalization pipeline.
- **Day 65 ISel** — consumes only legal types/ops.
- **Days 67–68 GlobalISel** — alternate path.
- **TargetLowering** — policy tables.

## Check yourself

1. **Q:** What type action turns `v3i32` into `v4i32`?  
   **A:** Widen (WidenVector).

2. **Q:** What turns `v8i32` into two `v4i32` ops?  
   **A:** SplitVector.

3. **Q:** Where do targets declare that `v4i32` ADD is Legal but SDIV is Expand?  
   **A:** `TargetLowering` / `getOperationAction` (set in target lowering setup).

4. **Q:** Which debug-only flags dump these phases?  
   **A:** `legalize-types` and `legalize-dag`.

5. **Q:** Is `<3 x float>` a legal x86 type?  
   **A:** No—expect widening (typically toward `v4f32`) before ISel.

6. **Q:** Name the two main vector legalization source files.  
   **A:** LegalizeVectorTypes.cpp and LegalizeVectorOps.cpp.

<!-- expanded -->
## More on padding lanes and poison

When `v3i32` widens to `v4i32`, the fourth lane is typically `UNDEF`. Downstream ops that are lane-wise (`add`, `mul`, bitwise) are safe: computing junk in the padding lane does not affect the three defined lanes. Horizontal ops (`hadd`, reductions, some shuffles) are different—if a combine or custom lower folds across all four lanes, it can observe poison/undef from padding. Legalization and later DAGCombine must keep reduction-style rewrites restricted to the original element count (often via extract/partial shuffle).

Stores of `<3 x i32>` must not blindly store sixteen bytes of the widened value unless the ABI/memory model says so. Type legalization for memory ops often lowers to a sequence that stores only the defined bytes/elements (or uses a masked store when the target has one). Always check the load/store legalization path in LegalizeVectorTypes when you see surprising memory traffic around odd vectors.

## Custom vector ops after types are legal

Even after `v4i32` is legal, `ISD::SDIV` on vectors may still Expand into scalar divides or a library helper. That work is LegalizeDAG / LegalizeVectorOps, not type widening. Conversely, a Custom shuffle lower may run while types are already legal. Keep the questions separate: “Is the MVT OK?” vs “Is this opcode OK on that MVT?”

## Feature-dependent legality on x86

```
SSE2:  v4i32, v2i64, v4f32, v2f64 commonly legal
AVX:   v8f32, v4f64, …
AVX2:  v8i32, v4i64, …
AVX-512: v16i32, … (and mask registers as a separate story)
```

`llc -mcpu=…` and `-mattr=±avx2` change `getTypeAction` outcomes. The same IR `<8 x i32> add` is one `vpaddd` with AVX2 and two `paddd`s without. Teaching experiments should always pin CPU/features.

## GlobalISel legalizer (brief)

Days 67–68 cover GISel. For vectors, `LegalizerInfo` rules use actions like moreElements (widen), fewerElements (split), scalarize, and lower. You will not see SDNodes; you will see `G_ADD` rewritten in MIR. Mentally map:

| SelectionDAG | GlobalISel |
|--------------|------------|
| LegalizeVectorTypes | Legalizer type morphs |
| LegalizeVectorOps / LegalizeDAG | Legalizer op lowers |
| TargetLowering tables | LegalizerInfo tables |

## Extended check yourself

7. **Q:** Why can widen be wrong for a reduction?  
   **A:** Padding lanes may be undef/poison; reducing over them changes semantics.

8. **Q:** Does LegalizeVectorOps run under pure GlobalISel?  
   **A:** No—the GISel Legalizer handles the analogous rewrites on GMIR.

9. **Q:** What command shows vector type rewrites?  
   **A:** `llc -debug-only=legalize-types`.

