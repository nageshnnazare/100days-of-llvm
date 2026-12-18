# Day 85 Extra: PGO Use — Deep Dive

Pair with [Day-85-0-PGO-Use.md](Day-85-0-PGO-Use.md) and [Day-85-2-Extra-PGO-Use-Examples.md](Day-85-2-Extra-PGO-Use-Examples.md).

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

## Use-pass control flow in `PGOInstrumentation.cpp`

After locating the use entry points in the file:

1. Construct `IndexedInstrProfReader` from the profile path (module flag / clang options plumb the filename).
2. For each function, compute the PGO hash and query the reader.
3. If found, annotate entry count and translate counter values into branch weights on IR terminators.
4. If not found, skip (count toward mismatch stats).

Generate and use share helpers for hashing—intentionally—so both sides agree.

## `IndexedInstrProfReader`

Lives under [llvm/lib/ProfileData/](https://github.com/llvm/llvm-project/blob/main/llvm/lib/ProfileData). It understands the indexed format produced by `llvm-profdata merge`: random access by function name, including counts and value-profile records.

Text vs binary profiles: you almost always use binary indexed profdata in builds; text forms exist for debugging small cases.

## ProfileSummaryInfo

[ProfileSummaryInfo.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/ProfileSummaryInfo.cpp) aggregates counts and answers `isHotCount` / `isColdCount` style queries. Many passes ask PSI rather than interpreting raw weights themselves—keep that API in mind when reading inliner code.

Summary metadata can also be attached at module level so LTO/backends see global cutoffs consistently.

## Inliner thresholds under PGO

The inliner boosts or cuts thresholds based on callsite hotness and callee entry counts. A tiny cold callee might still not inline into a cold callsite if size opts dominate; a medium callee might inline into a very hot callsite where static heuristics would refuse.

`-Rpass=inline` lines mentioning profile or hotness (wording varies by version) are your evidence.

## MachineBlockPlacement

In CodeGen, layout wants hot successors to fall through. Branch weights → MBPI → MBFI → placement. Mis-annotated weights produce measurable i-cache and branch-predictor pain. BOLT (Day 88) can fix layout post-link when compile-time placement still misses, but good PGO reduces how much BOLT must fight.

## Loop unrolling and peeling

Hot loops with known trip-count vibes from profiles unroll more aggressively. Cold loops stay small. This is one reason PGO helps both speed and size: budget moves to hot loops.

## Mismatch diagnostics

Enable warnings in development builds when bringing up PGO. A sudden spike in mismatches after a refactor means hashes changed—often expected—but a spike without code changes means pipeline drift (different passes before use).

## Cold function handling

PSI-driven coldness can:

- Apply `cold` attribute.
- Affect section placement (`.text.cold` style) depending on target/options.
- Discourage inlining into hot callers (and vice versa).

Exact section placement is ABI/OS dependent; read as “optimizer hints that backend/linker honor when configured.”

## Partial inlining

Partial inlining outlines cold regions from an otherwise hot function so the hot path becomes inline-friendly. Profiles identify which regions are cold. Without profiles, partial inlining heuristics are weaker.

## Reading order inside analyses

1. How use pass writes metadata.
2. How BFI reads branch weights.
3. How PSI classifies counts.
4. How one consumer (pick Inliner) queries them.

That four-step chain is the whole PGO-use architecture.

## Lab

Take two profiles from different workloads (arg vs no-arg from Day 84 example). Build twice with `-fprofile-use` each. Diff `-Rpass=inline` and the `branch_weights` in emit-llvm output. You should see the trained path win each time.

## Pitfalls for pass writers

If your pass duplicates a conditional without copying weights, BFI becomes wrong. Prefer existing CFG utilities that know about profiles. Add tests with `!prof` metadata in lit (Day 91).

## Connection to CS-PGO

Day 87’s instrumentation CS-PGO runs a **second** generate/use style pipeline after inlining so counts become context-aware. Ordinary Day-85 use is context-insensitive: one entry count per function body version in the profile.

## Annotated IR gallery

Hot function:

```llvm
define i32 @api(i32 %x) !prof !10 {
entry:
  %cmp = icmp sgt i32 %x, 0
  br i1 %cmp, label %pos, label %neg, !prof !11
pos:
  ret i32 %x
neg:
  %n = sub i32 0, %x
  ret i32 %n
}
!10 = !{!"function_entry_count", i64 1000000}
!11 = !{!"branch_weights", i32 999000, i32 1000}
```

Readers should infer: almost always positive; layout should favor `pos`.

## How BFI uses weights

BlockFrequencyInfo converts branch probabilities into block frequencies relative to entry. A hot entry count multiplies through, giving absolute-ish counts analyses can threshold via PSI. If weights are missing, BFI falls back to static guesses (uniform or heuristic)—exactly the pre-PGO world.

## Inliner cost vs profile

Even with PGO, the inliner still computes a size cost. Profiles change **thresholds** and callsite priorities more than they rewrite the cost model’s IR size accounting. A 10k-instruction function remains expensive.

## Value profile → ICP metadata

When value profiles exist, use/ICP related logic attaches metadata describing hot targets. Later ICP pass rewrites:

```llvm
call void %fp()
```

into a diamond comparing `%fp` to `@hot_target` with a direct call on the hot side. Branch weights on that diamond come from the value profile histogram.

## Debugging “PGO did nothing”

1. `llvm-profdata show` — non-empty?
2. Symbol names match (`_Z...` vs C names)?
3. Mismatch warnings?
4. Is the use flag actually on the compile that produces the IR you inspect?
5. Are you looking at `-O0` / `optnone` code?

Work this list before reading inliner source.

## ThinLTO + PGO use

Summaries built from IR that already has `!prof` carry hotness into import. Order of operations in clang’s thinlto compile pipeline matters: use pass should annotate before summary analysis when you want hot edges. The driver usually gets this right; custom opt pipelines may not.

## Historical note

Older LLVM used different metadata string spellings in rare cases. Trust `function_entry_count` and `branch_weights` as the modern pair; when reading ancient blog posts, verify against current IR from your clang.

## Lab

Force a mismatch, collect warning text, then restore matching IR and confirm warnings disappear and weights return. That is the hash contract in experiential form.

## See also

SampleProfile loader code for contrast (Day 86), and CS instrumentation use (Day 87) which reapplies a similar annotation story with context-enriched counters.

## Source map table

| Symbol / idea | Likely home |
|---------------|-------------|
| Use pass entry | `PGOInstrumentation.cpp` |
| IndexedInstrProfReader | `ProfileData/InstrProfReader.cpp` |
| ProfileSummaryInfo | `Analysis/ProfileSummaryInfo.cpp` |
| BlockFrequencyInfo | `Analysis/BlockFrequencyInfo.cpp` |
| Inliner hotness | `Transforms/IPO/Inliner.cpp` / advisor code |
| MBPL | `CodeGen/MachineBlockPlacement.cpp` |

Open only what you need; the table prevents aimless browsing.

## Numeric example

Suppose entry count 10_000, branch weights 9_000 vs 1_000. BFI will treat the heavy successor as ~0.9 of the function frequency mass. PSI may classify the light successor as cold if the global cutoff says so. Unroll and inline decisions on that light successor should be conservative.

## Lab 2

Dump PSI decisions with debug flags available in your build (`-debug-only` names vary; search `ProfileSummary` in llvm/lib/Analysis). Correlate one cold block with a low weight in IR.
