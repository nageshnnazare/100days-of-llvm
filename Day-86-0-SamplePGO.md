# Day 86: Sample PGO (AutoFDO)

Sample PGO feeds **statistical profiles** from hardware sampling (typically `perf` with last-branch records) into the mid-end without shipping an instrumented binary to production. The LLVM pass is `sample-profile` in [SampleProfile.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp). Extras: [Day-86-1-Extra-SampleProfile-DeepDive.md](Day-86-1-Extra-SampleProfile-DeepDive.md), [Day-86-2-Extra-SamplePGO-Examples.md](Day-86-2-Extra-SamplePGO-Examples.md).

## Why this exists

Instrumentation PGO (Days 84–85) is accurate for the training run but:

- Requires a special build and slower training binaries.
- Is awkward to run on production traffic at scale.
- Can perturb timing-sensitive code.

Sample PGO observes the **already optimized** product binary (or a close build) via CPU sampling, then applies those samples to a new compile. Overhead during collection is whatever `perf` costs—not a counter update on every edge.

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

## The idea

1. Build with enough debug info or **pseudo-probes** to map samples back to IR.
2. Run workload under `perf record` (ideally with LBR: `-b` / last branch).
3. Convert with `llvm-profgen` (modern) or older `create_llvm_prof` into a sample profile.
4. Rebuild with `-fprofile-sample-use=file.prof`.

The loader matches samples to IR using **debug-info line mapping** or **pseudo-probes** (`-fpseudo-probe-for-profiling`, pass `pseudo-probe`). Probes are more stable when line tables shift.

## Where it sits (tools and pass names)

| Item | Value |
|------|--------|
| Pass name | `sample-profile` |
| Implementation | [SampleProfile.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp) |
| Clang use | `-fprofile-sample-use=file.prof` |
| Probes | `-fpseudo-probe-for-profiling`; pass `pseudo-probe` |
| Converter | `llvm-profgen` |
| Collect | `perf record -b` (LBR) or `perf record` |
| Debug | `-mllvm -debug-only=sample-profile` |

```bash
clang -O2 -gline-tables-only -fpseudo-probe-for-profiling app.c -o app
perf record -b -o perf.data ./app
llvm-profgen --binary=./app --perfdata=perf.data --output=app.prof
clang -O2 -fprofile-sample-use=app.prof app.c -o app_opt
```

Exact `llvm-profgen` flags evolve—`--help` is authoritative.

## Core concepts

### Sample profile shape

Profiles are trees of samples: per function, per relative line / probe id, with nested **callsite** records for callees. That nesting is the seed for CSSPGO (Day 87). Flat profiles lose caller context.

### Line mapping vs probes

| | Debug lines | Pseudo-probes |
|--|-------------|-----------------|
| Stability | Fragile under edits/formatting | Stable IDs in IR |
| Build req | `-g` / `-gline-tables-only` | `-fpseudo-probe-for-profiling` |
| Matching | File:line → IR loc | Probe id → IR |

### Stale profiles / fuzzy matching

When code drifts, fuzzy matching tries to salvage samples. Quality drops gracefully rather than hard-failing like InstrProf hash mismatch—but silent mis-application is a risk. Prefer regenerating profiles after large edits; probes reduce staleness vs pure lines.

### Advantages / disadvantages

**Pros:** low collection overhead; real production traffic; works on large binaries.  
**Cons:** statistical noise; cold code may be unseen; without CSSPGO, context is limited; needs careful build identity (same binary you sampled).

## Algorithm / pipeline walk

1. Probe-enabled optimized build (or line-tables build).
2. `perf` sampling with LBR for call stacks / branches.
3. `llvm-profgen` aggregates samples into LLVM’s sample profile format.
4. `sample-profile` pass annotates IR (entry counts, branch weights, inline hints).
5. Normal opts + optional ThinLTO consume the metadata.

## Code map + GitHub links

| Role | Path |
|------|------|
| Loader / pass | [SampleProfile.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp) |
| Pseudo-probe | under [llvm/lib/Transforms/IPO/](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/) / Utils for probe emission |
| Profgen | [llvm/tools/llvm-profgen/](https://github.com/llvm/llvm-project/blob/main/llvm/tools/llvm-profgen) |
| Docs | Clang UsersManual Sample Profile sections; AutoFDO docs in-tree where present |

## Worked example

A hot loop in an optimized binary shows up as heavy samples on its probe/line. After `-fprofile-sample-use`, expect `!prof` metadata and more aggressive inlining of the hot callee—similar *kind* of metadata as InstrPGO, different *source*.

## Reading order

1. This note.
2. [Day-86-1](Day-86-1-Extra-SampleProfile-DeepDive.md).
3. [Day-86-2](Day-86-2-Extra-SamplePGO-Examples.md).
4. Day 87 CSSPGO / context tracker.
5. Day 88 BOLT if layout remains the bottleneck after sample PGO.

## Hands-on

```bash
clang -O2 -fpseudo-probe-for-profiling -gline-tables-only app.c -o app
# If perf / llvm-profgen unavailable in your environment, study llvm/test/Transforms/SampleProfile/*.ll
opt -passes='sample-profile' -sample-profile-file=llvm/test/Transforms/SampleProfile/Inputs/... -S test.ll
```

Use upstream inputs when `perf` is not on your machine (common on CI laptops / macOS without the same stack).

## Pitfalls

- Sampling a binary that does not match the rebuild (different probe IDs / lines).
- Too few samples → noisy decisions.
- Forgetting LBR → weaker call context / branch quality.
- Confusing `-fprofile-sample-use` with `-fprofile-use`.

## Neighbors

- Days 84–85 instrumentation PGO.
- Day 87 CSSPGO.
- Day 88 BOLT.
- Day 98 debug info (line mapping).

## Check yourself

1. **Pass name?** `sample-profile`.
2. **Clang flag to apply?** `-fprofile-sample-use=`.
3. **Why pseudo-probes?** More stable matching than source lines.
4. **Tool from perf.data to profile?** `llvm-profgen` (modern).
5. **Main downside vs instr PGO?** Statistical / can miss cold paths.

## Extended notes

Sample PGO still emits the same consumer-facing metadata shapes (`function_entry_count`, branch weights) when matching succeeds, which is why Days 85’s consumers keep working. The intellectual distinction is **provenance**, not a parallel universe of optimizations.

When both instrumentation and sample profiles exist in an org, pick one primary story per binary family to avoid dueling annotations. Mixing without clear pipeline ownership produces “why did PSI say cold?” tickets.

### Production collection tips

- Sample under load, not idle.
- Pin to the right binary build-id (`perf` buildid-cache).
- Keep probe builds reproducible.
- Store profiles next to the commit that produced the sampled binary.

### Teaching without Linux perf

Many readers are on macOS. Rely on `llvm/test/Transforms/SampleProfile` and textual `.prof` inputs checked into the suite. The IR transformations are the course goal; `perf` is the collection vehicle on Linux.

### Relationship to AutoFDO naming

Industry docs say “AutoFDO” for this family of sample-based feedback. LLVM’s user-facing flag is `-fprofile-sample-use`. Treat names as synonyms at the concept level, then use LLVM flag names in commands.

## Extended reading notes
### Reading bite 1

When studying sample PGO, keep a running list of flags, file paths, and one observation from a command you actually ran. Bite 1: re-skim the code map and tick off one path you have opened in a browser on llvm-project `main`.
### Reading bite 2

When studying sample PGO, keep a running list of flags, file paths, and one observation from a command you actually ran. Bite 2: re-skim the code map and tick off one path you have opened in a browser on llvm-project `main`.
### Reading bite 3

When studying sample PGO, keep a running list of flags, file paths, and one observation from a command you actually ran. Bite 3: re-skim the code map and tick off one path you have opened in a browser on llvm-project `main`.
### Reading bite 4

When studying sample PGO, keep a running list of flags, file paths, and one observation from a command you actually ran. Bite 4: re-skim the code map and tick off one path you have opened in a browser on llvm-project `main`.
### Reading bite 5

When studying sample PGO, keep a running list of flags, file paths, and one observation from a command you actually ran. Bite 5: re-skim the code map and tick off one path you have opened in a browser on llvm-project `main`.

## Neighbors (detail)

Instr PGO; CSSPGO; BOLT; debug info.

## Check yourself (answers short)

1. `sample-profile`. 2. `-fprofile-sample-use`. 3. Stability. 4. `llvm-profgen`. 5. Noise / coverage gaps.

## Lab log template

```text
Date:
Command:
Observed IR / output:
What surprised me:
Question to ask tomorrow:
```

Fill this once; it turns the day from passive reading into retained skill.

## Consumers after annotation

Once sample profiles become `!prof` metadata, Day 85 consumers apply. Sample PGO is a different loader, not a different universe of passes.

## Binary identity

Record build-id/commit next to profiles. Applying mismatched line-based profiles is silent danger; probes help.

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
