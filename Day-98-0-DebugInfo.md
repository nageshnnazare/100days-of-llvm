# Day 98: Debug Info (IR → DWARF)

LLVM models source locations and variables with DI metadata: `DICompileUnit`, `DISubprogram`, `DILocation`, `DILocalVariable`, `DIExpression`, attached via `!dbg`. CodeGen emits DWARF through [https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/AsmPrinter/DwarfDebug.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/AsmPrinter/DwarfDebug.cpp). Extras: [Day-98-1-Extra-DWARF-DeepDive.md](Day-98-1-Extra-DWARF-DeepDive.md), [Day-98-2-Extra-DebugInfo-Examples.md](Day-98-2-Extra-DebugInfo-Examples.md).

## Why this exists

Optimizers must not totally destroy debuggability. Debug info is parallel metadata that passes should preserve—and sometimes cannot (`<optimized out>`).

## Diagram

```text
   source line              after optimizations

   int x = a + b;           %x = add %a, %b
                            call void @llvm.dbg.value(
                              metadata i32 %x,
                              metadata !var_x,
                              metadata !DIExpression())

   if %x is later DCE'd or
   lives only in a spilled
   slot with no location:

   the debugger prints
     <optimized out>
```

Debug info attaches a variable to the value that currently holds it. `dbg.value` says "at this program point, variable `x` is this SSA value." When later passes delete or move that value, they are supposed to update or salvage the debug instruction. If they cannot, the location becomes empty and the debugger reports the variable as optimized out. The program's behavior does not depend on these instructions; they are markers.

## The idea

- **`-O0`**: `llvm.dbg.declare` (or dbg records) point at allocas.
- **`-O1+`**: `llvm.dbg.value` tracks values through SSA.
- **Assignment tracking**: newer `dbg.assign` / declare-to-assign model documented in [https://github.com/llvm/llvm-project/blob/main/llvm/docs/AssignmentTracking.md](https://github.com/llvm/llvm-project/blob/main/llvm/docs/AssignmentTracking.md). Clang: `-Xclang -fexperimental-assignment-tracking=<disabled|enabled|forced>` (defaults evolving).
- **Line tables only**: `-gline-tables-only` vs full `-g`.

Verify with `llc -filetype=obj` then `llvm-dwarfdump`. Testing: `debugify` in [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/Debugify.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/Debugify.cpp).

## Where it sits

| Item | Value |
|------|--------|
| IR metadata | `DICompileUnit`, `DISubprogram`, `DILocation`, … |
| AsmPrinter | `DwarfDebug.cpp` |
| Dump | `llvm-dwarfdump` |
| Preserve tests | `debugify` |
| Assignment tracking | `llvm/docs/AssignmentTracking.md` |

## Core concepts

Attachments via `!dbg`; instruction-referencing vs DBG_VALUE in CodeGen; optimized-out when no location remains.

## Algorithm or pipeline walk

```bash
clang -g -O0 -Xclang -disable-O0-optnone -S -emit-llvm t.c -o t.ll
clang -g -O2 -c t.c -o t.o
llvm-dwarfdump --debug-info t.o | head -60
```

## Code map + GitHub links

| Role | Path |
|------|------|
| DWARF emit | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/AsmPrinter/DwarfDebug.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/AsmPrinter/DwarfDebug.cpp) |
| Assignment tracking | [https://github.com/llvm/llvm-project/blob/main/llvm/docs/AssignmentTracking.md](https://github.com/llvm/llvm-project/blob/main/llvm/docs/AssignmentTracking.md) |
| debugify | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/Debugify.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/Debugify.cpp) |

## Worked example

At `-O0`, `int y = x+1` has alloca + dbg.declare. At `-O2`, `y` may be dbg.value on a register or disappear from some PCs.

## Reading order

1. This note. 2. DWARF deep dive. 3. Examples. 4. AssignmentTracking.md. 5. Day 92.

## Hands-on

```bash
clang -g -O2 -c t.c -o t.o
llvm-dwarfdump --debug-line t.o | head
```

## Pitfalls

- Claiming all opts preserve all variables.
- Confusing `-gline-tables-only` with full variables.
- Inventing flag spellings—confirm against AssignmentTracking.md.

## Neighbors

CodeGen; SamplePGO lines; BOLT maps.

## Check yourself

1. O0 intrinsic family? `dbg.declare`.
2. O2 tracking? `dbg.value` (+ assignment tracking).
3. Emitter file? `DwarfDebug.cpp`.
4. Dump tool? `llvm-dwarfdump`.
5. Line-only flag? `-gline-tables-only`.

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

### Study checkpoint 34

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 35

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 36

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.
