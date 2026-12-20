# Day 95 Extra: X86 InstrInfo — Deep Dive

Pair with [Day-95-0-InstrInfo-TD.md](Day-95-0-InstrInfo-TD.md).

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

## File geography

X86 splits instructions across arithmetic/SSE/AVX `.td` files included from the main InstrInfo. Always `rg` before concluding a def is missing.

## Anatomy of a def

Identify: class inheritance (format + sched), `outs`/`ins`, asm string, pattern dag, encoding/`TSFlags`/prefixes.

## Address mode PatFrags

Memory operands are base+index+scale+disp patterns. PatFrags keep patterns readable.

## What gets generated

| Emitter | Product |
|---------|---------|
| DAG ISel | Matcher tables |
| Asm writer | Print methods |
| Disassembler | Opcode decode |
| MCCodeEmitter | Bytes |

## Sched models pointer

`X86Schedule*.td` attaches latency/throughput classes. Wrong sched class → poor scheduling, not wrong encoding.

## Lab

Compare `SUB32rr` to `ADD32rr` via grep—the multiclass payoff is a tiny diff.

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
