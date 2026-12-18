# Day 84 Extra: PGO Instrumentation — Deep Dive

Pair with [Day-84-0-PGO-Instrumentation.md](Day-84-0-PGO-Instrumentation.md) and [Day-84-2-Extra-PGO-Instr-Examples.md](Day-84-2-Extra-PGO-Instr-Examples.md).

## Diagram

```text
   compile -fprofile-generate

   br i1 %c, label %t, label %e
        |
        v
   counter in a global array
   incremented on the edge

   run the instrumented binary
   on representative inputs
        |
        v
   default.profraw  ->  llvm-profdata merge
        |
        v
   default.profdata
```

Instrumentation PGO inserts a counter on control-flow edges and in function entries. A training run increments those counters. `llvm-profdata merge` turns the raw file into a profile the compiler can read. The counters measure the training run, not production, so a training input that never takes a cold error path will teach the compiler that the path does not exist.

## Pass structure in `PGOInstrumentation.cpp`

The file implements both **generate** and **use** paths (Day 85). For instrumentation, focus on:

- CFG analysis and edge selection.
- Insertion of `llvm.instrprof.increment` (and step variants) at chosen points.
- Optional value-profile intrinsic insertion at indirect call sites / memops depending on options.
- Generation of profile data schema (function hashing) so the use pass can match functions later.

Function hashing is critical: the use pass matches profile records to IR using a CFG/hash fingerprint. If you change the CFG between generate and use builds without matching hashes, counts will not apply (Day 85 mismatch warnings).

## MST / Kirchhoff intuition with a tiny CFG

Consider a diamond:

```text
       entry
      /     \
    left    right
      \     /
       join
        |
       exit
```

If you know `entry→left`, `entry→right`, and `join→exit`, you can infer the rest from conservation of flow (incoming = outgoing at each node), with care at loops and critical edges. The pass’s real algorithm is more careful about loops, irreducible CFG, and placement that plays well with later optimizations—but the spanning-tree idea is why you see fewer increments than branches.

When reading the code, look for how it selects instrumented edges and how it places counters to survive subsequent CFG simplification as much as possible.

## Intrinsics you will grep for

| Intrinsic | Role |
|-----------|------|
| `llvm.instrprof.increment` | Bump a counter region |
| `llvm.instrprof.increment.step` | Bump by a runtime step |
| `llvm.instrprof.value.profile` | Record a value (e.g. indirect call target) |

These lower to calls into the profile runtime or to inline counter updates depending on target and options.

## Runtime and `default.profraw`

compiler-rt’s profile library ([compiler-rt/lib/profile](https://github.com/llvm/llvm-project/blob/main/compiler-rt/lib/profile)):

- Maps counter sections from instrumented objects.
- At exit (or continuous mode), writes `.profraw`.
- Honors `LLVM_PROFILE_FILE` and `llvm_profile_set_filename`.

Continuous mode / online merging options exist for long-running servers—see Clang UsersManual / profile docs when you need production collection without process exit.

## IR PGO vs frontend instrumentation (details)

**IR PGO (`-fprofile-generate`)**:

- Runs as an LLVM pass on IR after early middle-end stages (exact pipeline position is PassBuilder-defined).
- Matches what the optimizer’s CFG looks like more closely at instrumentation time.
- Consumed by `-fprofile-use`.

**Frontend (`-fprofile-instr-generate`)**:

- Clang inserts counters based on AST/CFG earlier.
- Same family as `-fcoverage-mapping` source-based coverage.
- Use with `-fprofile-instr-use` (not the IR `-fprofile-use` path).

Profraw/profdata layouts differ enough that cross-use fails or silently applies nothing useful—treat them as different products.

## Value profiling

At an indirect call `p()`, instrumentation can record which function addresses were seen and how often. The use pass later emits ICP candidates with value-profile metadata. Without value profiling, you still get branch weights but weaker indirect-call optimization.

## Debugging

```bash
clang -O2 -fprofile-generate -mllvm -debug-only=pgo-instrumentation -c tiny.c 2> instr.log
less instr.log
```

Correlate log lines with `grep instrprof tiny.ll` after emitting IR at the right stage (`-emit-llvm` after passes, or save-temps).

## Interaction with LTO

Generate/use can be combined with `-flto` / `-flto=thin`. Training usually runs on a fully linked instrumented binary; the second build applies profiles during compile and again benefits at LTO time when summaries carry hotness (Days 82–83, 85).

## Common implementation pitfalls (reader awareness)

- Instrumenting after heavy CFG changes without stable hashes breaks use.
- Training only the idle path leaves hot server paths cold in the profile.
- Forgetting link with profile runtime (clang driver usually links it when the flag is present—raw `ld` may not).

## Next

Day 85 walks `IndexedInstrProfReader`, `!prof` metadata, and consumers (inliner, placement, unroll).


## Function hashing and CFG matching

Both generate and use compute a hash over function structural features so records line up. Sources of mismatch:

- Different optimization levels between generate and use before instrumentation/use run.
- Code changes (new branches, early exits).
- Different inlining prior to the PGO pass depending on pipeline flags.

Clang’s recommended flow uses matching `-O` levels and the same generate/use family. `-pgo-warn-mismatch` (Day 85) surfaces failures.

When reading the pass, find where the hash is computed and what CFG features feed it—knowing that makes mismatch warnings demystified.

## Critical edges and instrumentation placement

Critical edges (edge from a block with multiple successors to a block with multiple predecessors) complicate placing edge counters. Passes often split critical edges or place instrumentation carefully so counters remain attributable. If you see unexpected `split` blocks in instrumented IR, that is why.

## Value profile storage

Value profiles are not simple scalars; they track histograms of observed values (addresses). Runtime APIs record and eventually serialize them into profraw. The use pass reads top-N targets for ICP. Megamorphic sites may show many targets with no single dominant one—ICP correctly holds back.

## Thread safety of counters

Counter updates need to be correct enough under threads. Implementations use relaxed atomic increments or similar strategies depending on configuration. Exact model is in the instrumentation lowering / runtime—worth a skim if you train heavily multithreaded apps and worry about lost counts (usually approximate counts are fine for PGO).

## `llvm-profdata` subcommands to know

| Command | Use |
|---------|-----|
| `merge` | Combine raw/indexed inputs |
| `show` | Human summary / detailed counts |
| `overlap` | Compare two profiles’ similarity |

`show` is your day-to-day microscope before blaming the compiler for “ignoring” a profile that is simply empty.

## Frontend coverage overlap

`-fprofile-instr-generate -fcoverage-mapping` produces data for `llvm-cov`. That path shares “instr” naming with frontend PGO but optimizes for coverage visualization and region mapping. You *can* use frontend profiles for optimization via `-fprofile-instr-use`, but this course’s optimization-focused path standardizes on IR `-fprofile-generate` / `-fprofile-use` unless you have a reason not to.

## Source reading order inside the file

1. Generate entry / visitor that walks functions.
2. Edge selection / MST helpers.
3. Intrinsic insertion helpers.
4. Skip to use-pass entry only after Day 85’s motivation section—otherwise the file feels like two entangled programs (because it is).

## Microbenchmark overhead

Expect instrumented binaries to run slower and larger. Training time is a project cost. Sample PGO exists partly because always-on instrumentation is unpopular in production processes—though some orgs do run instrumented canaries.

## Bridging experiment

Instrument a 20-line program, dump IR, and count how many `instrprof` sites exist versus how many IR branches exist. The ratio is the MST lesson in one number.

## Lab

On a diamond CFG function, count IR branches vs `instrprof` sites after `-fprofile-generate`. Compute the ratio. Re-read the MST section with that ratio in hand.

Also run `llvm-profdata show --counts` and verify the hottest counter corresponds to the path you actually took in the training run.

## Relationship to Sample PGO

Instrumentation PGO is exact for the training run but invasive. Sample PGO (Day 86) is statistical and non-invasive. Many large binaries use sample PGO in production and instrumentation PGO in benchmarks. Knowing both prevents religious attachment to one pipeline.

