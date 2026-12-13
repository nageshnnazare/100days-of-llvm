# Day 71: Greedy register allocation (`RegAllocGreedy`)

Default optimizing allocator: [RegAllocGreedy.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/RegAllocGreedy.cpp), class `RAGreedy`. Works on LiveIntervals with a priority queue by spill weight; assigns physregs, splits live ranges (`SplitEditor`), spills via [InlineSpiller.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/InlineSpiller.cpp), or evicts cheaper intervals. Extras: [Day-71-1-Extra-RegAlloc-DeepDive.md](Day-71-1-Extra-RegAlloc-DeepDive.md), [Day-71-2-Extra-RegAlloc-Examples.md](Day-71-2-Extra-RegAlloc-Examples.md).

## Why this exists

Infinite vregs must map onto finite physregs. Graph coloring alone is too blunt for SSA machine code with hints, hints from copies, and hot/cold frequencies. Greedy allocation with live-range splitting is LLVM’s production approach (`-regalloc=greedy`).

## Diagram

```text
   live ranges                allocation

   %a  |####|                 %a -> $eax
   %b      |####|             %b -> $eax   (reuse, no overlap)
   %c  |##########|           %c -> $ecx   (overlaps both)

   a spill, if nothing is free:

   %c  |####|    |####|
            STORE   RELOAD
            to a stack slot between the two live segments
```

Greedy register allocation assigns physical registers to virtual ones by splitting and spilling live ranges. Two ranges that overlap cannot share a register. A range that does not overlap can reuse one, which is why shortening a live range in the IR often saves a register. A spill is a store to a stack slot and a reload later; it is correct, and it is what the allocator does when the register file runs out.

## The idea

```
  while intervals remain:
    pick highest priority interval
    try assign physreg without interference
    else try split
    else try evict
    else spill (reload around uses)
```

Spill weight uses block frequency—hot spills hurt more.

## Where in the codegen pipeline

After coalescing / pre-RA scheduling (typical), before VirtRegRewriter and PEI. Order is target-dependent (TargetPassConfig). At -O0, `RegAllocFast` is common instead.

| Item | Value |
|------|--------|
| Default | `-regalloc=greedy` |
| Fast -O0 | [RegAllocFast.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/RegAllocFast.cpp) |
| Also | `RegAllocBasic` |
| Debug | `-debug-only=regalloc` |

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=regalloc -o /dev/null
llc f.ll -stop-before=regalloc -simplify-mir -o pre.mir
```

## Core concepts

### LiveIntervals

Prerequisite analysis (Day 72). Interference = overlapping segments needing the same/overlapping physreg unit.

### Splitting

`SplitEditor` cuts a range so hot parts keep regs and cold parts spill—or so interference is avoided.

### Spilling

InlineSpiller inserts stores after defs and loads before uses through a stack slot.

### Eviction

Kick out a lower-weight interval already assigned to free a physreg (“last chance” style decisions inside the greedy stages).

### Fast RA

Not graph coloring: linear scan-ish / local assignment for compile time. Quality is worse.

## Algorithm

Stages inside RAGreedy (names vary by revision): try assign → try region/local split → try spill → retry. Uses AllocationOrder for preferred physregs (hints from copies to args/returns).

## Code map

1. RegAllocGreedy.cpp — RAGreedy
2. InlineSpiller.cpp
3. LiveIntervals.cpp / SplitKit
4. RegAllocFast.cpp

## Worked example: force spills

```llvm
define i32 @many(i32 %a0, i32 %a1, i32 %a2, i32 %a3,
                 i32 %a4, i32 %a5, i32 %a6, i32 %a7,
                 i32 %a8, i32 %a9, i32 %a10, i32 %a11) {
  %t0 = add i32 %a0, %a1
  %t1 = add i32 %a2, %a3
  %t2 = add i32 %a4, %a5
  %t3 = add i32 %a6, %a7
  %t4 = add i32 %a8, %a9
  %t5 = add i32 %a10, %a11
  %u0 = mul i32 %t0, %t1
  %u1 = mul i32 %t2, %t3
  %u2 = mul i32 %t4, %t5
  %v0 = add i32 %u0, %u1
  %v1 = add i32 %v0, %u2
  ; keep many values "live" by feeding a opaque sink
  call void @sink(i32 %t0, i32 %t1, i32 %t2, i32 %t3, i32 %t4, i32 %t5, i32 %v1)
  ret i32 %v1
}
declare void @sink(i32, i32, i32, i32, i32, i32, i32)
```

```bash
llc many.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o - | rg -n 'rsp|spill|mov.*\[|addl|imull' | head
```

**Expected:** Stack accesses (spills/reloads) once live values exceed comfortable GPRs—exact count varies.

## Reading order

1. High-level loop in RAGreedy.
2. Day 72 LiveIntervals.
3. Day 73 coalescer (feeds better intervals).
4. InlineSpiller insert points.

## Hands-on

```bash
llc many.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null 2>&1 | rg -i 'spill|assign' | head -n 40
```

## Pitfalls

- **Reading -O0 asm for greedy behavior:** uses FastRA.
- **Ignoring frequency:** spill weights aren’t static instruction counts alone.
- **Blaming RA for TwoAddress movs:** coalescer should have deleted them first.
- **Assuming coloring textbook:** splitting dominates LLVM’s approach.

## Neighbors

Day 70 TwoAddress · Day 72 LIS · Day 73 coalescer · Day 74 scheduler pressure · VirtRegRewriter.

## Check yourself

1. **Q:** Default allocator flag? **A:** `-regalloc=greedy`.
2. **Q:** Spill implementation file? **A:** InlineSpiller.cpp.
3. **Q:** -O0 allocator? **A:** Often RegAllocFast.
4. **Q:** What analysis? **A:** LiveIntervals.
5. **Q:** Debug? **A:** `regalloc`.
6. **Q:** What is eviction? **A:** Un-assign a cheaper interval to free a physreg.


<!-- expanded -->

## Stages inside the greedy cascade

Mentally stage RAGreedy as:

1. **Try assign** — AllocationOrder picks candidate physregs (hints first).
2. **Try split** — SplitEditor / region splits to dodge interference on hot paths.
3. **Try evict** — Un-assign a cheaper interval occupying a needed physreg.
4. **Spill** — InlineSpiller writes stack traffic; new tiny intervals for reloads.

Exact stage names evolve; the cascade idea is stable. Read [RegAllocGreedy.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/RegAllocGreedy.cpp) for the current enqueue/select loop.

## Hints from COPYs (ABI and TwoAddress leftovers)

A leftover `COPY %v, $edi` after coalescing failure still **hints** `%v` toward `edi`. Greedy tries hinted regs first—successful hint ⇒ fewer shuffles at call boundaries. Coalescer (Day 73) and RA cooperate: join when possible, else hint.

## Interference is regunit-based

x86 aliasing (`al`/`ah`/`eax`/`rax`) means interference is not a flat “32 colors.” Reg units model overlaps. When debugging a mysterious refusal to assign `$eax`, check subreg/regunit conflicts, not only full-reg names.

## Spill weight intuition

| Factor | Effect on spill reluctance |
| --- | --- |
| Hot block frequency | Higher weight → prefer keep in reg |
| Many uses | Higher weight |
| Tiny cold interval | Lower weight → spill first |
| Profile (`!prof`) | Changes frequencies |

Without profile, static estimates still differentiate entry vs rare cold blocks when available.

## Fast vs greedy vs basic

| Allocator | Typical use | Quality | Compile time |
| --- | --- | --- | --- |
| greedy | -O2 default | Best | Higher |
| basic | simpler / fallback | Medium | Medium |
| fast | -O0 | Lower | Lowest |

```bash
llc many.ll -mtriple=x86_64-unknown-linux-gnu -regalloc=greedy -o - | rg '\[' | wc -l
llc many.ll -mtriple=x86_64-unknown-linux-gnu -O0 -o - | rg '\[' | wc -l
```

**Expected:** Counts differ; treat as qualitative, not a golden number.

## VirtRegRewriter afterward

RA assigns a map; VirtRegRewriter rewrites operands to physregs and cleans identity copies. PEI then frames the function. When you `-stop-after=prologepilog`, you see the world after these rewrites—not “greedy’s internal interval IDs.”

## Opaque pointers and spills

Spill slots are raw stack memory. Values of pointer-sized vregs spill like integers—opaque `ptr` in IR already lowered to pointer-class regs by ISel. Spiller does not re-enter IR types.

## TargetPassConfig placement

Pre-RA MachineScheduler may run before greedy on optimizing paths—**target-dependent**. Scheduling that lengthens live ranges creates spills RA cannot avoid. When chasing spill bugs, dump pre-RA MIR and scheduler decisions (Day 74), not only `-debug-only=regalloc`.

## Extended worked notes on `many`

Keep the sink call so values remain live across a clobber point—calls create holes and raise pressure. Remove the call and watch spills often drop because ranges shrink / reorder.

## More pitfalls

- **Using -O0 dumps to judge greedy:** wrong allocator.
- **Ignoring call regmasks:** pressure spikes around calls are real.
- **Assuming split always better than spill:** cost model decides.
- **Forgetting remat:** cheap defs may rematerialize instead of reload.

## Extended check yourself

7. **Q:** Who inserts spill loads/stores? **A:** InlineSpiller.
8. **Q:** What analysis feeds interference? **A:** LiveIntervals.
9. **Q:** Hint source example? **A:** COPY from/to physreg.
10. **Q:** Eviction meaning? **A:** Un-assign cheaper interval.
11. **Q:** Post-assign rewriter? **A:** VirtRegRewriter.
12. **Q:** Pass order universal? **A:** No—TargetPassConfig-dependent.


## Neighbor table

| Day | Feeds / consumes RA |
| --- | --- |
| 70 | Produces COPYs / tied form |
| 72 | LiveIntervals interference |
| 73 | Joins intervals before RA |
| 74 | Scheduler changes pressure |
| 75 | PEI after VirtRegRewriter |

## One more hands-on

```bash
llc many.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o pre.mir
# Inspect how many distinct vregs are live across the sink call site.
```

**Expected:** A cluster of live vregs at the call—pressure explained before looking at spill asm.
