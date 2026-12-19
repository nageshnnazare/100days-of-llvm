# Day 88 Extra: BOLT — Deep Dive

Pair with [Day-88-0-BOLT.md](Day-88-0-BOLT.md).

## Diagram

```text
   already-linked binary
   (functions laid out in .text
    in compile order)
            |
            |  perf samples
            v
          BOLT
            |
            +-- reorder hot functions together
            +-- reorder blocks inside a function
            +-- split cold blocks out of the hot body
            |
            v
   rewritten binary
   (same instructions, different layout)
```

BOLT rewrites a linked binary. It does not run on LLVM IR. Profile data tells it which functions and which blocks are hot, and it moves those together so instruction-cache and branch-predictor behavior improve. Because it runs after inlining and register allocation, it sees the layout the processor will actually execute. It cannot undo a bad inlining decision; the code is already machine code.

## `RewriteInstance` flow

[https://github.com/llvm/llvm-project/blob/main/bolt/lib/Rewrite/RewriteInstance.cpp](https://github.com/llvm/llvm-project/blob/main/bolt/lib/Rewrite/RewriteInstance.cpp) orchestrates: load binary → discover functions → attach profile → run BOLT passes → emit rewritten ELF. Read it like an `opt` pipeline driver, but for binaries.

## `BinaryFunction` / `BinaryBasicBlock`

[https://github.com/llvm/llvm-project/blob/main/bolt/lib/Core/BinaryFunction.cpp](https://github.com/llvm/llvm-project/blob/main/bolt/lib/Core/BinaryFunction.cpp) is the hub: disassembled instructions, CFG edges, profile counts, layout order. Passes mutate block order and split points more often than they rewrite arbitrary algorithms.

## Passes worth knowing by name

Scan `bolt/lib/Passes/` for reorder, split, frame opts, PLT optimizations, etc. You do not need every pass; know that BOLT is pass-structured.

## Instrumentation vs sampling

`--instrument` produces a binary that writes BOLT-friendly profiles when run. Sampling + `perf2bolt` avoids a special instrumented ship but needs `perf` permissions and stable addresses (prefer non-PIE caution / correct ASLR handling as docs describe).

## Limitations deep dive

- **Strip**: symbols help; some modes require more than a fully stripped bin.
- **Relocations**: needed to safely move code.
- **Exceptions / unwind**: must rewrite unwind tables correctly—BOLT does, but weird frames can block functions.
- **Indirect branches**: CFG recovery is heuristic-assisted.

## Relationship to linker `--cp` / section ordering

Linker plugins can order functions by profile too. BOLT still sees **block** layout inside functions after codegen, which linkers typically do not.

## Debug / tracking

Bolted binaries should keep a mapping back to pre-bolt addresses for profiling/debug (docs describe naming conventions like `.bolt` outputs and map files). Do not discard the pre-bolt bin if you need symbolication continuity.

## Lab

Read `bolt/docs` until you can name three llvm-bolt flags and what profile input they expect. Then open `RewriteInstance.cpp` and find where passes are registered/run.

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
