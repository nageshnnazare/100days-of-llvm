# Day 81: Full LTO Overview

Link-time optimization (LTO) moves the optimizer’s view from one translation unit to the whole linked program (or a large subset of it). Full LTO merges bitcode into one module—or a small number of codegen partitions—then runs the normal LLVM pipeline. ThinLTO is the scalable sibling and starts on Day 82. Extra detail: [Day-81-1-Extra-LTO-DeepDive.md](Day-81-1-Extra-LTO-DeepDive.md), examples: [Day-81-2-Extra-LTO-Examples.md](Day-81-2-Extra-LTO-Examples.md).

## Why this exists

Without LTO, `clang -O2 -c a.c` and `clang -O2 -c b.c` optimize each file alone. A `static` helper in `a.c` is invisible to `b.c`, so the inliner cannot pull it across the TU boundary. Cross-module constant propagation, dead-global elimination, and whole-program visibility decisions are similarly blocked.

Full LTO solves that by compiling each TU to **bitcode** (LLVM IR serialized), then at link time merging those modules and optimizing as if they had been one huge `.ll` file. The cost is peak memory and serial work during the link; ThinLTO (Day 82–83) keeps per-module backends and exchanges summaries instead of a single merged IR.

## Diagram

```text
   a.c -> a.o (bitcode)        b.c -> b.o (bitcode)
              \                    /
               \                  /
                v                v
                 +--------------+
                 | linker + LTO |
                 +--------------+
                        |
            merge all IR into one Module
                        |
            ordinary -O2/-O3 pipeline
            (inliner can see across the
             old file boundary)
                        |
                        v
                    one native object
                        |
                        v
                    final link
```

Full LTO concatenates the IR of every translation unit and runs the normal optimization pipeline on that one module. The inliner, IPSCCP, and GlobalDCE then see across what used to be separate files. The cost is memory and time: one process holds the whole program. ThinLTO exists to get most of that win without the merge.

## The idea

User-facing flow:

1. Compile: `clang -flto[=full] -O2 -c file.c` → object that is (or contains) bitcode.
2. Link: `clang -flto -O2 a.o b.o -o prog` → linker hands bitcode to the LTO backend.
3. LTO: resolve symbols, optionally internalize non-exported symbols, run the opt pipeline, codegen native objects, finish the link.

The library entry points live under `llvm/lib/LTO/`. The class `lto::LTO` orchestrates modules and resolutions; `LTOBackend.cpp` runs optimization and codegen for a module (or partition). Linker drivers call into that API—most commonly **lld** via [lld/ELF/LTO.cpp](https://github.com/llvm/llvm-project/blob/main/lld/ELF/LTO.cpp); historically the gold plugin did the same job.

`llvm-lto2` is the test/driver tool that exercises the same LTO API without a full linker.

## Where it sits (tools and pass names)

| Item | Value |
|------|--------|
| User flags | `clang -flto` / `-flto=full` at compile and link; ThinLTO is `-flto=thin` |
| Core API | [llvm/lib/LTO/LTO.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/LTO/LTO.cpp) — class `lto::LTO` |
| Backend | [llvm/lib/LTO/LTOBackend.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/LTO/LTOBackend.cpp) |
| Config | `lto::Config` (optimization level, CPU features, remarks, save-temps, etc.) |
| ELF linker glue | [lld/ELF/LTO.cpp](https://github.com/llvm/llvm-project/blob/main/lld/ELF/LTO.cpp) |
| Test harness | `llvm-lto2` |
| Docs | [llvm/docs/LinkTimeOptimization.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LinkTimeOptimization.rst), Clang LTO docs |

Full LTO does **not** use the ThinLTO object cache the way ThinLTO does. Incremental builds with full LTO still re-merge and re-optimize affected bitcode; ThinLTO’s `--thinlto-cache-dir` is a different mechanism (Day 83).

## Core concepts

### Bitcode objects vs fat objects

`-flto` compile typically emits a bitcode file packaged as an object (or a “fat” object that also carries native code for non-LTO links, depending on toolchain and flags). The linker must understand LTO; with lld it does natively. Mixing LTO and non-LTO objects is allowed but shrinks the “whole program” the optimizer sees.

### Symbol resolution

Before optimizing, the linker (or `llvm-lto2`) supplies a **resolution** per symbol: which definition is **prevailing**, which symbols are exported / visible outside the LTO unit, which are weak, etc. The LTO API uses that to:

- Keep one prevailing definition when several TUs define the same weak/comdat symbol.
- **Internalize** symbols that are not exported, so IPO can treat them as private (rename, delete, specialize).
- Mark dead symbols so they can be dropped.

Without correct resolutions, internalization is unsafe and can break plugins, `dlsym`, or symbols referenced from non-LTO objects.

### Merge → opt → codegen

Full LTO’s mental model:

1. Parse bitcode modules into one (or partitioned) `Module`.
2. Apply resolutions / internalization / regularity setup.
3. Run the regular mid-end pipeline at the configured opt level (`lto::Config` drives PassBuilder similarly to `clang -O2`).
4. Codegen to native object(s).
5. Linker consumes those objects like any other `.o`.

Partitions exist to bound codegen memory for huge programs; the IR still sees cross-module information for optimization before partition codegen.

### Full vs Thin

| | Full LTO (`-flto=full`) | ThinLTO (`-flto=thin`) |
|--|-------------------------|-------------------------|
| IR shape | Merged module (or few partitions) | Per-TU modules + summary index |
| Parallelism | Limited during opt of the mega-module | Thin link then many parallel backends |
| Import | N/A (already one module) | Function import (Day 83) |
| Cache | Not the ThinLTO cache | `--thinlto-cache-dir` |

## Algorithm / pipeline walk

Concrete driver path with clang + lld:

```bash
# Compile to LTO bitcode objects
clang -flto=full -O2 -c a.c -o a.o
clang -flto=full -O2 -c b.c -o b.o

# Link: clang invokes the linker with LTO enabled
clang -flto=full -O2 a.o b.o -o prog
```

What happens inside:

1. Each `-c` run stops before native codegen for the LTO path and writes bitcode.
2. At link, lld collects bitcode inputs and builds `lto::LTO` with an `lto::Config` (opt level from `-O2`, target triple, etc.).
3. Resolutions are computed from the global symbol table (prevailing defs, exports).
4. Modules are merged; internalization runs for non-exported symbols.
5. `LTOBackend` runs optimization then codegen.
6. Native objects are fed back into the normal link.

Inspect intermediates with save-temps (linker/clang dependent), or drive the same API via `llvm-lto2` for smaller experiments.

## Code map + GitHub links

| Role | Path |
|------|------|
| Orchestrator | [llvm/lib/LTO/LTO.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/LTO/LTO.cpp) (`lto::LTO`) |
| Opt + codegen backend | [llvm/lib/LTO/LTOBackend.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/LTO/LTOBackend.cpp) |
| Public headers | [llvm/include/llvm/LTO/LTO.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/LTO/LTO.h), [Config.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/LTO/Config.h) |
| ELF lld integration | [lld/ELF/LTO.cpp](https://github.com/llvm/llvm-project/blob/main/lld/ELF/LTO.cpp) |
| Gold plugin (historical / still used in some builds) | under `llvm/tools/gold/` |
| `llvm-lto2` | [llvm/tools/llvm-lto2/](https://github.com/llvm/llvm-project/blob/main/llvm/tools/llvm-lto2) |

When reading `LTO.cpp`, track: adding modules, `run()` / optimization hooks, and how resolutions are applied. In `LTOBackend.cpp`, track how `Config` selects the PassBuilder pipeline and codegen options.

## Worked example: cross-TU inline of a static function

`a.c` — helper is file-local:

```c
static int scale(int x) { return x * 3; }
int use_scale(int x) { return scale(x) + 1; }
```

`b.c` — calls through an exported wrapper; for a clearer LTO demo, put the static in one file and the hot caller in another:

```c
/* a.c */
static inline int tid(int x) { return x + 1; }
int bump(int x) { return tid(x); }

/* b.c */
int bump(int);
int consumer(int x) { return bump(x) * 2; }
```

Better classic demo (static never leaves its TU without LTO merging):

```c
/* helper.c */
static int mul3(int x) { return x * 3; }
int apply(int x) { return mul3(x); }

/* main.c */
int apply(int);
int main(void) { return apply(7); }
```

Without LTO, `mul3` cannot be inlined into `main` because `main` only sees `apply`. With full LTO after internalization, `apply` / `mul3` become candidates for cross-module inlining into `main` (exact IR depends on size thresholds, but the *possibility* only exists under LTO).

```bash
clang -O2 -c helper.c main.c
clang -O2 helper.o main.o -o no_lto
# nm / objdump: apply still a separate call typically

clang -flto=full -O2 -c helper.c main.c
clang -flto=full -O2 helper.o main.o -o with_lto
# With LTO, expect more aggressive folding; save-temps / llvm-lto2 to inspect IR mid-link
```

A stronger inline-across-static demonstration: keep `mul3` static in `a.c` and call it only from `b.c` after LTO merge by exporting a pointer—or simply merge two files that each contribute part of a call chain. See Day-81-2 for a two-file recipe where a static in `a.c` is inlined into code from `b.c` only under `-flto`.

## Reading order

1. This note (model + flags).
2. [Day-81-1](Day-81-1-Extra-LTO-DeepDive.md) — `lto::LTO`, `Config`, resolutions, backend.
3. [Day-81-2](Day-81-2-Extra-LTO-Examples.md) — commands and counterexamples.
4. Skim `LTO.h` then `LTOBackend.cpp` pipeline setup.
5. Day 82–83 for ThinLTO summaries and import.

## Hands-on

```bash
# Bitcode from clang without running mid-end passes (for studying IR shape pre-LTO)
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes helper.c -o helper.ll

# Actual LTO objects
clang -flto=full -O2 -c helper.c -o helper.o
clang -flto=full -O2 -c main.c -o main.o
clang -flto=full -O2 helper.o main.o -o prog

# Confirm objects are bitcode-ish (file(1) / llvm-bcanalyzer vary by platform packaging)
file helper.o
```

Try `llvm-lto2 --help` and the tests under `llvm/test/LTO/` / `llvm/test/ThinLTO/` for resolution flag patterns.

## Pitfalls

- **Forgetting `-flto` at link time**: compile with LTO, link without → often falls back or fails depending on object format.
- **Wrong linker**: system `ld` without LTO plugin support will not run the LLVM LTO backend; use lld or a plugin-capable linker.
- **Over-internalization**: exporting via scripts / `dlopen` requires keeping symbols visible in resolutions.
- **Memory**: full LTO on large apps can OOM; that is why ThinLTO exists.
- **Mixing `-flto=thin` and `-flto=full` objects**: avoid; pick one mode for the link.
- **Assuming cache**: full LTO is not ThinLTO caching; do not expect `--thinlto-cache-dir` to accelerate full LTO the same way.

## Neighbors

- Day 82–83: ThinLTO summaries and function import.
- Day 85–87: PGO interacts strongly with LTO (more accurate hotness across TUs).
- Day 89–90: WPD and CFI need whole-program visibility → LTO/ThinLTO.
- Day 100: where LTO sits in the end-to-end pipeline.

## Check yourself

1. **What does `-flto=full` change at compile time vs link time?**  
   Compile emits bitcode (LTO) objects instead of final native-only codegen; link runs merge/opt/codegen via the LTO API then finishes the native link.

2. **What is a prevailing definition?**  
   The one definition the linker selects among duplicates (e.g. weak/comdat) for the LTO unit to keep and optimize.

3. **Why internalize non-exported symbols?**  
   So IPO can delete, rename, and specialize them safely as if they were `static` to the LTO module.

4. **Does full LTO use `--thinlto-cache-dir`?**  
   No—that cache is for ThinLTO backend objects. Full LTO’s model is merged IR, not summary+import caching.

5. **Name the main library class and backend file.**  
   `lto::LTO` in `LTO.cpp`; optimization/codegen in `LTOBackend.cpp`.


## Fat LTO objects and non-LTO links

Some toolchains can emit **fat objects**: native code plus bitcode. That lets a non-LTO link succeed using the native half, while an LTO-capable link can still consume bitcode. Behavior is platform- and flag-dependent; when teaching, verify with `file` and your clang driver’s `-flto` help text rather than assuming every `-flto -c` object is bitcode-only.

## Partitions without becoming ThinLTO

Full LTO may split **codegen** into partitions after optimizing a combined module. That is not ThinLTO:

- ThinLTO never forms one combined IR module for the whole program.
- Full LTO partitions are an implementation strategy to finish codegen under memory pressure after whole-program IR opts.

If a bug vanishes when you force a single partition, you may be looking at a partition-boundary codegen issue—not an import bug.

## How this connects to passes you already studied

Once `LTOBackend` runs the mid-end, familiar names reappear: `instcombine`, `inline`, `gvn`, `loop-rotate`, vectorizers, etc. Cross-module constants make IPSCCP and GlobalDCE noticeably stronger. When an LTO-only miscompile appears, bisect with remarks and save-temps around the same passes you debugged on single-TU IR in earlier days.

## Minimal glossary for LTO conversations

| Term | Meaning |
|------|---------|
| Bitcode | Serialized LLVM IR (`.bc` / wrapped in objects) |
| Prevailing | The definition the linker chose to keep |
| Internalize | Make a global private to the LTO unit |
| Resolution | Per-symbol linker decisions fed into `lto::LTO` |
| Partition | Codegen slice of a (possibly combined) module |
| Fat object | Object carrying both native and bitcode forms |

Keep this vocabulary handy when reading lld LTO logs or `llvm-lto2` failures.
