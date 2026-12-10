# Day 70: Two-address instruction pass

x86-style `ADD32rr` is two-address: destination must be one source. [TwoAddressInstructionPass.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TwoAddressInstructionPass.cpp) rewrites SSA-looking

`%2 = ADD32rr %0, %1`

into a tied form with a COPY:

`%2 = COPY %0` then `%2 = ADD32rr %2, %1` (tied).

The coalescer later tries to delete the COPY. Extras: [Day-70-1-Extra-TwoAddress-DeepDive.md](Day-70-1-Extra-TwoAddress-DeepDive.md), [Day-70-2-Extra-TwoAddress-Examples.md](Day-70-2-Extra-TwoAddress-Examples.md).

## Why this exists

TableGen instruction defs encode tied operands (`Constraints = "$src = $dst"`). Machine SSA wants a new vreg for each def. TwoAddress inserts copies so tying is true while leaving something the coalescer/RA can clean up. AArch64 three-address `ADD` often needs no such rewrite for ordinary ALU.

## Diagram

```text
   before two-address conversion

     %2 = ADD32rr %0, %1
     ; three registers: the add reads %0
     ; and %1 and writes a new %2

   x86 ADD32rr is two-address:
     the destination is also a source

   after:

     %2 = COPY %0
     %2 = ADD32rr %2, %1
     ; %0 is not clobbered
     ; tied operand: dest %2 is tied to src %2
```

Many x86 instructions write one of their inputs. SSA MIR uses three registers. Two-address instruction conversion inserts a copy so the tied operand is the same virtual register as the destination. The register coalescer later tries to delete that copy by giving both virtual registers the same physical register.

## The idea

```
  SSA:   %dst = ADD %a, %b     ; illegal for tied ADD32rr
  after: %dst = COPY %a
         %dst = ADD %dst, %b   ; tied src0 == dst
```

## Where in the codegen pipeline

After ISel, while still in (or leaving) machine SSA-ish form; before/near PHI elimination and coalescing—exact order is target-dependent via TargetPassConfig. RegisterCoalescer removes many inserted copies. Debug: `-debug-only=twoaddressinstruction`.

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=twoaddressinstruction \
  -simplify-mir -o -
```

(If the stop name differs slightly in your version, use `-print-after-all` / `-stop-after` help to find the TwoAddress pass.)

## Core concepts

### Tied operands

MCInstrDesc marks which use is tied to which def. Verifier enforces same register after RA.

### COPY insertion

The pass chooses which source to copy from (commutable ops may swap to reduce copies).

### SSA breakage

Inserting a def that reuses a vreg name in tied form / multiple defs through copies is part of leaving pristine SSA. PHIElimination also rewrites phis into copies. LiveIntervals still understands the resulting code (Day 72).

### Three-address targets

AArch64 `ADDXrr` with distinct dest can remain single MI without destructive tying—TwoAddress may largely no-op for those opcodes.

## Algorithm

1. Scan MIs with tied constraints.
2. If dest vreg ≠ tied src, insert COPY and rewrite operands to satisfy tie.
3. Handle commutativity to prefer already-matching regs.
4. Leave cleanup to coalescer.

## Code map

1. TwoAddressInstructionPass.cpp
2. TableGen Constraints on X86 ADD/SUB/…
3. RegisterCoalescer.cpp — copy removal (Day 73)

## Worked example

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
llc add.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=twoaddressinstruction -o /dev/null
```

**Expected:** After two-address processing, a COPY into the ADD’s destination vreg is visible unless early coalescing already ran in your stop point. Final asm often has no extra mov if coalescing joined `%a` with the ADD dest (especially when `%a` dies).

## Reading order

1. One tied ADD in X86 .td.
2. TwoAddressInstructionPass transform loop.
3. Day 73 coalescer.
4. Compare AArch64 MIR for the same IR.

## Hands-on

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -print-after=twoaddressinstruction -o /dev/null
llc add.ll -mtriple=aarch64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
```

## Pitfalls

- **Thinking x86 ADD is three-address in MIR forever:** ties appear early.
- **Blaming RA for extra movs:** often failed coalescing of TwoAddress copies.
- **Assuming SSA until RA:** SSA is intentionally weakened earlier.
- **Missing commutativity wins:** wrong source copied ⇒ extra pressure.

## Neighbors

Day 65 ISel · Day 69 MIR · Day 73 coalescer · PHIElimination · AArch64 three-address ops.

## Check yourself

1. **Q:** Pass file? **A:** TwoAddressInstructionPass.cpp.
2. **Q:** Typical rewrite? **A:** COPY then tied ADD.
3. **Q:** Who deletes many COPYs? **A:** RegisterCoalescer.
4. **Q:** Debug type? **A:** `twoaddressinstruction`.
5. **Q:** Why AArch64 cares less? **A:** True three-address ALU forms.
6. **Q:** Where do ties come from? **A:** TableGen Constraints / isTied.


<!-- expanded -->

## Tied operands from TableGen to verifier

X86 `.td` patterns mark constraints like `$src = $dst`. That becomes `isTied` in `MCInstrDesc`. After TwoAddress rewrites:

- The def and tied use **share a vreg**.
- MachineVerifier enforces the tie.
- After RA, they share a physreg—hardware destructive form.

AArch64 ordinary `ADDXrr` often has **distinct** dest—no tie—so the pass has little to do.

## Why COPY lands before the ADD

SSA forbids “op destroys %a while defining %a” as a single new value number without careful modeling. The practical encoding is:

```text
%dst = COPY %src0
%dst = ADD %dst, %src1   ; tied
```

Coalescing JoinCopy (Day 73) tries to merge `%dst` with `%src0` when `%src0` is dead afterward—recovering a single destructive instr in asm.

## Commutation as first optimization

If the ADD is commutable and `%src1` is a better tied candidate (already the same vreg identity you need, or cheaper), TwoAddress swaps operands **instead of** inserting a COPY. Debug with `-debug-only=twoaddressinstruction` to see swaps.

## Interaction diagram

```text
ISel (tied-capable opcodes, still SSA-looking)
   → TwoAddress (insert COPY / rewrite ties)
   → PHIElimination (more COPYs)   # order target-dependent
   → RegisterCoalescer (delete COPYs)
   → RegAllocGreedy
```

Exact order is **TargetPassConfig-dependent**. Do not hard-code one global sequence.

## Opaque pointers? Still irrelevant for ALU ties

TwoAddress cares about register operands, not IR pointer types. Memory addressing modes on x86 can still be two-address in the ALU sense when the op updates a reg while also using a memop—read the specific MI.

## Worked contrast: keep-live vs dead

**Dead source (coalesce-friendly):**

```llvm
define i32 @dead_src(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

**Live source (coalesce-hostile):**

```llvm
define i32 @live_src(i32 %a, i32 %b, ptr %p) {
  %r = add i32 %a, %b
  store i32 %a, ptr %p, align 4
  ret i32 %r
}
```

```bash
llc dead_src.ll -mtriple=x86_64-unknown-linux-gnu -o -
llc live_src.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Second more often keeps an extra `mov` because `%a` must survive.

## convertToThreeAddress escape hatch

X86 can sometimes replace a destructive op with LEA or another three-address form when profitable (`convertToThreeAddress` hooks in InstrInfo). That is a **quality** play against two-address pressure—not a denial that TwoAddress exists.

## Debugging recipe

```bash
llc t.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=twoaddressinstruction -o /dev/null
llc t.ll -mtriple=x86_64-unknown-linux-gnu -print-after=twoaddressinstruction -o /dev/null
llc t.ll -mtriple=aarch64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o - | rg ADD
```

**Expected:** x86 logs rewrites; AArch64 shows non-tied ADDs.

## More pitfalls

- **Counting COPYs in final asm:** too late—look mid-pipeline.
- **Ignoring commutativity:** wrong blame on RA.
- **Assuming GISel avoids TwoAddress always:** after InstructionSelect, target opcodes still may be tied; machine passes still run (target-dependent).
- **Early-clobber ties:** harder cases—Day 72 slots matter.

## Extended check yourself

7. **Q:** What deletes many TwoAddress COPYs? **A:** RegisterCoalescer.
8. **Q:** Why live `%a` after ADD hurts? **A:** Cannot join tied dest with `%a`.
9. **Q:** Debug type? **A:** `twoaddressinstruction`.
10. **Q:** TableGen source of ties? **A:** Constraints / tied operands.
11. **Q:** Is pass order fixed worldwide? **A:** No—TargetPassConfig-dependent.
12. **Q:** LEA role? **A:** Sometimes three-address alternative to destructive ops.


## Neighbor table

| Day | Role relative to TwoAddress |
| --- | --- |
| 65/67 | Produce tied-capable opcodes |
| 69 | MIR operand ties / verifier |
| 72 | LIS understands post-SSA ties |
| 73 | Deletes COPYs TwoAddress inserted |
| 71 | Allocates whatever COPYs remain |
