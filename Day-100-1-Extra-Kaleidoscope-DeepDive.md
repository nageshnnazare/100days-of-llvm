# Day 100 Extra: Reading Kaleidoscope

Companion to [Day-100-0-Full-Pipeline.md](Day-100-0-Full-Pipeline.md). Tutorial text: [MyFirstLanguageFrontend](https://github.com/llvm/llvm-project/tree/main/llvm/docs/tutorial/MyFirstLanguageFrontend). Code: [llvm/examples/Kaleidoscope](https://github.com/llvm/llvm-project/tree/main/llvm/examples/Kaleidoscope).

The chapters have been updated over the years. If a chapter still mentions MCJIT, translate it to the ORC API from Day 97 (`LLJIT`). The idea of the chapter did not change.

---

## Diagram

```text
   int f(int n) {
     int s = 0;
     for (int i = 0; i < n; ++i) s += i;
     return s;
   }

   clang -O0-ish IR     mem2reg/SROA     loop passes      ISel / RA
   alloca s, alloca i   phi for s and i  canonical loop   ADD, registers
        |                    |            maybe closed     prologue
        v                    v            form             |
   Day 3, 5, 6          Day 4, 5       Day 21-35        Day 61-80

   one function, read at each stage,
   and name the pass that made the
   change you are looking at
```

The capstone is one function walked through the pipeline these days covered. Early IR is allocas. After SSA construction it is phis. Loop passes rewrite the recurrence. Code generation turns the IR into machine instructions and registers. When something disappeared, the earlier day that owns that transform is the place to look.

## Chapter 3 — IR generation

`IRBuilder` creates instructions. Constants go through the folder (Day 1), so `1+2` in the language may never produce an `add` instruction if both sides are constant expressions the builder sees. That surprises people who want to "see the add". Emit a function of two parameters instead.

There is one basic block per function at this point. No phis. That is why the language has no `if` yet.

## Chapter 4 — JIT

This is Day 97. The chapter's `TheJIT` class wraps an execution session. When you update the code, keep:

- `InitializeNativeTarget` and the asm printer,
- a `ThreadSafeModule` with its own context,
- `lookup` of the mangled name,
- a generator for process symbols if you call `putchard` or `printf`.

The tutorial's function-pass manager that runs a small pipeline before JIT'ing is the Day 0 pipeline, shortened. Adding `instcombine` there is the moment the language gets optimizations "for free".

## Chapter 5 — control flow

You emit `icmp`, `br`, and phis. The phi's incoming values are filled when the predecessor blocks are finished. Compare this to Day 5: mem2reg computes where the phis go. Kaleidoscope knows, because the grammar says where the join is (the merge block after `if`). A frontend that emits allocas for every mutable variable never writes this phi code. Chapter 7 switches to that style and then calls `PromoteMemToReg`. Both are valid. The alloca style is what Clang does (Day 92). The explicit-phi style is what you do when the language is already SSA.

## Chapter 7 — mutable variables

The tutorial introduces an alloca per variable and a store on assignment, then runs mem2reg. Read `PromoteMemToReg` afterward (Day 5) and confirm the phis you would have written by hand are the ones the promoter inserted. That is the payoff of the hundred days: the tutorial's "magic" call is a file you have read.

## Chapter 8 — debug info

`DIBuilder` creates the compile unit, the function, and the locations. Compare the metadata in the Kaleidoscope output with Day 98's `hello.ll`. The nodes are the same nodes. Clang's `CGDebugInfo` is a larger `DIBuilder` driver, not a different format.

## What to skip in the tutorial

The object-oriented kaleidoscope chapters (9 and beyond, in some versions) and the libc++-style sections are optional. They do not teach a new LLVM subsystem. Finish 3, 4, 5, and 7.

## A way to read without drowning

Build only the chapter you are on (`Kaleidoscope-Ch4` or whatever the CMake target is named in `llvm/examples/Kaleidoscope`). Feed it:

```text
def add(x y) x+y;
add(20, 22);
```

Then dump IR before the JIT (`TheModule->print` or `-emit-llvm` if the chapter has a flag). You want to see the function. Execution is the second check. If the IR is wrong, do not debug the JIT.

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
