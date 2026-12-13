# Day 76: Machine LICM and Machine CSE

[MachineLICM.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/MachineLICM.cpp) and [MachineCSE.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/MachineCSE.cpp) hoist and common MachineInstrs using MachineDominatorTree, MachineLoopInfo, and MMOs—same ideas as IR LICM/EarlyCSE, but physreg-aware. Extras: [Day-76-1-Extra-MachineLICM-DeepDive.md](Day-76-1-Extra-MachineLICM-DeepDive.md), [Day-76-2-Extra-MachineLICM-Examples.md](Day-76-2-Extra-MachineLICM-Examples.md).

## Why this exists

ISel and legalization reintroduce redundant address math, constant materialization, and invariant loads that IR opts already cleaned at a higher level—or that only appear after lowering. Machine-level LICM/CSE catch what is profitable on real opcodes and addressing modes.

## Diagram

```text
   preheader
     |
   header <--+
     |       |
   body:     |
     %t = ADD32rr %r, 1     %r is invariant,
     ... use %t             the add is safe
     +-------+

   MachineLICM hoists the add
   into the preheader so it
   executes once.

   MachineCSE, separately:
     %a = ADD %x, %y
     %b = ADD %x, %y        same inputs, no
                            clobber between
                            -> reuse %a
```

Machine LICM and machine CSE are the same ideas as LICM and EarlyCSE, applied to machine instructions after instruction selection. Hoisting a register-to-register add out of a loop is still worth doing when the IR-level LICM never saw it, because the add was created during legalization. They use machine-level alias info and register defs, not LLVM IR SSA.

## The idea

```
  MachineLICM: hoist loop-invariant MI to preheader when safe
  MachineCSE:  replace dominated identical MI with prior def (reg-aware)
```

Respect **volatile** MMOs, stores, and **physical register** defs that aren’t SSA.

## Where in the codegen pipeline

Scheduled in TargetPassConfig—often **pre-RA** (and sometimes limited post-RA variants / related passes). Exact order is target-dependent.

| Item | Value |
|------|--------|
| Debug | `-debug-only=machine-licm`, `-debug-only=machine-cse` |

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-licm -o /dev/null
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-cse -o /dev/null
```

## Core concepts

### Invariance

An MI is invariant if operands are loop-invariant and memory effects allow hoisting (no aliasing stores in loop for loads—use MMOs/AA).

### Physregs

CSE must not assume SSA for `$eflags` / hardcoded regs. Dead flags matter.

### MMOs

MachineMemOperand carries size, AAInfo, volatility—same role as IR MemBehavior but on MI.

### Profitability

Hoisting a cheap instr into a cold preheader can hurt; heuristics apply.

## Algorithm

**LICM:** for loops innermost-out, find hoist candidates, check safety, move to preheader.

**CSE:** walk dominator tree / scopes, hash MIs, replace redundant defs when cross-class/phys constraints allow.

## Code map

1. MachineLICM.cpp
2. MachineCSE.cpp
3. MachineLoopInfo / MachineDominatorTree
4. TargetPassConfig — where they run

## Worked example

Conceptually, a loop that reloads a loop-invariant global each iteration may see the load hoisted after ISel if MMOs prove safety and IR LICM didn’t already get it (e.g. opaque lowering).

```bash
# After building IR with a clear invariant load in a loop:
llc loop.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-licm -o /dev/null
```

**Expected:** Debug mentions hoisting when legal; asm shows load outside loop.

## Reading order

1. Safety checks in MachineLICM.
2. Physreg handling in MachineCSE.
3. Compare to IR LICM day notes if present earlier in the series.
4. Neighbors: BranchFolder also moves code but differently (Day 77).

## Hands-on

```bash
llc loop.ll -mtriple=x86_64-unknown-linux-gnu -print-after=machinelicm -o /dev/null
```

## Pitfalls

- **Volatile:** never hoist/CSE volatile loads freely.
- **Flags:** CSE of flag setters is subtle.
- **Assuming IR LICM made it moot:** codegen recreates opportunities.
- **Post-RA limits:** physregs constrain much harder.

## Neighbors

IR LICM/CSE · Day 74 scheduler · Day 77 BranchFolder · AA/MMO.

## Check yourself

1. **Q:** Debug types? **A:** `machine-licm`, `machine-cse`.
2. **Q:** Analyses used? **A:** MachineLoopInfo, MachineDominatorTree, MMOs/AA.
3. **Q:** Why harder than IR? **A:** Physregs / non-SSA.
4. **Q:** Volatile loads? **A:** Not freely hoisted/CSEd.
5. **Q:** Files? **A:** MachineLICM.cpp, MachineCSE.cpp.
6. **Q:** Pass order universal? **A:** No—TargetPassConfig-dependent.

## TargetPassConfig: where MachineLICM / MachineCSE sit

Both passes are scheduled as machine-function passes from [TargetPassConfig](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetPassConfig.cpp) (with target overrides). They often run **pre-RA** while virtual registers still make CSE/hoisting profitable, but exact order relative to MachineScheduler, coalescing, and other MI cleanups is target-dependent. Always confirm:

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-pass=Structure -o /dev/null 2>&1 \
  | rg -i 'licm|cse|MachineLICM|MachineCSE'
```

Do not confuse them with IR `licm` / `early-cse` in `opt -passes=`—same vocabulary, different IR.

## Why codegen recreates IR-level opportunities

After ISel you commonly see:

- Recomputed LEA / add chains for addressing modes.
- Rematerialized constants folded into immediates incompletely.
- Loads reintroduced when legalization or COPY patterns broke IR LICM’s work.
- Flag-setting compares duplicated across blocks.

MachineLICM/CSE exist because **lowering is not a pure refinement**—it expands abstractions and creates new redundancies.

## MachineLICM safety sketch

For a candidate MI inside a loop:

1. All vreg operands must be loop-invariant (or rematerializable constants).
2. Memory ops need MMOs that allow hoisting: non-volatile, and no interfering stores in the loop (AA + MMO).
3. Side effects / calls generally block hoisting unless known clean.
4. Physreg defs (flags!) require extra conservatism.
5. A preheader must exist (MachineLoopInfo); otherwise hoisting may be skipped or require structural help from earlier IR LoopSimplify.

Profitability heuristics may refuse to hoist cheap ops into a cold preheader or inflate register pressure before RA.

## MachineCSE safety sketch

MachineCSE looks for identical MIs dominated by a prior compute:

1. Same opcode and comparable operands.
2. Dominator-tree relationship so the prior def reaches the redundant point.
3. No intervening clobber of implicit regs / memory that the MI depends on.
4. Register-class compatibility for reusing the prior dest.
5. Avoid CSE that lengthens live ranges disastrously (heuristics).

Physical registers and EFLAGS make this strictly harder than IR EarlyCSE on SSA values.

## Opaque pointers and MMOs

With opaque `ptr`, alias analysis and MMO size/AAInfo carry even more weight—there is no element type on the pointer to “guess” stride. When constructing teaching examples, put true sizes on loads/stores and avoid relying on typed-pointer folklore.

## Relationship to Day 74 MachineScheduler

Hoisting an invariant out of a loop changes the preheader and the loop body’s dependence graph. Scheduling after LICM sees a different region. Conversely, scheduling does not hoist across loop backedges—that remains LICM’s job. Pass order in TargetPassConfig determines which effect you observe first in dumps.

## Relationship to Day 77 BranchFolder

BranchFolder merges tails and edits CFG post-RA; MachineLICM/CSE usually already ran. Don’t expect MachineCSE to clean identical physreg epilog sequences across blocks—that’s closer to BranchFolder’s domain.

## Debugging and print-after

```bash
llc loop.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-licm -o /dev/null
llc cse.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-cse -o /dev/null
```

If quiet, IR may have already cleaned the opportunity—craft MIR-oriented examples with `-Xclang -disable-llvm-passes` and a minimal `llc` pipeline, or accept that “no hoist” is a successful negative lesson.

## Worked example (stronger IR)

```llvm
@g = external global i32
define i32 @sum(ptr noalias %a, i32 %n) {
entry:
  br label %loop
loop:
  %i = phi i32 [ 0, %entry ], [ %i2, %loop ]
  %s = phi i32 [ 0, %entry ], [ %s2, %loop ]
  %ge = getelementptr inbounds i32, ptr %a, i32 %i
  %av = load i32, ptr %ge
  %gv = load i32, ptr @g
  %s2 = add i32 %s, %av
  %s3 = add i32 %s2, %gv
  %i2 = add i32 %i, 1
  %c = icmp slt i32 %i2, %n
  br i1 %c, label %loop, label %exit
exit:
  ret i32 %s3
}
```

```bash
llc sumg.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-licm -o /dev/null
llc sumg.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Load from `@g` is a hoist candidate at MI level if still inside the loop after ISel; asm often shows a single load outside the loop body when safe.

## Extended check yourself

7. **Q:** IR pass name vs MI?  
   **A:** `licm`/`early-cse` in opt vs MachineLICM/MachineCSE in llc.

8. **Q:** Who schedules them?  
   **A:** TargetPassConfig (target-dependent order).

9. **Q:** Why MMOs matter?  
   **A:** Encode size/volatility/AA for memory safety of hoist/CSE.

10. **Q:** EFLAGS CSE?  
    **A:** Highly constrained—implicit clobbers/uses.

11. **Q:** Preheader missing?  
    **A:** Hoisting limited; IR LoopSimplify helps earlier.

<!-- expanded -->
