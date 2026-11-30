# Day 62 Extra: LegalizeTypes deep dive

## Diagram

```text
   IR type i24  on a target with i32 registers

        i24
         |
    legalize type
         |
        i32          promote: the value lives in an
                     i32 register, and operations are
                     widened (and the extra bits are
                     masked when the high bits matter)

   i64 on a 32-bit target:

        i64
       /   \
     i32   i32       expand: two legal halves
```

Type legalization makes every type in the DAG one the target can put in a register. Promoting widens a small type. Expanding splits a large type into several legal ones. Integer and floating-point promotions are different: an `i1` compare result often becomes an `i32`, while an `f16` may become an `f32` soft-float or a legal half operation. The bits that promotion added must not change the result the IR defined.

## 1. Results vs operands

Each node may need:

- **Result legalization** — the value produced has an illegal VT.
- **Operand legalization** — an input has an illegal VT even if the result is fine.

Handlers come in pairs (`ExpandIntegerResult` / `ExpandIntegerOperand`, etc.). Operand legalization often widens inputs, runs the op, then truncates back.

## 2. Integer expand details

Expanding `add` on i64 creates paired arithmetic with carry linking lo and hi. Shifts by variable amounts become particularly large sequences (or libcalls on some targets). Multiplies expand to multi-limb products.

Look for `GetExpandedInteger` / `SetExpandedInteger` style helpers in LegalizeIntegerTypes.cpp that track the lo/hi mapping for each SDValue.

## 3. Promote and AssertZext / AssertSext

When promoting i8 → i32, the legalizer must respect whether the high bits are defined. DAG nodes like AssertZext help later combines prove high bits are zero so trunc/zext pairs fold.

## 4. Soften float mechanics

Soften replaces `fadd` with a call sequence:

1. Bitcast/move float bits into GPRs as needed by the ABI.
2. Call `__addsf3` (or target-specific name via RuntimeLibcalls).
3. Consume the returned bits as the float result.

Calling convention for libcalls is handled like other calls (chains, glue). Soften also applies to conversions (`fptosi`, etc.) via appropriate `__fix*` helpers.

## 5. Float promote

Promoting f32→f64 inserts `fpext`/`fptrunc` around ops. Dangerous if the target’s `fptrunc` is also illegal—recursive legalization must bottom out. Strict FP / constrained intrinsics have stricter rules; this day’s classic path is non-strict ISD FP.

## 6. Vectors revisit

LegalizeVectorTypes is part of the same worklist. Split creates Lo/Hi; ConcatVectors / insert_subvector style nodes stitch results when needed. Undef padding on widen must not be treated as zero unless proven.

## 7. Debugging strategy

```bash
llc t.ll -mtriple=i386-unknown-linux-gnu -debug-only=legalize-types \
  -filter-print-funcs=addi64 -o /dev/null 2>&1 | tee types.log
```

Search the log for `Expand`, `Promote`, `Soften`, `Widen`, `Split`. Then compare assembly to the story.

## 8. Custom type lowering

Some targets mark types Custom and handle them in target hooks rather than generic expand. Always check `getTypeAction` return value in dumps when generic expectations fail.

## 9. After types, before ops

DAGCombine (post-types) should not reintroduce illegal types when running in the post-legalize-types stage. Day 64 discusses the `LegalTypes` / `LegalOperations` gates.

## 10. GlobalISel parallel

GISel LegalizerInfo type rules (`widenScalar`, `lower`, `moreElementsTo`, …) mirror these actions on GMIR. Same porting problem, different API (Days 67–68).

<!-- expanded -->

## 11. Worklist and reprocessing

Type legalization is iterative: expanding a result can create new illegal operand edges elsewhere. The driver re-queues users. Infinite loops are guarded by progress expectations—if you add a Custom type action that recreates the same illegal VT, you can hang or assert. When prototyping target hooks, always produce strictly “more legal” results.

## 12. Get/Set expanded and promoted maps

Helpers stash the lo/hi or promoted counterpart for each SDValue so operand legalization can find replacements without re-expanding. Mis-updating these maps in a fork of LLVM is a classic source of “uses old illegal value” failures. Read `SetExpandedInteger` / `GetPromotedInteger` style APIs in LegalizeIntegerTypes.cpp as the register of record for replacements.

## 13. Strict FP and type legalization

Constrained / strict FP nodes carry chains and forbid some speculative folds. Type softening still occurs, but around stricter node kinds. If your test uses `llvm.experimental.constrained.*`, do not expect identical dumps to classic `fadd`. Prefer non-strict IR for first contact with soften/promote, then revisit strict.

## 14. Calling convention vs expand

Expanding `i64` return on i386 into `edx:eax` is ABI, visible in CopyToReg pairs into physical registers. Type legalization cooperates with calling-convention lowering already present in the DAG (from the builder / LowerFormalArguments). When asm looks “weird” for returns, check ABI first, then expand second.

## 15. Vector split and endianness

Splitting `v8i32` into two `v4i32` creates Lo/Hi subvectors. Which lanes land in Lo depends on conventions used by LegalizeVectorTypes—correlate with `EXTRACT_SUBVECTOR` indices in dumps. Big-endian targets add another twist for bitcasts between vectors and integers.

## 16. Soften libcall names

RuntimeLibcalls map abstract ops to symbols (`__addsf3`, `__divdf3`, `__fixdfsi`, …). Targets can override names. When objdump shows an unexpected symbol, check RTLIB selection for the triple, not only LegalizeFloatTypes.

## 17. Comparison table: DAG types vs GISel

| Problem | SelectionDAG | GlobalISel |
|---------|--------------|------------|
| i64 on 32-bit | ExpandInteger | widen/narrow / bitcast split rules |
| f32 soft | SoftenFloat | lower to libcalls via LegalizerInfo |
| v3i32 | WidenVector | moreElementsTo |

Same architecture decisions; different code. Learning one accelerates the other.

## 18. Hands-on progressive suite

```bash
# A. legal i64
llc a.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=legalize-types -o /dev/null
# B. expand i64
llc a.ll -mtriple=i386-unknown-linux-gnu -debug-only=legalize-types -o /dev/null
# C. soft float
llc f.ll -mtriple=arm-unknown-linux-gnueabi -mattr=+soft-float -debug-only=legalize-types -o /dev/null
# D. weird vector
llc v.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=legalize-types -o /dev/null
```

Save logs; annotate which action dominated each.

## 19. Study checklist

- Recite Promote vs Expand vs Soften without mixing them.
- Point to integer/float/vector cpp files on github.
- Explain why type legality ≠ op legality.
- Predict asm for `addi64` on i386 vs x86_64 before running llc.
- Name the debug type string exactly: `legalize-types`.

## 20. Extended Q&A

**Q:** Can Promote and Expand apply to the same node’s different operands?  
**A:** Yes—mixed situations happen; handlers compose carefully.

**Q:** Who runs first, LegalizeTypes or LegalizeDAG?  
**A:** LegalizeTypes (with combines around the boundary).

**Q:** Where is vector widen implemented?  
**A:** LegalizeVectorTypes.cpp.


## 21. Operand-first vs result-first legalization stories

Sometimes the result VT is legal but an operand is not (rare but real with mixed widen/promote). Operand legalization widens the input, reruns the op at the wide VT, then truncates. Result legalization focuses on replacing the produced value. When reading a failure, ask: “Is the *result* illegal, or an *operand*?” The answer picks which helper family to open.

## 22. Bitcast-heavy soften patterns

Softening often bitcasts FP SDValues to integer VTs of equal bit width (`f32`↔`i32`, `f64`↔`i64`) around libcalls. Those bitcasts are not “free optimizations”—they model the ABI’s GPR transport of FP bits. DAGCombine may later fold redundant bitcast pairs; do not delete them by hand in a custom pass without ABI reasoning.

## 23. Half and bfloat (survey)

`f16` / `bf16` legalization is target-feature heavy: promote to `f32`, soft-promote, or native ops on new ISAs. For study, pick one triple and one type; do not generalize from x86 AVX into ARM FP16 without re-dumping.

## 24. Deep-dive checklist

- [ ] Expand i64 add on i386 predicted correctly
- [ ] Soften libcall name found in asm
- [ ] Widen v3 observed in debug
- [ ] Can name three Legalize*Types.cpp files
- [ ] Explained type vs op legality split to a rubber duck


## 25. End-to-end narrative for one function

Take `addi64` on i386:

1. Builder: `i64` ADD SDNode.
2. LegalizeTypes: Expand → lo/hi `i32` ADDC/ADDE style nodes.
3. DAGCombine: tidy constants / dead bits.
4. LegalizeDAG: mostly Legal for those adds.
5. ISel: `ADD32rr` + `ADC32rr`.
6. Asm: `addl` + `adcl`.

Recite this chain when someone asks “where did my i64 go?”

## 26. Extra Q

**Q:** Name the debug-only string again.  
**A:** `legalize-types`.
