# Day 94 Extra: TableGen — Deep Dive

Pair with [Day-94-0-TableGen.md](Day-94-0-TableGen.md).

## Diagram

```text
   X86InstrInfo.td
     class, def, dag
            |
            |  llvm-tblgen
            v
   X86GenInstrInfo.inc
   X86GenDAGISel.inc
   X86GenRegisterInfo.inc
            |
            |  #include from C++
            v
   the matcher and the instruction
   tables the backend compiles against

   edit the .td, not the .inc
```

TableGen reads `.td` files of classes and records and emits C++ tables. Instruction definitions, register classes, and DAG selection patterns are records. The generated `.inc` files are build products. A change to an instruction's encoding or its selection pattern belongs in the `.td` file, and the next build regenerates the tables.

## Multiclass / defm

```tablegen
multiclass BinOp<string opc> {
  def rr : SomeInst<!strconcat(opc, "rr"), ...>;
  def ri : SomeInst<!strconcat(opc, "ri"), ...>;
}
defm ADD : BinOp<"ADD">;
```

Day 95 uses this for rr/rm/ri forms.

## let and field overrides

`let Field = value in { ... }` scopes overrides when a few instructions differ from the class default.

## Bang operators worth memorizing

| Op | Role |
|----|------|
| `!add` / `!sub` | Arithmetic |
| `!cast` | Casts |
| `!subst` | String subst |
| `!if` | Conditional |
| `!listconcat` | List concat |

## How backends plug in

Each `-gen-foo` is a TableGen backend in C++. The `.td` author and backend author share a schema of expected class names/fields.

## Debugging records

When an instruction “doesn’t exist” in ISel, print records / search generated `.inc`. Often a Predicate filtered it out.

## Lab

Write a multiclass that stamps three defs, `-print-records`, confirm names. Add a `foreach` over a list of ints.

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
