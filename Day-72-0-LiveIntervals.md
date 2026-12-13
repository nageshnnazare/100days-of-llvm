# Day 72: Live intervals

[LiveIntervals.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/LiveIntervals.cpp) builds SSA-based liveness for virtual registers on machine code: each `LiveInterval` is a set of segments `[start, end)` plus `VNInfo` value numbers. `SlotIndex` places four slots per instruction. Extras: [Day-72-1-Extra-LiveIntervals-DeepDive.md](Day-72-1-Extra-LiveIntervals-DeepDive.md), [Day-72-2-Extra-LiveIntervals-Examples.md](Day-72-2-Extra-LiveIntervals-Examples.md).

## Why this exists

RA, coalescing, and splitting need precise “where is this vreg live?” queries faster and more precise than classic iterative dataflow over MBBs. SlotIndex + segments give a total order for interference tests.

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

## The idea

```
  SlotIndex per MI: Block | EarlyClobber | Register | Dead
  LiveRange = segments + VNInfos
  LiveInterval = LiveRange for a vreg (+ subranges for subregs)
```

`LIS->getInstructionIndex(MI)` returns the index used in segments.

## Where in the codegen pipeline

Analysis used pre-RA (coalescer, scheduler variants, greedy RA). After RA, physical liveness uses `LiveRegUnits` / `LivePhysRegs` instead—don’t expect LiveIntervals as the post-RA workhorse.

Machine code starts in SSA form after ISel; PHIElimination / TwoAddress alter form, but LiveIntervals is designed around machine SSA with VNInfos. Exact pass ordering is TargetPassConfig-dependent.

| Item | Value |
|------|--------|
| File | LiveIntervals.cpp |
| Calc | LiveRangeCalc |
| Debug | often via `-debug-only=regalloc` dumps |

## Core concepts

### Slot_ enum

Typically: `Slot_Block`, `Slot_EarlyClobber`, `Slot_Register`, `Slot_Dead`—four positions around each instruction so early-clobbers and dead defs are distinguishable.

### Segments

Half-open intervals between SlotIndexes. A use at Register slot keeps the value live through that point per rules in LiveRangeCalc.

### VNInfo

SSA value numbers inside an interval: different defs produce different VNInfos; phis get VNInfos too. Coalescing joins intervals carefully w.r.t. VNInfos.

### Subranges

Subregister defs/uses get separate live subranges (x86 8-bit pieces, ARM lanes).

### Undef uses / dead defs

Undefs don’t extend liveness the same way; dead defs create tiny segments—important for correctness of tied early-clobbers.

## Algorithm

1. Number instructions with SlotIndexes.
2. LiveRangeCalc computes segments from SSA defs/uses / phis.
3. Queries: overlap, peek at segment containing index, etc.
4. Mutations from split/spill update LIS incrementally when possible.

## Code map

1. LiveIntervals.cpp / LiveInterval.h
2. SlotIndexes.cpp
3. LiveRangeCalc.cpp
4. Consumers: RegisterCoalescer, RegAllocGreedy

## Worked example

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o -
llc add.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null
```

**Expected:** Debug prints intervals with segment ranges and VNInfos for each vreg around allocation time.

## Reading order

1. SlotIndex four slots.
2. LiveInterval::Segment structure.
3. Day 71 RA interference using overlaps.
4. Day 73 JoinCopy needing non-interference.

## Hands-on

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -verify-machineinstrs \
  -debug-only=regalloc -o /dev/null
```

## Pitfalls

- **Using LIS post-RA for physregs:** use LivePhysRegs/LiveRegUnits.
- **Ignoring early-clobber slots:** leads to wrong interference.
- **Thinking segments are basic-block bitvectors:** they’re slot-precise.
- **SSA until forever:** phis/two-address change the MI shape; VNInfos still track values.

## Neighbors

Day 71 RA · Day 73 coalescer · SlotIndexes · LiveVariables (older/related).

## Check yourself

1. **Q:** Four slot kinds? **A:** Block, EarlyClobber, Register, Dead.
2. **Q:** What is VNInfo? **A:** Value number within a LiveRange.
3. **Q:** Subranges for? **A:** Subregisters.
4. **Q:** API to get MI index? **A:** `LIS->getInstructionIndex`.
5. **Q:** Post-RA phys liveness? **A:** LiveRegUnits / LivePhysRegs.
6. **Q:** Who computes ranges? **A:** LiveRangeCalc / LiveIntervals analysis.


<!-- expanded -->

## SlotIndex four slots (teaching picture)

For one MachineInstr, imagine:

```text
   [Block)[EarlyClobber)[Register)[Dead)
```

- **Block:** boundary-related indexing.
- **EarlyClobber:** defs that kill the dest early.
- **Register:** normal def/use point.
- **Dead:** end-of-instr dead packaging.

Queries like “is this vreg live at this MI?” pin to a slot, not just “the instruction.”

## Reading dump notation

Typical debug print:

```text
%3 [32r,80r:0)[80r,128r:1)  0@32r 1@80r
```

Meaning sketch: segments covering `[32r,80r)` with VNInfo 0 defined at `32r`, then another value number after a redef. Learn by dumping a real function—notation is denser than prose.

## VNInfo and machine SSA

Each def (including phi-like points) gets a VNInfo. Coalescing joins intervals carefully so value numbers stay consistent. Splitting creates new VNInfos. When JoinCopy fails “mysteriously,” overlapping segments for conflicting values are the usual reason.

## Subranges

```text
Full vreg live range
  sub_8bit lane live range
  high-byte lane live range
```

x86 partial updates need this. Ignoring subranges causes incorrect clobber conclusions when only `al` is written.

## Consumers

| Pass | LIS use |
| --- | --- |
| RegisterCoalescer | Interference before join |
| RegAllocGreedy | Assign / split / spill |
| SplitEditor | Update segments |
| Some schedulers | Pressure / liveness queries |

Post-RA: prefer LivePhysRegs / LiveRegUnits.

## Building LIS

Analysis depends on SlotIndexes numbering. If you `-run-pass` without indexes/LIS, passes complain. Full `llc` from IR computes them in the normal TargetPassConfig sequence (**target-dependent** exact placement).

## Opaque pointers

LIS tracks register liveness, not IR pointer types. A pointer-class vreg has segments like any other—load/store addresses do not get special “opaque” intervals.

## Worked: predict then confirm

```llvm
define i32 @live(i32 %a, i32 %b, i32 %c) {
  %x = add i32 %a, %b
  %y = mul i32 %c, 7
  %z = xor i32 %x, %y
  ret i32 %z
}
```

Predict: `%x` live across `%y`’s mul. Confirm:

```bash
llc live.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null
```

## PHI case

```llvm
define i32 @diamond(i1 %c, i32 %a, i32 %b) {
  br i1 %c, label %t, label %f
t:
  %x = add i32 %a, 1
  br label %e
f:
  %y = add i32 %b, 2
  br label %e
e:
  %r = phi i32 [ %x, %t ], [ %y, %f ]
  ret i32 %r
}
```

```bash
llc diamond.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o -
llc diamond.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null
```

**Expected:** Multiple VNInfos feeding a joined result interval around the phi/copy region (shape depends on PHIElimination timing).

## Pitfalls expanded

- **Equating IR liveness with LIS:** machine COPYs change everything.
- **Using LIS after VirtRegRewriter casually:** wrong tool.
- **Ignoring EarlyClobber:** false interference freedom.
- **Assuming bitvector MBB liveness:** too coarse for RA.

## Extended check yourself

7. **Q:** Half-open segments? **A:** Yes, `[start, end)` style.
8. **Q:** Who updates after split? **A:** Split/LIS update paths.
9. **Q:** Subranges why? **A:** Subregister lanes.
10. **Q:** Debug often via? **A:** `regalloc` dumps / LIS dump.
11. **Q:** Older cousin analysis? **A:** LiveVariables.
12. **Q:** Pass order fixed? **A:** No—TargetPassConfig-dependent.
