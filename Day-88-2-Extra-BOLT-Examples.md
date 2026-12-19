# Day 88 Extra: BOLT — Examples

Main: [Day-88-0-BOLT.md](Day-88-0-BOLT.md).

---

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

## Example 1: Help / tool presence

### Commands

```bash
llvm-bolt --help | head -20
```

### Expected result

Option list including data/profile and reorder flags.

### Why it fires

BOLT tools installed in your LLVM build.

### Counterexample

Empty PATH without bolt build → command not found.

---

## Example 2: perf2bolt sketch (Linux)

### Commands

```bash
perf record -o perf.data ./app
# perf2bolt -p perf.data -o app.fdata ./app
```

### Expected result

An `.fdata` (or equivalent) profile file for llvm-bolt.

### Why it fires

Address samples mapped onto the binary.

### Counterexample

Wrong binary than the one profiled → nonsense layout.

---

## Example 3: llvm-bolt rewrite sketch

### Commands

```bash
llvm-bolt ./app -o app.bolt -data=app.fdata -reorder-blocks=ext-tsp
```

### Expected result

New ELF `app.bolt` with reordered code.

### Why it fires

Profile-guided block layout.

### Counterexample

Running without `-data` when you intended profiled opts → limited/default behavior.

---

## Example 4: Instrumentation mode awareness

### Commands

```bash
llvm-bolt --help | grep -i instrument
```

### Expected result

Instrument-related options listed.

### Why it fires

BOLT can gather its own profiles.

### Counterexample

Leaving an instrumented binary in production permanently without need.

---

## Example 5: Not a substitute for LTO

### Commands

```bash
true  # conceptual: compare clang -flto binary vs bolted no-lto binary on inlining-sensitive code
```

### Expected result

BOLT will not create cross-module inlines LTO would.

### Why it fires

Different optimization layers.

### Counterexample

Skipping LTO because BOLT exists.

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
