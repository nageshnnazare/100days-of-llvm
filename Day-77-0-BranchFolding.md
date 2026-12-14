# Day 77: Branch folding

[BranchFolding.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/BranchFolding.cpp) (`BranchFolder`) performs **tail merging** (identical block suffixes share one copy), optimizes branches (remove branch-to-next, reverse conditions for fall-through), and related cleanup. Runs **post-RA**, so it must not incorrectly extend physreg live ranges. Extras: [Day-77-1-Extra-BranchFolding-DeepDive.md](Day-77-1-Extra-BranchFolding-DeepDive.md), [Day-77-2-Extra-BranchFolding-Examples.md](Day-77-2-Extra-BranchFolding-Examples.md).

## Why this exists

ISel and earlier CFG passes leave redundant tails and awkward branches. Tail merging reduces code size; fall-through optimization reduces taken branches on hot paths. Doing this after RA is powerful (sees real layout pressures) but delicate with physregs.

## Diagram

```text
   before                         after branch folding

   bb.1:                          bb.1:
     cmp ...                        cmp ...
     jne bb.3                       jne bb.3
   bb.2:                          bb.3:
     jmp bb.3                       ...
   bb.3:
     ...

   bb.2 was only a jump.
   Folding it makes the taken
   and fall-through edges point
   directly at the real target.

   a conditional branch whose
   condition is known becomes
   a plain jump, then folds away.
```

Branch folding deletes blocks that only jump, merges a block into its only predecessor, and removes a branch that can never be taken. It runs late, on machine code, so it sees the layout the assembler will emit. Tail merging is the related transform: identical tails of two blocks become one block with two predecessors.

## The idea

```
  bb1: ...; common; jmp exit
  bb2: ...; common; jmp exit
  →
  bb1: ...; jmp common_bb
  bb2: ...; jmp common_bb
  common_bb: common; jmp exit
```

Control: `-enable-tail-merge`. Debug: `-debug-only=branch-folder`.

## Where in the codegen pipeline

Late machine passes after PEI (typically), before or near block placement—**target-dependent** (TargetPassConfig). MachineBlockPlacement (Day 78) may undo/revisit some merging via tail duplication.

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge \
  -debug-only=branch-folder -o /dev/null
```

## Core concepts

### Tail merging

Hash/compare suffixes of MIs; merge when identical and profitable; update CFG.

### Branch opt

- Branch to next block → fall through.
- Invert condition to prefer fall-through on likely edge.
- Remove empty blocks / useless jumps.

### Post-RA safety

Cannot hoist/merge in ways that lengthen live physregs across paths incorrectly. BranchFolder contains careful checks.

### Common code hoisting

Some cases hoist identical instructions—still constrained by liveness.

## Algorithm

1. Analyze MBB tails / branch conditions.
2. Attempt merges under size thresholds.
3. Iteratively optimize branches and CFG.
4. Update successors; keep MachineFunction consistent.

## Code map

1. BranchFolding.cpp — BranchFolder
2. TargetPassConfig — placement among late passes
3. MachineBlockPlacement.cpp — interacts via tail dup (Day 78)

## Worked example

Two diamond arms ending with the same store+ret sequence should merge when `-enable-tail-merge` is on and thresholds allow—asm shows one shared epilog-ish tail with jumps into it.

```bash
llc diamond.ll -mtriple=x86_64-unknown-linux-gnu -o - | less
```

## Reading order

1. Tail merge entry in BranchFolding.cpp.
2. Physreg safety comments.
3. Day 78 placement/tail dup.
4. Compare to IR SimplifyCFG tail merge (earlier idea).

## Hands-on

```bash
llc diamond.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge=false -o no.s
llc diamond.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge -o yes.s
diff -u no.s yes.s | head
```

## Pitfalls

- **Ignoring post-RA constraints:** merges that look fine in SSA can be illegal.
- **Fighting block placement:** later passes may re-duplicate tails for fall-through.
- **Size thresholds:** tiny identical tails may not be worth an extra jump.
- **Thinking it only merges:** also optimizes ordinary branches.

## Neighbors

Day 78 BlockPlacement · SimplifyCFG · PEI · MachineVerifier.

## Check yourself

1. **Q:** Class name? **A:** BranchFolder.
2. **Q:** Flag? **A:** `-enable-tail-merge`.
3. **Q:** Debug? **A:** `branch-folder`.
4. **Q:** Why post-RA careful? **A:** Physreg liveness.
5. **Q:** File? **A:** BranchFolding.cpp.
6. **Q:** Neighbor that may undo merges? **A:** MachineBlockPlacement tail duplication.

## TargetPassConfig late CFG hygiene

BranchFolder is inserted among late machine passes by [TargetPassConfig](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetPassConfig.cpp) / target overrides—typically **after PEI**, near MachineBlockPlacement. Exact order matters because placement’s tail duplication can re-expand merges BranchFolder just created. Dump:

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-pass=Structure -o /dev/null 2>&1 \
  | rg -i 'branchfold|tail.?merge|block.?placement'
```

## Why post-RA changes the problem

Before RA, identical tails might use different vregs that still “look” mergeable after renaming. After RA, tails contain concrete `$ebx` restores and stack offsets. Merging is more valuable (real code size) and more dangerous (physreg liveness across predecessors). BranchFolder’s checks exist for that danger.

## Tail merging mechanics (teaching model)

1. Consider ends of MBBs (excluding debug instrs as configured).  
2. Hash suffixes; verify equality of MI sequences.  
3. Estimate savings vs cost of extra jumps / new blocks.  
4. Redirect predecessors to a shared common block; delete duplicate MIs.  
5. Update successors, live-ins, and CFG analyses as required.

Thresholds and `-enable-tail-merge` gate the feature for experiments and size-sensitive configs.

## Branch optimization patterns

Common cleanups unrelated to merging:

- Remove jump-to-next-block.  
- Invert `jcc` to prefer fall-through layout currently assumed.  
- Fold empty blocks that only jump.  
- Simplify secondary jumps after earlier CFG edits.

These run even when tail merge finds nothing—BranchFolder is not only a merger.

## Interaction with Day 78 placement

MachineBlockPlacement builds hot fall-through chains and may **tail-duplicate** small blocks to avoid jumps on hot edges—partially undoing merges. The two passes form a size/speed dialectic:

- BranchFolder: prefer sharing (size).  
- BlockPlacement: prefer hot contiguous layout (speed), sometimes via duplication.

Studying both debug streams on one function is the intended exercise.

## Interaction with PEI epilogs

Identical epilog sequences (`pop` CSR; `ret`) across multiple return blocks are prime tail-merge candidates. Merging them creates a shared epilog block; placement may later rearrange relative to cold returns.

## Physreg live-in pitfalls (example)

If predecessor A has `$eax` live into the tail meaning “return value” and predecessor B redefines `$eax` differently before a seemingly identical memory store tail, the tails are not identical—Operand mismatch should reject the merge. Bugs happen when equality is too weak (ignoring an implicit) or too strong (missing merges). Prefer reading equality helpers in BranchFolding.cpp over assuming asm text equality.

## EH / funclet / CFI constraints

Landing pads and Windows funclets restrict merging. CFI must remain consistent along merged paths. Treat EH edges as “probably don’t merge across” unless the pass explicitly proves safety.

## Debugging recipe

```bash
llc d.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge \
  -debug-only=branch-folder -o /dev/null
llc d.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge=false -o no.s
llc d.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge -o yes.s
diff -u no.s yes.s | head
```

## vs IR SimplifyCFG

IR SimplifyCFG also merges tails and rewrites branches—but on LLVM IR before register allocation and frame lowering. Machine BranchFolder sees CSR restores, concrete SP math, and post-RA layout constraints IR never had. Same idea, different soundness obligations.

## Extended check yourself

7. **Q:** Typical pipeline neighbor?  
   **A:** Near MachineBlockPlacement; after PEI—confirm via TargetPassConfig dump.

8. **Q:** Speed vs size tension?  
   **A:** Merge shares code; placement may re-duplicate for fall-through.

9. **Q:** Why identical asm text isn’t enough?  
   **A:** Liveness / implicits / EH may still forbid merges.

10. **Q:** Flag to disable merge?  
    **A:** `-enable-tail-merge=false`.

11. **Q:** Only merges tails?  
    **A:** No—also branch/fall-through cleanups.


## Worked diamond at IR level (opaque ptr)

```llvm
define i32 @diamond(i32 %x, ptr %p) {
entry:
  %c = icmp sgt i32 %x, 0
  br i1 %c, label %pos, label %neg
pos:
  store i32 1, ptr %p
  br label %ret
neg:
  store i32 1, ptr %p
  %nx = sub i32 0, %x
  br label %ret
ret:
  %r = phi i32 [ %x, %pos ], [ %nx, %neg ]
  ret i32 %r
}
```

```bash
llc diamond.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge -o - | less
llc diamond.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge \
  -debug-only=branch-folder -o /dev/null
```

**Expected:** Shared store region more likely when MI tails match; PHI/return value setup may still differ per path—merge applies to the identical suffix only.

## Size vs speed one-pager

| Goal | Prefer |
|------|--------|
| `-Os` / minsize | Tail merge more aggressively |
| Hot fall-through | Placement / possible tail dup (Day 78) |
| Correctness | Physreg liveness + EH constraints first |

## Neighbors (extended)

MachineVerifier · PEI epilogs · MachineBlockPlacement · IR SimplifyCFG · PostRA sched (reorder within BB, doesn’t merge tails).

<!-- expanded -->
