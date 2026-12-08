# Day 68 Extra: IRTranslator deep dive

## Diagram

```text
   IR                         generic MIR

   %t = add i32 %a, %b        %t:gpr(s32) = G_ADD %a, %b
   store i32 %t, ptr %p       G_STORE %t, %p :: (store 4)

   a phi becomes a COPY between
   virtual registers at the
   block boundary, not a G_PHI
   that lives forever:

   %x = phi i32 [%a, %bb1], [%b, %bb2]

        bb1:  %x.bb1 = COPY %a
        bb2:  %x.bb2 = COPY %b
        join uses one vreg the
        translator defined for %x
```

IRTranslator is the front of GlobalISel. It walks IR and emits generic machine instructions. Constants become `G_CONSTANT`. Calls become the target's call sequence, lowered far enough to mention argument registers, but not yet register-allocated. The mapping from each IR value to its virtual register is the translator's main data structure.

## 1. translate dispatch

`IRTranslator::translate(const Instruction &I)` switches on opcode and delegates to `translateAdd`, `translateCall`, etc. Intrinsics have a large separate path (`translateIntrinsic` / known intrinsic handlers).

## 2. Formal arguments in detail

`CallLowering::lowerFormalArguments`:

- Assigns locations via CC analysis (same CallingConv as IR).
- Emits `G_COPY` from physregs or loads from frame indices for stack args.
- Handles byval / split integer args / HFA on AArch64, etc.

Incoming values are recorded in ValueToVReg for the IR Argument*.

## 3. Calls

Outgoing: evaluate args into vregs, `lowerCall` places them, emits call instruction (still often target-specific call opcode even mid-GISel), handles return value copy.

Must maintain correct implicit physreg defs/uses (clobbers) via register masks—same as MIR call modeling generally (Day 69).

## 4. Constants

`G_CONSTANT` materializes immediates. Translators may reuse a local constant cache to avoid duplicate G_CONSTANTs in a block.

## 5. GEP

GEPs become pointer arithmetic via `G_PTR_ADD` / offsets computed from DataLayout—similar responsibility to SelectionDAG’s `visitGetElementPtr`.

## 6. Switches

Lowered to a chain of compares or a jump table using target helpers. Large switches exercise CFG emission in MachineFunction.

## 7. Debug values

DBG_VALUE generation tries to keep -O0 debugging usable; translation must not drop debug uses carelessly.

## 8. Divergence from SelectionDAGBuilder

- No SDNode CSE graph—MachineInstr list in BBs.
- Optional GISel CSE analyzer can still merge.
- Legalization happens later as MI rewrites, not SDValue RAUW.

## 9. Failure cases

Unimplemented IR (rare intrinsics, certain GC states, weird address spaces) returns false. When developing a target, expand translator coverage before chasing Legalizer bugs that are really missing translation.

## 10. Exercise

Translate a function with a struct argument and dump `-stop-after=irtranslator`. Count how many vregs one Argument became.


<!-- expanded -->

## 11. File and class entry

Primary: [IRTranslator.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/GlobalISel/IRTranslator.cpp). Companion headers under `llvm/include/llvm/CodeGen/GlobalISel/`. Call lowering: target `*CallLowering.cpp` (e.g. [AArch64CallLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/AArch64/GISel/AArch64CallLowering.cpp) path may vary slightly—search the tree).

`DEBUG_TYPE` related to translator dumps: `irtranslator`.

## 12. MachineFunction setup sequence

Before translating instructions, the translator:

1. Ensures MachineFunction / MBBs exist for IR blocks (mapping IR BB → MBB).
2. Lowers formals into ValueToVReg.
3. Walks blocks in an order that keeps defs available for uses where possible.
4. Fixes terminators / CFG edges as branches are translated.

If you dump mid-function under a debugger, incomplete CFG is normal until the function finishes.

## 13. Memory operands (MMOs)

Every interesting load/store should carry MachineMemOperands: size, align, AA metadata, addrspace. Verifier and later AliasAnalysis-at-MI rely on them. Opaque pointers make MMOs **more** important—type is not on the pointer IR type.

## 14. Atomic / volatile

Volatile and atomic loads/stores must preserve ordering semantics into GMIR flags / MMO fields. Translator bugs here show up as “optimized away” volatiles later—rarely InstructionSelect’s fault.

## 15. Intrinsics matrix

Intrinsics bifurcate:

- Known → dedicated `translate*` / helpers (memcpy expansion hooks, overflow arithmetic, etc.).
- Unknown → may call lower as a call, or fail translation.

When adding target intrinsics, extend translator coverage deliberately; do not assume Legalizer will invent meaning.

## 16. Invoke / EH sketch

Exception-handling IR (`invoke`, landingpads, etc.) needs CFG + call lowering cooperation. Coverage varies by target. For study, stick to plain `call` until comfortable; then read invoke translation carefully with EH MIR dumps.

## 17. SelectionDAGBuilder comparison table

| Topic | IRTranslator | SelectionDAGBuilder |
| --- | --- | --- |
| Output | MachineInstr GMIR | SDNodes |
| Scope | Function | Primarily per-BB DAG |
| Legalize | Later Legalizer | DAG legalize |
| Constants | `G_CONSTANT` MI | ConstantSDNode |
| Failure | false → fallback | Often abort/fatal in ISel |

## 18. Debugging unmet expectations

Symptom → check:

| Symptom | Check |
| --- | --- |
| Missing `G_ADD` | Was GISel enabled? Wrong stop? |
| Weird arg regs | CallLowering / PCS |
| Too many vregs | Aggregate split |
| Translator false | Unsupported inst/intrinsic |
| Bad GEP scale | DataLayout / index type |

## 19. Allocas and frame indices

`alloca` typically becomes `G_FRAME_INDEX` or equivalent referencing MachineFrameInfo objects. PEI later turns FI into SP/FP offsets (Day 75). Translator should not hardcode SP math.

## 20. Returns

Return lowering moves the IR return value into ABI locations (regs/stack) then emits a return pseudo/opcode. Compare `-stop-after=irtranslator` return block with final asm `$w0`/`%eax`—same ABI story, different stages.

## 21. Opt-level and translator

Translator itself is mostly faithful; combiners after it change shape. At -O0 you see “closer to IR” GMIR. Do not attribute combiner folds to translator when diffing -O0 vs -O2 dumps.

## 22. Source reading checklist

1. `IRTranslator::runOnMachineFunction` / pass `run` entry.
2. `translate(const Instruction &)`.
3. `translateAdd` + `translateLoad`.
4. `CallLowering::lowerFormalArguments` on one target.
5. `lowerCall` for a simple external call.
6. One aggregate / split case.

## 23. Takeaway

IRTranslator is **ABI + CFG + opcode import**. Master ValueToVReg cardinality and CallLowering before debugging Legalizer. Pass order around translator remains target-dependent in TargetPassConfig.


## 24. G_MERGE_VALUES / G_UNMERGE_VALUES

When aggregates are handled in registers, translator/legalizer may emit merge/unmerge generics to glue pieces. Reading MIR with these opcodes usually means “one IR value, multiple machine pieces,” not a bug.

## 25. Target hooks worth grepping

Search target trees for `CallLowering`, `translateIntrinsic`, and GISel-related `InstrInfo` helpers. Translator calls outward for ABI and some expansions; knowing the hook names speeds navigation.

## 26. Verify with MachineVerifier

```bash
llc t.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -verify-machineinstrs -simplify-mir -o /dev/null
```

**Expected:** Clean exit for ordinary IR. Verifier failures at translator output mean broken GMIR **before** legalize—fix those first.

## 27. Takeaway (reinforced)

Treat IRTranslator as the contract boundary between LLVM IR (opaque pointers, SSA, ABI attributes) and GMIR. Everything later assumes that contract held—or that fallback restarted ISel via SelectionDAG.
