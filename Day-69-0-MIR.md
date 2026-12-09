# Day 69: Machine IR (MIR)

Machine IR is LLVM’s post-ISel representation: `MachineFunction` of `MachineBasicBlock`s holding `MachineInstr`s with `MachineOperand`s. Virtual registers carry register classes until RA assigns physical registers. Extras: [Day-69-1-Extra-MIR-DeepDive.md](Day-69-1-Extra-MIR-DeepDive.md), [Day-69-2-Extra-MIR-Examples.md](Day-69-2-Extra-MIR-Examples.md).

## Why this exists

Codegen passes after ISel (coalescing, scheduling, RA, PEI, branch folding, …) need a mutable, SSA-or-post-SSA machine-level IR with explicit registers, frame indices, and call clobber masks. MIR is that IR; it also serializes to text for FileCheck tests.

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

## The idea

```
  MachineFunction
    MachineBasicBlock
      MachineInstr  (opcode + operands)
        MachineOperand: reg | imm | FI | global | symbol | regmask | ...
```

Print with:

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -stop-after=finalize-isel -simplify-mir -o -
```

## Where in the codegen pipeline

Produced at ISel / FinalizeISel (or after GISel InstructionSelect), then consumed until AsmPrinter lowers to MC (Day 80). Exact machine pass order is target-dependent via TargetPassConfig—do not treat one list as universal.

Simplified machine order taught in this series:

TwoAddress (SDISel path) → coalescer → pre-RA MachineScheduler → Greedy RA → VirtRegRewriter → (shrink-wrap earlier) PrologEpilogInserter → BranchFolder → MachineBlockPlacement → PostRA sched → AsmPrinter

## Core concepts

### Headers

- [MachineInstr.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/MachineInstr.h)
- [MachineFunction.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/MachineFunction.h)

### Operand kinds

Register (virt/phys), immediate, frame index (`%stack.0`), global address, block address, register mask (call clobbers), metadata/CFI, etc.

### Virtual registers

Before RA: `%0:gr32`. After VirtRegRewriter: `$eax`. Tied operands encode two-address constraints (Day 70).

### Bundles / VLIW

Bundled instructions group multi-issue packets on some targets. Most x86 code is unbundled.

### MachineVerifier

Validates SSA form (when expected), operand constraints, liveness properties—run in tests with `-verify-machineinstrs`.

## Algorithm / workflows

1. Dump MIR at stop points (`-stop-before=regalloc`, `-stop-after=prologepilog`, …).
2. Round-trip some MIR with `llc -run-pass=passname input.mir`—works well for many mid/late machine passes; not every early stage accepts arbitrary textual MIR equally.
3. Write FileCheck tests under `llvm/test/CodeGen/`.

## Code map

1. MachineInstr / MachineFunction headers
2. [MachineVerifier.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/MachineVerifier.cpp)
3. MIRParser / MIRPrinter under `llvm/lib/CodeGen/`
4. TargetPassConfig.cpp — pass order

## Worked example

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
```

**Expected:** `ADD32rr` with vregs; `RET` with implied return register copies.

## Reading order

1. Read one printed MIR function top to bottom.
2. Skim MachineOperand kind enum in the header.
3. Days 70–75 as pass-by-pass consumers of MIR.

## Hands-on

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o pre-ra.mir
llc -run-pass=machine-cse -simplify-mir pre-ra.mir -o -   # may work depending on MIR completeness
```

## Pitfalls

- **Assuming all MIR round-trips:** early ISel state / incomplete MF properties can reject `-run-pass`.
- **Confusing GMIR G_* with post-select MIR:** both are MachineInstrs; opcodes differ.
- **Ignoring regmasks:** missing clobbers break RA.
- **SSA myths:** TwoAddress / PHIElimination break SSA deliberately (Day 70).

## Neighbors

Day 65/67 ISel producers · Days 70–79 machine passes · Day 80 MC · MachineVerifier.

## Check yourself

1. **Q:** Print MIR after ISel? **A:** `-stop-after=finalize-isel -simplify-mir`.
2. **Q:** What is `%stack.0`? **A:** Frame index operand.
3. **Q:** What is a regmask? **A:** Call clobber mask operand.
4. **Q:** Who checks MIR validity? **A:** MachineVerifier.
5. **Q:** Can `-run-pass` run machine passes on .mir? **A:** Yes, for many passes—not universally all stages.
6. **Q:** Vregs become physregs after? **A:** RA + VirtRegRewriter.


<!-- expanded -->

## Reading a textual MIR function end-to-end

A typical `-simplify-mir` dump contains:

1. **Function header** — name, alignment, exposed registers / frame info summaries.
2. **`registers:`** — vreg IDs with classes (`%0:gr32`).
3. **`body:`** — MBBs with predecessors/successors, liveins, instructions.
4. **Operands** — regs, imms, FI (`%stack.N`), globals, regmasks.

Practice: dump once, then annotate by hand which vregs are args, temps, and return.

## Opaque pointers vs MIR addresses

By the time you are in post-select MIR, IR pointer types are gone. Addresses are:

- Register holding a pointer.
- Frame index `%stack.0`.
- Global address operands with target flags (GOT, TLS, …).

There is no `ptr` keyword in MIR the way IR has it—do not search for opaque ptr syntax in `.mir` files.

## GMIR vs selected MIR (same container)

| | GMIR (GISel early) | Post-select MIR |
| --- | --- | --- |
| Opcodes | `G_ADD`, … | `ADD32rr`, `ADDWrr`, … |
| Regs | vregs (+ banks mid-GISel) | vregs with classes |
| Passes | Legalizer, RegBankSelect, … | TwoAddress, coalescer, RA, … |

Both use `MachineInstr`. Day 67–68 dumps and Day 69–73 dumps look related but mean different pipeline stages.

## Operand flags that matter for RA

| Flag | Meaning |
| --- | --- |
| def | Writes the reg |
| kill | Last use |
| dead | Def unused |
| implicit | Not explicit in asm syntax but required (e.g. EFLAGS) |
| early-clobber | Def begins early (SlotIndex EarlyClobber) |
| tied | Must match another operand’s reg |

Misreading `implicit-def $eflags` is a common x86 MIR confusion.

## Stop points cheat sheet

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o -
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=prologepilog -simplify-mir -o -
```

**Expected:** vregs → still vregs pre-RA → physregs post-RA/PEI. Exact pass names around these stops are **target-dependent** (TargetPassConfig).

## MachineVerifier in daily use

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -verify-machineinstrs -o /dev/null
```

Enable when editing MIR tests. Failures cite the MI—read the operand that violated MCInstrDesc constraints.

## Bundles (brief)

On most X86/AArch64 Linux code you will not see bundles. On VLIW targets, bundle boundaries affect schedulers and RA. Know the API exists (`isBundledWithPred`) so exotic dumps do not surprise you.

## Pseudos you will meet

| Pseudo | Later fate |
| --- | --- |
| `COPY` | Coalesce / RA |
| `ADJCALLSTACK*` | PEI / frame |
| Target pseudos | ExpandPseudos |
| `DBG_VALUE` | Asm / DWARF |

MIR “incomplete looking” before PEI is normal.

## Worked example: call clobbers

```llvm
declare void @g()
define void @f() {
  call void @g()
  ret void
}
```

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
```

**Expected:** Call MI with a **register mask** operand listing clobbered regs—essential for liveness across calls.

## Round-trip discipline

1. Dump MIR from a nearby `-stop-before=` / `-stop-after=`.
2. Trim with FileCheck-friendly `-simplify-mir`.
3. `llc -run-pass=...` for the pass under test.
4. If verifier explodes, restore required analyses / liveins from a fuller dump—hand-minimized MIR is an art.

## Extended pitfalls

- **Editing MIR without updating successors:** CFG mismatch → verifier / wrong liveness.
- **Dropping regmasks when reducing tests:** RA rethinks call boundaries wrongly.
- **Assuming TargetPassConfig order from a blog:** always check your target.
- **Confusing `$noreg` / `$eax` / `%0`:** phys vs virt vs none.

## Extended check yourself

7. **Q:** Where are classes printed? **A:** `%vreg:class` in MIR.
8. **Q:** What attaches call clobbers? **A:** Regmask operands.
9. **Q:** Who expands frame indexes? **A:** PEI (later day).
10. **Q:** GMIR and MIR share? **A:** MachineInstr infrastructure.
11. **Q:** Flag for tied two-address? **A:** Tied operands / TableGen constraints.
12. **Q:** Is machine pass order universal? **A:** No—target-dependent TargetPassConfig.
