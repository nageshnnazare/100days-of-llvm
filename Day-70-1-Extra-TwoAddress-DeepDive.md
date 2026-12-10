# Day 70 Extra: TwoAddress deep dive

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

## 1. Commutativity

If ADD is commutable and `%1` already equals the desired dest identity, the pass swaps operands to avoid a COPY. MCInstrDesc commutativity bits drive this.

## 2. Interaction with PHIElimination

Phis become copies in predecessor blocks. TwoAddress and PHIElimination together create many COPYs that look redundant but encode dataflow; coalescing is the cleanup phase.

## 3. Undef / early-clobber ties

Some instructions early-clobber the dest (tied, but dest dies before uses of other operands are read in the old value sense)—SlotIndex EarlyClobber (Day 72) matters. TwoAddress must respect early-clobber constraints when rewriting.

## 4. Register class mismatches

COPY may need a subclass conversion. If classes conflict, the pass may insert more elaborate sequences or leave work for RA.

## 5. Soften impact on quality

Every failed coalesce of a TwoAddress COPY is a real `mov` in the final program. This is a major reason x86 asm has more register moves than AArch64 for similar IR.

## 6. Debug

```bash
llc t.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=twoaddressinstruction -o /dev/null
```

Logs which instrs were rewritten and whether commutativity applied.

## 7. Verification

After the pass, tied uses and defs must share the vreg; MachineVerifier checks this once SSA rules are adjusted for the new form.

## 8. Targets without the pass effect

If all selected instrs are three-address, the pass is cheap. Don’t delete it from mental models—x86 still needs it.

## 9. Related: convert-to-three-address

Some x86 LEAs / special forms convert two-address ops back to three-address when profitable (`convertToThreeAddress` style hooks in InstrInfo). That fights TwoAddress’s destructive form for specific cases.

## 10. Next

LiveIntervals + coalescer make sense of the COPY forest (Days 72–73).


<!-- expanded -->

## 11. Code entry points

File: [TwoAddressInstructionPass.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TwoAddressInstructionPass.cpp). Search for the main rewrite loop and commutativity helpers. `DEBUG_TYPE` is `twoaddressinstruction`.

## 12. Detecting ties on an MI

Pseudo-logic:

```text
for each tied use/def pair in MCInstrDesc:
  if useReg != defReg:
    need COPY or commute
```

After rewrite, useReg == defReg for that pair.

## 13. Dist vs kill of the source

If the tied source has other uses later, joining later will fail—TwoAddress still inserts COPY so the ADD can destroy `%dst` while `%src`’s value lives in the original vreg. That COPY is load-bearing, not optional.

## 14. Interaction with register classes

COPY must land in a class compatible with the ADD’s tied operand. If `%src` is a subclass / superclass mismatch, expect extra COPYs or constrained classes—MRI `constrainRegClass` style fallout.

## 15. SSA and LiveIntervals after the pass

Leaving pristine SSA means multiple defs / tied redefs appear. LiveIntervals uses VNInfos and SlotIndexes to keep interference correct (Day 72). When verifier complains post-TwoAddress, check ties and liveness updates—not only “SSA one def.”

## 16. PHIElimination COPY forest

Phis become edge copies. TwoAddress adds more. The coalescer’s job is erasure. Studying MIR at `-stop-before=regalloc` without knowing these producers makes COPY spam look like ISel bugs.

## 17. Early-clobber specials

Some instrs early-clobber dest: the dest reg is unavailable for overlapping uses at EarlyClobber slot. TwoAddress + LIS must honor this so RA does not assign the same physreg unsafely. Rare in simple ADD demos; critical in some expansions.

## 18. TargetInstrInfo hooks

Targets provide:

- Commutativity queries.
- `convertToThreeAddress`.
- Possibly special rewrite preferences.

Read X86InstrInfo for concrete hooks when studying why one ADD became LEA.

## 19. GISel selected tied ops

After GlobalISel InstructionSelect, you still get target MIR. If the selected opcode is tied, TwoAddress (if in the pipeline for that target/opt) rewrites just like SDISel output. GISel does not magically eliminate two-address ISA constraints.

## 20. Debugging failed coalesces of TwoAddress COPYs

1. Dump intervals for src and dst (Day 72).
2. Check for overlapping live ranges.
3. Check store/later uses of the original source.
4. Check class inflation failures (Day 73).

## 21. Opt-level note

-O0 may keep more COPYs (RegAllocFast, fewer coalesces). Compare -O0 vs -O2 asm mov counts carefully—different allocators, not only TwoAddress.

## 22. Source reading checklist

1. TableGen Constraints on `ADD32rr`.
2. TwoAddress rewrite for non-matching tied regs.
3. Commute path.
4. One `convertToThreeAddress` success case.
5. RegisterCoalescer JoinCopy on the inserted COPY.

## 23. Takeaway

TwoAddress is the bridge between SSA-friendly MIR and destructive ISA forms. Quality depends on later coalescing; pass placement remains target-dependent in TargetPassConfig.


## 24. Kill flags after rewrite

After inserting `%dst = COPY %src`, the COPY’s use of `%src` may be a kill if that was the last use—or not, if later uses remain. Incorrect kill maintenance confuses humans reading MIR; LIS remains authoritative for coalescer/RA.

## 25. Multiple tied pairs

Some instructions have more than one tied constraint (rare in simple ALU, more in complex pseudos). The pass walks all pairs. When reading exotic MIs, do not stop after the first tied operand.

## 26. Soft vs hard two-address

Hardware two-address (x86 ADD) is mandatory. Soft preferences (folding to reload into dest) are quality heuristics elsewhere. TwoAddressInstructionPass is about **matching described ties**, not inventing ties.

## 27. Test patterns in-tree

Search `llvm/test/CodeGen` for `twoaddress` / `TwoAddress` RUN lines and MIR tests that CHECK for COPY insertion. Those tests document intended edge cases better than random blogs.

## 28. Relation to MachineCSE

MachineCSE might delete identical COPYs or redundant defs **before/after** depending on PassConfig. Do not attribute every missing COPY to TwoAddress skipping work—another pass may have cleaned the board.

## 29. AArch64 with GISel still instructive

```bash
llc add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=instruction-select -simplify-mir -o - | rg 'ADD|COPY'
```

**Expected:** Three-address ADD forms dominate; COPY presence is ABI/return shaped, not tie-shaped. Contrasts x86 TwoAddress motivation.

## 30. Takeaway (reinforced)

Every destructive ISA op that TableGen marks tied creates pressure on the COPY → coalesce pipeline. TwoAddress is where that pressure becomes explicit MIR.


## 31. Checklist before blaming RA for a mov

1. Did TwoAddress insert a COPY?
2. Did coalescer refuse JoinCopy (interference)?
3. Did FastRA run instead of greedy?
4. Did a call clobber force reshuffles?

Only after these, dig into AllocationOrder.
