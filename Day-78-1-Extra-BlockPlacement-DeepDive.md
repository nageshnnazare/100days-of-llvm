# Day 78 Extra: Block placement deep dive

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

## 1. Profile sources

`!prof` branch_weights metadata, instrumentation PGO, sample PGO—all feed MBPI. Without them, BranchProbabilityInfo uses built-in guesses (e.g., “pointer null checks rarely taken” heuristics at IR—machine level may already see lowered forms).

## 2. Chain algorithm intuition

Treat hot edges as “glue” bonding blocks into a chain. Cold successors become separate chains placed later (or far), reducing taken branches on the hot path.

## 3. Loop-aware placement

Prefer contiguous loop bodies; place loop preheaders appropriately; rotate so the hottest exit/latch configuration matches fall-through hardware bias.

## 4. Tail duplication details

Duplicates a block’s instructions into predecessors when:

- The block is small enough.
- Duplication removes a contested jump on a hot edge.
- Size cost is acceptable under thresholds (cl::opts in the file—read current names).

May undo BranchFolder merges deliberately.

## 5. Alignment

Hot loop headers may get alignment directives (`.p2align`) for fetch efficiency—placement/pass neighbors participate.

## 6. EH pads and cold blocks

Landing pads and rarely executed recovery stay out of hot chains. Don’t layout-optimize them into the middle of hot loops.

## 7. Debugging layout

```bash
llc t.ll -debug-only=block-placement -mtriple=x86_64-unknown-linux-gnu -o /dev/null
```

Prints chain decisions and final MBB order.

## 8. Neighbor: hot-cold splitting

IR HotColdSplitting outlines cold regions. MachineFunctionSplitter can split cold MBBs into separate sections. Placement still orders what’s left; sectioning is a stronger “send cold far away.”

## 9. Interaction with PostRA sched

Layout first or sched first depending on config—scheduling within a block doesn’t change MBB order; placement does.

## 10. Exercise

Annotate a branch with explicit `!prof` weights and watch layout flip which side falls through.

## 11. Edge probability representation

Probabilities are typically ratios / fixed-point—not floats in APIs you should hand-edit. When printing, debug shows human-readable percents. Trust analyses, don’t invent weights in MIR by hand without matching the metadata schema.

## 12. Triangle CFGs

`if (c) { hot } else { cold }` with return in both sides: placement wants entry→hot fall-through and a jump to cold (or jump to hot if weights invert). Explicit `!prof` makes this deterministic for demos.

## 13. Loop exits

Hot loops with rare exits place exit blocks outside the tight loop chain. That can look like “exit code is far below” in asm—good. The taken branch on exit is the uncommon path.

## 14. Switch / jump tables

Switches may lower to jump tables; placement of case blocks still matters for default/hot cases. Table contents point at labels; layout of case MBBs affects locality when cases fall through into each other (rare) or when binary-search lowering is used instead of tables.

## 15. Tail call blocks

Blocks ending in tail calls are layout-sensitive for I-cache but don’t fall through. Placement still clusters them by frequency relative to callers’ paths.

## 16. Size thresholds for dup

Read cl::opts near tail duplication in MachineBlockPlacement.cpp. Teaching experiments: duplicate a 1-instruction block vs a 30-instruction block—only small ones should dup.

## 17. Interaction with PostRA sched

Scheduler reorders **inside** MBB; placement reorders **among** MBBs. Neither replaces the other. If TargetPassConfig runs scheduling after placement, it still won’t move instructions to another block.

## 18. Cold landing pads

EH landing pads should not sit between a header and its hot latch fall-through. Placement special-cases pads—if you see a pad mid-hot-loop in asm, treat it as a bug or a forced CFG constraint worth investigating.

## 19. Sample PGO vs instrumentation

Sample PGO probabilities can be noisier; instrumentation is heavier but cleaner for tiny tests. For notes, hand-written `!prof` is enough.

## 20. Function sections / `-ffunction-sections`

Section-per-function doesn’t remove the need for placement *within* a function. It helps linker --gc-sections / ordering across functions (PGO linker scripts)—neighbor topic.

## 21. Study checklist

1. `!prof` flip layout.  
2. Debug `block-placement`.  
3. Contrast BranchFolder debug.  
4. Loop sum layout peek.  
5. Find pass in TargetPassConfig structure dump.

## 22. Glossary

| Term | Meaning |
|------|---------|
| Chain | Contiguous MBB sequence for layout |
| Fall-through | Physical next block = CFG successor |
| Tail dup | Copy block to extend chain |
| MBFI | Block frequency analysis |

## 23. Misreads

- IR order survives → false.  
- Hotcoldsplit ≡ placement → false.  
- Placement fixes latency inside BB → false (that’s sched).

## 24. Renumbering and readability

After placement, block numbers in MIR dumps may be sequential in layout order. Don’t assume `%bb.3` is still “the rare case” from IR without reading successors/freqs.

## 25. Fall-through vs explicit jmp

In asm, fall-through has no `jmp` to the next label; a taken path uses `jcc`/`jmp`. Count unconditional jumps on the hot path before/after adding profile weights—placement quality shows up as fewer taken jumps, not as different arithmetic.

## 26. Multi-exit loops

Loops with two exits place the hotter exit preferentially. Profile on exit edges matters as much as the backedge—synthetic weights on both help demos.

## 27. Outline of algorithm phases (conceptual)

1. Compute frequencies.  
2. Build worklists of blocks.  
3. Grow chains along preferred successors.  
4. Order chains; splice into function layout.  
5. Run tail-dup fixups; update CFG.

Exact helper names evolve—use this as a map while reading MachineBlockPlacement.cpp.

## 28. Interaction with shrink-wrapping

Shrink-wrapped prologs may live on cold paths; placement should not yank them into the middle of a hot loop chain. Another reason to study PEI+placement together on realistic CFGs.

## 29. CSPGO / CSSPGO awareness

Context-sensitive sample PGO can refine edge weights further. For this day’s scope, treating MBPI as “given better numbers” is enough; the placement algorithm stays the same.

## 30. When layout looks “wrong”

1. Check whether profile metadata actually survived to MF.  
2. Check weight operand order.  
3. Check EH constraints.  
4. Check whether you’re looking at pre-placement MIR.  
5. Check TargetPassConfig that the pass ran.

## 31. Study extension

Flip three different weight pairs on the same CFG; screenshot or save asm each time; annotate which edge falls through. That single exercise teaches more than rereading the chain prose.

## 32. Takeaway

Placement = **profile-guided MBB order (+ light duplication)** under TargetPassConfig, consuming MBPI/MBFI, negotiating with BranchFolder’s merges.

<!-- expanded -->
