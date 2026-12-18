# Day 84: PGO Instrumentation

Profile-Guided Optimization starts by **instrumenting** a binary, running a representative workload, then feeding counts back into a second build (Day 85). This day covers IR-level instrumentation: counters on a spanning tree of CFG edges, value profiling for indirect calls, and the `llvm-profdata` workflow. Extras: [Day-84-1-Extra-PGO-Instr-DeepDive.md](Day-84-1-Extra-PGO-Instr-DeepDive.md), [Day-84-2-Extra-PGO-Instr-Examples.md](Day-84-2-Extra-PGO-Instr-Examples.md).

## Why this exists

Static heuristics guess which branches are hot. Real programs have phase behavior and megamorphic call sites that heuristics miss. Instrumentation PGO measures actual edge execution counts (64-bit counters) and optional value profiles so later compiles can set `!prof` metadata accurately.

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

## The idea

Two related but **incompatible** Clang modes:

| Flag | Mechanism | Typical use |
|------|-----------|-------------|
| `-fprofile-generate[=path]` | **IR PGO** — LLVM pass inserts `llvm.instrprof.*` | Optimization PGO (`-fprofile-use`) |
| `-fprofile-instr-generate[=path]` | **Frontend / Clang instrumentation** | Also paired with source-based coverage (`-fcoverage-mapping`); different profdata shape |

Be precise: **`-fprofile-generate` is IR PGO**. **`-fprofile-instr-generate` is frontend-based** (historically “Clang instrumentation”) and is what coverage builds use. Merged `.profdata` from one family is not a drop-in for the other family’s `-fprofile-use` / `-fprofile-instr-use`.

IR PGO pass: [PGOInstrumentation.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp).

Runtime: compiler-rt profile library writes **`default.profraw`** (or a path you configure). Merge:

```bash
llvm-profdata merge -output=default.profdata default.profraw
# or multiple raw files:
llvm-profdata merge -output=default.profdata *.profraw
```

## Where it sits (tools and pass names)

| Item | Value |
|------|--------|
| Pass source | [PGOInstrumentation.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp) |
| Generate (IR) | `clang -fprofile-generate` |
| Frontend generate | `clang -fprofile-instr-generate` |
| Merge | `llvm-profdata merge` |
| Intrinsics | `llvm.instrprof.increment`, `llvm.instrprof.increment.step`, `llvm.instrprof.value.profile`, … |
| Debug | `-mllvm -debug-only=pgo-instrumentation` |
| Filename API | `llvm_profile_set_filename` (runtime) |

```bash
clang -fprofile-generate -O2 -c app.c -o app.o
clang -fprofile-generate -O2 app.o -o app
./app   # workload → default.profraw
llvm-profdata merge -output=default.profdata default.profraw
```

## Core concepts

### MST of CFG edges (Kirchhoff)

You do not need a counter on every edge. If the CFG is treated like a flow network, counts on a **spanning tree**’s complement (or carefully chosen instrumented edges) plus Kirchhoff’s law recover the rest. The instrumentation pass picks an efficient set of edges/blocks to instrument so runtime overhead stays lower than “counter on every branch.”

Mental model: measure enough edges to reconstruct all edge frequencies.

### Function coverage vs entry

Instrumentation also establishes function-level execution (entry counts appear later at use time as `!"function_entry_count"` metadata).

### Value profiling

Indirect calls and some other sites can record **value profiles** via `llvm.instrprof.value.profile` so the use pass can promote hot targets (ICP — indirect call promotion) in the second compile.

### 64-bit counters

Counters are 64-bit to reduce overflow on long-running server workloads. Overflow is still possible in theory; representative shorter training runs are the usual practice.

### Raw vs indexed

- **`.profraw`**: runtime dump, one or more per process/run.
- **`.profdata`**: indexed profile after `llvm-profdata merge`, what `-fprofile-use` consumes.

## Algorithm / pipeline walk

1. Compile/link with `-fprofile-generate`.
2. Run training workload; set `LLVM_PROFILE_FILE` if you need patterned paths (`%p`, `%m`, etc. for multi-process).
3. Merge raw files → `default.profdata`.
4. Rebuild with `-fprofile-use=default.profdata` (Day 85).

Inspect instrumented IR:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fprofile-generate app.c -o app.ll
# Or compile with generate and look for instrprof intrinsics after the instrumentation pass runs
grep instrprof app.ll
```

## Code map + GitHub links

| Role | Path |
|------|------|
| Instrumentation / use | [PGOInstrumentation.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp) |
| Profile runtime | [compiler-rt/lib/profile/](https://github.com/llvm/llvm-project/blob/main/compiler-rt/lib/profile) |
| `llvm-profdata` | [llvm/tools/llvm-profdata/](https://github.com/llvm/llvm-project/blob/main/llvm/tools/llvm-profdata) |
| InstrProf formats | [llvm/include/llvm/ProfileData/](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/ProfileData) |

## Worked example

```c
#include <stdio.h>
int main(int argc, char **argv) {
  int n = argc > 1 ? 1000 : 1;
  int s = 0;
  for (int i = 0; i < n; ++i) s += i;
  printf("%d\n", s);
  return 0;
}
```

```bash
clang -fprofile-generate -O2 loop.c -o loop
LLVM_PROFILE_FILE=loop.profraw ./loop 1
llvm-profdata merge -output=loop.profdata loop.profraw
llvm-profdata show loop.profdata | head
```

Expect non-zero counts for `main` and hot loop edges when run with the larger trip count.

## Reading order

1. This note — IR vs frontend distinction.
2. [Day-84-1](Day-84-1-Extra-PGO-Instr-DeepDive.md) — MST and intrinsics.
3. [Day-84-2](Day-84-2-Extra-PGO-Instr-Examples.md).
4. Day 85 use pass.
5. Day 86 sample PGO (no instrumentation in the binary).

## Hands-on

```bash
clang -fprofile-generate -O2 app.c -o app
./app
ls -l default.profraw
llvm-profdata merge -output=default.profdata default.profraw
llvm-profdata show --counts default.profdata | head -40
```

Try `-mllvm -debug-only=pgo-instrumentation` on a small file and skim which edges were selected.

## Pitfalls

- Mixing IR and frontend profdata.
- Training on unrepresentative inputs → worse than no PGO.
- Forgetting to merge before `-fprofile-use`.
- Multi-process clobbering one `default.profraw` — use `LLVM_PROFILE_FILE` with unique patterns.
- Comparing coverage builds to IR PGO builds as if flags were synonyms.

## Neighbors

- Day 85: applying the profile.
- Day 86–87: sample / context-sensitive alternatives.
- Day 81–83: LTO + PGO amplify cross-module decisions.

## Check yourself

1. **Which flag is IR PGO generate?** `-fprofile-generate`.
2. **Which flag is frontend instrumentation?** `-fprofile-instr-generate`.
3. **Why not instrument every edge?** Spanning-tree / Kirchhoff reconstruction reduces overhead.
4. **What merges raw profiles?** `llvm-profdata merge`.
5. **Name one value-profiling intrinsic.** `llvm.instrprof.value.profile`.


## Training design matters more than flags

A perfectly merged `default.profdata` from the wrong workload will confidently steer the inliner and block placement toward the wrong paths. Treat profile collection as a product problem:

- Cover the hot APIs and request shapes you care about.
- Avoid letting startup-only code dominate short runs.
- For services, use representative traffic, not only unit tests.

PGO is not magic; it is measured bias.

## Continuous integration pattern

Typical CI:

1. Build instrumented artifacts (often nightly, not per-commit).
2. Run a fixed benchmark suite with `LLVM_PROFILE_FILE` uniqued per shard.
3. `llvm-profdata merge` into a checked-in or artifact-store profile (careful with binary churn).
4. All production builds use `-fprofile-use=...`.

Profiles go stale as code changes (Day 85 mismatch). Some orgs refresh profiles on a schedule; Sample PGO (Day 86) can be easier to refresh from production `perf` data.

## Counter section layout (conceptual)

Instrumented binaries carry counter arrays in special sections. The runtime locates them, updates in place, and serializes to profraw. Understanding “the binary owns the counters; the runtime owns the dump” helps when counters stay zero—you linked a different binary than the one you ran, or the dump path failed.

## Relationship to sanitizers

ASan/TSan (Day 96) and PGO instrumentation both insert runtime calls and can be combined carefully, but overhead stacks and some interactions are subtle. For learning, keep PGO experiments sanitizer-free unless you are specifically studying the combination.

## Opcode-level view of a counter update

At IR level you see an intrinsic; at machine level you often get a load-add-store to a counter location (or a call into the runtime). That memory traffic is why MST edge selection matters: every avoided counter is avoided cache noise in the training binary. The **use** build does not pay that cost—only the training build does.

## What “incompatible profdata” looks like

Symptoms of mixing IR and frontend profiles:

- Warnings about profile format / missing functions.
- Empty application of counts.
- Tools accepting the file but matching zero functions.

When unsure which generate flag produced a profile, re-run the generate step rather than guessing.

## Preview of metadata you will see on Day 85

```llvm
define i32 @f(i32 %x) !prof !{!"function_entry_count", i64 1000} {
  br i1 %cond, label %a, label %b, !prof !{!"branch_weights", i32 990, i32 10}
}
```

Instrumentation’s job is to gather the numbers; the use pass’s job is to write these attachments. Keep that division clear while reading `PGOInstrumentation.cpp`.

## Lab

Generate IR PGO for a program with a clear hot and cold function, merge, then jump to Day 85 and confirm `function_entry_count` metadata matches which function you exercised.

## Minimal glossary

| Term | Meaning |
|------|---------|
| profraw | Runtime dump of counters |
| profdata | Indexed merged profile |
| IR PGO | `-fprofile-generate` / `-fprofile-use` |
| Frontend PGO | `-fprofile-instr-generate` / `-fprofile-instr-use` |
| Value profile | Histogram of observed values at a site |
