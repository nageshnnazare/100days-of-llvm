# Day 80 Extra: MC layer examples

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

## Example 1: filetype=asm

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -filetype=asm -o -
```

**Expected:** Human-readable `.text` assembly with `addl`/`leal`/`retq` (exact mnemonic varies).

## Example 2: filetype=obj + objdump

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -filetype=obj -o add.o
llvm-objdump -d --no-show-raw-insn add.o
```

**Expected:** Disassembly matching the asm opcodes at symbol `add`.

## Example 3: llvm-mc round-trip

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -filetype=asm -o add.s
llvm-mc -triple=x86_64-unknown-linux-gnu -filetype=obj add.s -o add.mc.o
llvm-objdump -d add.mc.o
```

**Expected:** Equivalent machine code to Example 2 for the function body (aside from possible assembler directive differences).

## Example 4: Relocations visible

```llvm
declare i32 @g(i32)
define i32 @f(i32 %x) {
  %r = call i32 @g(i32 %x)
  ret i32 %r
}
```

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -filetype=obj -o f.o
llvm-readobj -r f.o
```

**Expected:** Relocation toward `g` (e.g. R_X86_64_PLT32 / similar)—MC recorded a fixup for the call.

## Example 5 (counterexample): MC does not run mid-level IR opts

```bash
llvm-mc -triple=x86_64-unknown-linux-gnu -filetype=asm <<'EOF'
  .text
  addl %edi, %esi
  movl %esi, %eax
  retq
EOF
```

**Expected:** Assembles/prints what you wrote—**no** InstCombine, **no** SelectionDAG. **Counterexample** to “everything goes through opt/llc pipelines.” MC is emission/assembly, not IR optimization.

## Example 6: Compare InstPrinter path vs objdump

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -filetype=asm -o -
llc add.ll -mtriple=x86_64-unknown-linux-gnu -filetype=obj -o add.o
llvm-objdump -d --no-show-raw-insn add.o
```

**Expected:** Mnemonics agree on the function body; objdump shows addresses. Differences in directives/labels are normal.

## Example 7: PIC reloc flavor peek

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -relocation-model=pic -filetype=obj -o f.pic.o
llvm-readobj -r f.pic.o
```

**Expected:** Relocations appropriate to PIC (often PLT-related for external calls)—contrast with static when you rebuild without PIC.

## Example 8: Disassemble raw bytes with llvm-mc

```bash
echo '0x01 0xfe' | llvm-mc -disassemble -triple=x86_64-unknown-linux-gnu
```

**Expected:** Disassembly of `addl %edi, %esi` (bytes may map that way)—isolates MCDisassembler from llc.

## Example 9: Structure note—AsmPrinter not mid-list

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -debug-pass=Structure -o /dev/null 2>&1 \
  | rg -i 'AsmPrinter|Emit' | head
```

**Expected:** Emission-related passes appear at the end / in emit pathways—not beside early MachineLICM.

## Example 10: Absolute local branch may need no reloc

```llvm
define void @br(i1 %c) {
entry:
  br i1 %c, label %t, label %f
t:
  ret void
f:
  ret void
}
```

```bash
llc br.ll -mtriple=x86_64-unknown-linux-gnu -filetype=obj -o br.o
llvm-readobj -r br.o
```

**Expected:** Often few/no external relocs for local labels—fixups resolved inside the object; contrast with Example 4’s call to `g`.

## Example 11: filetype=asm directives peek

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -filetype=asm -o - | rg '\\.(text|globl|cfi_|p2align|size)' | head
```

**Expected:** Section/globl/CFI (and maybe align/size) directives from AsmPrinter/streamer—not from mid-level IR passes.

## Example 12: Help for llvm-mc

```bash
llvm-mc --help 2>&1 | rg -i 'filetype|disassemble|triple' | head
```

**Expected:** Confirms assembler/disassembler switches for local experiments.

## Example 13: Series endpoint

MC emission is the last stop after Days 74–79 late machine passes—AsmPrinter / MCStreamer / MCCodeEmitter turn final MIR into `.s` or `.o`.

<!-- expanded -->
