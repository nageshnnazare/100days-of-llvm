# Day 90 Extra: CFI — Deep Dive

Pair with [Day-90-0-CFI.md](Day-90-0-CFI.md).

## Diagram

```text
   indirect call through a function pointer

     %fp = ...
     call %fp()

   CFI inserts a type check before the call:

     %ok = icmp eq ... %fp's type id, expected id
     br i1 %ok, label %call, label %trap
   call:
     call %fp()

   a call whose target was not compiled
   with a matching type id traps,
   instead of jumping to it

   Cross-DSO CFI uses a table shared
   across DSOs so the check still works
   when the target is in another library
```

Control-flow integrity checks that an indirect call only reaches a function of the expected type. Clang emits type-test intrinsics; LLVM lowers them to compares against tables in the binary. A mismatch traps. Cross-DSO CFI is this machinery extended across shared libraries. It is not an inliner and it does not change linkage.

## `LowerTypeTests.cpp`

Turns `llvm.type.test` into executable checks:

- Build sets of functions per type id under LTO.
- Emit jump tables or inline bit tests.
- Redirect address-taken uses to canonical entries when required.

Read with a tiny bitcode module that still has type tests (pre-lowering LTO temp).

## `CrossDSOCFI.cpp`

Handles the case where caller and callee live in different DSOs. This file is **not** about inlining. Old outlines that attached it to inline tips were wrong—keep it in the CFI chapter.

## Trap vs diagnostic

- Trap mode: minimal, fail closed.
- `-fno-sanitize-trap=cfi` (and related): may call diagnostic runtime in compiler-rt (ubsan family) to print a report before aborting.

## KCFI

`-fsanitize=kcfi` embeds a type hash and checks it at the callsite—favored by the Linux kernel. Lowering differs from classic userspace CFI jump tables. Mention it as a sibling scheme when talking to systems programmers.

## Interaction with pointers and assembly

Hand-written asm that calls through registers without respecting jump tables can break under CFI. `no_sanitize("cfi")` and careful attribute use appear in real codebases for this reason.

## Lab

Grep llvm tests for `LowerTypeTests` and run one lit test. Note FileCheck patterns for jump table symbols.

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
