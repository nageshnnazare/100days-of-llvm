# Day 115: Remarks and statistics

Extras: [deep dive](Day-115-1-Extra-Remarks-DeepDive.md) · [examples](Day-115-2-Extra-Remarks-Examples.md)

## Why

An optimizer can change code without explaining why a transformation happened or was skipped.
Optimization remarks provide a user-facing account of profitable, missed, and analytical decisions.
Statistics provide aggregate counters that help LLVM developers measure how often an implementation path runs.
These mechanisms answer different questions and should not be treated as interchangeable logs.
Remarks can identify a function, pass, debug location, hotness, and a reason.
Statistics normally report a numeric count owned by a source file or pass implementation.

Clang exposes selected optimization remarks with `-Rpass`, `-Rpass-missed`, and `-Rpass-analysis`.
With `-fsave-optimization-record`, it can save a machine-readable record for later tooling.
The record can be YAML or a bitstream-backed format depending on the selected extension and toolchain support.
LLVM developers can additionally inspect pass changes and pass-manager tracing with `-print-changed` and `-debug-pass-manager`.

## Diagram

```text
+-------------+      invokes       +-------------------------+
| Clang / opt | ------------------> | optimization pass       |
| driver      |                     | e.g. loop/vector pass  |
+------+------+                     +------------+------------+
       |                                         |
       | diagnostic flags                        | ORE emits
       v                                         v
+-------------+      terminal output     +----------------------+
| -Rpass*     | <----------------------- | OptimizationRemark   |
+------+------+                         | success/missed/info  |
       |                                  +----------+-----------+
       | -fsave-optimization-record                  |
       v                                              v
+-------------+                             +--------------------+
| YAML or     | --------------------------> | opt-viewer or      |
| bitstream   |                             | llvm-opt-report    |
+-------------+                             +--------------------+

+----------------------+     -stats       +----------------------+
| STATISTIC counters   | ----------------> | aggregate report     |
| inside LLVM build    |                  | asserts-enabled use |
+----------------------+                  +----------------------+
```

A pass reports a remark through `OptimizationRemarkEmitter`, and the driver decides whether to print or save it.
The same decision stream can be consumed interactively or written for later visualization.
`STATISTIC` counters follow a separate aggregate path and are generally queried through `-stats`.
`-print-changed` and `-debug-pass-manager` observe pass execution and IR changes rather than replacing remarks.
The diagram therefore has two related but distinct observability branches.

## The idea

An optimization remark is structured diagnostic data, not merely a string printed by a pass.
The pass supplies a remark kind, a pass name, a function or location, and explanatory arguments.
The emitter applies enablement and filtering rules before forwarding the remark.
Clang maps command-line remark options to the LLVM remark infrastructure used by optimization passes.
A missed remark can explain a legality, profitability, cost-model, or unsupported-pattern decision.
An analysis remark can provide context without claiming that a transformation occurred.

The `OptimizationRemarkEmitter` interface keeps pass logic connected to the current function and analysis context.
Passes commonly construct a remark and stream key/value arguments into it.
The exact text is useful to humans, but structured fields make tools more robust than scraping prose.
Hotness information can be attached when profile data makes it available.

Statistics are intentionally simpler.
The `STATISTIC` macro declares a counter that is incremented in implementation code.
LLVM’s statistics machinery aggregates counters and prints them when requested.
In many configurations, statistics support is meaningful only in assertions-enabled builds.
A counter such as “number of eliminated instructions” is not an explanation of any one decision.

## Where in the pipeline

Optimization remarks arise while middle-end or backend passes analyze and transform IR.
Clang enables selected pass remarks while compiling source and can save records at the driver boundary.
`opt` can run passes directly and expose pass diagnostics in an IR-focused experiment.
The pass manager schedules passes; it does not itself invent the semantic reason in each remark.
`-debug-pass-manager` shows which passes execute and how they are nested.
`-print-changed` compares IR before and after passes and is useful when a remark needs context.

Statistics are collected while the relevant code executes.
The `-stats` option requests the aggregate report after the run in builds that support it.
A zero counter can mean a pass was not scheduled, its preconditions were absent, or the path was not taken.
It is not automatically evidence that an optimization is broken.

## Core concepts

**OptimizationRemarkEmitter.** The API passes use to create and emit structured optimization diagnostics.

**Passed remark.** A report that a transformation or optimization opportunity succeeded.

**Missed remark.** A report that an expected or considered transformation did not happen, with a reason.

**Analysis remark.** Context or analysis output that is not necessarily a success or failure.

**`-Rpass`.** Clang selection for successful optimization remarks.

**`-Rpass-missed`.** Clang selection for missed optimization remarks.

**`-Rpass-analysis`.** Clang selection for analysis remarks.

**Optimization record.** A saved YAML or bitstream representation for later tools.

**`STATISTIC`.** A macro-based aggregate counter in LLVM implementation code.

**`-stats`.** A request to print supported statistics, commonly useful with assertions-enabled builds.

**`-print-changed`.** Pass-manager output comparing IR before and after passes.

**`-debug-pass-manager`.** Pass scheduling and execution tracing, not a replacement for a semantic remark.

## Algorithm or walk

1. The driver parses remark flags and configures the optimization remark stream.
2. A pass obtains or constructs an `OptimizationRemarkEmitter` for its function.
3. The pass analyzes legality, cost, profitability, or a transformation opportunity.
4. It emits a passed, missed, or analysis remark with structured arguments.
5. The emitter applies filters such as pass name patterns and hotness settings.
6. Clang prints selected records using diagnostic formatting when `-Rpass*` is enabled.
7. If saving is requested, the handler serializes records to YAML or the supported bitstream record format.
8. A viewer or report generator reads the saved records and groups them by function, source location, and pass.
9. Independently, code guarded by `STATISTIC` increments counters as implementation paths execute.
10. At program termination or a requested reporting point, the statistics framework prints aggregate values.

The “pass considered something” event is not the same as “pass changed IR.”
A missed remark may be exactly what is needed to explain unchanged code.
Conversely, `-print-changed` proves an IR diff but may not state the user-facing reason.

## Code map

The central implementation is
[OptimizationRemarkEmitter.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/OptimizationRemarkEmitter.cpp).
It connects remark construction with analysis and diagnostic emission.
Pass implementations across LLVM use the emitter and define their own meaningful pass names and messages.
Search for `OptimizationRemarkEmitter`, `OptimizationRemarkMissed`, and `OptimizationRemarkAnalysis` to find callers.
Search for `STATISTIC(` to find counters and inspect where each counter is incremented.
The command-line drivers and remark libraries provide the serialization and presentation edges.

Use symbol names and pass names when following code.
Source line numbers move frequently as passes evolve, while an emitter call or counter declaration is a better landmark.
When a remark seems absent, inspect both the pass filter and whether the pass actually ran.

## Worked example

Consider a loop that the vectorizer cannot legally widen:

```c
void copy_or_add(int *dst, const int *src, int n) {
  for (int i = 0; i < n; ++i)
    dst[i] = src[i] + 1;
}
```

Compile with:

```bash
clang -O2 -Rpass=loop-vectorize -Rpass-missed=loop-vectorize \
  -Rpass-analysis=loop-vectorize copy.c -c -o copy.o
```

The terminal may contain a success, missed, or analysis diagnostic depending on target, alias information, and cost.
The exact wording is version- and target-dependent; the stable point is the selected pass and remark class.
If records are saved, a viewer can correlate the remark with source locations and hotness.
If no vectorizer remark appears, check that the pass-name filter matches the implementation’s pass name.

Now add:

```bash
clang -O2 -fsave-optimization-record copy.c -c -o copy.o
```

The output directory can contain a machine-readable optimization record beside the object or in the configured location.
That record is intended for tools, not for byte-for-byte comparison across all compiler versions.

## Hands-on

Generate clean front-end IR using the study recipe:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes copy.c -o copy.ll
opt -passes='default<O2>' -print-changed -S copy.ll -o /dev/null
opt -passes='default<O2>' -debug-pass-manager -S copy.ll -o /dev/null
```

Use `-print-changed` to ask which passes changed IR and `-debug-pass-manager` to ask which passes ran.
They answer different observability questions.
To request statistics, use an assertions-enabled LLVM build:

```bash
opt -stats -passes='default<O2>' -disable-output copy.ll
```

A release distribution may omit or limit useful statistics.
Treat an unavailable counter as a build-configuration limitation, not as a pass result.

## Pitfalls

Do not parse optimization remark prose as a stable API; use structured records where possible.
Do not assume `-Rpass` includes missed remarks; use `-Rpass-missed` explicitly.
Do not assume a missing remark proves a pass did not run; inspect pass-manager tracing and filters.
Do not interpret a statistic as a per-function explanation.
Do not expect `-stats` to work identically in every build, especially without assertions.
Do not confuse `-print-changed` with an optimization record; one shows diffs, the other stores decisions.
Do not promise an exact diagnostic sentence across LLVM releases or targets.
Do not attribute a remark to a source line invented from a source listing; use locations actually present in the record.

## Neighbors

The pass manager schedules and instruments pass execution.
Optimization analyses such as block frequency, alias analysis, and the vectorizer cost model supply facts a remark may report.
Debug locations connect records to source when front-end metadata exists.
`opt-viewer` and `llvm-opt-report` consume saved records for summaries and visual reports.
LLVM statistics are adjacent to, but conceptually separate from, remarks.
`-debug-pass-manager` and `-print-changed` are useful companions when a remark needs pipeline context.
Profile data can affect hotness and profitability, so it is another important neighbor.

## Check yourself (with answers)

1. Which flag asks Clang for missed optimization remarks?

   **Answer:** `-Rpass-missed`.

2. What does `OptimizationRemarkEmitter` provide?

   **Answer:** A structured way for passes to emit optimization, missed, and analysis remarks.

3. Does `-print-changed` explain every reason a pass declined?

   **Answer:** No. It shows IR changes; a missed remark may carry the reason.

4. What is the purpose of `-fsave-optimization-record`?

   **Answer:** Save machine-readable optimization records for later tools such as opt-viewer or llvm-opt-report.

5. Are `STATISTIC` counters per-instruction explanations?

   **Answer:** No. They are aggregate implementation counters.

6. Why can `-stats` be unavailable or unhelpful?

   **Answer:** Statistics support and counters depend on the build, commonly requiring assertions-enabled support.

7. What should you inspect when a requested remark is absent?

   **Answer:** Pass execution, pass-name filters, remark kind, optimization level, and relevant enablement.

8. Why can a vectorization remark differ between machines?

   **Answer:** Target features, cost models, profile data, alias facts, and LLVM version can differ.
