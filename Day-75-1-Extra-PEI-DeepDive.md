# Day 75 Extra: PEI deep dive

## Diagram

```text
   function entry, after PEI

     push rbp
     mov  rbp, rsp
     sub  rsp, 32          ; frame for spills and locals
     ...
     use [rbp-8]           ; a spill slot
     ...
     mov  rsp, rbp
     pop  rbp
     ret

   the sub/add of rsp and the saves of
   callee-saved registers are inserted here,
   not by the allocator itself
```

Prologue/epilogue insertion builds the stack frame. The allocator assigned spill slots as abstract frame indices. PEI turns those indices into concrete offsets, saves callee-saved registers the function clobbers, and emits the instructions that adjust the stack pointer. A function with no spills and no calls can end up with no prologue at all.

## 1. Frame layout computation

MachineFrameInfo tracks fixed objects (incoming args), CSR spills, spill slots from RA, alloca objects, scavenging slots. PEI assigns concrete offsets with alignment constraints.

## 2. FP vs SP addressing

With a frame pointer, locals often use RBP-relative addressing (stable across SP adjustments). Without FP (frame pointer elimination), everything is RSP-relative and PEI must adjust offsets when SP changes mid-function.

## 3. Callee-saved set

Determined by which physregs RA used that are callee-saved. Unused CSRs need not be saved—smaller prologs.

## 4. Red zone caveats

Windows x86-64 has no SysV red zone. Signals/interrupts / `-mno-red-zone` / non-leaf calls disable it. Leaf + no calls + within 128 bytes ⇒ PEI may omit `sub rsp`.

## 5. Scavenging

Eliminating FI sometimes needs a scratch register when the offset form isn’t encodable. Emergency spill slots / register scavenging kick in—debug PEI when you see mysterious extra spills at PEI time.

## 6. CFI directives

PEI / frame lowering emit CFI instructions for unwind tables (`.cfi_def_cfa_offset`, etc.). Wrong CFI ⇒ broken backtraces, even if code runs.

## 7. Shrink-wrapping interaction

ShrinkWrap picks save/restore blocks; PEI must emit consistent prolog/epilog pairs along all paths. Fast path may fall through without saving if it never needs the frame.

## 8. eliminateCallFramePseudoInstr

If the target reserved a call frame max size in the prolog, ADJCALLSTACK* become no-ops or small adjustments. Otherwise SP moves around each call.

## 9. VLAs / stack realignment

Dynamic alloca and over-aligned locals complicate layout (base pointers, realign). Read X86FrameLowering paths for `hasFP` / realignment.

## 10. Exercise

Compare asm for a leaf touching 16 bytes of locals vs one that calls printf—red zone vs full frame.

## 11. Fixed object layout

Incoming stack arguments are fixed objects with positive offsets from the incoming SP/FP. PEI must keep those offsets ABI-correct while assigning negative offsets to locals/spills. Mixing them up is a classic ABI bug when porting frame lowering.

## 12. CSR save area ordering

Callee-saved registers are typically saved in a consistent order defined by the target (push order vs mov-to-stack order depending on strategy). Epilog restores must mirror that. Reading x86 epilog code next to prolog code is the fastest way to internalize the pairing.

## 13. `hasFP` decision factors

Targets set `hasFP` for debugging (“keep frame pointers”), dynamic allocas, stack realignment, or certain ABI needs. Compiler flags (`-fno-omit-frame-pointer`) feed into this. PEI behavior changes sharply with FP present vs absent—study both asm shapes.

## 14. Segmented stacks / special ABIs (awareness)

Some ABIs (segmented stacks, stack probes on Windows for large frames) insert probes or more complex prologs. If you see extra calls like `__chkstk` in Windows large-frame prologs, that is frame-lowering policy, still under the PEI umbrella of “emit prolog.”

## 15. Debug values and FI

`DBG_VALUE` operands can reference frame indices. PEI must rewrite those too so Location lists stay meaningful. Forgetting debug FI rewrite is a debug-info bug, not a functional one.

## 16. Multiple return blocks

Functions with several `ret` blocks need epilog copies (or shared epilog via jumps). Shrink-wrapping plus multiple restores gets intricate—BranchFolder (Day 77) may later merge identical epilog tails.

## 17. Interaction with MachineBlockPlacement

Placement can reorder blocks so the “epilog” falls through from hot paths. PEI emits instructions; placement decides adjacency. Don’t expect PEI alone to optimize fall-through into `ret`.

## 18. Stack size remarks / remarks API

Some pipelines emit remarks about stack size. Useful when teaching why a “tiny” function still reserved 16+ bytes (alignment padding + CSR area).

## 19. Comparing stop points

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=prologepilog -simplify-mir -o pre.mir
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=prologepilog -simplify-mir -o post.mir
```

Diff mentally: `%stack.` disappearance, prolog MIs appearance, physreg memory operands. Exact pass names can vary—confirm via `-debug-pass=Structure`.

## 20. Base pointers

When both FP and dynamic SP adjustments exist, targets may reserve a base pointer register to address locals. This shows up as an extra CSR-like save and different eliminateFrameIndex bases. Rare in simple examples; important in VLA-heavy code.

## 21. Alignment padding

ABI stack alignment (16-byte SysV) plus over-aligned objects create padding holes in MachineFrameInfo. “Mysterious” gaps in offsets are often alignment, not wasted spills.

## 22. Bare-metal / freestanding notes

Without a red zone and with unusual `TargetFrameLowering`, PEI still runs the same phases—layout, emit, resolve, eliminate pseudos—but every leaf may look “heavy.” Always qualify red-zone lessons with the triple.

## 23. Failure modes to recognize

- Unaligned `rsp` at a `call` → ABI violation.  
- Missing CSR restore on an alternate return path → corruption.  
- Wrong CFA in `.cfi_*` → broken unwind.  
- FI not eliminated → assembler/MC cannot encode `%stack.` 

## 24. Reading checklist

1. Walk `emitPrologue` for a simple x86 function in a debugger or editor.  
2. Find `resolveFrameIndices` / `eliminateFrameIndex` call path.  
3. Diff pre/post PEI MIR for one alloca.  
4. Repeat on Win64 triple for contrast.  
5. Trace one scavenger emergency spill if you can provoke it (far FI + high pressure).

## 25. Tie-back

PEI is the moment abstract stack slots become ABI reality. Everything after (Days 76–80) sees concrete SP/FP addressing and real prolog instructions—MachineLICM, BranchFolder, placement, PostRA sched, and AsmPrinter all assume PEI already happened (or will soon, depending on exact TargetPassConfig order—confirm per target).

## 26. `calleesavedinfo` and spilled CSRs

RA / PEI communicate which CSRs were actually spilled. Unused callee-saved regs need not be saved—prologs shrink automatically when RA avoids them. This is why “same function, different -O” changes push counts.

## 27. Stack protector interaction

Stack canaries add slots and prolog/epilog checks. Frame layout must place the guard slot correctly relative to locals. When reading PEI output on `-fstack-protector` builds, expect extra stores/loads around the canary.

## 28. Funclets / EH on Windows

Windows EH funclets complicate epilogs and frame restoration. If you work on SEH targets, treat PEI+frame lowering EH paths as a separate study track from SysV leaf functions.

## 29. Mini glossary

| Term | Meaning |
|------|---------|
| FI | Frame index — abstract stack object |
| CSR | Callee-saved register |
| CFA | Canonical Frame Address (CFI) |
| Red zone | 128B below RSP on SysV x86-64 leaves |
| Scavenge | Free a reg / use emergency slot for FI rewrite |

## 30. Exercise extended

1. Build leaf with 8-byte local; check red-zone-ish asm on SysV.  
2. Add an external call; watch SP adjust + CSR saves appear.  
3. Force `-frame-pointer=all`; re-read offsets as RBP-relative.  
4. Stop before/after PEI; confirm `%stack.` elimination.  
5. Repeat (1)–(2) on `x86_64-pc-windows-msvc`.

## 31. Prolog size and I-cache

Large CSR save sequences hurt I-cache on tiny hot functions—another reason shrink-wrapping and RA’s CSR avoidance matter. When optimizing leaf-heavy code, measure prolog bytes, not only loop bodies.

## 32. Asynchronous unwind vs PEI

`.cfi_*` must match mid-prolog states so profilers sampling mid-prolog unwind correctly. Frame lowering emits stepwise CFI as SP moves; PEI is part of making that timeline honest.

## 33. Takeaway

Study PEI as **layout + emit + FI resolve + call-pseudo elimination**, with TargetPassConfig defining neighbors and ShrinkWrap defining optional placement—not as a single “insert push rbp” function.

## 34. Opaque pointers reminder

Alloca/slot examples in these notes use `ptr` uniformly—frame lowering cares about object size/alignment from MachineFrameInfo, not legacy pointer element types.

<!-- expanded -->
