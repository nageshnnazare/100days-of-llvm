# Day 85: PGO Use

The use phase reads an indexed profile (`default.profdata`) and annotates IR with execution counts so the rest of the optimizer can treat hot and cold paths differently. Same implementation file as generate: [PGOInstrumentation.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp). Extras: [Day-85-1-Extra-PGO-Use-DeepDive.md](Day-85-1-Extra-PGO-Use-DeepDive.md), [Day-85-2-Extra-PGO-Use-Examples.md](Day-85-2-Extra-PGO-Use-Examples.md).

## Why this exists

Instrumentation without a second compile is only a slow binary. The payoff is **metadata**: function entry counts and branch weights that drive inliner thresholds, block placement, unrolling, partial inlining, and size opts on cold code. `ProfileSummaryInfo` then classifies globals/blocks as hot or cold relative to the whole program summary.

## Diagram

```text
   profdata                      IR after use

   @foo entry count: 10000       define void @foo() !prof !{!"function_entry_count", i64 10000}
   edge then/else: 99 / 1
                                 br i1 %c, label %then, label %else
                                 !prof !{!"branch_weights", i32 99, i32 1}

   the inliner reads the entry
   count. Block placement reads
   the weights. A hot call in a
   cold function stays cold.
```

Profile use attaches entry counts and branch weights to the IR. Passes do not read the profdata file themselves; they read the metadata the frontend or an IR pass attached. Those weights bias inlining, block placement, and unrolling. A mismatch between the training binary and this IR (different inlining, different CFG) makes the counts attach to the wrong edges, which is why CS-PGO and pseudo-probes exist.

## The idea

```bash
clang -fprofile-use=default.profdata -O2 app.c -o app
```

The use pass:

1. Opens the indexed profile via `IndexedInstrProfReader`.
2. Matches each function by name + CFG hash.
3. On match: sets `!prof !{!"function_entry_count", i64 N}` and branch `!"branch_weights"`.
4. On mismatch: leaves the function unmarked (optionally warn with `-pgo-warn-mismatch`).

Later analyses read that metadata; they do not reopen the profdata file themselves in most cases.

## Where it sits (tools and pass names)

| Item | Value |
|------|--------|
| Flag | `-fprofile-use=path.profdata` (IR PGO) |
| Pass file | [PGOInstrumentation.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp) |
| Reader | `IndexedInstrProfReader` in [llvm/lib/ProfileData/](https://github.com/llvm/llvm-project/blob/main/llvm/lib/ProfileData) |
| Summary | `ProfileSummaryInfo` analysis |
| Inspect profile | `llvm-profdata show` |
| Mismatch | `-pgo-warn-mismatch` / related cl::opts |
| Remarks | `-Rpass=inline` (compare with vs without profile) |

Frontend counterpart is `-fprofile-instr-use` (Day 84 distinction).

## Core concepts

### `function_entry_count`

```llvm
define i32 @hot_api(i32 %x) !prof !0 {
entry:
  ...
}
!0 = !{!"function_entry_count", i64 500000}
```

Inliner and other IPO passes scale thresholds from this.

### Branch weights

```llvm
br i1 %c, label %then, label %else, !prof !1
!1 = !{!"branch_weights", i32 1000, i32 1}
```

Used by block frequency analysis → machine block placement, if-conversion heuristics, etc.

### ProfileSummaryInfo hot/cold

Across the module, counts form a summary (total counts, hot thresholds as percentiles / cutoff). A block can be **hot**, **cold**, or neither. Cold regions attract size optimizations and avoid aggressive speculation; hot regions get the opposite.

### Cold attribute synthesis

Functions that are globally cold may receive attributes / linkage behaviors that keep them out of the hot working set (exact attribute spelling can include `cold` and related optimizer hints). This interacts with placement of cold outlined code.

### Consumers (non-exhaustive)

| Consumer | Effect of profile |
|----------|-------------------|
| Inliner | Hot callsites inline more eagerly; cold less |
| MachineBlockPlacement | Hot path fallthrough layout |
| LoopUnroll | Hot loops more willing to unroll |
| Partial inlining | Outline cold parts of hot functions |
| Size opts / cold codegen | Shrink cold functions |

## Algorithm / pipeline walk

1. Build with `-fprofile-generate`, train, `llvm-profdata merge` (Day 84).
2. Rebuild with `-fprofile-use=default.profdata -O2`.
3. Early: use pass applies metadata.
4. Mid-end: analyses see BFI/PSI with real counts.
5. Optional LTO/ThinLTO: summaries carry hotness into import/WPD decisions.

Compare:

```bash
clang -O2 -Rpass=inline app.c -o app_noprofile 2> nop.rm
clang -fprofile-use=default.profdata -O2 -Rpass=inline app.c -o app_pgo 2> pgo.rm
diff -u nop.rm pgo.rm | head -50
```

## Code map + GitHub links

| Role | Path |
|------|------|
| Use/apply | [PGOInstrumentation.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp) |
| Indexed reader | [llvm/lib/ProfileData/InstrProfReader.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/ProfileData/InstrProfReader.cpp) |
| ProfileSummary | [llvm/lib/Analysis/ProfileSummaryInfo.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/ProfileSummaryInfo.cpp) |
| Block frequency | [llvm/lib/Analysis/BlockFrequencyInfo.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/BlockFrequencyInfo.cpp) |

## Worked example

After Day 84’s merge producing `loop.profdata`:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fprofile-use=loop.profdata loop.c -o /dev/null
# Better: let use pass run
clang -O2 -fprofile-use=loop.profdata -S -emit-llvm loop.c -o loop.use.ll
grep -n 'function_entry_count\|branch_weights' loop.use.ll | head
```

Expect weights skewed toward the trained path.

## Reading order

1. This note.
2. [Day-85-1](Day-85-1-Extra-PGO-Use-DeepDive.md).
3. [Day-85-2](Day-85-2-Extra-PGO-Use-Examples.md).
4. Skim ProfileSummaryInfo.
5. Days 86–87 for sample / CS alternatives when instrumentation is impractical.

## Hands-on

```bash
llvm-profdata show --topn=20 default.profdata
clang -fprofile-use=default.profdata -O2 -mllvm -pgo-warn-mismatch app.c -c
```

Intentionally edit a branch in `app.c` after profiling and rebuild with warn-mismatch to see unmarked functions.

## Pitfalls

- CFG changed → silent loss of profile on that function unless warnings enabled.
- Using IR profile with wrong flag family.
- Assuming metadata survives all transforms unchanged—passes should maintain weights, but bugs happen.
- Comparing `-Rpass=inline` without keeping other flags identical.

## Neighbors

- Day 84 generate; Day 86 sample; Day 87 CS-PGO; Day 88 BOLT (post-link layout).
- ThinLTO import hotness (Day 83).

## Check yourself

1. **What reader class loads indexed profiles?** `IndexedInstrProfReader`.
2. **Name two metadata kinds applied.** `function_entry_count`, `branch_weights`.
3. **What analysis classifies hot/cold?** `ProfileSummaryInfo`.
4. **What happens on hash mismatch?** Function stays unmarked; optional warning.
5. **Name two consumers.** Inliner and MachineBlockPlacement (among others).

## Stale profiles and partial application

Real codebases evolve daily. A profile collected last month still helps unchanged functions and still mismatches on edited ones. Partial application is normal: you do not need a 100% match rate for PGO to win. Track match rate in CI (`llvm-profdata show` / mismatch warnings) and refresh when it drops.

## Metadata maintenance contract

Passes that alter CFG should update branch weights (or invalidate carefully). When writing an out-of-tree pass (Day 93) that splits blocks, preserve `!prof` or clear it intentionally—do not leave contradictory weights.

## Entry counts vs BFI

Entry counts seed block frequency inference together with branch weights. BFI outputs relative frequencies used by many heuristics. If entry count is missing but weights exist (or the reverse), quality degrades. The use pass aims to supply a coherent pair.

## ICP briefly

Value profiles from Day 84 become indirect-call promotion decisions in the use/ICP pipeline: guard a direct call to the hot target with a type/pointer check. Remarks and `-debug-only` for ICP-related passes show when this fires. Without value profiles, ICP is limited to static analysis.

## LTO note

Under full LTO or ThinLTO, apply profiles consistently in the compile that produces bitcode and ensure LTO backends still see metadata (they should—it rides in bitcode). Cross-module inlining with real entry counts is one of the largest PGO+LTO wins.

## Glossary

| Term | Meaning |
|------|---------|
| Indexed profile | `.profdata` ready for use |
| PSI | ProfileSummaryInfo |
| BFI | BlockFrequencyInfo |
| Mismatch | Hash/CFG failed to match a record |
| Cold synthesis | Marking cold functions for size/placement |

## Pipeline placement details

The use pass must run early enough that subsequent passes see metadata, but late enough that the CFG being hashed matches the CFG that was instrumented as closely as the pipeline allows. Clang’s PassBuilder PGO machinery wires this; when using bare `opt`, include the use pass explicitly in a pipeline that mirrors clang’s.

```bash
# Illustrative — exact pass name strings vary; check `opt -print-passes | grep -i pgo`
opt -passes='pgo-instr-use' -pgo-test-profile-file=default.profdata -S app.ll -o app.use.ll
```

Confirm pass names with your version’s help; do not invent spellings in regressions without checking.

## Branch weight encoding quirks

Weights are relative, not probabilities. `branch_weights` of `99,1` and `9900,100` encode the same ratio but can interact differently with saturation/scaling in analyses. The use pass scales from counter real values; later transforms should preserve ratios when splitting edges.

Switch instructions get weight lists across all successors. When lowering switches, backends must keep weight order aligned with successor order.

## Module flags

Clang embeds profile filename / PGO kind module flags so LTO backends know how the bitcode was built. If you hand-assemble teaching IR with `!prof` but without those flags, some tooling paths may skip PGO-aware behavior. For lit tests, copying an upstream PGO test’s module flags is safest.

## Comparing Sample PGO use

`-fprofile-sample-use` (Day 86) also produces entry counts and branch weights, but the loader and matching algorithm differ (debug info or pseudo-probes). Do not assume the InstrProf use pass runs for sample profiles—it is a different pass (`sample-profile`).

## Check-in lab spanning Days 84–85

1. Instrument and train two workloads.
2. Merge two profdata files separately.
3. Build two binaries.
4. Benchmark micro-difference.
5. Enable mismatch warnings on a deliberately edited source.

Write your observations in a personal log; that log is more valuable than rereading this note.

## Final reminder

PGO use does not replace algorithmic improvements; it reallocates optimizer courage toward measured hot paths. When a profile is good, trust the metadata. When it is stale, refresh it—do not disable PGO forever because of one mismatch spike.
