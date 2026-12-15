# Day 78: Machine block placement

[MachineBlockPlacement.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/MachineBlockPlacement.cpp) orders MBBs to maximize fall-through on likely edges using MachineBranchProbabilityInfo and MachineBlockFrequencyInfo (from `!prof` and heuristics). Includes machine-level loop rotation and **tail duplication** to extend hot chains. Extras: [Day-78-1-Extra-BlockPlacement-DeepDive.md](Day-78-1-Extra-BlockPlacement-DeepDive.md), [Day-78-2-Extra-BlockPlacement-Examples.md](Day-78-2-Extra-BlockPlacement-Examples.md).

## Why this exists

Taken branches are more expensive than fall-through. Profile-guided layout puts the hot successor next in memory. Loop rotation at machine level makes the latch fall through into the header when profitable. Tail duplication undoes some Day 77 merges when doing so builds a longer hot fall-through chain.

## Diagram

```text
   CFG edges with frequencies          laid-out order

        entry                              entry
        /   \  (hot)                       hot body
     cold   hot                           fall through
      |      |                            into the hot
      v      v                            successor
     join   join
                                          cold is placed
   block placement puts the               out of line
   hotter successor as the
   fall-through. The cold
   edge becomes a taken branch.
```

Machine block placement orders basic blocks in the function so the common path falls through and the rare path is a forward or backward branch. It reads branch probabilities from `!prof` metadata or from heuristics. A loop's latch is placed so the backedge is the taken or the fall-through edge the target prefers. This is a layout pass: it does not delete code.

## The idea

```
  edge probs → prefer layout:  pred ; hot_succ ; ... ; cold_succ far away
  loop rotate so latch falls into header
  optionally duplicate tails to avoid jumps on hot path
```

Debug: `-debug-only=block-placement`.

Neighbor (not this pass): hot/cold splitting—IR `hotcoldsplit` and machine `MachineFunctionSplitter` / related—may move cold blocks toward `.text.unlikely`; mention only as a neighbor.

## Where in the codegen pipeline

Late post-RA layout pass among BranchFolder / PostRA sched—**target-dependent** order in TargetPassConfig.

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu \
  -debug-only=block-placement -o /dev/null
```

## Core concepts

### Probabilities and frequencies

MBPI gives edge probabilities; MBFI aggregates block hotness. Without profile, static heuristics (e.g. “not EH pad”) apply.

### Chain formation

Build chains of blocks that should be contiguous; place chains by frequency.

### Loop rotation (machine)

Reorder so the hottest loop edge is fall-through—analogous to IR loop-rotate goals but on MBB layout.

### Tail duplication

Duplicate a small successor into predecessors to eliminate jumps—thresholds prevent code bloat.

## Algorithm

1. Collect freqs/probs.
2. Build preferred chains (including loop-aware).
3. Place function entry chain first; place cold blocks later.
4. Apply tail dup where profitable; update CFG.

## Code map

1. MachineBlockPlacement.cpp
2. MachineBranchProbabilityInfo / MachineBlockFrequencyInfo
3. BranchFolding.cpp — earlier merges
4. HotColdSplitting / MachineFunctionSplitter — neighbors

## Worked example

```c
int classify(int x) {
  if (x == 0) return 0;          // rare
  /* hot path */
  return x * 2;
}
```

With profile metadata marking the `x==0` edge cold, layout should place the hot return path as fall-through and the rare case out-of-line.

```bash
llc classify.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=block-placement -o /dev/null
llc classify.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

## Reading order

1. Chain building overview in MachineBlockPlacement.cpp.
2. Tail duplication thresholds.
3. Day 77 interaction.
4. Profile metadata refresher (`!prof`).

## Hands-on

```bash
llc classify.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=block-placement -o /dev/null
```

## Pitfalls

- **No profile ⇒ weak layout:** heuristics only.
- **Assuming IR block order survives:** placement reorders freely.
- **Tail dup vs size:** can increase I-cache pressure.
- **Confusing with HotColdSplitting:** different pass/family.

## Neighbors

Day 77 BranchFolder · MBFI/MBPI · HotColdSplitting · PostRA sched.

## Check yourself

1. **Q:** Debug type? **A:** `block-placement`.
2. **Q:** Analyses? **A:** MBPI and MBFI.
3. **Q:** Why tail dup? **A:** Extend hot fall-through chains.
4. **Q:** Loop rotation goal? **A:** Latch falls through to header (hot edge).
5. **Q:** File? **A:** MachineBlockPlacement.cpp.
6. **Q:** HotColdSplit relation? **A:** Neighbor only—different pass.

## TargetPassConfig and layout passes

MachineBlockPlacement is a late machine pass scheduled via [TargetPassConfig](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetPassConfig.cpp). Neighbors typically include BranchFolder (Day 77) and possibly PostRA scheduling (Day 79). Order decides whether placement sees already-merged tails and whether scheduling runs on final MBB contents before or after layout—**layout changes MBB order**, not instruction order inside a block.

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-pass=Structure -o /dev/null 2>&1 \
  | rg -i 'block.?placement|branchfold|postra|PostMachine'
```

## Probabilities deep dive

[MachineBranchProbabilityInfo](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/MachineBranchProbabilityInfo.h) exposes edge probabilities. Sources:

- `!prof` `branch_weights` metadata from IR.
- Instrumentation / sample PGO summarized into MF analyses.
- Static heuristics when profile is absent.

[MachineBlockFrequencyInfo](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/MachineBlockFrequencyInfo.h) folds edge probs into relative block hotness. Placement uses both: edge glue for chains, frequency for ordering chains.

## Chain formation intuition

Think of each MBB as a bead. A hot edge is a strong magnet bonding successor after predecessor in the layout list. Cold edges do not bond—those successors start or continue colder chains placed farther away (often after a taken jump from the hot path).

Entry’s chain is placed first. Loop bodies try to stay contiguous. EH pads avoid hot magnets.

## Loop rotation at machine level

IR `loop-rotate` already tried to make loops bottom-tested. Machine rotation adjusts **layout** so the hot latch→header edge is fall-through even if IR block order differs. You may see the header not as the first physical block of the loop in the asm file order—placement cares about fall-through, not IR numbering.

## Tail duplication vs BranchFolder

| Pass | Action | Motive |
|------|--------|--------|
| BranchFolder | Merge identical tails | Size |
| BlockPlacement tail dup | Copy small tails into preds | Hot fall-through / avoid jump |

They intentionally disagree. Thresholds on duplication size prevent runaway I-cache bloat.

## Profile metadata refresher (opaque ptr example)

```llvm
define i32 @cls(i32 %x) {
entry:
  %c = icmp eq i32 %x, 0
  br i1 %c, label %rare, label %hot, !prof !0
hot:
  %r = mul i32 %x, 2
  ret i32 %r
rare:
  ret i32 0
}
!0 = !{!"branch_weights", i32 1, i32 999}
```

Weight operand order follows LangRef for `br`—verify which weight applies to which successor in your LLVM version before trusting a teaching dump.

## Hot/cold splitting neighbors (not this pass)

- IR `hotcoldsplit` outlines cold regions to separate functions.  
- MachineFunctionSplitter / section placement can move cold MBBs to `.text.unlikely`.  

Placement still orders blocks that remain in the function. Do not rename Day 78 to hotcoldsplit.

## Alignment of hot headers

Placement / related asm emission may request alignment on hot loop headers (`.p2align`) for fetch bandwidth. That is layout-adjacent policy visible in asm after MC (Day 80).

## Debugging

```bash
llc cls.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=block-placement -o /dev/null
llc cls.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

Read chain building messages, then inspect whether the hot successor physically follows its predecessor without an intervening cold block.

## Extended check yourself

7. **Q:** Analyses?  
   **A:** MBPI + MBFI.

8. **Q:** Who schedules the pass?  
   **A:** TargetPassConfig.

9. **Q:** Tail dup vs merge?  
   **A:** Dup for hot fall-through; merge for size (BranchFolder).

10. **Q:** Profile absent?  
    **A:** Static heuristics only—weaker layout.

11. **Q:** Changes instr order inside MBB?  
    **A:** No—orders MBBs (and may duplicate blocks).


## Worked loop layout sketch

For a counted sum loop, expect roughly:

1. Preheader setup chain.  
2. Contiguous header/body/latch favoring fall-through on the continue edge.  
3. Exit/epilog after a taken branch out of the loop.

```bash
llc sum.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=block-placement -o /dev/null
llc sum.ll -mtriple=x86_64-unknown-linux-gnu -o - | less
```

Compare MBB order in debug to labels in asm—numbers may not match IR names after renumbering.

## One-line takeaway

MachineBlockPlacement reorders **basic blocks** (and may tail-duplicate) using MBPI/MBFI so hot edges fall through—distinct from BranchFolder merging and from hot/cold splitting.

<!-- expanded -->
