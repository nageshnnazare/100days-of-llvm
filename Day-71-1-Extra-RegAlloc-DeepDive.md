# Day 71 Extra: RegAlloc deep dive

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

## 1. Priority / spill weights

Weights roughly combine block frequency, number of uses/defs, and size of the interval. Tiny cold intervals spill preferentially. Profile data (`!prof`) changes outcomes.

## 2. AllocationOrder and hints

COPY from `$edi` hints the vreg wants `edi`. Satisfying hints reduces copies at ABI boundaries—greedy tries hinted regs first.

## 3. Interference and regunits

x86 AH/AL/EAX alias via register units. Interference queries use regunit liveness, not only full physreg names—subreg aware.

## 4. Split kinds

Local splits around a busy region; global splits along CFG edges. SplitKit/SplitEditor create new vregs and rewrite uses carefully, updating LIS.

## 5. InlineSpiller

Creates a stack object; after each def (that needs spill) stores; before each use loads into a new temporary vreg (or reloads into a foldable mem operand when possible). Rematerialization may replace reload if the def was cheap (`Remat`).

## 6. RegAllocBasic vs Fast vs Greedy

- Basic: simpler greedy teaching tool / fallback.
- Fast: -O0 compile-time.
- Greedy: production optimizing.

## 7. VirtRegRewriter

After assignment maps are final, rewriter substitutes physregs into MIs and deletes identity copies. PEI follows.

## 8. Debugging spills

```bash
llc t.ll -debug-only=regalloc -mtriple=x86_64-unknown-linux-gnu -o /dev/null
```

Search for “spilling” / interval IDs; correlate with `-stop-before=regalloc` MIR vregs.

## 9. Register pressure and the scheduler

Pre-RA MachineScheduler (Day 74) can increase or reduce pressure; bad schedules create unavoidable spills. RA cannot invent registers.

## 10. Takeaway

Greedy RA is a cascade of increasingly desperate tactics: assign, split, evict, spill—guided by profile-aware weights.


<!-- expanded -->

## 11. Code map (deeper)

| Piece | Link |
| --- | --- |
| Greedy | [RegAllocGreedy.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/RegAllocGreedy.cpp) |
| Spiller | [InlineSpiller.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/InlineSpiller.cpp) |
| Fast | [RegAllocFast.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/RegAllocFast.cpp) |
| Split | SplitKit / LiveRangeEdit under `llvm/lib/CodeGen/` |

## 12. Priority queue mechanics

Intervals enter a priority queue ordered by spill weight / size heuristics. The top interval is the next to allocate. Spilling/splitting produces new intervals that re-enter the queue. Understanding “why this spilled first” starts from weights, not from final asm order.

## 13. AllocationOrder

Builds a candidate physreg list:

1. Hints.
2. Preferred allocation order from target register class.
3. Others.

Interference filters the list. Empty list → need split/evict/spill tactics.

## 14. Last-chance / eviction intuition

When only a physreg blocked by a lighter interval remains, greedy may evict that interval (requeue it) to place the heavier one. This is not infinite thrashing—there are guards—but it explains non-monotone “who owns `$eax`” during debug logs.

## 15. Rematerialization

If a def is cheap (`G_CONSTANT` selected into a move-immediate, or similar), LiveRangeEdit/spiller can remat at use sites instead of reloading from the stack. Remat is not JoinCopy (Day 73)—different mechanism, same “delete memory traffic” goal.

## 16. Folding memory operands

On x86, a reload might fold into a memory operand of an instruction (`addl mem, %reg`) when legal—InlineSpiller / folding helpers cooperate with InstrInfo. Fewer explicit loads in asm than spill count suggests.

## 17. Debugging with interval IDs

`-debug-only=regalloc` prints interval numbers matching pre-RA vregs. Keep a `-stop-before=regalloc` MIR open beside the log. Correlate “spilling %12” with the MIR temp that carries a hot value.

## 18. Register classes and constrained allocation

After ISel/two-address/coalesce, a vreg’s class may be tight (`gr32_norex` style constraints on x86). Fewer colors ⇒ more spills. Class inflation from coalescing can both help (more freedom) and hurt (larger/scarcer regs)—Day 73 tension.

## 19. Calls and CSR / clobbers

Across a call, caller-saved reg units become free in a sense (values can’t stay there), forcing spills/reloads around calls for values that must survive. Callee-saved regs cost PEI save/restore if used—RA’s cost model balances these.

## 20. TargetPassConfig and -O0

Many targets install FastRA at -O0 and greedy at optimizing opts. Confirm in target PassConfig rather than assuming. Mixing `-O0` with `-regalloc=greedy` is a valid experiment (`llc` flags) when studying algorithm behavior.

## 21. Source reading checklist

1. RAGreedy select/enqueue loop.
2. AllocationOrder hint path.
3. InlineSpiller spill insertion points.
4. One split path in SplitEditor.
5. VirtRegRewriter’s physreg substitution.

## 22. Failure modes that look like RA bugs

| Symptom | Often actually |
| --- | --- |
| Extra mov | Failed coalesce (TwoAddress) |
| Spill in cold leaf | Weight correct |
| Spill after schedule | Pre-RA pressure |
| Weird subreg clash | Regunit interference |

## 23. Takeaway

Greedy RA is weighted search with split/evict/spill escapes, fed by LiveIntervals and COPY hints. Judge it at the right opt level; respect target-dependent pass order around it.


## 24. LiveRangeEdit

Spilling and splitting mutate intervals through LiveRangeEdit helpers—create new vregs, reconnect uses, update LIS. Bugs surface as verifier failures or wrong values after reload. When reading spill code, follow LiveRangeEdit calls.

## 25. Compact vs non-compact intervals

After many splits, interval fragmentation increases. That can raise COPY/spill overhead. Extreme fragmentation is a smell in debug logs (“too many pieces”).

## 26. Error: ran out of registers

Targets can fatal if even spill slots / emergency tactics fail (rare on x86 with stack). More often you get poor code, not a crash. On constrained classes (no stack fold), failures are more visible in tests.

## 27. Comparing asm across triples

```bash
llc many.ll -mtriple=x86_64-unknown-linux-gnu -O2 -o -
llc many.ll -mtriple=aarch64-unknown-linux-gnu -O2 -o -
```

**Expected:** Different spill aesthetics (x86 often more mov/spill noise; AArch64 more regs). Same IR stress, different coloring problems.

## 28. MachineVerifier + RA

```bash
llc many.ll -mtriple=x86_64-unknown-linux-gnu -verify-machineinstrs -o /dev/null
```

**Expected:** Clean. When developing allocator changes, verifier is mandatory after VirtRegRewriter.

## 29. Profile-guided weights

With entry counts / block profile metadata, spill decisions shift toward protecting hot paths. Teaching IR without `!prof` still works; know that PGO builds change RA outcomes.

## 30. Takeaway (reinforced)

RAGreedy is not textbook graph coloring with a fixed interference graph alone—it **edits** the graph via splits while allocating, guided by weights and hints.
