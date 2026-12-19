# Day 86 Extra: Sample Profile — Deep Dive

Pair with [Day-86-0-SamplePGO.md](Day-86-0-SamplePGO.md) and [Day-86-2-Extra-SamplePGO-Examples.md](Day-86-2-Extra-SamplePGO-Examples.md).

## Diagram

```text
   production binary, no counters
        |
        |  perf record / AutoFDO
        v
   sample profile
     @foo:total:1000
     0: 10
     4: 900          <-- this offset was hot
     12: 2

   compiler matches offsets back
   to IR lines using debug info
   or pseudo-probes, then sets
   the same !prof weights PGO would
```

Sample PGO does not instrument. A sampling profiler records which instructions were running. The compiler maps those addresses back onto IR using debug locations or pseudo-probes and turns the samples into the same branch-weight metadata as instrumentation PGO. The mapping is approximate: an instruction with no samples is "cold," not "never executed."

## Pass responsibilities

[SampleProfile.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp) roughly:

1. Load the sample profile file.
2. For each function, find matching profile records (name + probe/line mapping).
3. Annotate entry counts and distribute samples onto branches.
4. Optionally drive guided inlining using callsite samples in the profile tree.
5. Handle stale/fuzzy matches when configured.

This is both an annotation pass and sometimes an inlining driver—read carefully which behaviors are enabled by which flags.

## Profile file formats

Sample profiles may be text or binary (extbinary) forms. Text is teachable:

```text
foo:1000:100
 1: 200
 2: 800
 4: foo:bar:50
  1: 50
```

(Exact syntax varies by version—copy from `llvm/test/Transforms/SampleProfile/Inputs`.) Nested indentation expresses callsite context toward CSSPGO.

## Pseudo-probe mechanics

Probe emission inserts probe markers into IR/MC so that even after optimizations, a stable id remains to attribute samples. The `pseudo-probe` pass and related codegen support must be present in the **sampled** binary. Rebuilding without probes but with a probe-based profile fails matching.

Document to skim: in-tree pseudo probe docs / comments near the pass registration.

## LBR vs plain samples

Last Branch Record stacks give better edge and call-chain attribution than IP-only sampling. `perf record -b` enables this on supported Intel/AMD setups. Without LBR, `llvm-profgen` still works but with less precise context—CSSPGO suffers more than flat SamplePGO.

## Fuzzy matching

When function bodies drift, the loader may approximate. That can mis-attribute samples to the wrong block after a refactor. For compiler development, prefer exact matches and refreshed profiles; for production sticky profiles, fuzzy matching is a pragmatic trade.

## Debug dump

```bash
clang -O2 -fprofile-sample-use=app.prof -mllvm -debug-only=sample-profile -c app.c 2> sp.log
```

Look for which functions matched, sample counts applied, and inline decisions attempted.

## Interaction with ThinLTO

Sample profiles applied at compile time flow into IR metadata then summaries. Applying again at LTO time can be part of some pipelines—check clang’s thinlto + sample profile driver logic if counts seem doubled or missing. Upstream tests under ThinLTO+SampleProfile exist; use them as ground truth.

## Common failure modes

| Symptom | Likely cause |
|---------|----------------|
| No metadata | Path wrong / no match |
| Weird inlines | Stale line mapping |
| Missing hot function | Not sampled / stripped names |
| Context-poor | No LBR / flat profile |

## Code reading plan

1. Test input in `llvm/test/Transforms/SampleProfile/Inputs`.
2. Corresponding `.ll` test RUN line with `opt -passes=sample-profile`.
3. Jump into `SampleProfile.cpp` at the function that applies samples to a `Function`.
4. Note guided inlining entry points.

## Probes vs assignment tracking

Unrelated systems: pseudo-probes are for profiling correlation; assignment tracking (Day 98) is for debug variable locations. Do not conflate “probe” words in unrelated chapters.

## Lab

Run one upstream SampleProfile lit test with `llvm-lit -v` and then re-run the `opt` command manually, dumping before/after IR. Label each new `!prof` as sample-derived.

## Extended discussion: variance

Two `perf` runs of a short benchmark can disagree on cold functions. Gate decisions on sufficient sample counts; do not chase noise in tiny tests. For course demos, prefer checked-in profiles with deterministic `opt` over live `perf`.

## Bridge to Day 87

If you see nested callsite samples in a text profile, you are already looking at the substrate CSSPGO consumes via `SampleContextTracker`.

## Glossary

| Term | Meaning |
|------|---------|
| AutoFDO | Sample-based feedback style |
| LBR | Last Branch Record |
| Pseudo-probe | Stable IR/MC marker for samples |
| Guided inlining | Inlining driven by sample tree |
| Fuzzy match | Approximate stale profile apply |

## Another lab

Compare `-gline-tables-only` matching vs probe-enabled matching on an upstream test that mentions probes. Note which FileCheck patterns differ.

## Guided inlining

Sample trees can prioritize hot callsites for inlining. CSSPGO makes context explicit (Day 87).

## llvm-profgen stages

Parse perf → resolve addresses via probes/DWARF → aggregate → serialize.

## Test corpus

```bash
ls llvm/test/Transforms/SampleProfile/*.ll | head
```

## Flag threading

Use `clang -###` to see how `-fprofile-sample-use` reaches LLVM.

### Study checkpoint 1

Open one linked source file from this note’s code map on llvm-project `main`, skim a single function, and write a one-line summary in your own words. Then run one concrete command (opt/clang/llvm-lit) related to this day and note the keyword you grepped for in the output.

### Study checkpoint 2

Open one linked source file from this note’s code map on llvm-project `main`, skim a single function, and write a one-line summary in your own words. Then run one concrete command (opt/clang/llvm-lit) related to this day and note the keyword you grepped for in the output.

### Study checkpoint 3

Open one linked source file from this note’s code map on llvm-project `main`, skim a single function, and write a one-line summary in your own words. Then run one concrete command (opt/clang/llvm-lit) related to this day and note the keyword you grepped for in the output.

### Study checkpoint 4

Open one linked source file from this note’s code map on llvm-project `main`, skim a single function, and write a one-line summary in your own words. Then run one concrete command (opt/clang/llvm-lit) related to this day and note the keyword you grepped for in the output.

### Study checkpoint 5

Open one linked source file from this note’s code map on llvm-project `main`, skim a single function, and write a one-line summary in your own words. Then run one concrete command (opt/clang/llvm-lit) related to this day and note the keyword you grepped for in the output.

### Study checkpoint 6

Open one linked source file from this note’s code map on llvm-project `main`, skim a single function, and write a one-line summary in your own words. Then run one concrete command (opt/clang/llvm-lit) related to this day and note the keyword you grepped for in the output.

### Study checkpoint 7

Open one linked source file from this note’s code map on llvm-project `main`, skim a single function, and write a one-line summary in your own words. Then run one concrete command (opt/clang/llvm-lit) related to this day and note the keyword you grepped for in the output.

### Study checkpoint 8

Open one linked source file from this note’s code map on llvm-project `main`, skim a single function, and write a one-line summary in your own words. Then run one concrete command (opt/clang/llvm-lit) related to this day and note the keyword you grepped for in the output.

### Study checkpoint 9

Open one linked source file from this note’s code map on llvm-project `main`, skim a single function, and write a one-line summary in your own words. Then run one concrete command (opt/clang/llvm-lit) related to this day and note the keyword you grepped for in the output.

### Study checkpoint 10

Open one linked source file from this note’s code map on llvm-project `main`, skim a single function, and write a one-line summary in your own words. Then run one concrete command (opt/clang/llvm-lit) related to this day and note the keyword you grepped for in the output.

### Study checkpoint 11

Open one linked source file from this note’s code map on llvm-project `main`, skim a single function, and write a one-line summary in your own words. Then run one concrete command (opt/clang/llvm-lit) related to this day and note the keyword you grepped for in the output.
