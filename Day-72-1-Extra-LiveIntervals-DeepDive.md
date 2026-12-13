# Day 72 Extra: LiveIntervals deep dive

## Diagram

```text
   bb.0:
     16B  %0 = COPY $edi          %0 defined at 16
     32B  %1 = ADD32rr %0, %0     %0 used at 32
     48B  $eax = COPY %1

   live interval of %0:   [16, 32)
   live interval of %1:   [32, 48)

   a hole:

     16B  %0 = ...
     32B  store %0 to slot        %0 dead across the call
     48B  call @g                 if @g clobbers the reg
     64B  %0 = reload             a new segment [64, ...)
```

A live interval is the set of instruction indices where a virtual register holds a value that some later use reads. Slots are numbered so a def and a use at the same instruction can be ordered. A hole means the value is not live there, and the allocator may reuse the physical register in the hole. The interval is what "overlap" means in register allocation.

## 1. Why four slots

Consider an instruction that early-clobbers its destination while reading a source that might alias the same physreg unit after RA. The EarlyClobber slot makes the def start before the Register-slot uses, modeling that the old value in the dest register is gone before those uses—critical for tied early-clobber correctness.

Dead slot marks end-of-instruction deadness packing.

## 2. LiveRangeCalc algorithm sketch

Dominator-tree based propagation from defs through SSA uses, accounting for phis at MBB starts. Similar spirit to classic SSA liveness but indexed by SlotIndex.

## 3. Segments and queries

`find(SlotIndex)` locates a segment. Overlap tests drive interference. Coalescer asks “do A and B overlap?” before JoinCopy.

## 4. Subreg scenarios

Writing `AL` shouldn’t necessarily kill `AH` liveness of the same vreg’s high part—subranges track independently then compose for full-reg queries.

## 5. Updates after split

SplitEditor creates new intervals and surgically rewrites segments. Bugs here show up as MachineVerifier liveness failures or miscompiles after RA.

## 6. LiveVariables vs LiveIntervals

Older LiveVariables analysis exists; modern RA path is LiveIntervals-centric. Don’t mix APIs casually.

## 7. Printing

`LIS->dump()` / debug prints show:

```
%0 [16r,32r:0)  0@16r
```

Meaning: segment from index 16 Register to 32 Register, VNInfo 0 defined at 16r. Learn to read this notation from a real dump.

## 8. Undef

An undef use does not require a reaching def the same way; intervals may have gaps. Spiller/coalescer must not invent wrong values.

## 9. After RA

Assigned intervals can update to physreg units, but many post-RA passes switch to LivePhysRegs walking backwards through MBBs—simpler for physregs with fixed aliases.

## 10. Exercise

Dump intervals for a function with a phi of two adds; identify VNInfos for each predecessor value and the phi result.


<!-- expanded -->

## 11. Primary sources

| File | Role |
| --- | --- |
| [LiveIntervals.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/LiveIntervals.cpp) | Analysis API |
| [SlotIndexes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SlotIndexes.cpp) | Numbering |
| LiveRangeCalc | Construct segments |
| LiveInterval.h | Segment / VNInfo structs |

## 12. getInstructionIndex and queries

`LIS->getInstructionIndex(MI)` returns the base index; slot helpers pick EarlyClobber/Register/Dead. Interference tests ask whether two LiveRanges overlap in the SlotIndex order.

## 13. Dominator-tree flavor of LiveRangeCalc

Propagation follows SSA def dominance toward uses, inserting phi VNInfos at merges. Irreducible CFG and after-SSA forms need careful maintenance when passes update LIS incrementally.

## 14. Gaps and undefs

Live ranges need not be contiguous forever—undef uses and dead gaps appear. Spiller must not “reload” a value into a gap that never defined it. Undef-aware logic prevents fake dependencies.

## 15. Early-clobber example narrative

Instr reads `%a` and early-clobbers `%b` where `%a` and `%b` might later share a physreg unit. At EarlyClobber slot, `%b`’s new value starts before Register-slot uses finish in the old model—LIS encodes that so RA will not assign conflicting units.

## 16. Updating after COPY insertion

TwoAddress inserts COPY → LIS must reflect new def/use. Passes either invalidate/recompute or surgically update. Stale LIS after MIR edits → miscompiles. Verifier + `-verify-machineinstrs` catch many.

## 17. Physreg reserved intervals

Before/during RA, some physreg liveness (live-ins, call clobbers) exists as reserved ranges. Joining a vreg to `$rax` consults those. This bridges Day 73 physreg joins and Day 71 assignment.

## 18. Printing APIs

`LIS->dump()` / interval `print` methods produce the bracket notation. When writing tests, prefer FileCheck on MIR; when learning, dump intervals liberally.

## 19. LivePhysRegs algorithm (contrast)

Post-RA backwards walk: start from live-outs, step through instrs removing defs and adding uses. Simpler for physregs with fixed aliases via regunits. Different data structure, same “what’s live?” question.

## 20. Common bug classes

| Bug | Symptom |
| --- | --- |
| Missed segment update | Verifier / wrong join |
| Wrong slot for EC | Overlap allowed wrongly |
| Subrange ignore | Lane clobber |
| Using LIS post-RA | Nonsense queries |

## 21. Hands-on exercise

1. Dump intervals for `live` (above).
2. Identify the segment that covers the mul while `%x` is live.
3. Modify IR so `%x` is dead before mul; confirm segment shrinks.

## 22. Source reading checklist

1. SlotIndex slot enum.
2. LiveInterval::Segment.
3. LiveRangeCalc entry.
4. One coalescer overlap query.
5. One split update path.

## 23. Takeaway

LiveIntervals is the pre-RA truth for “where does this vreg’s value exist?” Slot-precise segments + VNInfos beat coarse bitvectors for modern LLVM RA/coalescing.


## 24. SlotIndexes renumbering

Inserting/deleting MIs forces SlotIndexes to renumber or patch indexes. Passes that edit MIR heavily must keep indexes consistent. Seeing nonsensical huge gaps or overlapping contradictions after a custom pass often means indexes were not updated.

## 25. Interference vs “same time in a BB”

Two vregs in one BB can still be non-interfering if one dies before the other is defined (SlotIndex order). Humans eyeballing “same block” over-approximate interference—LIS is precise.

## 26. Coalescer join precondition

JoinCopy asks: after merging, do we create overlapping conflicting segments for distinct values that must not share a reg? If yes, refuse. Reading JoinCopy without LIS overlap intuition is painful—study Day 72 before Day 73 deeply.

## 27. Greedy split and LIS

Splits cut segments and create new vregs whose intervals cover subsets of uses. Hot uses keep short privileged intervals; cold uses may spill. LIS updates are part of the split contract.

## 28. Exercise: early-clobber grep

```bash
llc t.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o - | rg -i 'early-clobber|earlyclobber' || true
```

When non-empty, reason about EarlyClobber slots for those MIs while reading interval dumps.

## 29. Takeaway (reinforced)

If RA/coalescer answers surprise you, dump SlotIndexes + LiveIntervals before guessing. The notation is the language those passes speak.


## 30. Neighbor days

| Day | Relationship |
| --- | --- |
| 70 | Insert after TwoAddress |
| 71 | Interference for assign/spill |
| 73 | Overlap tests in JoinCopy |

## 31. Minimal reading path

1. Four slots.
2. One real `LIS` dump line decoded by hand.
3. One interference yes/no prediction confirmed in debug.
4. Move to JoinCopy with that vocabulary.
