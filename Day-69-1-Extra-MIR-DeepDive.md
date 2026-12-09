# Day 69 Extra: MIR deep dive

## Diagram

```text
   MachineFunction @foo
     bb.0.entry:
       liveins: $edi
       %0:gr32 = COPY $edi
       %1:gr32 = ADD32rr %0, %0
       $eax = COPY %1
       RET  implicit $eax

   one MachineInstr:
     opcode ADD32rr
     operands: dest %1, src %0, src %0
     the register class gr32 is on the vreg
```

MIR is the machine-level IR. Each instruction has an opcode from the target's TableGen and a list of operands: virtual registers, physical registers, immediates, and block labels. Virtual registers carry a register class. Liveness of physical registers is explicit (`liveins`, implicit defs). `llc -stop-after=finalize-isel -simplify-mir` prints this form, and tests match it with FileCheck.

## 1. MachineOperand details

Registers store Reg, SubReg, isDef/isUse/isKill/isDead/isImplicit/isTied. Immediates may be target flags annotated (GOT, TLS). Frame indices reference `MachineFrameInfo` objects that PEI later turns into SP+offset (Day 75).

## 2. Register classes

`%0:gr32` means the vreg must allocate from GR32. Instruction descriptors from TableGen declare constraints; the verifier enforces them. Inflating a class (coalescer) means moving to a superclass that still satisfies all instructions.

## 3. Tied operands

Two-address instrs mark src0 tied to dest: rewriting requires the same physreg. Encoded from TableGen `Constraints = "$src = $dst"` / `isTied`. Day 70 inserts COPYs to satisfy ties in SSA form.

## 4. Bundles

`MIBundleBuilder` / `isBundledWithPred` group instructions. Schedulers and RA understand bundle boundaries. On x86, mostly unused; on VLIW, central.

## 5. Slots and indexes

LiveIntervals uses SlotIndex over instructions (Day 72). Understanding MIR layout (MBB order, terminator placements) is prerequisite to reading interval dumps.

## 6. MIR YAML-ish syntax

Textual MIR includes `registers:`, `body: |`, basic block labels with successors/probs, liveins. `-simplify-mir` reduces noise for tests.

## 7. MachineVerifier checks (examples)

- SSA: one def per vreg (when SSA).
- Uses dominated by defs.
- Operand types match MCInstrDesc.
- Frame index validity.

Failures print the offending MI—fix MIR tests often run with verification on.

## 8. Pseudo instructions

Targets emit pseudos (`COPY`, `ADJCALLSTACKDOWN`, statepoints, …) eliminated later. MIR may look “incomplete” until PEI/expand pseudos.

## 9. `-run-pass` practicality

Works best when the MIR was dumped from a nearby stop point with required analyses available. Starting from hand-minimized MIR for RA is a common test style; starting from empty MF for ISel is not.

## 10. Reading tests

Open `llvm/test/CodeGen/X86/*.mir` and `*.ll` FileCheck tests—best documentation for MIR idioms.


<!-- expanded -->

## 11. Header reading order

1. [MachineOperand.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/MachineOperand.h) — kinds + flags.
2. [MachineInstr.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/MachineInstr.h) — iterators, bundles, flags.
3. [MachineBasicBlock.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/MachineBasicBlock.h) — CFG, liveins.
4. [MachineFunction.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/MachineFunction.h) — frame info, reg info.

## 12. MachineRegisterInfo (MRI)

MRI tracks vreg defs/uses, classes, and reg unit pressure helpers. Passes query `MRI->hasOneNonDBGUse`, walk use iterators, constrain classes. Coalescer and RA are heavy MRI clients.

## 13. MCInstrDesc constraints

TableGen generates operand type info: register class, immediates, tied pairs. MachineVerifier checks MI against `MCInstrDesc`. When a hand-edited MIR test fails, compare operands to the `.td` definition for that opcode.

## 14. Live-ins and physregs

MBB `liveins:` lists physregs live into the block (arguments, CSRs after PEI, etc.). Pre-RA dumps show arg liveins; post-RA shows more physreg reality. Missing liveins in reduced MIR tests cause mysterious verifier/liveness bugs.

## 15. Successor probabilities

MIR can print successor probabilities (from profile or static estimates). MachineBlockPlacement (Day 78) uses them. For RA study you can ignore probs; for layout study you cannot.

## 16. CFI and frame directives

CFI instructions appear as MIR opcodes for unwind tables. They are not “real” compute. Do not allocate registers for them; PEI/frame lowering maintain them.

## 17. SSA form in machine code

After ISel, code is often in machine SSA (one def per vreg). PHIElimination and TwoAddress intentionally leave that world. LiveIntervals still works via VNInfos. Verifier’s SSA checks are mode-sensitive—know which form you are in when debugging.

## 18. Printing vs parsing asymmetries

Pretty-printer and MIRParser accept a large language, but not every printed artifact round-trips forever (target-specific quirks, missing MMOs). Prefer dumps from the same LLVM revision you parse with.

## 19. `-run-pass` vs full pipeline

`-run-pass=copyprop` on a pre-RA dump is common. Running `greedy` requires LiveIntervals and friends—tests usually build MIR that already matches the analyses the pass expects. Full `llc` from `.ll` is simpler when learning.

## 20. Relation to MC layer

AsmPrinter lowers MIR to MCInst / MCStreamer (Day 80). MIR still has virtual concepts (FI, vregs pre-rewrite). MC is closer to bytes/relocations. Do not expect MIR opcodes to be 1:1 with every assembler mnemonic forever (pseudos intervene).

## 21. Debugging workflow

```bash
llc t.ll -mtriple=x86_64-unknown-linux-gnu -print-after-all -filter-print-funcs=foo -o /dev/null 2> log.txt
rg -n '*** IR Dump|*** Machine Function' log.txt | head
```

Then jump to the dump banner for the pass you care about. Pass banners follow TargetPassConfig order for that triple—**target-dependent**.

## 22. Source reading checklist

1. Print one finalize-isel MIR function; name every operand kind.
2. Read MachineOperand kind enum.
3. Skim MachineVerifier SSA and type checks.
4. Open one in-tree `.mir` test and its RUN line.
5. Compare GISel `-stop-after=irtranslator` vs SDISel finalize-isel for the same IR.

## 23. Takeaway

MIR is the shared substrate of post-ISel codegen. Learn operand flags, regmasks, and verifier expectations; treat pass order as TargetPassConfig-dependent rather than memorizing a single global list.


## 24. Implicit operands and EFLAGS

x86 arithmetic often `implicit-def $eflags`. The flags register is real for branches/cmovs even when asm syntax hides it. RA and verifiers track it. When reducing MIR, dropping implicits breaks compare/branch pairs.

## 25. Subregisters in MIR

Operands may include subreg indices (`%0.sub_8bit`). Classes and LiveIntervals subranges (Day 72) interact. Printing shows subreg suffixes; RA must not clobber sibling lanes incorrectly.

## 26. Global address target flags

Operands like `@foo@GOTPCREL` carry target flags separating “which symbol” from “how to reference it.” ISel/lowering sets flags; AsmPrinter emits the right relocation. Mis-copied flags in tests cause wrong linkages.

## 27. MachineFrameInfo objects

Each `%stack.N` indexes an object with size, align, spill identifier, etc. Spiller creates spill slots; allocas create fixed objects. PEI assigns offsets. Dumping frame info alongside MIR clarifies why a load uses `%stack.2`.

## 28. Kill markers vs LiveIntervals

Kill flags on operands are hints/maintenance; LiveIntervals is the authoritative pre-RA liveness for RA/coalescer. After heavy transforms, kills can be stale until updated—trust LIS when they disagree during debugging.

## 29. Debug values and `-simplify-mir`

Simplify may drop noise but keep enough structure for FileCheck. Debug instrs can still clutter; tests often CHECK-NOT them or filter functions. For learning dumps, leave DBG_* visible once to see -O0 fidelity.

## 30. GISel early stop vs finalize-isel

```bash
llc t.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -stop-after=irtranslator -simplify-mir -o -
llc t.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
```

Same IR, different MIR dialects (GMIR vs selected). Both are “Machine IR” in the broad sense—specify the stop when talking about shapes.

## 31. TargetPassConfig dependence (again)

TwoAddress may run on X86 paths where AArch64 barely notices. Pre-RA schedulers differ. When a blog says “MIR after ISel always looks like …,” translate that to “on that author’s triple/opt level.” Read PassConfig.

## 32. Practical MIR test minimization

1. Start from full dump at the right stop.
2. Delete unrelated MBBs only when CFG/liveness still make sense.
3. Keep liveins, regmasks, and class annotations.
4. Run verifier every edit.
5. Prefer `%ir-block` references only when needed—many tests use plain bb ids.

## 33. Takeaway (reinforced)

Fluency in MIR operands and verifier rules pays off across Days 70–80. Everything after ISel is a MIR-to-MIR rewrite pipeline whose order is target-dependent.
