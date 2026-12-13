# Day 74 Extra: MachineScheduler deep dive

## Diagram

```text
   MachineInstr in one block, before scheduling
   (program order, not issue order):

     %a = load  [%p]
     %b = load  [%q]          independent of %a
     %c = add %a, 1           depends on %a
     %d = add %b, 1           depends on %b

   after MachineScheduler, a better
   issue order might be:

     %a = load [%p]
     %b = load [%q]           both loads issued early
     %c = add %a, 1           so their latency overlaps
     %d = add %b, 1
```

The machine scheduler reorders instructions inside a block to hide latency and respect issue width. Edges in its graph are real dependencies: a use of a register, or a memory order it must not break. It will not move a load above a store that may alias. The schedule changes instruction order only; the register allocation either already happened (post-RA) or has not (pre-RA).

## 1. Region formation

Calls, scheduling boundaries, and target hooks split BBs into regions. Scheduling never moves instructions across a call (generally)—ABI and clobbers.

## 2. Graph construction

`ScheduleDAGInstrs` walks MIs, adds edges for memory dependencies via AA/MMOs, register data deps, and artificial edges from itineraries/sched models.

## 3. GenericScheduler scoring

Ready instructions get latency / resource / pressure criticality scores. Top and bottom queues compete. Exact heuristics evolve—read GenericScheduler in MachineScheduler.cpp.

## 4. Pressure sets

Targets define pressure sets (GPRs, VGPRs, …). Crossing high-water marks penalizes candidates that define new values in hot sets.

## 5. Cluster edges

Load clustering / fused pairs may get weak edges to keep them near each other without hard constraints.

## 6. Pre-RA vs Post-RA modes

Same framework; post-RA forbids renames so anti-deps matter more (Day 79). Pre-RA can reorder more freely because RA renames.

## 7. Disabling

`-enable-misched=false` or target defaults. Useful for bisecting miscompiles vs RA interactions.

## 8. Debug reading

Debug prints ready lists, chosen MI, and resource cycles. Follow one region end-to-end.

## 9. Legacy SDNode scheduler

`ScheduleDAGSDNodes` with BURR/source/ILP strategies still exists. Know the name so docs/comments don’t confuse you—MachineScheduler is what modern x86 uses for MI.

## 10. Exercise

Compare schedules for `-mcpu=skylake` vs a generic cpu without a rich model; note reduced reordering.

## 11. ScheduleDAGMI vs ScheduleDAGMILive

`ScheduleDAGMI` is the base MI DAG used for scheduling. `ScheduleDAGMILive` adds live-interval / pressure-set tracking so the strategy can penalize pressure spikes. Pre-RA x86 normally wants the live variant; post-RA mode cares less about vreg pressure (physregs are fixed) and more about anti-deps (Day 79).

## 12. SUnit anatomy worth knowing

Each SUnit wraps a MachineInstr (or a boundary node). Important fields conceptually:

- Pred/Succ edges with latency and kind.
- Ready cycle estimates as scheduling proceeds.
- Node number for debug.

When debug prints `SU(3): ...`, that index is your handle into the graph—grep the same dump for edges mentioning `SU(3)`.

## 13. Memory dependence conservatism

If AA cannot prove independence, the DAG adds a may-alias order edge. That serializes loads/stores that *might* have been movable. Restrict-style IR and better MMOs improve schedules indirectly by thinning these edges—same theme as IR LICM/AA quality.

## 14. Policy hooks on the target

Targets subclass `MachineSchedStrategy` or tweak `createMachineSched` factories. Some CPUs want in-order-ish behavior; others aggressive OoO models. Always check whether your subtarget replaces `GenericScheduler` before assuming generic scoring.

## 15. Copies, kill flags, and bundling

COPY instructions participate in the DAG; coalescer may remove them later. Kill flags help liveness but scheduling must not break semantics if it reorders relative to kills incorrectly—verifier catches many mistakes. Bundles (VLIW / packed groups) constrain motion inside a bundle as an atomic unit on targets that use them.

## 16. Experimental / alternate strategies

The tree has held alternate strategies (e.g. convergence-oriented or experimental policies) over time. Treat names as unstable; read whatever `createMachineSched` returns for your revision. The durable skills are: region → DAG → ready queue → model → pressure.

## 17. Miscompiles and bisect pattern

When suspecting misched:

1. `-enable-misched=false` — does the bug vanish?
2. If yes, reduce the function; compare MIR immediately before/after the scheduler.
3. Check for missing memory edges (AA) or wrong sched-model latency (less often “wrong answer”, more “bad perf”).
4. Confirm you are not looking at post-RA scheduler output by mistake.

## 18. Relation to instruction itineraries

Older targets used `InstrItineraryData` heavily. Many modern x86 paths prefer `MCSchedModel`. PostRASchedulerList (Day 79) historically leaned on hazard recognizers + itineraries. Knowing both vocabularies avoids misreading comments that predate SchedMachineModel.

## 19. Pressure sets vs register classes

Pressure sets are not identical to register classes: a set can group classes that share a physical pool. Spilling pressure in one set may not equal “GPR count.” When interpreting debug pressure numbers, map them through the target’s pressure-set definitions.

## 20. Macro-fusion and clustering

x86 may want compare+branch or certain load pairs kept adjacent for fusion. Cluster edges encode “prefer near” without requiring hard mutual order beyond data deps. If fusion breaks in asm, check whether scheduling pulled the pair apart—and whether the model expressed a cluster.

## 21. Debugging resource cycles

With a model, debug may show reserved proc resources over time. Saturation of a port means further issues stall in the model’s accounting—GenericScheduler tries to avoid piling onto a hot resource when alternatives exist.

## 22. Single-BB vs multi-region functions

Large MBBs with mid-block calls become many regions. Looking only at the first region’s dump misses later hot loops. Filter by function and skim for `Region` markers through the whole log.

## 23. Interaction with rematerialization

RA remat decisions assume some instruction order and live ranges. Aggressive scheduling that lengthens live ranges of expensive values can defeat remat profitability. Again: spills/reloads after a scheduler change are not always “RA bugs.”

## 24. What to read in-tree

1. `GenericScheduler::pickNode` (and helpers) in MachineScheduler.cpp.  
2. `ScheduleDAGInstrs::buildSchedGraph` overview.  
3. A small fragment of X86Schedule*.td for a familiar opcode class.  
4. TargetPassConfig scheduling pass registration.  
5. Day 79 notes for post-RA differences.

## 25. Study checklist

1. Dump misched for a load+independent mul function on skylake.  
2. Repeat with `-enable-misched=false` and diff asm.  
3. Force a call barrier and confirm separate regions.  
4. Compare `-mcpu=generic` vs `-mcpu=skylake` reorder aggressiveness.  
5. Name three differences vs ScheduleDAGSDNodes without looking at this file.

## 26. Ready-cycle advancement

As each instruction is scheduled, the scheduler advances a “current cycle” notion for top and bottom frontiers and unlocks successors when predecessors complete (plus latency). Understanding ready-cycle math explains why a long-latency load unlocks its consumers later than a cheap ALU op—even when both became data-ready in program order.

## 27. Bottom-up vs top-down bias

Some regions are latency-bound from roots (loads); bottom-up scheduling can prioritize critical consumers. Other regions are pressure-bound; top-down may serialize defs. GenericScheduler’s competition between queues is how those biases mix without a single fixed direction.

## 28. Debug: correlating SU to asm

Map `SU(n)` → opcode from the dump, then find that opcode sequence in `-o -` asm. If the asm order matches neither original MIR nor an obvious latency hide, look for pressure serialization or artificial edges you missed.

## 29. Artificial edges from the target

Targets can add edges via hooks when building the graph (e.g., to preserve required order for a pseudo sequence). If a “free” reorder never happens, search for artificial preds in the dump before blaming GenericScheduler scoring.

## 30. Pre-RA scheduler and call ABI sequences

Argument setup copies into `$edi`/`$rsi` etc. must remain correctly ordered relative to the call. Region splitting usually prevents the scheduler from interleaving post-call code into the call sequence; still verify when reading unusual MIR with many physreg copies near calls.

## 31. Large region performance

Pathological MBBs with thousands of MIs make DAG construction expensive. This rarely matters for normal code; it matters for generated code / megafunctions. Knowing the cost model exists avoids surprise compile-time spikes when misched is enabled.

## 32. Verifier after scheduling

`MachineVerifier` should still pass: kills, liveness, bundle integrity. A scheduler bug often shows as verifier failure or subtle miscompile on memory order—not as a crash inside pickNode.

## 33. Summary distinction card

- **ScheduleDAGSDNodes:** DAG nodes, ISel-time, legacy strategies.  
- **MachineScheduler / ScheduleDAGMI*:** MachineInstrs, TargetPassConfig-placed, modern path.  
- **PostMachineScheduler:** same MI framework, post-RA constraints (Day 79).  
- **PostRASchedulerList:** separate legacy list scheduler (Day 79).

## 34. One-line takeaway

Pre-RA MachineScheduler reorders **MachineInstrs** under a dependence graph and SchedMachineModel, balancing latency against register pressure—distinct from legacy **ScheduleDAGSDNodes** and from post-RA list/MI schedulers.

<!-- expanded -->
