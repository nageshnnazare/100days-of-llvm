# Day 75: Prolog / epilog insertion (PEI)

[PrologEpilogInserter.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/PrologEpilogInserter.cpp) runs after RA to emit function prologues/epilogues via `TargetFrameLowering::emitPrologue/emitEpilogue` (x86: [X86FrameLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86FrameLowering.cpp)), replace frame indices with SP/FP offsets (`resolveFrameIndices`), and eliminate call-frame pseudos. Extras: [Day-75-1-Extra-PEI-DeepDive.md](Day-75-1-Extra-PEI-DeepDive.md), [Day-75-2-Extra-PEI-Examples.md](Day-75-2-Extra-PEI-Examples.md).

## Why this exists

During RA, stack slots are abstract (`%stack.N`). Callee-saved registers aren’t yet saved. PEI materializes the real frame: push FP, save CSRs, `sub rsp, N`, then rewrite every FI operand to `{rsp|rbp}+offset`. Shrink-wrapping ([ShrinkWrap.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/ShrinkWrap.cpp)) may have moved prolog points into colder paths earlier.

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

## The idea

```
  before PEI:  MOV32mr %stack.0, %0
  after PEI:   mov [rbp-8], eax     (concrete)
  prolog:      push rbp; mov rbp,rsp; push CSRs; sub rsp, K
```

x86-64 System V **red zone**: 128 bytes below rsp may be used by leaf functions without adjusting rsp—when allowed (not all platforms/features).

## Where in the codegen pipeline

After RA + VirtRegRewriter (and after shrink-wrap earlier). Before late machine opts / assembly. Debug: `-debug-only=prologepilog`.

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=prologepilog -o /dev/null
llc f.ll -stop-after=prologepilog -simplify-mir -o -
```

## Core concepts

### Frame indices → addressing

`resolveFrameIndices` / target `eliminateFrameIndex` convert FI to reg+imm.

### Callee-saved registers

Spill CSR set in prolog; restore in epilog. Determines whether a frame is needed.

### Call frame pseudos

`ADJCALLSTACKDOWN` / `UP` eliminated by `eliminateCallFramePseudoInstr`—either adjust SP around calls or rely on red zone / reserved call area.

### Stack alignment

Keep SP aligned (16-byte on SysV x86-64) before calls.

### Shrink-wrapping

Separate pass: delay save/restore to regions that need them so fast paths skip prolog cost.

## Algorithm

1. Compute final frame layout (object offsets, CSR save area, alignment padding).
2. Emit prolog/epilog MIs at designated points.
3. Rewrite FIs; scavenge emergency spill slots if needed for FI elimination.
4. Eliminate call-frame pseudos; finalize.

## Code map

1. PrologEpilogInserter.cpp
2. X86FrameLowering.cpp — emitPrologue/Epilogue
3. ShrinkWrap.cpp
4. MachineFrameInfo

## Worked example

```c
int f(int n) {
  volatile int a[4];
  a[0] = n;
  return a[0];
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes f.c -o f.ll
llc f.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** `pushq %rbp` / `movq %rsp, %rbp` / `subq $…, %rsp` (or similar), accesses via rbp/rsp offsets, matching epilog.

## Reading order

1. emitPrologue in X86FrameLowering.cpp.
2. PEI resolveFrameIndices loop.
3. Red zone comments in X86 frame lowering.
4. ShrinkWrap pass overview.

## Hands-on

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=prologepilog -o /dev/null
llc leaf.ll -mtriple=x86_64-unknown-linux-gnu -o -   # tiny leaf may use red zone
```

## Pitfalls

- **Assuming every leaf skips prolog:** CSRs, VLAs, and features disable red zone.
- **Forgetting alignment:** misaligned SP before call is ABI-illegal.
- **Confusing shrink-wrap with PEI:** shrink-wrap decides *where*; PEI emits *what*.
- **Looking at pre-RA MIR for final offsets:** FIs still abstract.

## Neighbors

Day 71 RA · Day 69 FI operands · ShrinkWrap · Day 80 AsmPrinter · calling conventions.

## Check yourself

1. **Q:** Debug type? **A:** `prologepilog`.
2. **Q:** Who emits x86 push rbp? **A:** X86FrameLowering::emitPrologue (via PEI).
3. **Q:** What happens to %stack.0? **A:** Rewritten to SP/FP+offset.
4. **Q:** Red zone size on SysV x86-64? **A:** 128 bytes (when usable).
5. **Q:** ShrinkWrap file? **A:** ShrinkWrap.cpp.
6. **Q:** Call frame pseudos? **A:** Eliminated in PEI (`eliminateCallFramePseudoInstr`).

## TargetPassConfig placement

PEI is a late machine pass inserted from `TargetPassConfig` (see defaults in [TargetPassConfig.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetPassConfig.cpp) and target overrides). It must run **after** virtual registers are rewritten to physregs and stack slot references are still expressed as frame indices. Typical neighborhood: after RA/VirtRegRewriter, around shrink-wrapping decisions already made, before late block placement / some post-RA schedulers—**verify with** `-debug-pass=Structure` rather than memorizing a frozen order.

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-pass=Structure -o /dev/null 2>&1 \
  | rg -i 'prolog|epilog|shrink|frame'
```

## What MachineFrameInfo still knows before PEI

Before PEI, [MachineFrameInfo](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/MachineFrameInfo.h) records:

- Stack objects (fixed incoming args, spill slots, allocas, scavenger slots).
- Max call frame size estimates.
- Whether the function has a var-sized object / must realign the stack.
- CSR save size hints as layout progresses.

Offsets become concrete when PEI finalizes layout and calls into `TargetFrameLowering`.

## emitPrologue / emitEpilogue contract

`TargetFrameLowering::emitPrologue` / `emitEpilogue` are the target hooks PEI calls. On x86, [X86FrameLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86FrameLowering.cpp) decides:

- Whether to use RBP (`hasFP`).
- Which CSRs to push/pop or store/load.
- How much to adjust RSP.
- What CFI instructions to emit for unwinders.

PEI orchestrates *when* and *that* frame indices get resolved; the *shape* of the prolog is target code.

## resolveFrameIndices and eliminateFrameIndex

PEI walks the function and rewrites FI operands. Targets implement `eliminateFrameIndex` to pick base register (RSP vs RBP vs base pointer), immediate displacement, and possibly scratch registers when the addressing mode cannot encode the offset. If a scratch is required and none is free, scavenging uses an emergency spill slot—surprising “extra” stores at PEI time often come from here, not from RA.

## Call-frame pseudos in depth

ISel emits `ADJCALLSTACKDOWN` / `ADJCALLSTACKUP` (names vary slightly by target) around calls so the DAG/MI phases need not know final SP math. PEI’s `eliminateCallFramePseudoInstr` either:

- Folds adjustments into a reserved max call-frame area allocated in the prolog, or
- Emits concrete SP adjustments around each call site.

Red-zone-eligible leaves may avoid SP motion entirely for small local frames.

## Red zone rules of thumb (SysV x86-64)

Usable when roughly all of:

- Not Windows ABI.
- Leaf (no calls) or otherwise allowed by the target logic.
- Stack usage fits in 128 bytes below RSP.
- Not disabled (`-mno-red-zone`, certain sanitizers, etc.).

Then locals can be `[rsp − k]` without `sub rsp, k`. Always confirm in asm—heuristics evolve.

## Shrink-wrapping vs PEI

[ShrinkWrap.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/ShrinkWrap.cpp) chooses **blocks** where save/restore should occur so hot paths that never touch the frame skip CSR saves. PEI still **emits** the prolog/epilog instructions at those points. Debugging “missing prolog on entry” is often shrink-wrap success, not PEI failure.

## CFI and debugging quality

Incorrect CFA offsets break stack unwinding (profilers, debuggers, exception personality). When studying PEI dumps, skim `.cfi_*` directives in asm alongside the pushes/subs. A function can return correct values and still be “wrong” for tooling if CFI drifts.

## Frame pointer elimination

Without FP, all references are SP-relative. Mid-function SP changes (alloca, push) require PEI/frame-lowering to adjust displacements carefully. With FP, locals stay RBP-relative while outgoing call frames use RSP—often simpler mentally when reading asm.

## VLAs and stack realignment

Variable-length arrays and over-aligned types may force:

- A frame pointer and/or base pointer.
- Dynamic SP adjustment.
- Realignment (`and rsp, -32`, etc.).

These paths in X86FrameLowering are denser—read them when your example uses `alloca` with a runtime size or `_Alignas(32)` locals.

## Extended reading order

5. `TargetPassConfig` for PEI registration.  
6. Scavenger call sites near FI elimination.  
7. Compare Windows vs SysV prologs for the same IR.  
8. Day 80: how AsmPrinter prints the final prolog MIs / CFI.

## Extended check yourself

7. **Q:** Does TargetPassConfig run PEI?  
   **A:** Yes—it schedules the PEI pass (target-dependent neighbors).

8. **Q:** Who implements x86 `sub rsp` decisions?  
   **A:** `X86FrameLowering` via PEI’s emitPrologue call.

9. **Q:** Why might PEI add a spill RA did not?  
   **A:** Register scavenging while eliminating a frame index.

10. **Q:** ShrinkWrap emits pushes?  
    **A:** No—it selects placements; PEI/frame lowering emit.

11. **Q:** Red zone on Win64?  
    **A:** Not the SysV 128-byte red zone model.


## One-line takeaway

PEI is where abstract `%stack.*` frame indices and CSR obligations become concrete SP/FP addressing, prolog/epilog instructions, and CFI—scheduled by **TargetPassConfig** after RA.

<!-- expanded -->
