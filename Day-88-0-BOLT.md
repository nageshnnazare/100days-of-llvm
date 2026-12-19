# Day 88: BOLT (Binary Optimization and Layout Tool)

BOLT is a **post-link** optimizer in the `bolt` subproject. It reads a linked ELF binary plus a profile, disassembles into `BinaryFunction` / `BinaryBasicBlock`, reorders code, and rewrites a faster binary. It complements PGO/LTO—it does not replace them. Extras: [Day-88-1-Extra-BOLT-DeepDive.md](Day-88-1-Extra-BOLT-DeepDive.md), [Day-88-2-Extra-BOLT-Examples.md](Day-88-2-Extra-BOLT-Examples.md).

## Why this exists

Even after PGO + LTO, the **final layout** of a large binary can be poor for i-cache and i-TLB: hot functions far apart, hot blocks with cold fallthroughs, huge functions mixing rare error paths. The linker’s view is coarser than BOLT’s block-level profile-guided layout. BOLT operates on the linked image you actually run (including the library pieces you choose to bolt).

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

## The idea

1. Build a high-quality binary (ideally already PGO/LTO).
2. Collect a profile: `perf` → `perf2bolt`, or BOLT instrumentation (`llvm-bolt --instrument`).
3. Run `llvm-bolt` to rewrite: function reorder, block reorder, splitting, optional ICF / peepholes.
4. Ship the bolted binary; keep the original for debug mappings as docs recommend.

Entry reader: [https://github.com/llvm/llvm-project/blob/main/bolt/lib/Rewrite/RewriteInstance.cpp](https://github.com/llvm/llvm-project/blob/main/bolt/lib/Rewrite/RewriteInstance.cpp). Core IR-like structures: [https://github.com/llvm/llvm-project/blob/main/bolt/lib/Core/BinaryFunction.cpp](https://github.com/llvm/llvm-project/blob/main/bolt/lib/Core/BinaryFunction.cpp).

## Where it sits (tools and pass names)

| Item | Value |
|------|--------|
| Tool | `llvm-bolt` |
| Profile | `perf2bolt`, or `llvm-bolt --instrument` |
| Core | `BinaryFunction`, `BinaryBasicBlock` |
| Rewrite driver | `RewriteInstance.cpp` |
| Docs | [https://github.com/llvm/llvm-project/blob/main/bolt/docs/](https://github.com/llvm/llvm-project/blob/main/bolt/docs/) |
| Tree | `bolt/` under llvm-project |

BOLT is **after** compile and link. Clang flags from Days 81–87 still matter for the input binary’s quality.

## Core concepts

### Disassemble to BinaryFunction

BOLT reconstructs CFG-like structures from machine code using relocations and heuristics. Functions without enough information (hand-written asm, some JIT, heavily stripped) are harder or skipped.

### Layout optimizations

- Reorder functions so hot callers/callees are close.
- Reorder blocks for hot fallthrough.
- Split cold blocks/functions to shrink the hot working set.
- Optional identical code folding and limited peepholes.

### Profiles

Sampling profiles attribute counts to addresses; BOLT maps them onto `BinaryBasicBlock`. Instrumentation mode inserts counters into a temporary binary when sampling is inconvenient.

### Complementary, not competing

PGO teaches the compiler; BOLT teaches the final layout. Best results usually stack: LTO+PGO build → BOLT.

## Algorithm or pipeline walk

```bash
# After building ./app
perf record -e cycles:u -o perf.data ./app ...
perf2bolt -p perf.data -o app.fdata ./app
llvm-bolt ./app -o app.bolt -data=app.fdata -reorder-blocks=ext-tsp -reorder-functions=hfsort -split-functions
```

Exact flags evolve—read `llvm-bolt --help` and `bolt/docs`.

## Code map + GitHub links

| Role | Path |
|------|------|
| Rewrite entry | [https://github.com/llvm/llvm-project/blob/main/bolt/lib/Rewrite/RewriteInstance.cpp](https://github.com/llvm/llvm-project/blob/main/bolt/lib/Rewrite/RewriteInstance.cpp) |
| BinaryFunction | [https://github.com/llvm/llvm-project/blob/main/bolt/lib/Core/BinaryFunction.cpp](https://github.com/llvm/llvm-project/blob/main/bolt/lib/Core/BinaryFunction.cpp) |
| Docs | [https://github.com/llvm/llvm-project/blob/main/bolt/docs/](https://github.com/llvm/llvm-project/blob/main/bolt/docs/) |

## Worked example

A server binary with hot request path scattered across megabytes of `.text` sees reduced i-cache misses after function+block reordering guided by a production `perf` profile. Microbenchmarks may show modest gains; large apps often show clearer wins.

## Reading order

1. This note. 2. Day-88-1. 3. Day-88-2. 4. `bolt/docs` quickstart. 5. Skim `RewriteInstance.cpp` setup path.

## Hands-on

```bash
llvm-bolt --help | head -40
# On a small ELF (Linux):
# llvm-bolt ./app -o ./app.bolt -data=app.fdata
```

macOS readers: study docs/tests; BOLT’s primary production target is ELF.

## Pitfalls

- Stripped binaries without relocation info.
- JIT / self-modifying code.
- Hand asm without unwind/reloc coverage.
- Bolting without a representative profile.
- Expecting BOLT to invent inlining that LTO missed—it is mainly layout (+ limited opts).

## Neighbors

PGO/LTO days; Day 100 pipeline; sanitizers may interact—usually bolt release bins.

## Check yourself

1. Pre- or post-link? Post-link.
2. Tool name? `llvm-bolt`.
3. Core classes? `BinaryFunction` / `BinaryBasicBlock`.
4. Profile paths? `perf2bolt` or `--instrument`.
5. Replace PGO? No—complementary.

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
