# Day 95 Extra: InstrInfo — Examples

Main: [Day-95-0-InstrInfo-TD.md](Day-95-0-InstrInfo-TD.md).

---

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

## Example 1: Locate ADD32rr

### Commands

```bash
rg -n "def ADD32rr" llvm/lib/Target/X86/
```

### Expected result

File/line of the def.

### Why it fires

Instructions live in `.td`.

### Counterexample

Searching only build `.inc`.

---

## Example 2: Find GR32

### Commands

```bash
rg -n "def GR32" llvm/lib/Target/X86/X86RegisterInfo.td
```

### Expected result

Register class definition.

### Why it fires

Operand classes from RegisterInfo.td.

### Counterexample

Assuming GR32 is hand-written C++ only.

---

## Example 3: Formats skim

### Commands

```bash
head -80 llvm/lib/Target/X86/X86InstrFormats.td
```

### Expected result

Format class hierarchy.

### Why it fires

Encoding templates centralized.

### Counterexample

Raw ModRM in every def.

---

## Example 4: Multiclass search

### Commands

```bash
rg -n "^multiclass" llvm/lib/Target/X86/X86InstrArithmetic.td | head
```

### Expected result

List of multiclasses.

### Why it fires

Form explosion pattern.

### Counterexample

One def per mnemonic total—false.

---

## Example 5: llc uses tables

### Commands

```bash
echo 'define i32 @f(i32 %x, i32 %y) { %r = add i32 %x, %y; ret i32 %r }' | llc -march=x86-64 -filetype=asm -o - 2>/dev/null | head
```

### Expected result

Asm with an add-like inst.

### Why it fires

Patterns connect to IR add.

### Counterexample

Expecting TableGen to change without rebuild.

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
