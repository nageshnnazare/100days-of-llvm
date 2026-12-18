# Day 80 Extra: MC layer deep dive

## Diagram

```text
   MachineInstr                 MCInst / object file

   $eax = ADD32rr $eax, $ecx    encoding bytes
                                01 C8
                                |
                                v
                          +------------------+
                          | MCCodeEmitter    |  bytes
                          | MCAsmStreamer    |  "addl %ecx, %eax"
                          | MCObjectStreamer |  .text section
                          +------------------+
                                |
                                v
                          relocatable .o
                          (symbols, relocations, EH frame)
```

The MC layer turns machine instructions into bytes or into assembly text. `MCInst` is the instruction as the assembler sees it: opcode plus immediate operands, no virtual registers. The object streamer writes sections, relocations, and unwind information. `llc -filetype=obj` takes this path. A `.s` file is the same instructions through the assembly streamer instead of the object streamer.

## 1. AsmPrinter responsibilities beyond instructions

Emits constant pools, jump tables, global ctors, debug info (via DwarfDebug / CodeView), CFI, and remarks sections. Instruction lowering is only one part.

## 2. Target AsmPrinter

`X86AsmPrinter` custom-lowers certain pseudos and prints operand syntax. Some MIs expand to multiple MCInsts (e.g., certain ENDBR / NOP pads / macros).

## 3. MCExpr and symbols

Relocatable operands are `MCExpr` trees referencing `MCSymbol`s. The object streamer records fixups; the linker/loader patches.

## 4. Relaxation

A short Jcc might not reach; MCAsmBackend relaxes to a longer form, shifting subsequent offsets—may need multiple rounds. Assembler and compiler share this logic when emitting objs.

## 5. Fragment streams

Object streamers use fragments (data, align, fixup-containing inst fragments) for efficient layout. Understanding fragments helps when debugging weird section sizes.

## 6. llvm-mc modes

```bash
llvm-mc -triple=x86_64 -filetype=asm input.s      # parse/print
llvm-mc -triple=x86_64 -filetype=obj input.s -o t.o
llvm-mc -disassemble -triple=x86_64 < bytes.txt
```

Useful to isolate assembler bugs from codegen bugs.

## 7. TableGen path for encoding

Instr formats in .td describe opcode bytes, ModRM forms, etc. CodeEmitterGen emits huge switch/tables. When an instruction encodes wrong, check .td encoding fields first.

## 8. JIT vs file

RuntimeDyld / JITLink consume object-like bytes from MC emission without writing ELF to disk—same MCInst pipeline.

## 9. Disassembler twin

`MCDisassembler` inverts CodeEmitter; mismatches mean .td encoding bugs. llvm-objdump uses it.

## 10. End of the codegen series arc

Days 59–80 walked SelectionDAG/GlobalISel → MIR → RA → late machine → MC. For a new instruction, you typically touch .td (patterns + encoding), lowering, and tests at MIR and MC layers.

## 11. AsmPrinter pass registration

AsmPrinter is created as part of target machine setup / addPassesToEmitFile pathways—not as a random mid-pipeline TargetPassConfig opt. When teaching pass lists, expect machine passes first, then emission.

## 12. Pseudo expansion at emission

Some MIs remain pseudo until AsmPrinter expands them to real MCInsts (or multiple). If `-stop-before=asm-printer` still shows a pseudo, that’s OK—emission lowers it. Don’t confuse with ISel pseudos eliminated earlier.

## 13. MCOperand kinds

Registers, immediates, expressions (symbols + addends), subregs as lowering dictates. Relocatable call targets are expressions, not raw integers, until link/load.

## 14. Section switching

Streamer `switchSection` creates `.text` / `.data` / `.rodata` / cold sections. Placement/hot-cold neighbors (Day 78) may have marked cold; MC still emits the bytes into whichever section AsmPrinter selects.

## 15. Alignment and nops

`.p2align` becomes align fragments; backends may pad with NOPs. This is MC layout, not MachineScheduler.

## 16. Compact unwind / EH flavors

Mach-O compact unwind vs DWARF EH frames are object-format policies in MC/object writers. Same MIR CFI inputs can become different object artifacts per triple.

## 17. Disassembler round-trip tests

In-tree MC tests often assemble then disassemble expecting stable text. When adding an instruction, add MC encoding tests *and* CodeGen tests—Day 80 is why both exist.

## 18. Endianness and reloc models

`PIC` vs `static` vs `PIE` changes reloc kinds (`R_X86_64_PLT32` vs others). MC records what AsmPrinter/lowering requested given the `TargetMachine` reloc model.

## 19. Filetypes beyond asm/obj

`llc -filetype=` also supports null / other experimental modes depending on build. Focus on `asm` and `obj` for this day.

## 20. Common bug classes

| Symptom | Likely layer |
|---------|--------------|
| Wrong mnemonic text | AsmPrinter print / InstPrinter |
| Wrong bytes | MCCodeEmitter / .td encoding |
| Missing reloc | Fixup not recorded / wrong MCExpr |
| Infinite relax | Backend relax bug |
| Works in .s, fails link | Reloc model / symbol linkage |

## 21. Study checklist

1. `filetype=asm` vs `obj` on one function.  
2. `llvm-mc` round-trip.  
3. `llvm-readobj -r` on a call.  
4. Skim X86MCCodeEmitter + generated inc (don’t memorize).  
5. Recite AsmPrinter / MCStreamer / MCCodeEmitter roles.

## 22. Glossary

| Name | Role |
|------|------|
| MCInst | Target opcode + MC operands |
| MCStreamer | Emit API |
| MCCodeEmitter | Bytes + fixups |
| MCAsmBackend | Relax / finish |
| ObjectWriter | File format |

## 23. Series coda

Days 59–80: legalize → select → MIR → RA → PEI → late MI opts → **MC**. New instructions usually need .td patterns, lowering, and MC encoding tests together.

## 24. Takeaway

Emission is a layered handoff—**AsmPrinter** lowers MIR, **MCStreamer** chooses text vs object shape, **MCCodeEmitter** encodes bytes—shared with `llvm-mc` and JITs.

## 25. InstPrinter vs CodeEmitter

**InstPrinter** turns MCInst into human syntax for asm streamers / objdump. **MCCodeEmitter** turns MCInst into bytes. They must agree on the meaning of each opcode, but they are separate tables/paths—hence “prints fine, encodes wrong” bugs.

## 26. Operand print methods

Targets customize how memory operands print (`(%rip)`, scaled indexes). AsmParser must parse what InstPrinter prints for round-trips—assembler syntax is part of the MC contract.

## 27. Relaxation iteration bounds

Backends guard against non-convergence when relaxing. If you hit relax-related assertions while hacking encodings, check whether instruction sizes flip-flop as symbols move.

## 28. COFF vs ELF vs Mach-O streamers

[MCELFStreamer](https://github.com/llvm/llvm-project/blob/main/llvm/lib/MC/MCELFStreamer.cpp), Mach-O, and COFF streamers share the MCStreamer API but differ in symbols, sections, and unwind. Triple selection picks the streamer—same AsmPrinter call sites.

## 29. Absolute vs relative fixups

Some fixups resolve completely at assemble time (same-section local labels after relax); others must become relocations. Understanding which is which explains when `llvm-readobj -r` is empty for a tiny TU.

## 30. Debug line programs

`.loc` / line tables are also streamer traffic. Codegen bugs vs MC bugs flip when line info is wrong but bytes are right—or the reverse.

## 31. Testing strategy for a new opcode

1. MC encode/decode tests.  
2. AsmParser round-trip.  
3. CodeGen lit test with FileCheck on asm.  
4. Optional objdump checks for bytes.  

Skipping (1) is how encoding bugs ship.

## 32. Study extension

Trace one `call` from X86AsmPrinter lowering → MCInst → fixup kind → `llvm-readobj -r` line. That single path connects Days 75–80 better than rereading diagrams.

## 33. Takeaway

Keep **AsmPrinter / MCStreamer / MCCodeEmitter / InstPrinter** roles distinct; use `llvm-mc` to isolate assembler/encoding from the rest of CodeGen.

<!-- expanded -->
