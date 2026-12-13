# Day 76 Extra: Machine LICM/CSE deep dive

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

## 1. Hoisting stores

Stores are rarely hoisted; LICM focuses on invariant loads and pure compute (LEA, constant materialization, address setup). Speculative stores are generally forbidden.

## 2. Rematerializable instructions

CSE/LICM interact with rematerialization philosophy: sometimes remat at use is better than keeping a long live interval from a hoist. Heuristics weigh this.

## 3. Cross-class CSE

Two identical loads into differently constrained vregs may not CSE if register classes conflict with a single def feeding both.

## 4. EFLAGS and condition codes

x86 compares define EFLAGS implicitly. CSE must understand clobbers; reordering relative to other flag users is constrained. MachineCSE is conservative.

## 5. Preheader requirements

MachineLoopInfo must provide a preheader (or MachineLICM creates/requires structure). Loops without preheaders limit hoisting—LoopSimplify at IR helps earlier.

## 6. Copy CSE

COPY CSE is often left to coalescer; MachineCSE focuses on non-copy instructions. Overlap exists; pass order matters.

## 7. Debug

```bash
llc t.ll -debug-only=machine-licm -mtriple=x86_64-unknown-linux-gnu -o /dev/null
llc t.ll -debug-only=machine-cse -mtriple=x86_64-unknown-linux-gnu -o /dev/null
```

## 8. Opt remarks

Some builds emit optimization remarks for hoists—search ORE usage in MachineLICM.cpp.

## 9. Post-RA CSE variants

Limited cleanups may run late; full MachineCSE is primarily useful while vregs remain.

## 10. Exercise

Construct a loop with two identical invariant `MOV32rm` loads from the same MMO-friendly address; see if MachineCSE merges them when LICM hoists one.

## 11. Alias scopes and noalias

IR `noalias` / alias.scope metadata can survive into MMOs and unlock hoists MachineLICM would otherwise refuse. When a teaching example “should hoist” but doesn’t, check whether stores in the loop may alias the load’s pointer.

## 12. Remat vs hoist

Hoisting creates a long live range from preheader to uses. Rematerializing inside the loop (or at each use) may be cheaper for constants/LEA. MachineLICM profitability and later RA remat cooperate—and sometimes fight. Spills after a hoist are a signal to revisit profitability, not always a LICM bug.

## 13. Store sinking (related but not the same)

Some machine passes sink stores out of loops when safe; classic MachineLICM focuses on hoisting. Don’t attribute sink messages to MachineLICM without checking the pass name in the dump.

## 14. Nested loops

MachineLICM typically works innermost-out (as IR LICM does). An invariant for the inner loop may still be variant for the outer—hoist only to the inner preheader. Re-run mental multi-level analysis when reading nested MIR.

## 15. CSE scope and nonlocal identical ops

MachineCSE is dominator-oriented. Two identical loads in sibling blocks don’t CSE into one without a common dominating compute. BranchFolder-style merging is a different hammer.

## 16. Implicit operands

Many MIs carry implicit `$eflags` or register masks. Equality tests for CSE must account for implicits—or conservatively refuse. This is a frequent reason “obvious” CSE doesn’t fire on x86 compares.

## 17. PRE vs CSE

Partial redundancy elimination is a broader classic optimization. MachineCSE is closer to local/dominated commoning than full PRE. Don’t expect PRE-strength results from MachineCSE alone.

## 18. Opt remarks

Search MachineLICM.cpp for remark emitters; when enabled, remarks give file:line style feedback for hoists—handy in larger apps, overkill for tiny lit tests.

## 19. Interaction with constant islands / materialization

Materializing large constants may use movabs / literal pools. CSE of identical materializations reduces pressure; LICM can hoist them from loops. Schedulers later place the materialization for latency.

## 20. Post-RA limitations revisited

After RA, identical `MOV32ri` into different physregs might look CSE-able but physreg assignment and liveness often block it. Prefer studying MachineCSE pre-RA.

## 21. Verifier expectations

After hoisting, SSA-like vreg properties and kill flags must remain valid. MachineVerifier failures after forcing aggressive flags are your first debugging clue.

## 22. Contrast table

| Layer | Pass | IR | Hard part |
|-------|------|----|-----------|
| Mid-end | LICM / EarlyCSE | LLVM IR SSA | AA, speculation |
| Codegen | MachineLICM / MachineCSE | MIR | Physregs, flags, MMOs |

## 23. Study checklist

1. Confirm pass presence with `-debug-pass=Structure`.  
2. Build invariant global load in a loop; try to see hoist.  
3. Duplicate mul; watch MachineCSE / ISel folds.  
4. Volatile pair—confirm no CSE.  
5. Note TargetPassConfig order vs MachineScheduler.

## 24. Load vs compute priority

Invariant loads and invariant address math are the usual wins. Hoisting a dependent load+add chain requires each piece to be invariant—MachineLICM may hoist stepwise across iterations of the pass or in one go depending on implementation details; read the candidate walk in MachineLICM.cpp for your tree.

## 25. Speculation and guard constraints

Hoisting from a guard-protected region (faulting load only legal after a check) is unsafe. MachineLICM must respect control dependence roughly analogous to IR LICM’s speculation rules. Faulting loads and `null` checks are the teaching examples.

## 26. Copy-propagation neighbors

Machine copy propagation / peephole passes may eliminate COPYs that look like CSE opportunities. If MachineCSE is quiet, a neighbor may have already cleaned the pattern.

## 27. Loop-invariant calls

Pure calls (`llvm.sqrt`, some target intrinsics lowered to instructions) may hoist; general calls do not. After lowering, “call-like” vs “safe arithmetic” distinctions live in target opcode properties (`isTriviallyRecomputable`, side-effect flags)—consult MI flags when surprised.

## 28. Pressure interaction with RA

A hoist that creates an additional live-in to the loop increases pressure inside the loop for that register. MachineLICM heuristics may estimate this; RA still has the final spill decision. Cross-check Days 71 and 74 when chasing spill regressions after enabling LICM.

## 29. Debugging false negatives

When you expect a hoist:

1. Confirm the load still sits in the loop post-ISel (`-stop-before` MachineLICM).  
2. Check volatility and AA.  
3. Confirm MachineLoopInfo sees a preheader.  
4. Confirm the pass runs (`-debug-pass=Structure`).  
5. Only then dig into profitability heuristics.

## 30. Debugging false positives (miscompiles)

If enabling MachineLICM miscompiles:

1. Disable the pass / bisect.  
2. Look for missing store→load edges (AA bug or missing MMO).  
3. Check flag/physreg clobbers.  
4. Reduce to a single loop nest test case.

## 31. CSE hash collisions

MachineCSE hashes MIs; collisions must full-compare. Pathological hash issues are rare; more common is mismatched MMOs or implicits making “equal” ops compare unequal.

## 32. Opaque pointer GEPs

`getelementptr inbounds i32, ptr %a, i32 %i` style addresses—lane math may be loop-variant even when `%a` is invariant. Only the base load of `%p` in earlier examples is invariant; don’t expect GEP+load of `a[i]` to hoist.

## 33. Cross-pass curriculum position

IR LICM → ISel expands → MachineLICM/CSE repair → MachineScheduler orders → RA assigns → PEI frames → late BranchFolder/placement. MachineLICM is the post-lowering “invariant hygiene” step in that arc.

## 34. Mini glossary

| Term | Note |
|------|------|
| Preheader | Block dominating loop with single entry to header |
| MMO | MachineMemOperand on MI |
| Invariant | Same value each iteration |
| Physreg | Blocks naive SSA CSE |

## 35. Exercise list

1. Structure dump for MachineLICM/CSE.  
2. Invariant global load loop.  
3. Volatile negative test.  
4. Duplicate arithmetic CSE attempt.  
5. Compare with `opt -passes=licm` on the same IR first.

<!-- expanded -->
