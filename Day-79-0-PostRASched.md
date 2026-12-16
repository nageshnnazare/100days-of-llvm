# Day 79: Post-RA scheduling

After physical registers are fixed, renaming can no longer fix WAR/WAW hazards. Post-RA scheduling reorders MachineInstrs to hide latency while respecting true anti/output dependencies. Two implementations matter: the legacy list scheduler [PostRASchedulerList.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/PostRASchedulerList.cpp) and the modern post-RA mode of MachineScheduler (`PostMachineScheduler` / `createPostMachineScheduler` in [MachineScheduler.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/MachineScheduler.cpp)). Extras: [Day-79-1-Extra-PostRA-DeepDive.md](Day-79-1-Extra-PostRA-DeepDive.md), [Day-79-2-Extra-PostRA-Examples.md](Day-79-2-Extra-PostRA-Examples.md).

## Why this exists

Pre-RA scheduling assumed RA would rename. After RA, `add %eax; use %eax; def %eax` anti-deps are hard constraints. Yet loads still have latency—reordering independent instrs (different physregs) still helps. Some targets prefer the legacy PostRASchedulerList; many use MI scheduler post-RA.

## Diagram

```text
   post-RA schedule

   physical registers are already chosen,
   so the scheduler must not extend a
   live range into a register that is
   occupied:

     $eax = MOV ...
     $ecx = ADD $eax, ...
     ; a later instruction that wants to
     ; move above this ADD cannot clobber
     ; $eax if $eax is still live

   two implementations:
     PostRASchedulerList     (list scheduler)
     MachineScheduler        (post-RA mode)
   the target's TargetPassConfig picks one
```

After register allocation, scheduling can still hide latency, but it can no longer rename registers. Any move that would overwrite a physical register that is still live is illegal. Some targets use the older post-RA list scheduler; others run MachineScheduler in its post-RA mode. Both are post-RA schedulers. Which one runs is a target choice.

## The idea

```
  Pre-RA:  anti-deps soft (renaming)
  Post-RA: anti-deps hard; schedule within those edges using latency model
```

Debug: `-debug-only=post-RA-sched` (legacy) and/or `-debug-only=machine-scheduler` for MI post-RA mode—check which your target enables.

## Where in the codegen pipeline

Late, after PEI / around placement—**target-dependent** via TargetPassConfig. Exact choice of list vs MI post-RA is also target-configured.

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=post-RA-sched -o /dev/null
llc f.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=machine-scheduler -o /dev/null
```

## Core concepts

### Dependency reality check

- RAW: always respected.
- WAR/WAW: real post-RA because the same physreg.
- Memory deps: still from MMOs/AA.

### Legacy PostRASchedulerList

Classic list scheduling on MachineInstrs with hazard recognizers / itineraries for older models.

### Post MachineScheduler

Reuses ScheduleDAGMI machinery with a post-RA strategy that treats anti-deps as barriers and doesn’t assume rename.

### Target preference

Read the target’s TargetPassConfig overrides to see which post-RA scheduler is added.

## Algorithm

1. Build dep graph with physreg anti/output edges.
2. List-schedule or MI-strategy schedule for latency.
3. Emit reordered MIs; preserve correctness of flag regs / packages.

## Code map

1. PostRASchedulerList.cpp — legacy
2. MachineScheduler.cpp — PostMachineScheduler / createPostMachineScheduler
3. TargetPassConfig — which one is enabled
4. HazardRecognizer / SchedModel

## Worked example

```llvm
define i32 @hide(ptr %p, i32 %x, i32 %y) {
  %v = load i32, ptr %p
  %a = mul i32 %x, %y
  %b = mul i32 %a, %y
  %r = add i32 %v, %b
  ret i32 %r
}
```

```bash
llc hide.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** Independent arithmetic may sit between load and use of `%v` when latency hiding applies—and physreg conflicts don’t forbid it. Compare `-debug-only=post-RA-sched` output if the legacy pass runs on your CPU config.

## Reading order

1. TargetPassConfig for your triple: which post-RA pass?
2. Open that file (list vs MI).
3. Day 74 pre-RA contrast.
4. Day 80—after scheduling, AsmPrinter.

## Hands-on

```bash
llc hide.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -print-after-all -filter-print-funcs=hide -o /dev/null 2>&1 | rg -i 'postra|PostRA|MachineScheduler' | head
```

## Pitfalls

- **Assuming one implementation:** two exist—verify which runs.
- **Reordering across anti-deps:** illegal post-RA.
- **Ignoring flags:** EFLAGS deps constrain x86 heavily.
- **Expecting huge wins on OoO CPUs:** smaller than on in-order targets, still used.

## Neighbors

Day 74 MachineScheduler · Day 78 placement · HazardRecognizer · Day 80 MC.

## Check yourself

1. **Q:** Legacy file? **A:** PostRASchedulerList.cpp.
2. **Q:** Modern file/mode? **A:** MachineScheduler post-RA / PostMachineScheduler.
3. **Q:** What becomes hard after RA? **A:** Anti/output deps on physregs.
4. **Q:** Debug type (legacy)? **A:** `post-RA-sched`.
5. **Q:** Who chooses which? **A:** TargetPassConfig / target.
6. **Q:** Same as pre-RA misched? **A:** Related framework possible, different constraints.

## TargetPassConfig chooses *which* post-RA scheduler

Critical distinction for this day:

| Pass | File | Role |
|------|------|------|
| **PostRASchedulerList** | [PostRASchedulerList.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/PostRASchedulerList.cpp) | Legacy list scheduler + hazard recognizers |
| **PostMachineScheduler** | [MachineScheduler.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/MachineScheduler.cpp) (`createPostMachineScheduler`) | MI scheduler in post-RA mode |

`TargetPassConfig` (and target overrides such as X86’s pass config) decides which is added—or neither in unusual configs. **Never assume both run.** Confirm:

```bash
llc e.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-pass=Structure -o /dev/null 2>&1 | rg -i 'postra|PostRA|PostMachine|Scheduler'
```

## Pre-RA MachineScheduler vs post-RA (same framework, different physics)

Day 74’s pre-RA MachineScheduler treats many anti-deps as soft because RA can rename. Post-RA:

- **WAR/WAW on physregs are hard edges.**  
- Pressure-set vreg tracking is largely moot—registers are concrete.  
- Latency hiding still uses SchedMachineModel when present.  
- Call boundaries / tied ops / bundles remain barriers.

If you reuse `-debug-only=machine-scheduler`, read banners carefully to see pre- vs post-RA invocations.

## PostRASchedulerList (legacy) sketch

Classic algorithm:

1. Build dependence graph on MIs with physreg anti-deps.  
2. Maintain a ready list.  
3. Pick using latency / hazard recognizer scoreboard (itineraries).  
4. Emit in order.

Debug type historically: `post-RA-sched`. Silence usually means “this pass is not in the pipeline,” not “nothing to schedule.”

## Hazard recognizers vs SchedMachineModel

Older itinerary pipelines count stage conflicts via ScoreboardHazardRecognizer. Newer models count proc-resource cycles via `MCSchedModel`. PostRASchedulerList is associated with the hazard/itinerary style; PostMachineScheduler prefers the MI SchedModel path. Targets in transition may still have vestigial itinerary data—read what your subtarget enables.

## Anti-dependence breaking (related history)

Some post-RA passes / strategies try to break anti-deps by reassigning free physregs when legal (anti-dep breaking). That is *related* to post-RA freedom but not identical to scheduling. If you see “anti-dep breaker” in pass structure, treat it as a neighbor that can re-enable ILP the scheduler then exploits.

## Flags and EFLAGS reality on x86

Almost every `cmp`/`test`/`add`-that-sets-flags creates EFLAGS edges. Post-RA cannot freely move flag setters across flag users. Many “why didn’t it schedule?” answers are EFLAGS, not missing models.

## Pipeline neighborhood

Typical late order themes (verify per target):

- PEI (Day 75) materializes frame.  
- BranchFolder / BlockPlacement (Days 77–78) edit CFG/layout.  
- Post-RA sched reorders within MBBs.  

Whether scheduling is before or after placement affects only which MBB contents exist—not whether scheduling can move code across blocks (it can’t).

## Worked example revisited

```llvm
define i32 @hide(ptr %p, i32 %x, i32 %y) {
  %v = load i32, ptr %p
  %a = mul i32 %x, %y
  %b = mul i32 %a, %y
  %c = xor i32 %b, 9
  %r = add i32 %v, %c
  ret i32 %r
}
```

Independent mul/xor chains can sit between load and `add` consuming `%v` if physreg conflicts allow. Compare asm with a CPU that runs post-RA sched vs a config that disables it (target-dependent flags—discover via `--help-hidden` / structure dumps, don’t invent flag names).

## Extended check yourself

7. **Q:** Two implementations?  
   **A:** PostRASchedulerList vs PostMachineScheduler.

8. **Q:** Who picks?  
   **A:** TargetPassConfig / target.

9. **Q:** Pre-RA anti-deps soft why?  
   **A:** Renaming; post-RA they are hard.

10. **Q:** Silent `post-RA-sched` debug?  
    **A:** Likely legacy pass absent—check structure + `machine-scheduler`.

11. **Q:** Same as ScheduleDAGSDNodes?  
    **A:** No—that is DAG-era SDNode scheduling.


## Distinction card (pin this)

- **ScheduleDAGSDNodes** — SelectionDAG node order (legacy ISel-time).  
- **MachineScheduler (pre-RA)** — Day 74; vregs; pressure + latency.  
- **PostMachineScheduler** — same MI framework, post-RA hard anti-deps.  
- **PostRASchedulerList** — separate legacy list scheduler + hazards.

TargetPassConfig selects among the MI/list post-RA options; DAG schedulers are a different era.

## One-line takeaway

After RA, scheduling must obey physreg WAR/WAW; LLVM may use **PostRASchedulerList** or **PostMachineScheduler**—check TargetPassConfig before debugging.

<!-- expanded -->
