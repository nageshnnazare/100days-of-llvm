# Day 77 Extra: Branch folding deep dive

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

## 1. Hashing tails

BranchFolder hashes instruction sequences from MBB ends (ignoring some debug instrs). Collisions checked with full MI equality (opcode+operands as defined for merging).

## 2. Profitability

Merging saves static size but may add jumps. Thresholds and whether the merge creates an extra block matter. `-enable-tail-merge` can disable the feature for bisect.

## 3. Physreg liveness checks

Before merging, ensure that live-out physregs of predecessors remain valid. Extending a path through a merged block must not clobber a register still live on another path incorrectly—or must insert compensating moves (usually avoided by rejecting the merge).

## 4. Branch reversal

If `jcc far; jmp near` patterns appear, reversing the condition and swapping targets can create fall-through. Uses analyses of block layout at the time—placement may run after and reshuffle.

## 5. Interaction with CFI / EH

Must not break landing pads or CFI. Exception edges constrain merging.

## 6. Empty block removal

Jump-only blocks get folded away when safe—common cleanup after other CFG edits.

## 7. Debugging

```bash
llc t.ll -debug-only=branch-folder -mtriple=x86_64-unknown-linux-gnu -o /dev/null
```

Look for “tail merging” messages and before/after MBB dumps if printed.

## 8. vs IR SimplifyCFG

IR tail merging happens earlier on LLVM IR. Machine BranchFolder sees post-RA opcodes and layout realities IR never had (including CSR restores duplicated across arms).

## 9. Size vs speed

Os/Oz bias toward more merging; speed opts may keep duplication for fall-throughs that placement will exploit.

## 10. Exercise

Build a diamond with identical 5-instruction tails; compare asm with merge on/off and then with block placement debug (Day 78).

## 11. Hashing and equality details

Tail hashing typically ignores certain non-semantic instrs (debug). Full equality must compare opcodes, explicit operands, and relevant implicits. Memory operands need matching MMO-ish behavior for safety when loads/stores are in the tail.

## 12. Threshold knobs

Hidden cl::opt thresholds control minimum common instructions and maximum growth. Read BranchFolding.cpp options for your revision when a “should merge” case doesn’t. Size opts (`Os`/`Oz`) bias toward merging.

## 13. Indirectbr and computed gotos

Exotic CFG with `indirectbr` / jump tables limits structured rewrites. BranchFolder remains conservative—placement and table emission dominate those shapes.

## 14. Unconditional branch chains

`bb -> bb -> bb` jump chains get collapsed when safe. This is simple but common after other passes introduce empty blocks. Verifier ensures successors update.

## 15. Cond branch + fallthrough idiom

After layout assumptions, `jcc L1; jmp L2; L1:` patterns rewrite to `jcc L2` with inverted condition when L1 falls through—classic textbook peephole on control flow, implemented here at MI level.

## 16. Live-in recomputation

Merging changes which registers are live into the common block. BranchFolder must fix live-ins; failures show up as MachineVerifier errors or rare miscompiles. When hacking on the pass, run with `-verify-machineinstrs`.

## 17. Profile awareness

If branch probabilities exist, branch reversal may prefer making the hot edge fall through *given current block order*. Later placement may reorder blocks again—order of passes matters for the final asm.

## 18. Code size accounting

Merging saves `k * (preds-1)` instruction bytes roughly, minus jump overhead into the common block. Tiny tails (single `ret`) may already be shared or cheap enough that thresholds refuse.

## 19. Relationship to MachineCSE

MachineCSE commons identical computes in dominator order; BranchFolder commons identical **end-of-block sequences** by CFG edit. A redundant compute mid-block is not a BranchFolder job.

## 20. Same pass, multiple iterations

BranchFolder may iterate cleanups because one merge exposes another fall-through opportunity. Debug logs can show multiple rounds—read them as a fixed-point loop.

## 21. MinSize attributes

Functions with `minsize`/`optsize` attributes bias thresholds. Contrast the same diamond under default vs `#0 = { minsize }` attributes in IR.

## 22. Study checklist

1. Diamond identical tails with merge on/off.  
2. Debug `branch-folder` log.  
3. Structure dump vs `block-placement`.  
4. Inspect epilog merging on multi-return functions.  
5. Invert a trivial fall-through pattern in a small CFG.

## 23. Glossary

| Term | Meaning |
|------|---------|
| Tail merge | Share identical block suffixes |
| Fall-through | Next MBB in layout is successor |
| Branch reverse | Flip cc to swap targets |
| Physreg safety | Don’t break post-RA liveness |

## 24. Common misreads

- “No diff with flag toggle” ⇒ IR already shared / thresholds / tails not identical at MI.  
- “Placement undid my merge” ⇒ expected tension with Day 78.  
- “SimplifyCFG should have done it” ⇒ different stage; MI epilogs didn’t exist yet.

## 25. When merge creates a new block

If two tails merge into a block that didn’t exist as a standalone MBB, BranchFolder creates one and redirects jumps. That new block becomes a placement citizen—Day 78 will decide whether it sits hot or cold.

## 26. Identical tails with different debug info

Debug instructions should not block merges (generally stripped from comparison). If a merge seems blocked “for no reason,” check for non-debug differences you missed (implicit regs, memory operands).

## 27. Stack adjustments in tails

Post-PEI tails might include SP adjustments. Merging requires identical adjustments or the merge is wrong. This is one reason PEI-before-BranchFolder ordering matters in TargetPassConfig.

## 28. Atomic sequences / locked ops

Don’t casually merge blocks containing differently ordered atomics even if they “look” similar after simplification—safety checks should refuse; if you hack equality, you can break concurrency. Treat atomics as merge-hostile unless proven identical including ordering constraints.

## 29. Compare-and-branch only blocks

Blocks that only test and branch are optimized by branch opts more than by tail merge. Placement then lays out the successful fall-through. Split mental models: merge vs branch-opt vs placement.

## 30. Iterating with MachineVerifier

```bash
llc d.ll -mtriple=x86_64-unknown-linux-gnu -verify-machineinstrs -enable-tail-merge -o /dev/null
```

**Expected:** Clean exit; failures point at live-in / CFG inconsistency after fold.

## 31. Historical note

Tail merging is an old compiler idea (assembler-era even). LLVM’s contribution is doing it correctly on SSA-turned-physreg MIR with CFI/EH. The pedagogy is constraints, not the cartoon diagram.

## 32. Extended exercise

1. Toggle `-enable-tail-merge` on a diamond.  
2. Add `minsize`; retry.  
3. Run `block-placement` debug; note tail dup.  
4. Verify with `-verify-machineinstrs`.  
5. Find BranchFolder registration in TargetPassConfig.

## 33. Takeaway

BranchFolder is late **CFG size/branch hygiene** on physreg MIR—tail merge plus fall-through opts—scheduled by TargetPassConfig and often in creative tension with MachineBlockPlacement’s tail duplication.

## 34. Opaque ptr tails

Store tails in examples use `ptr` operands—merge equality still keys off MI operands/opcodes after ISel, not IR pointer element types.

<!-- expanded -->
