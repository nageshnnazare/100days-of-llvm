# Day 73 Extra: Coalescer deep dive

## Diagram

```text
   before coalesce                 after

     %1 = COPY %0                    %0 and %1 are the
     %2 = ADD32rr %1, %3             same virtual register
     ; %1 and %0 do not both         %2 = ADD32rr %0, %3
     ; need to be live at once

   if the copy joins two ranges
   that overlap, coalescing is
   illegal and the copy stays
   for the allocator to spill
   or to color differently
```

The coalescer removes copies between two virtual registers by merging their live ranges, when the merged range does not interfere with itself. The copies that two-address conversion inserted are the common case. A successful coalesce is one fewer instruction and one fewer register. A failed coalesce leaves the copy in place.

## 1. Join policies

Not every legal join is profitable. The coalescer estimates cost (larger intervals may increase pressure) vs benefit (delete COPY). Large joins that hurt RA can be refused.

## 2. Partial joins / subranges

Subregister copies may join only a subrange. Sibling lanes stay separate. Bugs cause partial-overwrite miscompiles—handled carefully in JoinCopy.

## 3. Cross-class copies

Copy between related classes may inflate to a common class. If no common class exists, join fails and RA must insert a real cross-class move (or the COPY stays).

## 4. Physreg intervals

Physical registers have reserved intervals for ABI live-ins/live-outs and call clobbers at call sites. Joining a vreg into `$rax` must not overlap other `$rax` users.

## 5. Dead copies and identity

After join, COPY destination equals source—MI deleted. Identity moves that remain are RA’s problem.

## 6. Interaction with scheduling

Coalescing before MachineScheduler means the scheduler sees fewer COPYs and different pressure. Pass order matters (TargetPassConfig).

## 7. Debugging failed joins

When a mov survives into asm:

1. Was there interference? (dump intervals)
2. Was class inflation illegal?
3. Did TwoAddress choose the wrong tied source so both inputs stay live?

## 8. Remat clarification

During spilled range editing, rematerializing a def can eliminate a reload—that’s LiveRangeEdit/spiller, not JoinCopy. Mentally separate “delete COPY by joining” from “delete reload by remat.”

## 9. Terminal copies

Copies into return registers (`$eax`) are high-value joins—successful coalescing makes the defining ADD write `$eax` directly.

## 10. Reading tip

Step through one successful JoinCopy with a debugger once; the interval merge code is dense but enlightening.


<!-- expanded -->

## 11. Source map

| Piece | Link |
| --- | --- |
| Coalescer | [RegisterCoalescer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/RegisterCoalescer.cpp) |
| LIS | [LiveIntervals.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/LiveIntervals.cpp) |
| TwoAddress | [TwoAddressInstructionPass.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TwoAddressInstructionPass.cpp) |

Search for `JoinCopy` and related join helpers.

## 12. Worklist / iteration

Coalescer collects COPYs and attempts joins, updating LIS, possibly exposing new opportunities (identity chains). Iterate until quiescence. Order of attempting COPYs can matter at the margins.

## 13. Large interval caution

Joining two huge intervals may increase pressure and cause more spills later—heuristics can refuse. A deleted COPY that causes two spills is a bad trade; profitability logic exists for that reason.

## 14. Subregister joins

`%dst = COPY %src.sub_xxx` style joins merge lanes carefully. Sibling lanes must not be implicitly clobbered. Mis-joins here are classic miscompile magnets—read subrange updates slowly.

## 15. Cross-bank / cross-class

If classes are incompatible (no common superclass), join fails. RA emits a real move / cross-class COPY remains. On targets with many classes, this shows up often around address vs data regs (depending on ISA).

## 16. Physreg reserved ranges

Joining into `$rax` requires the vreg’s segments fit around reserved `$rax` uses (live-ins, call defs, etc.). Call sites punch holes via clobbers—joining across a call into a clobbered physreg is impossible for values that must survive.

## 17. Debug recipe

```bash
llc t.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null 2>&1 | rg -i 'join|with|copy' | head -n 50
llc t.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o -
```

Compare remaining COPYs in MIR with join log lines.

## 18. Interaction with MachineScheduler

If coalescing runs before pre-RA scheduling, the scheduler sees fewer COPYs and different pressure. If order flips on some target/config, outcomes change—another TargetPassConfig lesson.

## 19. Identity COPY cleanup vs rewriter

Some identity moves disappear in coalescer; others die in VirtRegRewriter after assignment makes them trivial. Don’t require coalescer to delete every COPY you hate—RA may finish the job when colors align.

## 20. Failure taxonomy

| Refuse reason | What to inspect |
| --- | --- |
| Interference | LIS overlap |
| Class | MRI classes / inflate |
| Subreg | Lane subranges |
| Policy | Size/pressure heuristics |
| Physreg conflict | Reserved intervals / calls |

## 21. Source reading checklist

1. JoinCopy high-level control flow.
2. Interference query on LIS.
3. Class inflation helper.
4. Physreg join path.
5. One refused join with a live source after TwoAddress ADD.

## 22. GISel note

After GISel select, COPYs still exist (ABI, legalize leftovers). Coalescer is shared machine IR technology—not SDISel-only.

## 23. Takeaway

RegisterCoalescer turns SSA/ABI/two-address COPY noise into joined intervals when LIS says it is safe—and leaves breadcrumbs (failed COPYs) as RA hints when not.


## 24. COPY kinds worth classifying

| COPY kind | Join hope |
| --- | --- |
| TwoAddress dest←src0 | High if src0 dies |
| Phi edge copy | Medium—depends on interference |
| Arg physreg→vreg | High value ABI join |
| Vreg→return physreg | High value ABI join |
| Cross-class obligatory | Often fails |

## 25. Inflate example narrative

Vreg A used only in `gr32` ops joins with vreg B needing a superclass. MRI moves both to the superclass. If an instruction cannot accept the superclass, join aborts—better a COPY than an illegal MI.

## 26. Verifying after coalescer

```bash
llc t.ll -mtriple=x86_64-unknown-linux-gnu -verify-machineinstrs -o /dev/null
```

Broken joins fail verifier (SSA-ish rules / operand constraints) or miscompile. Always verify when hacking JoinCopy.

## 27. Opt levels

-O0 may run fewer coalescing efforts and FastRA—more movs. Compare -O2 when studying JoinCopy success rates.

## 28. Relation to copy propagation naming

Older literature says “copy propagation.” LLVM’s RegisterCoalescer is interval-joining with LIS, not a simple syntactic copyprop walk. Machine copyprop-like passes may also exist nearby—check PassConfig for your target.

## 29. Subreg partial join sketch

Joining only the low 8-bit lane leaves high-lane intervals alone. Full-reg queries compose subranges. When debugging partial overwrite bugs, dump subranges explicitly.

## 30. Call clobber vs join

A value live across `call` cannot join into a caller-saved physreg for the whole range—the reserved/clobber ranges conflict. Spills or CSR choices handle survival instead.

## 31. Reading JoinCopy with a debugger once

Set a breakpoint on JoinCopy, run `llc` on `add.ll`, step through interference check and LIS merge. One session beats three lectures.

## 32. Takeaway (reinforced)

Coalescer deletes COPYs only when LiveIntervals and class/subreg rules allow a single interval to carry both names—profitably. Everything else is RA’s problem (with hints).
