# Day 79 Extra: Post-RA scheduling deep dive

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

## 1. Why anti-deps appear

Pre-RA: `%1 = add %0; %2 = add %3; %0 = …` can reuse the same physreg later after renaming. Post-RA the concrete `$eax` chain creates WAR if a later def overwrites too early relative to a use.

## 2. Hazard recognizers

Older itinerary-based targets use ScoreboardHazardRecognizer with pipeline stages. SchedModels use resource counters instead. PostRASchedulerList historically integrated tightly with hazard recognizers.

## 3. PostMachineScheduler strategy

Uses the MI scheduler DAG but:

- Adds anti-dep edges for physregs.
- Disables strategies that assume virtual rename freedom.
- Still uses latency from SchedMachineModel when present.

## 4. Critical resources on x86

OoO x86 reduces sensitivity, but flag dependencies, partial-register stalls (historical), and load latency still motivate some post-RA motion. In-order or VLIW targets benefit more.

## 5. Bundling

Post-RA may form bundles on targets that need packetization—related but not identical to pure latency list scheduling.

## 6. Finding what your target runs

```bash
llc -mtriple=x86_64-unknown-linux-gnu -debug-pass=Structure empty.ll -o /dev/null
```

Search the pass structure dump for PostRA / PostMachineScheduler.

## 7. Debugging tips

If `-debug-only=post-RA-sched` is silent, the legacy pass isn’t in the pipeline—try `machine-scheduler` or the pass-structure dump.

## 8. Correctness over peak ILP

Post-RA must never break call ABI sequences, tied instructions, or locked instruction pairs. Strategies refuse many moves near call boundaries.

## 9. Relation to peephole

Peephole opts change opcodes; post-RA sched only reorders. They complement each other.

## 10. Exercise

On an in-order-ish `-mcpu` (if available) vs `skylake`, compare how much post-RA reordering debug shows.

## 11. Naming collisions in conversation

People say “post-RA scheduler” generically. Pin them down:

- List (`PostRASchedulerList`)?  
- MI (`PostMachineScheduler`)?  
- Or they meant pre-RA `MachineScheduler`?

This day’s job is making that disambiguation automatic.

## 12. Dependence kinds post-RA (recap table)

| Dep | Pre-RA | Post-RA |
|-----|--------|---------|
| RAW | Hard | Hard |
| WAR | Often soft (rename) | Hard on same physreg |
| WAW | Often soft | Hard on same physreg |
| Mem | AA/MMO | AA/MMO |

## 13. In-order vs OoO teaching angle

On OoO x86, post-RA wins are modest but nonzero (load latency, flags, ports). On in-order/VLIW, post-RA (or bundling) is critical. Use `-mcpu` choices that stress the model when demonstrating.

## 14. Bundles and VLIW packets

Some targets form instruction bundles post-RA. Packetization constraints override pure latency list scheduling. X86 rarely needs this; DSP/VLIW targets do—know the concept when reading generic CodeGen.

## 15. Tied operands

Instructions with tied src/dst restrict reordering that would break the tie encoding. Schedulers see these as constraints in the DAG.

## 16. Inline asm

Inline asm is a black box barrier—scheduler won’t look inside. Regions split around it similarly to calls for many purposes.

## 17. Debugging workflow that always works

1. `-debug-pass=Structure` → which post-RA sched name?  
2. Turn on that pass’s debug type.  
3. `-filter-print-funcs=...` on a reduced function.  
4. Correlate SU/ready picks to final asm order.  
5. If no reorder, check anti-deps/EFLAGS before blaming the model.

## 18. Miscompile fingerprint

Illegal post-RA reorder often flips memory order or clobbers a physreg still live. Bisect with pass disable; reduce; compare MIR immediately before/after the scheduler.

## 19. Relation to Day 74 models

The same `SchedMachineModel` tables feed both pre- and post-RA MI scheduling. Differences are constraint sets and strategy flags—not a second copy of Skylake port data.

## 20. Relation to MC emission

Scheduler only reorders MIR. Encoding, relaxation, and object writing (Day 80) see the final order. A “wrong opcode” is not a scheduler bug; a “wrong order” might be.

## 21. Pass disable archaeology

Flag names change. Prefer structure dumps + source registration over memorizing `-disable-post-ra` folklore from old blog posts. When you find the current flag, use it for bisect—and note it in your private scrap, not as eternal truth in these notes without verification.

## 22. Study checklist

1. Structure dump → name the post-RA sched.  
2. Run the matching debug type.  
3. Hide load latency example.  
4. Contrast with `-enable-misched` pre-RA dumps.  
5. Write one sentence distinguishing PostRASchedulerList vs PostMachineScheduler from memory.

## 23. Glossary

| Name | Meaning |
|------|---------|
| PostRASchedulerList | Legacy list post-RA sched |
| PostMachineScheduler | MI scheduler post-RA mode |
| HazardRecognizer | Itinerary scoreboard helper |
| Anti-dep | WAR on a register |

## 24. Takeaway

Post-RA scheduling reorders **physreg MIR** under hard anti-deps; LLVM has **two** families—confirm which TargetPassConfig selected before debugging.

## 25. Memory disambiguation still matters

Post-RA does not magically know two stores are independent—MMOs/AA still feed the DAG. Restrict/`noalias` quality continues to pay off late.

## 26. Partial register dependencies (historical x86)

Older x86 partial-reg stalls influenced scheduling folklore. Modern CPUs and LLVM’s zeroing idioms (`xor eax,eax`) changed the landscape; still, merging of aliasing subregs can create deps the scheduler must respect.

## 27. Load/store reordering vs IR concurrency

Scheduler only reorders when the MI dep graph allows. It must not violate atomic/volatile MMOs. Teaching concurrent code: don’t use volatile as a lock—but do expect volatile to block free reorder.

## 28. Compare to peephole/MachineCombiner

Those change opcodes / fuse patterns; post-RA sched changes order. A fusion may create a new hazard picture—order of TargetPassConfig neighbors matters for seeing fused pairs scheduled together.

## 29. Extended exercise

1. Structure dump → write down the exact post-RA pass name.  
2. Debug that pass on `hide`.  
3. Build an EFLAGS-heavy variant; note reduced motion.  
4. Optional: try an in-order-oriented `-mcpu` if available.  
5. Recite the four-way distinction card (DAG / pre-RA MI / PostMI / List).

## 30. Takeaway

Disambiguate the post-RA **implementation**, then debug deps (especially physreg + flags) before doubting SchedMachineModel numbers.

## 31. Opaque pointers

Load/store examples use `ptr`; post-RA memory edges still come from MMOs/AA on those ops—pointer element types are not required.

<!-- expanded -->
