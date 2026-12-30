# Day 115 Extra: Remarks and statistics examples

Related notes: [main Remarks note](Day-115-0-Remarks.md) · [deep dive](Day-115-1-Extra-Remarks-DeepDive.md)

## Diagram

```text
+----------------+     pass runs      +----------------------+
| source / IR    | -----------------> | decision             |
| loop, call     |                    | transform or decline |
+----------------+                    +----------+-----------+
                                                   |
                         +-------------------------+------------------------+
                         |                                                  |
                         v                                                  v
                +------------------+                              +------------------+
                | before IR        | -- changed? --> | after IR   |              |
                +------------------+                              +------------------+
                         |                                                  |
                         +----------------------+---------------------------+
                                                v
                                      +----------------------+
                                      | remark record        |
                                      | passed/missed/info  |
                                      +----------------------+
```

The before/after path shows what `-print-changed` can reveal.
The remark path explains a decision when the pass emits one.
There can be a missed remark with identical IR, or a changed IR result without a user-facing remark.
Statistics add an aggregate count beside this flow rather than replacing either observation.

## Example 1: Select vectorizer remarks

Create `loop.c`:

```c
void add(int *a, const int *b, int n) {
  for (int i = 0; i < n; ++i)
    a[i] += b[i];
}
```

Run:

```bash
clang -O2 -Rpass=loop-vectorize -Rpass-missed=loop-vectorize \
  -Rpass-analysis=loop-vectorize loop.c -c -o loop.o
```

**Expected result:** The compiler may print passed, missed, or analysis remarks for the loop vectorizer.
**Why:** Each flag selects a different remark kind from the same optimization remark machinery.
The exact message depends on target features, alias analysis, and cost modeling.
**Counterexample:** Using only `-Rpass` does not request missed remarks, so a declined vectorization may be silent.

## Example 2: Save an optimization record

```bash
clang -O2 -fsave-optimization-record loop.c -c -o loop.o
ls loop.*opt* 2>/dev/null || true
```

**Expected result:** A machine-readable optimization record is written in the configured output location, commonly with a YAML-like suffix.
**Why:** The driver serializes structured records so opt-viewer or llvm-opt-report can process them after compilation.
File naming and exact extension vary with toolchain configuration.
**Counterexample:** Reading a saved record as though it were final assembly loses its purpose; it records decisions, not machine instructions.

## Example 3: See pass scheduling

Generate IR using the study recipe:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes loop.c -o loop.ll
opt -passes='default<O2>' -debug-pass-manager -S loop.ll -o /dev/null
```

**Expected result:** The output traces pass-manager execution and nesting for the selected pipeline.
**Why:** This distinguishes “the pass did not run” from “the pass ran and declined an opportunity.”
The exact pipeline is revision- and target-dependent.
**Counterexample:** A pass trace alone does not guarantee that the pass changed IR or emitted a remark.

## Example 4: Print changed IR

```bash
opt -passes='default<O2>' -print-changed -S loop.ll -o /dev/null
```

**Expected result:** Passes that change IR can show before-and-after representations, subject to output settings.
**Why:** An IR diff provides evidence of mutation while remarks provide a reason or narrative.
This is particularly useful when a successful remark is absent or terse.
**Counterexample:** If no diff appears, do not conclude that no pass ran; unchanged passes can still execute and emit analysis output.

## Example 5: Request statistics

Use an assertions-enabled LLVM build:

```bash
opt -stats -passes='default<O2>' -disable-output loop.ll
```

**Expected result:** Supported `STATISTIC` counters are printed after the run.
**Why:** The statistics registry aggregates increments made by LLVM implementation code.
Counts are process- and pipeline-dependent, not explanations for individual loops.
**Counterexample:** A release build may print no useful counters or reject the option; that is a build configuration issue.

## Example 6: Separate a missed remark from a statistic

```bash
clang -O2 -Rpass-missed=loop-vectorize -fsave-optimization-record \
  loop.c -c -o loop.o
```

**Expected result:** A missed vectorization record may identify a loop and reason, while no `STATISTIC` total is shown by this command.
**Why:** Remarks are enabled through Clang diagnostic and record options; statistics require their own reporting path.
The two outputs can be enabled together but have different schemas and lifetimes.
**Counterexample:** Counting lines in terminal diagnostics is not a reliable substitute for a `STATISTIC` counter.

## Example 7: Narrow the pass filter

```bash
clang -O2 -Rpass='loop.*' -Rpass-missed='loop.*' \
  -Rpass-analysis='loop.*' loop.c -c -o loop.o
```

**Expected result:** Remarks from matching loop-related pass names are selected, while unrelated pass output is reduced.
**Why:** Filters are about the pass identifier attached to a remark, not necessarily the source function name.
Use the name shown in a record when a pattern appears not to match.
**Counterexample:** Filtering for a source-level spelling such as `add` can hide all remarks if the pass name is `loop-vectorize`.

## Example 8: Compare target-dependent results

```bash
clang -O2 -Rpass=loop-vectorize -Rpass-missed=loop-vectorize \
  -march=native loop.c -c -o native.o
clang -O2 -Rpass=loop-vectorize -Rpass-missed=loop-vectorize \
  -march=x86-64 loop.c -c -o baseline.o
```

**Expected result:** Remark decisions can differ because target features change vector costs and legal instruction choices.
**Why:** The optimization decision is not independent of the target machine model.
Keep the target options with the saved record when comparing experiments.
**Counterexample:** A different remark does not automatically mean the pass became nondeterministic.

## Example 9: Inspect a record with report tooling

After saving a record, try the tools installed with your LLVM distribution:

```bash
opt-viewer.py --help
llvm-opt-report --help
```

**Expected result:** At least one command may provide usage information; availability and options vary by installation.
**Why:** These tools consume optimization records and present them grouped by pass, function, or source location.
They are presentation layers over saved structured data.
**Counterexample:** If the scripts are absent, the compiler can still emit records; missing viewer tooling is not a failed optimization.

## Example 10: Correlate a source location carefully

```bash
clang -O2 -g -fsave-optimization-record -Rpass-missed=loop-vectorize \
  loop.c -c -o loop.o
```

**Expected result:** Records may contain source locations that a viewer can use to link remarks back to `loop.c`.
**Why:** Debug information and IR debug locations provide the correlation; the record does not invent a source location.
The displayed line and column are compiler-produced metadata.
**Counterexample:** Do not add a line number to a study note merely because a nearby source snippet looks similar.

## Example 11: Use a deliberately non-vector-friendly loop

Create `depend.c`:

```c
void dependent(int *a, int n) {
  for (int i = 1; i < n; ++i)
    a[i] = a[i - 1] + 1;
}
```

```bash
clang -O2 -Rpass=loop-vectorize -Rpass-missed=loop-vectorize \
  -Rpass-analysis=loop-vectorize depend.c -c -o depend.o
```

**Expected result:** A missed or analysis remark may explain a loop-carried dependence, though wording is version-dependent.
**Why:** The recurrence can limit legal independent vector lanes.
The result is a good test of diagnostic usefulness, not a promise about every target.
**Counterexample:** A compiler may transform or recognize the pattern differently, so absence of one exact message is not proof of incorrectness.
