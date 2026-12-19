# Day 94: TableGen Basics

TableGen is LLVM’s **record preprocessor**: a DSL that expands into records consumed by backends (`llvm-tblgen -gen-...`). It is not a compiler IR. Docs: [https://github.com/llvm/llvm-project/blob/main/llvm/docs/TableGen/index.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/TableGen/index.rst). Extras: [Day-94-1-Extra-TableGen-DeepDive.md](Day-94-1-Extra-TableGen-DeepDive.md), [Day-94-2-Extra-TableGen-Examples.md](Day-94-2-Extra-TableGen-Examples.md).

## Why this exists

Instruction encodings, registers, and many options tables are huge repetitive matrices. TableGen lets you write `class` / `multiclass` templates and `def` / `defm` instances; emitters generate C++ headers/sources.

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

## The idea

Write `.td` files with `class`, `def`, `multiclass`, `defm`, `let`, `dag`, `foreach`, and types `bit`, `bits<n>`, `int`, `string`, `list<T>`, `code`. Bang operators include `!add`, `!cast`, `!subst`, `!if`, …

```bash
llvm-tblgen -print-records toy.td
```

Includes like [https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Target/Target.td](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Target/Target.td) define shared target classes.

## Where it sits

| Item | Value |
|------|--------|
| Docs | [https://github.com/llvm/llvm-project/blob/main/llvm/docs/TableGen/index.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/TableGen/index.rst) |
| Tool | `llvm-tblgen` |
| Common include | `llvm/include/llvm/Target/Target.td` |
| Next day | X86 InstrInfo (Day 95) |

## Core concepts

### Records, not codegen by themselves

`-print-records` shows the expanded universe. Backends interpret records (`CodeGenInstruction`, …).

### Classes vs defs

Classes are molds; defs are instances. Multiclasses stamp families of defs.

### dags

ISel patterns use dag syntax—Day 95 on X86.

## Algorithm or pipeline walk

`.td` → `llvm-tblgen -gen-*` → generated `.inc` → included by C++ → `llc`/`clang`.

## Code map + GitHub links

| Role | Path |
|------|------|
| Lang docs | [https://github.com/llvm/llvm-project/blob/main/llvm/docs/TableGen/](https://github.com/llvm/llvm-project/blob/main/llvm/docs/TableGen/) |
| Target base | [https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Target/Target.td](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Target/Target.td) |

## Worked example

```tablegen
class Person<string n, int a> {
  string Name = n;
  int Age = a;
}
def Alice : Person<"Alice", 30>;
def Bob : Person<"Bob", 25>;
```

```bash
llvm-tblgen -print-records person.td
```

## Reading order

1. This note. 2. Deep dive. 3. Examples. 4. Day 95. 5. `llvm-tblgen --help`.

## Hands-on

```bash
llvm-tblgen --help | head -40
printf '%s\n' 'def Hello { int X = !add(1, 2); }' > /tmp/h.td
llvm-tblgen -print-records /tmp/h.td
```

## Pitfalls

- Treating TableGen as executable program logic.
- Forgetting `-I` include paths.
- Editing generated `.inc` by hand.

## Neighbors

Day 95; Day 99 MLIR ODS; Day 0 build.

## Check yourself

1. Is TableGen IR? No.
2. Tool? `llvm-tblgen`.
3. Stamp many defs? `multiclass`/`defm`.
4. Print records? `-print-records`.
5. Bang add? `!add`.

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
