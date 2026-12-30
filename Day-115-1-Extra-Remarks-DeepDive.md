# Day 115 Extra: Remarks and statistics deep dive

Related notes: [main Remarks note](Day-115-0-Remarks.md) · [examples](Day-115-2-Extra-Remarks-Examples.md)

## Why this deserves a deeper look

The useful part of an optimization remark is its structured provenance.
A message such as “not vectorized” is only actionable when it names the pass, function, location, and reason.
The emitter also has to respect diagnostic filters without forcing every pass to implement output policy.
Statistics have a different lifecycle and can be compiled out or limited by build configuration.
This division keeps user diagnostics useful while giving developers low-cost aggregate instrumentation.

## Diagram

```text
                         +----------------------+
                         | pass decision        |
                         | legality / cost / IR  |
                         +-----------+----------+
                                     |
                   +-----------------+-----------------+
                   |                                   |
                   v                                   v
        +----------------------+             +----------------------+
        | OptimizationRemark   |             | STATISTIC counter    |
        | pass, kind, loc, args |             | named aggregate      |
        +----------+-----------+             +----------+-----------+
                   |                                   |
          +--------+--------+                          |
          |                 |                          v
          v                 v                 +----------------------+
   +-------------+   +-------------+           | -stats report        |
   | -Rpass*     |   | record       |           | build-dependent      |
   | diagnostic  |   | serializer   |           +----------------------+
   +-------------+   +------+------+ 
                                  |
                         +--------v---------+
                         | viewer/report    |
                         | grouping/filter  |
                         +------------------+
```

One pass decision can produce a structured remark and increment an aggregate counter.
Those outputs are related by execution but not by identity: one record explains a case, one counter totals cases.
The diagnostic branch can be printed immediately or serialized for later processing.
The statistics branch is usually summarized at process scope and does not preserve every location.
This diagram emphasizes observability fan-out rather than the compiler pipeline.

## Remark object anatomy

A remark has a pass name so filters and tools can associate it with an implementation.
Its kind distinguishes passed, missed, and analysis-oriented output.
It can carry a function name, debug location, hotness, and named arguments.
Arguments can include costs, thresholds, instruction descriptions, or a nested explanation.
The presentation layer turns those fields into terminal text or a saved record.
The semantic value comes from the fields, not from punctuation in the rendered sentence.

The emitter is commonly obtained from a function analysis manager.
That lets a pass use the current function and relevant analysis results without inventing global output plumbing.
The pass remains responsible for choosing a useful reason and not emitting noise for every internal branch.
The driver remains responsible for user-facing selection such as pass-name filters.

## Kinds and filters

`-Rpass` selects successful optimization remarks.
`-Rpass-missed` selects remarks that explain a missed opportunity.
`-Rpass-analysis` selects analysis remarks, which can be emitted without a transformation.
The filters accept pass-name patterns, so a user can narrow output to a family of passes.
An emitted record can still be suppressed if it does not match the requested kind or name.
This means “the pass emitted a remark” and “the terminal displayed a remark” are distinct events.

Hotness filtering can make output manageable on large programs.
When profile information is present, a remark can carry a hotness value or classification.
Without usable profile data, hotness may be absent or less informative.
Do not treat a missing hotness field as proof that a function is cold.

## Saved formats

Optimization records are designed to outlive one terminal invocation.
YAML is convenient for inspection and scripting, while a bitstream-backed representation can be more compact.
The record schema and supported extensions are toolchain details and can evolve.
`opt-viewer` and `llvm-opt-report` read records to produce grouped or visual reports.
A report tool may normalize fields, sort records, and link them to source locations.
Source correlation depends on debug information and front-end metadata being present.

Saved records should be treated as compiler-versioned artifacts.
A viewer from a different release may accept them, warn, or fail to understand newer fields.
Preserve the command line, target, profile inputs, and compiler version alongside a report for reproducibility.

## Statistics lifecycle

The `STATISTIC` macro declares a counter with a name and description.
Code increments it when a relevant implementation event occurs.
The statistics registry aggregates counters from components that participate in the process.
`-stats` requests a summary, generally after the compilation or `opt` run.
The report is useful for trends and tests, but it loses the individual causal context of each increment.

Assertions-enabled builds are especially important for many statistics workflows.
A distribution build can have statistics disabled, reduced, or configured differently.
An absent statistic is therefore not necessarily a zero count.
When comparing counts, use the same LLVM revision, build mode, target, input, and pass pipeline.

## Pass manager correlation

`-debug-pass-manager` reports pipeline nesting and pass execution.
It can show that a pass was skipped, invalidated, or run on a different IR unit than expected.
`-print-changed` shows before-and-after IR when a pass changes the representation.
Remarks add a semantic narrative, but only if the pass emits one and the filter admits it.
Together, these tools separate scheduling, transformation, and explanation.

For example, no vectorization remark plus no vectorizer in pass-manager output means a scheduling or pipeline issue.
No changed IR plus a missed remark means the pass ran and explained a decision.
Changed IR plus a passed remark gives both evidence and narrative.
Changed IR without a remark is possible and is not automatically a defect.

## Reading the implementation

Begin with
[OptimizationRemarkEmitter.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/OptimizationRemarkEmitter.cpp)
and identify how the emitter obtains analyses and forwards diagnostics.
Then find a concrete pass that constructs `OptimizationRemarkMissed` or `OptimizationRemarkAnalysis`.
Trace the named arguments into the serialized record and finally into a viewer.
For statistics, search the source tree for `STATISTIC(` and follow one counter from declaration to increment to report.
Use the pass and counter names as stable study landmarks.

The implementation has policy boundaries that are worth preserving in mental models.
Pass code supplies domain knowledge.
The emitter and handlers supply filtering and serialization.
The driver chooses command-line presentation.
The statistics framework aggregates independently.

## Investigation recipe

1. Compile with a narrow `-Rpass*` filter.
2. Save an optimization record for the same input.
3. Compare terminal output with the saved record’s fields.
4. Run the same pipeline with `-debug-pass-manager`.
5. Add `-print-changed` to identify actual IR mutations.
6. Repeat in an assertions-enabled build with `-stats`.

If the terminal and saved record disagree, check the output format, filter, and compiler version.
If the count and record count disagree, check whether the counter includes internal cases or multiple IR units.
Do not force these streams to match without reading what each one counts.

## Takeaways

Remarks are structured, filtered explanations of optimization decisions.
Statistics are aggregate counters and usually lack per-case provenance.
The pass manager and IR diff tools provide execution context that remarks alone cannot guarantee.
YAML and bitstream records support later tooling, but their schemas are versioned.
The most reliable diagnosis combines a remark, pass trace, IR diff, and reproducible build configuration.
