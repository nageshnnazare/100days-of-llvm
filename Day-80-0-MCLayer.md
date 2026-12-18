# Day 80: The MC layer

AsmPrinter lowers MachineInstrs to `MCInst`s; `MCStreamer` writes text (`MCAsmStreamer`) or object bytes (`MCObjectStreamer` / ELF / Mach-O / COFF). `MCCodeEmitter` encodes instructions; `MCAsmBackend` handles fixups/relaxation; object writers emit headers, sections, and relocations. `llvm-mc` is the standalone assembler/disassembler. Extras: [Day-80-1-Extra-MC-DeepDive.md](Day-80-1-Extra-MC-DeepDive.md), [Day-80-2-Extra-MC-Examples.md](Day-80-2-Extra-MC-Examples.md).

## Why this exists

MachineInstr still knows about vregs long gone and target pseudos. Emission needs a uniform MC layer shared by:

- `llc` assembly/object output
- `llvm-mc` assembler
- JIT object emission
- Disassemblers

Encoding tables come from TableGen (`X86InstrInfo.td` → `X86GenMCCodeEmitter.inc`).

## Diagram

```
  MachineInstr
    → AsmPrinter → MCInst
      → MCAsmStreamer → .s text
      → MCObjectStreamer → MCCodeEmitter → bytes + fixups
        → MCAsmBackend / ObjectWriter → ELF/Mach-O/COFF file
```

## Where in the codegen pipeline

Final stage after all machine passes. Not ordered by TargetPassConfig the same way as RA—AsmPrinter is the emission endpoint.

| Item | Value |
|------|--------|
| AsmPrinter | [AsmPrinter.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/AsmPrinter/AsmPrinter.cpp) |
| Asm streamer | [MCAsmStreamer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/MC/MCAsmStreamer.cpp) |
| ELF streamer | [MCELFStreamer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/MC/MCELFStreamer.cpp) |
| x86 encode | X86MCCodeEmitter.cpp (+ generated inc) |

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -filetype=asm -o f.s
llc f.ll -mtriple=x86_64-unknown-linux-gnu -filetype=obj -o f.o
llvm-objdump -d f.o
```

## Core concepts

### MCInst

Opcode + MCOperands (regs, imms, exprs for relocations).

### Streamers

Text vs binary backends implementing the same emit APIs (`emitInstruction`, `emitLabel`, `emitValue`, …).

### Fixups and relaxation

Branches/calls too far or needing linker relocs record fixups; backends relax (short ↔ near jmp) when possible.

### Object writers

Put sections (`.text`, `.data`, relocs) into file formats.

### llvm-mc

Assemble `.s` → `.o` or disassemble without running full codegen.

## Algorithm (emission)

1. AsmPrinter walks MF/MBBs/MIs.
2. Lower MI to MCInst (target AsmPrinter lowerToMCInst / print methods).
3. Streamer emits; for objects, encode bytes + accumulate fixups.
4. Finish object (symbols, relocs, EH frames).

## Code map

1. AsmPrinter.cpp
2. X86AsmPrinter.cpp / X86MCCodeEmitter.cpp
3. MCAsmStreamer.cpp, MCELFStreamer.cpp, MCMachOStreamer.cpp, MCWinCOFFStreamer.cpp
4. Generated X86GenMCCodeEmitter.inc
5. llvm-mc tool

## Worked example

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -filetype=asm -o -
llc add.ll -mtriple=x86_64-unknown-linux-gnu -filetype=obj -o add.o
llvm-objdump -d --no-show-raw-insn add.o
```

**Expected:** Asm shows `addl`/`leal`/`retq`; objdump shows the same at encoded addresses.

## Reading order

1. AsmPrinter::emitFunctionBody sketch.
2. One encode path in X86MCCodeEmitter.
3. Fixup kinds for x86 calls/jumps.
4. Round-trip with llvm-mc.

## Hands-on

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -filetype=asm -o add.s
llvm-mc -triple=x86_64-unknown-linux-gnu -filetype=obj add.s -o add2.o
llvm-objdump -d add2.o
```

## Pitfalls

- **Editing GenMCCodeEmitter.inc:** regenerate from .td.
- **Assuming asm and obj always match:** same pipeline, but directives/object-only data differ.
- **Ignoring relocations:** looking only at raw bytes misses linker-fixed fields.
- **Confusing MI opcode with MC opcode:** related but not always identical numbering.

## Neighbors

Day 69 MIR · Days 75–79 late machine · TableGen InstrInfo · llvm-objdump / llvm-readobj.

## Check yourself

1. **Q:** MI → MCInst who? **A:** AsmPrinter (target lowering).
2. **Q:** Text vs obj streamers? **A:** MCAsmStreamer vs MCObjectStreamer (ELF/MachO/COFF).
3. **Q:** Who encodes bytes? **A:** MCCodeEmitter.
4. **Q:** `llc -filetype` values? **A:** `asm` and `obj` (among others).
5. **Q:** Standalone asm tool? **A:** `llvm-mc`.
6. **Q:** Encoding tables from? **A:** TableGen InstrInfo → `*GenMCCodeEmitter.inc`.

## TargetPassConfig vs emission

Unlike Days 74–79, the MC layer is not “another TargetPassConfig machine pass” in the same sense as MachineScheduler. AsmPrinter is the **emission endpoint** after the machine pipeline finishes. TargetPassConfig still decides *which* machine passes ran; once MIR is final, AsmPrinter walks it and talks to MC.

Mental split:

- **TargetPassConfig** — order of codegen passes producing final MIR.  
- **AsmPrinter + MC\*** — lower final MIR to text or object code.

## Three names you must not confuse

| Component | Role |
|-----------|------|
| **AsmPrinter** | Walks MachineFunction; lowers `MachineInstr` → `MCInst`; emits constants, jump tables, debug, CFI glue |
| **MCStreamer** | Abstract emitter API; **MCAsmStreamer** prints `.s`, **MCObjectStreamer** (ELF/Mach-O/COFF) builds object fragments |
| **MCCodeEmitter** | Encodes `MCInst` → bytes (+ fixup records) for object emission |

AsmPrinter does not “write ELF.” It calls streamer methods. Object streamers call the code emitter. Text streamers pretty-print without needing raw opcodes (though they know mnemonics/operands).

## Pipeline diagram (expanded)

```
  Final MachineInstr stream
        │
        ▼
  Target AsmPrinter (e.g. X86AsmPrinter)
        │  lowers / expands pseudos
        ▼
     MCInst (+ MCExpr operands)
        │
        ├─ filetype=asm  → MCAsmStreamer → .s text
        │
        └─ filetype=obj  → MCObjectStreamer
                              → MCCodeEmitter (bytes + fixups)
                              → MCAsmBackend (relax / finish fixups)
                              → ObjectWriter (ELF/Mach-O/COFF headers, relocs)
```

## Fixups, relocations, relaxation

A `call g` cannot know `g`’s final address at compile time. MC records a **fixup** in the instruction fragment; the object writer emits a **relocation** for the linker. Branches that might fit in a short encoding start optimistic; **MCAsmBackend** relaxes to longer forms if needed, possibly iterating as offsets shift.

`llvm-readobj -r` / `llvm-objdump -r` make this visible—Day 80’s version of `-debug-only` for “what did MC leave for the linker?”

## TableGen encoding path

`X86InstrInfo.td` (and includes) describe instruction formats. CodeEmitterGen produces `X86GenMCCodeEmitter.inc`, consumed by [X86MCCodeEmitter](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/MCTargetDesc/X86MCCodeEmitter.cpp). Matching bugs (“asm prints X but obj encodes Y”) are often `.td` encoding field mistakes—or AsmPrinter lowering disagreeing with the assembler syntax path.

## llvm-mc as the scalpel

`llvm-mc` parses assembly (or hex for disassembly) and uses the same MCStreamer/MCCodeEmitter stack **without** running ISel/RA. Use it to:

- Prove an encoding bug independent of codegen.  
- Round-trip `llc` asm through the assembler.  
- Disassemble a byte string while hacking encodings.

## JIT / JITLink

ORC JIT stack emits object buffers via MC and links in-memory (JITLink / RuntimeDyld). Same MCInst path; different consumer than writing `a.out`. Useful awareness when debugging “works with llc -filetype=obj + ld, fails in JIT” (usually reloc/model issues—still MC/object territory).

## Debug info and CFI are MC traffic too

DwarfDebug / CodeView and `.cfi_*` travel through streamers as labels, bytes, and relocs—not as MachineInstr arithmetic. PEI (Day 75) emitted CFI MIs / instructions that AsmPrinter prints; MC places them in `.eh_frame` / similar.

## Hands-on triad

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -filetype=asm -o add.s
llc add.ll -mtriple=x86_64-unknown-linux-gnu -filetype=obj -o add.o
llvm-mc -triple=x86_64-unknown-linux-gnu -filetype=obj add.s -o add.mc.o
llvm-objdump -d add.o add.mc.o
llvm-readobj -r add.o
```

## Extended check yourself

7. **Q:** Who lowers MI→MCInst?  
   **A:** AsmPrinter (target-specific).

8. **Q:** Who encodes bytes?  
   **A:** MCCodeEmitter (via object streamer).

9. **Q:** Text vs obj streamer?  
   **A:** MCAsmStreamer vs MCObjectStreamer family.

10. **Q:** TargetPassConfig schedule AsmPrinter like misched?  
    **A:** No—emission endpoint after the MF pipeline.

11. **Q:** Tool to assemble without llc codegen?  
    **A:** `llvm-mc`.

<!-- expanded -->
