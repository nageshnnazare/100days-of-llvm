# Day 86 Extra: Sample PGO — Examples

Prefer upstream textual profiles when `perf` is unavailable.

Main: [Day-86-0-SamplePGO.md](Day-86-0-SamplePGO.md).

---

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

## Example 1: `opt` with a checked-in sample profile

### Input

Copy any small test from `llvm/test/Transforms/SampleProfile/` plus its `Inputs/*.prof`.

### Commands

```bash
# From an llvm-project build, adjust paths:
opt -passes='sample-profile' -sample-profile-file=Inputs/foo.prof -S foo.ll -o foo.out.ll
grep function_entry_count foo.out.ll | head
```

### Expected result

Functions mentioned in the profile gain `!prof` metadata; some tests also check inlining.

### Why it fires

`sample-profile` loader matched names/locations.

### Counterexample

Point `-sample-profile-file` at an empty file → no annotations.

---

## Example 2: Clang flag smoke

### Commands

```bash
clang -O2 -fprofile-sample-use=Inputs/foo.prof -S -emit-llvm foo.c -o /tmp/out.ll
```

(Use a C file that matches the profile’s symbols, or use the test’s `.ll` via `opt` instead.)

### Expected result

Driver runs sample profile use in the pipeline.

### Why it fires

`-fprofile-sample-use` is the clang entry.

### Counterexample

`-fprofile-use` expects InstrProf indexed data—wrong tool for sample text profiles.

---

## Example 3: Pseudo-probe build (Linux)

### Commands

```bash
clang -O2 -fpseudo-probe-for-profiling -gline-tables-only app.c -o app
llvm-objdump -d app | head   # probes may show as marker call sites / notes depending on target
```

### Expected result

Binary contains probe information usable by `llvm-profgen`.

### Why it fires

Probe pass + codegen support.

### Counterexample

Building without probes then using a probe-based profile → poor/no match.

---

## Example 4: `perf` + `llvm-profgen` sketch (Linux)

### Commands

```bash
perf record -b -o perf.data ./app
llvm-profgen --help | head
# llvm-profgen --binary=./app --perfdata=perf.data --output=app.prof
```

### Expected result

A non-empty `app.prof` after a successful conversion (flags per `--help`).

### Why it fires

Samples mapped through build-id / probes / lines.

### Counterexample

Profiling a stripped binary with no probes/line tables → unusable profile.

---

## Example 5: Debug dump

### Commands

```bash
opt -passes='sample-profile' -sample-profile-file=Inputs/foo.prof -debug-only=sample-profile -S foo.ll -o /dev/null 2> sp.log
head -50 sp.log
```

### Expected result

Match / apply messages for functions in the profile.

### Why it fires

`-debug-only=sample-profile`.

### Counterexample

Wrong debug-only name → empty log.

---

## Example 6: Wrong profile family

### Commands

```bash
# Do not pass a sample text profile to -fprofile-use
clang -O2 -fprofile-use=sample.prof app.c -c  # expect failure or useless match
```

### Expected result

Error or no useful annotations.

### Why it fires

InstrProf use ≠ sample use.

### Counterexample

`-fprofile-sample-use=sample.prof` is the matching flag.
