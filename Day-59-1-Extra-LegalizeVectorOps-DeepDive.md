# Day 59 Extra: LegalizeVectorOps / LegalizeVectorTypes deep dive

This note zooms into how SelectionDAG rewrites illegal vector types and ops, how X86 declares legality, and how that differs from GlobalISel’s legalizer.

## Diagram

```text
   IR:  %r = add <8 x i32> %a, %b

   the target's legal vector is <4 x i32>

   LegalizeVectorOps splits:

   %a.lo = extract <4 x i32> from %a
   %a.hi = extract <4 x i32> from %a
   %r.lo = add <4 x i32> %a.lo, %b.lo
   %r.hi = add <4 x i32> %a.hi, %b.hi
   %r    = concat %r.lo, %r.hi
```

LegalizeVectorOps runs on the SelectionDAG when an operation's vector type is not legal for the target. A too-wide vector is split. A type the target cannot do at all, such as a vector divide on a machine with no vector divide, is scalarized: one scalar operation per lane. This is type and operation legalization for vectors, before the final instruction is chosen.

## 1. Type legalization entry for vectors

[LegalizeTypes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeTypes.cpp) owns the worklist / DAG update loop. When a result type is an illegal vector, control transfers into [LegalizeVectorTypes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorTypes.cpp).

Typical result handlers (names as in tree; skim the file for the exact set):

- **WidenVectorResult** — pad element count to the next legal vector size (`v3i32` → `v4i32`). Extra lanes are usually `UNDEF`. Consumers that only demand three lanes still see a four-lane value; extracts/stores of the original type must ignore padding.
- **SplitVectorResult** — bisect into Lo/Hi vectors (`v8i32` → two `v4i32`). Ops become two ops plus a concat when a single value is needed again.
- **ScalarizeVectorResult** — `v1x` becomes a scalar; inserts/extracts become trivial.
- **PromoteVectorResult** — widen *elements* (`v8i8` → `v8i16`) when the target lacks that element type in vector form but has a wider one.

Operand legalization mirrors this (`WidenVectorOperand`, etc.): if an input is illegal, cast/widen/split it before the op, then possibly truncate/narrow the result back if the result type differed.

## 2. `getTypeAction` decision tree (conceptual)

`TargetLoweringBase::getTypeAction(EVT)` returns an enum. For vectors, the target’s “legal vector” set is built from what the subtarget enables (SSE2 ⇒ `v4i32`, `v2i64`, `v4f32`, …; AVX2 adds `v8i32`, etc.). Pseudo-algorithm:

```
if isTypeLegal(VT): return Legal
if vector:
  if can widen to legal: Prefer Widen over Split when padding is cheap
  else if can split into legal halves: Split
  else if v1: Scalarize
  else Promote elements or Expand to scalars
```

Exact preference order is implemented in TargetLoweringBase and queried by the legalizer; do not memorize a frozen priority without reading the function for your LLVM revision.

## 3. LegalizeVectorOps vs LegalizeDAG

[LegalizeVectorOps.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorOps.cpp) handles vector-specific operation expansion once types are in better shape: unrolling a vector op into scalar ops, expanding vector `SETCC`, legalizing shuffles into supported shuffle masks, and similar.

[LegalizeDAG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeDAG.cpp) is the general op legalizer (also used for scalars). Vector nodes still flow through the same `getOperationAction` policy. Custom lowering often lands in `X86TargetLowering::LowerOperation` for shuffles, truncates, and target ISD nodes (`X86ISD::*`).

Mental model:

| Layer | Question |
|-------|----------|
| LegalizeVectorTypes | “Is `v3i32` OK?” |
| LegalizeVectorOps / LegalizeDAG | “Is `ISD::SDIV` on `v4i32` OK?” |

## 4. X86 examples of policy

In [X86ISelLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86ISelLowering.cpp), the lowering constructor registers hundreds of `setOperationAction` / type legality decisions based on `Subtarget.hasSSE2()`, `hasAVX()`, etc.

Illustrative behaviors (verify with debug dumps for your CPU):

- `v4i32` ADD/SUB/AND/OR/XOR: Legal with SSE2.
- Integer vector divides: often Expand or Custom rather than a single hardware opcode.
- Odd-length vectors: not listed as legal MVTs → type legalizer widens/splits first.
- Without SSE, scalar x86 has essentially no packed integer vectors → expect scalarization / soft expansion.

## 5. Loads and stores of non-legal vectors

A `<3 x i32>` load is not “load xmm”. Legalization must:

1. Choose a memory strategy: load three scalars; or load a widened legal vector and mask; or load as `i96` / byte sequence depending on alignment and legality.
2. Keep chain ordering (`MVT::Other`) so side effects stay correct.
3. Preserve alignment info from the `LoadSDNode` / MMO.

When debugging, watch both the value DAG and the chain edges in `-debug-only=legalize-types` output.

## 6. Widen vs split tradeoffs

- **Widen** keeps one op and uses hardware width; good when padding is free and the op is lane-independent (`add`, `mul`, bitwise).
- **Split** is required when the type is wider than any legal register (`v16i32` on SSE-only → repeated splits toward `v4i32`).
- **Horizontal** ops and shuffles care about lanes: blind widening can change semantics if you accidentally use padding lanes in reductions—legalization and later combines must not fold across undef padding incorrectly. Poison/undef rules matter here.

## 7. GlobalISel counterpart (preview of Days 67–68)

GlobalISel does not build a SelectionDAG. The **Legalizer** pass rewrites GMIR:

- Illegal `G_ADD` on `<3 x s32>` becomes widen/split/scalarize according to `LegalizerInfo` tables (e.g. X86LegalizerInfo / AArch64LegalizerInfo).
- Debug with `llc -global-isel -debug-only=legalizer` (and related gisel debug types).
- Fallback: many targets abort or fall back to SelectionDAG if legalization fails (`-global-isel-abort=0` to fall back quietly on some setups).

Same *ideas* (legal / widen / narrow / scalarize / lower), different IR (`MachineInstr` + generic opcodes).

## 8. Debugging recipe

```bash
llc t.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=legalize-types -filter-print-funcs=add3 -o /dev/null

llc t.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=legalize-dag -o /dev/null

llc t.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -stop-after=finalize-isel -simplify-mir -o -
```

Read the type-legalizer messages for “Widen” / “Split” / “Promote”, then confirm the selected opcodes in MIR.

## 9. Interaction with DAGCombine

After widen/split, DAGCombine often:

- Removes unnecessary concatenations.
- Folds shuffles that extract only defined lanes.
- Canonicalizes build_vector of loads.

Combines run with different `LegalOperations` / legalization-stage flags (Day 64). Before legalization, combines may create temporarily illegal types; after, they must not.

## 10. What to read next

1. One Widen and one Split function body in LegalizeVectorTypes.cpp.
2. A vector Expand path in LegalizeVectorOps.cpp.
3. Day 62–63 for the unified legalization narrative.
4. Day 59 examples file for concrete `llc` transcripts to expect.

<!-- expanded -->
## 11. Build_vector and scalarization interplay

When scalarizing `v1` or expanding an illegal vector op to scalars, the legalizer often creates `ISD::BUILD_VECTOR` / `INSERT_VECTOR_ELT` / `EXTRACT_VECTOR_ELT` chains. Those nodes themselves may be illegal or Custom on the target (x86 has rich insert/extract lowering into pinsr/pextr or stack temps). A single illegal vector divide can explode into a large DAG; DAGCombine afterward is essential to clean extracts of build_vectors.

## 12. Concat and split round-trips

Split(Lo, Hi) followed by CONCAT_VECTORS should be identity. Combines try to remove useless concat/split pairs. If a bug leaves them, ISel may still match but produce extra shuffles/moves. When reading dumps, watch for ping-pong split/concat as a smell that an earlier transform fought the legalizer.

## 13. Floating-point vector soft expansion

On soft-float targets, vector FP may scalarize then soften each lane to libcalls—extremely expensive. Targets sometimes prefer keeping scalar FP hardware for lane loops. Policy is all in TargetLowering setup; LegalizeVectorTypes just executes the declared actions.

## 14. Masked and predicated ops

Modern ISAs add mask registers (AVX-512, SVE). Predicated ISD nodes and EVEX encodings complicate legality: a type may be legal only with masks. This day’s classic widen/split story still applies to unpredicated packed ops; treat masks as a related but separate lowering domain when you meet them.

## 15. Testing methodology

In-tree tests under `llvm/test/CodeGen/X86/` with odd vectors (`v3f32`, `v6i16`, …) are the ground truth for expected widen/split. Prefer reading those FileCheck patterns over guessing assembly.

## 16. Common misreads of debug output

- “Promote” on vectors often means element promote, not integer-style “compute in i32 GPR.”
- “Expand” on a type sometimes means “scalarize this vector type entirely.”
- Multiple rounds appear because operand legalization can create new illegal results.

## 17. Relationship to shufflevector in IR

IR `shufflevector` becomes `ISD::VECTOR_SHUFFLE`. Illegal masks Custom-lower to sequences of shufps/pshufd/permps/etc. Type legality of the vector VT is still a prerequisite—shuffle legalization assumes the VT is something the target can hold in a register class.

## 18. Study checklist

1. Dump legalize-types for v3, v5, v7, v8 on the same CPU.  
2. Repeat with `-mattr=-avx,-avx2`.  
3. Read one WidenVectorResult and one SplitVectorResult fully.  
4. Trace one vector SDIV expand in LegalizeVectorOps.  
5. Compare AArch64 GISel legalizer dump for the same IR.

## 19. Where legalization sits vs TargetPassConfig

SelectionDAG legalization is **not** a MachineFunctionPass you add in `TargetPassConfig::addPreISel` / `addMachinePasses`. It runs inside the DAG ISel pipeline when `SelectionDAGISel` builds and legalizes the DAG for each basic block. TargetPassConfig still decides *whether* you use SelectionDAG vs GlobalISel and which pre/post-ISel machine passes run around it—but the widen/split work itself lives in the DAG legalizer files above, not in a separately scheduled “LegalizeVectorOps” MF pass.

## 20. Memory vs arithmetic legalization order

Loads/stores of illegal vector types often force type legalization first so the memory VT becomes something the target can encode. Arithmetic on already-legal vectors that still has an illegal *operation* (e.g. vector `sdiv`) is then handled by LegalizeVectorOps / LegalizeDAG. When both are illegal, expect type morphs before op expansion in the dumps.


## 19. One-paragraph recap

Illegal vector types are rewritten by LegalizeVectorTypes (widen/split/promote/scalarize); illegal vector ops on legal types are rewritten by LegalizeVectorOps and LegalizeDAG. Targets declare policy in TargetLowering; GlobalISel does the same job later on GMIR. Always pin `-mtriple`/`-mcpu` and trust `-debug-only=legalize-types` over guesses.

See also Day 62–63 for the full scalar+vector legalization pipeline narrative.

