# Day 95: TableGen InstrInfo (X86 tour)

Walk [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86InstrInfo.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86InstrInfo.td) at **structure** level—not every instruction. See how `def ADD32rr`-style records gain patterns, formats, and encodings that feed ISel, MC, asm writer, and disassembler tables. Extras: [Day-95-1-Extra-X86InstrInfo-DeepDive.md](Day-95-1-Extra-X86InstrInfo-DeepDive.md), [Day-95-2-Extra-InstrInfo-Examples.md](Day-95-2-Extra-InstrInfo-Examples.md).

## Why this exists

Hand-writing matcher tables for thousands of X86 ops is impossible. TableGen records + emitters produce ISel matchers, encodings, assembly strings, and disassembler tables from descriptions split across `.td` files.

## Diagram

```text
   assembly                TableGen record

   addl %ecx, %eax         def ADD32rr : I<0x01, MRMSrcReg,
                             (outs GR32:$dst),
                             (ins GR32:$src1, GR32:$src2),
                             "addl\t{$src2, $dst|$dst, $src2}",
                             [(set GR32:$dst,
                                (add GR32:$src1, GR32:$src2))]>;

   the encoding prefix and opcode
   are fields of that record.
   The pattern in brackets is what
   instruction selection matches.
```

An instruction you see in assembly is one TableGen record: an encoding, an operand list, an assembly string, and usually a DAG pattern. Reading the record tells you both how the instruction is printed and which IR-level DAG node selects it. The record often lives in an included arithmetic `.td`, not only in `X86InstrInfo.td`. Search for the mnemonic.

## The idea

An instruction def roughly binds:

- **outs / ins** — operands (`GR32` from `X86RegisterInfo.td`)
- **pattern** — `(set GR32:$dst, (add GR32:$src1, GR32:$src2))`
- **encoding** — format classes in `X86InstrFormats.td`, prefixes, opcodes, `TSFlags`
- **asm string** — asm writer text

`multiclass` stamps rr/rm/mr/ri forms. `Pat` fragments help address modes. Scheduling models live in `X86Schedule.td`—know they exist.

## Where it sits

| Item | Value |
|------|--------|
| Main | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86InstrInfo.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86InstrInfo.td) |
| Formats | `X86InstrFormats.td` |
| Registers | `X86RegisterInfo.td` |
| Sched | `X86Schedule.td` |
| Emitters | `llvm-tblgen -gen-dag-isel`, `-gen-asm-writer`, `-gen-disassembler`, … |

## Core concepts

### Pattern → ISel

The pattern dag is what SelectionDAG ISel matches. Complex addressing uses PatFrags.

### Formats → bytes

Format classes know ModRM/SIB/imm layouts.

### Multiclass explosion

One logical ADD becomes many defs: width × form × variants.

## Algorithm or pipeline walk

Edit `.td` → rebuild `llc` (tblgen runs) → new matcher/encoding → lit tests.

## Code map + GitHub links

| Role | Path |
|------|------|
| InstrInfo | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86InstrInfo.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86InstrInfo.td) |
| Formats | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86InstrFormats.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86InstrFormats.td) |
| Regs | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86RegisterInfo.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86RegisterInfo.td) |

## Worked example

```bash
rg -n "def ADD32rr" llvm/lib/Target/X86/
```

Follow the hit (often under arithmetic `.td` includes). Read outs/ins/pattern/format bases.

## Reading order

1. This map. 2. Deep dive. 3. Examples. 4. Day 94. 5. A tiny `llc` test.

## Hands-on

```bash
rg -n "def ADD32rr" llvm/lib/Target/X86/
rg -n "^multiclass" llvm/lib/Target/X86/X86InstrArithmetic.td | head
```

## Pitfalls

- Reading only `X86InstrInfo.td` when defs live in includes.
- Editing `.inc` outputs.
- Confusing asm strings with ISel patterns.

## Neighbors

Day 94; earlier ISel days; Day 99 ODS analogy.

## Check yourself

1. X86 InstrInfo tree? `llvm/lib/Target/X86/*.td`.
2. 32-bit GPR class? `GR32`.
3. Stamps rr/ri? `multiclass`.
4. Formats file? `X86InstrFormats.td`.
5. Find one inst? `rg -n 'def ADD32rr'`.

### Study checkpoint 1

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 2

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 3

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 4

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 5

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 6

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 7

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 8

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 9

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 10

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 11

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 12

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 13

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 14

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 15

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 16

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 17

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 18

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 19

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 20

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 21

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 22

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 23

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 24

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 25

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 26

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 27

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 28

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 29

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 30

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 31

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 32

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 33

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.
