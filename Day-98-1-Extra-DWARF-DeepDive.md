# Day 98 Extra: DWARF — Deep Dive

Pair with [Day-98-0-DebugInfo.md](Day-98-0-DebugInfo.md) and [Day-98-2-Extra-DebugInfo-Examples.md](Day-98-2-Extra-DebugInfo-Examples.md).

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

## Sections you will dump

| Section | Role |
|---------|------|
| `.debug_info` | DIEs for types/functions/vars |
| `.debug_line` | Line program |
| `.debug_loclists` / loc | Variable locations across PC ranges |

`llvm-dwarfdump` is the microscope after `clang -g -c` or `llc -filetype=obj`.

## Assignment tracking

Read [https://github.com/llvm/llvm-project/blob/main/llvm/docs/AssignmentTracking.md](https://github.com/llvm/llvm-project/blob/main/llvm/docs/AssignmentTracking.md). The design tracks stores to variables more accurately through opts via `dbg.assign` and related records. Clang flag form: `-Xclang -fexperimental-assignment-tracking=<disabled|enabled|forced>`. Defaults have been moving—trust that doc for your tree rather than blog posts.

When enabled, Clang asks LLVM to run `declare-to-assign`, which converts conventional debug records and sets module flag `debug-info-assignment-tracking`.

## debugify

`Debugify` in [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/Debugify.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/Debugify.cpp) plants artificial debug info, runs a pass, and checks preservation. Used heavily in LLVM’s own testing of mid-end passes. Related tooling searches often mention original-DI preservation checks in the test suite.

## Instruction referencing vs DBG_VALUE

Some backends prefer referencing the producing instruction instead of emitting many DBG_VALUE motions as values move. Both aim to describe where a variable lives across PC ranges. Know both names exist when reading CodeGen debug logs.

## From IR to object

1. Frontend attaches DI metadata / dbg records.
2. Opts attempt to keep them coherent (imperfect).
3. `DwarfDebug.cpp` lowers surviving info into DWARF sections.
4. Debugger reads DWARF; missing locations become `<optimized out>`.

## Lab

Compile one function `-g -O0` and `-g -O2`, `llvm-dwarfdump` both, and compare whether local `y` still has a location at the return PC. Write one sentence on what was lost and whether that loss is acceptable.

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
