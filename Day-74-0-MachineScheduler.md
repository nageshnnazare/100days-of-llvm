# Day 74: Machine scheduler

[MachineScheduler.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/MachineScheduler.cpp) builds a dependence graph for a scheduling region (`ScheduleDAGMI` / `ScheduleDAGMILive`) and uses heuristics (`GenericScheduler`, bidirectional) plus an optional `MachineSchedModel` from TableGen (`SchedMachineModel` in X86Schedule*.td) to reorder MachineInstrs pre-RA. Extras: [Day-74-1-Extra-MachineScheduler-DeepDive.md](Day-74-1-Extra-MachineScheduler-DeepDive.md), [Day-74-2-Extra-MachineScheduler-Examples.md](Day-74-2-Extra-MachineScheduler-Examples.md).

## Why this exists

ISel emits roughly source / DAG order. CPUs have latency and limited issue ports; reordering can hide latency. Pre-RA scheduling can also manage **register pressure**—too aggressive ILP increases spills. This is **not** the older SelectionDAG SDNode scheduler (`ScheduleDAGSDNodes`).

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

## The idea

```
  region (usually BB, split at calls)
    → dependence graph (data, anti, output, artificial)
    → pick from top / bottom ready queues (GenericScheduler)
    → emit new MI order
```

Enable/control with `-enable-misched` (and related flags). Debug: `-debug-only=machine-scheduler`.

## Where in the codegen pipeline

Typically **pre-RA** (and a post-RA sibling exists—Day 79). Exact placement is target-dependent via TargetPassConfig.

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -enable-misched -debug-only=machine-scheduler -o /dev/null
```

## Core concepts

### Dependence kinds

- Data (true): RAW
- Anti: WAR
- Output: WAW
- Artificial / cluster: latency edges from the model

### MachineSchedModel

TableGen models issue units, latency, resource cycles. Without a model, heuristics are weaker.

### Pressure tracking

ScheduleDAGMILive tracks pressure sets; strategy balances pressure vs latency.

### Bidirectional scheduling

Pick next instr from top-down or bottom-up ready list based on scores—GenericScheduler strategy.

### vs ScheduleDAGSDNodes

Legacy SDNode scheduler runs on SelectionDAG before MI emission on some paths; MachineScheduler runs on MachineInstrs and is the modern approach for most targets.

## Algorithm

1. Identify regions.
2. Build ScheduleDAGMI.
3. While not empty: choose candidate; update ready queues & pressure.
4. Commit order into MBB.

## Code map

1. MachineScheduler.cpp
2. MachineSchedStrategy / GenericScheduler
3. X86Schedule.td / SchedMachineModel
4. ScheduleDAGInstrs base

## Worked example

```llvm
define i32 @lat(ptr %p, i32 %x) {
  %v = load i32, ptr %p
  %a = mul i32 %x, %x
  %b = mul i32 %a, %x
  %r = add i32 %v, %b
  ret i32 %r
}
```

```bash
llc lat.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
llc lat.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=machine-scheduler -o /dev/null
```

**Expected:** Independent muls may move relative to the load to hide load latency when the model says so; debug shows picks and pressure.

## Reading order

1. GenericScheduler pick logic overview.
2. One SchedMachineModel fragment for x86.
3. Day 79 post-RA differences (anti-deps become real).
4. Contrast ScheduleDAGSDNodes comments in-tree.

## Hands-on

```bash
llc lat.ll -mtriple=x86_64-unknown-linux-gnu -enable-misched=false -o - | tee off.s
llc lat.ll -mtriple=x86_64-unknown-linux-gnu -enable-misched -o - | tee on.s
diff -u off.s on.s | head
```

## Pitfalls

- **Confusing with DAG scheduler:** different IR, different era.
- **Ignoring pressure:** ILP-only schedules spill.
- **No model:** limited benefit on exotic CPUs without SchedWrite defs.
- **Regions end at calls:** call boundaries constrain movement.

## Neighbors

Day 71 RA pressure · Day 79 PostRA · SchedMachineModel · SelectionDAG SDNode scheduler (legacy).

## Check yourself

1. **Q:** Debug type? **A:** `machine-scheduler`.
2. **Q:** Flag family? **A:** `-enable-misched`.
3. **Q:** DAG class names? **A:** ScheduleDAGMI / ScheduleDAGMILive.
4. **Q:** Model source? **A:** TableGen SchedMachineModel.
5. **Q:** Bidirectional means? **A:** Schedule from top and bottom heuristics.
6. **Q:** Same as ScheduleDAGSDNodes? **A:** No.

## TargetPassConfig and when misched runs

MachineScheduler is registered from the target’s `TargetPassConfig` (base defaults in [TargetPassConfig.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetPassConfig.cpp), overrides in e.g. [X86PassConfig](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86TargetMachine.cpp)). Pre-RA scheduling typically lands after coalescing / before or interleaved with RA-related passes—**do not assume a universal slot**. Dump the structure for your triple:

```bash
llc empty.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-pass=Structure -o /dev/null 2>&1 | rg -i 'MachineScheduler|misched'
```

Post-RA reuse of the same framework is a *different* pass insertion (Day 79). Confusing “I saw machine-scheduler debug” with “only pre-RA ran” is a common footgun—banners and pass-structure dumps settle it.

## ScheduleDAGSDNodes vs MachineScheduler (hard distinction)

| Aspect | ScheduleDAGSDNodes | MachineScheduler |
|--------|--------------------|------------------|
| IR | SelectionDAG `SDNode`s | `MachineInstr`s |
| When | During/around DAG ISel (legacy path) | After MI emission, typically pre-RA |
| Goals | Order nodes before MI emission | Latency + pressure on real MIs |
| Modern x86 | Mostly historical interest | Primary MI scheduler |

Comments and old tutorials still mention BURR / ILP / source-list DAG scheduling. Treat those as **DAG-era** names. For MI study, stay in [MachineScheduler.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/MachineScheduler.cpp) and [ScheduleDAGInstrs.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/ScheduleDAGInstrs.cpp).

## Region boundaries in more detail

A scheduling region is usually a contiguous instruction range inside one MBB, cut at:

- Calls and call-like instructions (ABI / clobber barriers).
- Scheduling boundaries the target marks (`isSchedulingBoundary`).
- Sometimes inline asm, landing-pad edges, or other hooks.

Instructions never “float” across a call in the MI scheduler the way independent DAG nodes might look movable in IR. That is intentional: stack adjustments, CSR clobbers, and argument physregs make cross-call motion unsafe without full ABI modeling.

## Dependence graph construction (MI)

`ScheduleDAGInstrs` builds SU (SUnit) nodes per MI and edges for:

1. **Register data deps** — def → use (RAW), plus anti/output for the same vreg/physreg as appropriate.
2. **Memory deps** — from MachineMemOperands + AA; may be may-alias (conservative) edges.
3. **Artificial / cluster** — weak edges from the itinerary or sched model (keep a load near its address setup, fuse pairs, etc.).

Latency on an edge comes from `TargetSchedModel` / `MCSchedModel` when available. Missing model ⇒ weaker latency guidance; the scheduler still respects correctness edges.

## GenericScheduler and bidirectional pick

`GenericScheduler` maintains top-down and bottom-up ready queues. Each pick scores candidates on:

- Critical-path latency remaining.
- Resource / issue-port pressure from the model.
- Register pressure deltas (`ScheduleDAGMILive` tracks sets).

Bidirectional means the strategy may emit the next instruction at the **top** of the schedule or the **bottom**, growing the ordered region from both ends. This is a heuristic search, not an ILP solver—expect good practical schedules, not optimality proofs.

## Register pressure as a first-class objective

Pre-RA, maximizing ILP can inflate live ranges and force spills in Day 71-style RA. `ScheduleDAGMILive` integrates pressure tracking so a “fast” candidate that spikes a hot pressure set can lose to a slightly slower one. When debugging spills, toggle `-enable-misched` and compare spill counts—scheduler/RA coupling is real.

## SchedMachineModel sketch (x86)

TableGen `SchedMachineModel` / `SchedWrite` / `SchedRead` in files such as `X86Schedule.td` and CPU-specific `X86Schedule*.td` describe:

- Issue width and proc resources (ports).
- Latency of writes.
- Resource cycles per opcode class.

`llc -mcpu=skylake` loads a richer model than a generic CPU. Difference in reordering between CPUs often traces to the model, not to a different scheduler algorithm.

## Debugging practice

```bash
llc lat.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=machine-scheduler -filter-print-funcs=lat -o /dev/null
```

Read, in order: region begin, ready list dumps, chosen SU, pressure notes, region end. For MIR before/after:

```bash
llc lat.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -stop-before=machine-scheduler -simplify-mir -o before.mir
# or print-after if the pass name matches your tree’s registration
```

Exact `-stop-before` / `-print-after` names follow the pass registry—confirm with `-debug-pass=Structure`.

## Interaction with other late pre-RA passes

MachineLICM/CSE (Day 76) may change which invariants exist before scheduling. Coalescing changes copy patterns and pressure. Order is TargetPassConfig-defined; when a “scheduler bug” appears, bisect neighboring passes too.

## Extended check yourself

7. **Q:** Who inserts MachineScheduler into the pipeline?  
   **A:** `TargetPassConfig` (target overrides allowed).

8. **Q:** Can misched move an MI across a call?  
   **A:** Generally no—calls split regions / act as barriers.

9. **Q:** What live-tracking DAG variant helps pressure?  
   **A:** `ScheduleDAGMILive`.

10. **Q:** Where do port/latency numbers come from?  
    **A:** TableGen `SchedMachineModel` / related SchedWrite defs.

11. **Q:** Legacy SDNode scheduler file family?  
    **A:** `ScheduleDAGSDNodes` (DAG era)—not MachineScheduler.

<!-- expanded -->
