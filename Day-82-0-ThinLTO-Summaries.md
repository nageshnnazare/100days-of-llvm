# Day 82: ThinLTO Summaries

ThinLTO avoids merging all IR into one mega-module. Each translation unit keeps its own bitcode; a compact **module summary index** describes globals, call edges, and flags so the thin link can decide imports without parsing every function body. This day is about building and reading that summary. Import mechanics are Day 83. Extras: [Day-82-1-Extra-Summary-DeepDive.md](Day-82-1-Extra-Summary-DeepDive.md), [Day-82-2-Extra-Summary-Examples.md](Day-82-2-Extra-Summary-Examples.md).

## Why this exists

Full LTO (Day 81) scales poorly: memory and serial optimization grow with total IR size. ThinLTO’s bet:

- Keep per-TU modules for parallel backend compiles.
- Exchange a **lossy** summary that is still rich enough for: which functions to import, what is live, what participates in WPD, rough hotness, and eligibility.

The summary is intentionally not a second copy of the IR. If a fact is missing from the summary, the thin link must assume conservatively or skip an optimization.

## Diagram

```text
   per-module summary (small):

   @foo
     live = true
     refs = { @bar }
     calls = { @bar }
     size  = ...
   @bar
     refs = {}

   the summary is a graph of symbols,
   not the instruction bodies.

   thin link reads only summaries:
     who is live, who should be imported,
     which prevailing definition wins
```

A ThinLTO summary is a compact description of a module: symbols, call edges, and enough size information to decide imports. The thin link builds an index from every summary and writes a decision for each module. It does not load function bodies. That is why the thin link stays cheap when the program is large.

## The idea

At compile time (`clang -flto=thin -c`):

1. Frontend + mid-end produce a module (often already optimized per-TU to some degree, depending on pipeline).
2. [ModuleSummaryAnalysis](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/ModuleSummaryAnalysis.cpp) walks the module and builds a `ModuleSummaryIndex`.
3. The bitcode writer emits the IR **and** a summary block (or the thin link later combines per-module summaries into a combined index / `.thinlto.bc`).

Per global, the index stores a summary record:

- `FunctionSummary` — size (instruction count), refs, calls with hotness, type-test / vtable refs for WPD, flags (`live`, `dsoLocal`, `notEligibleToImport`, …).
- `GlobalVarSummary` — refs / flags for variables.
- `AliasSummary` — alias targets.

## Where it sits (tools and pass names)

| Item | Value |
|------|--------|
| Analysis | [llvm/lib/Analysis/ModuleSummaryAnalysis.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/ModuleSummaryAnalysis.cpp) |
| Index IR | [llvm/include/llvm/IR/ModuleSummaryIndex.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/ModuleSummaryIndex.h) |
| Bitcode write | [llvm/lib/Bitcode/Writer/BitcodeWriter.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Bitcode/Writer/BitcodeWriter.cpp) (summary block) |
| Bitcode read | [llvm/lib/Bitcode/Reader/BitcodeReader.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Bitcode/Reader/BitcodeReader.cpp) / summary readers |
| Opt helper | `opt -module-summary` (embed summary into bitcode) |
| User flag | `clang -flto=thin` |
| Inspect | `llvm-dis`, `llvm-bcanalyzer`, `llvm-lto2` |

```bash
clang -flto=thin -O2 -c file.c -o file.o
# or for readable IR + summary tooling:
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -module-summary -o file.sum.bc file.ll
llvm-bcanalyzer -dump file.sum.bc | less
```

## Core concepts

### Lossy by design

A `FunctionSummary` might tell you “F is ~40 instructions, calls G (hot), references @vtable.T, notEligibleToImport=false”. It does **not** include the instruction stream. Import (Day 83) must load the real IR of F from F’s module when the thin link decides to import.

### Call edges and hotness

Edges record callee GUIDs (hashes of names) plus hotness classifications derived from profile metadata when present. Import thresholds treat hot callees preferentially (`-import-instr-limit` and related knobs on Day 83).

### Flags you will see constantly

- **`live`** — reaches from preserved / exported roots after dead-stripping analysis on the index.
- **`dsoLocal`** — DSO-local; affects interposable assumptions.
- **`notEligibleToImport`** — set for things like `noinline`, certain intrinsic-heavy or otherwise unsafe-to-import bodies; importer must skip.

### Type tests / vtables

Summaries record enough type metadata references for whole-program devirtualization (Day 89) to run on the index during the thin link without opening every module up front.

### Combined index

The thin link merges per-module summaries into one `ModuleSummaryIndex`, computes liveness and import/export sets, and often writes a per-module thinlto index bitcode (`.thinlto.bc`) that backends consume.

## Algorithm / pipeline walk

1. **Compile each TU** with `-flto=thin` → bitcode + summary.
2. **Thin link** (lld or `llvm-lto2`): read all summaries → combined index → mark live → compute imports/exports → write backend indices.
3. **Backend compile** (parallel): each module loads its IR, imports functions as `available_externally` per the index (Day 83), optimizes, codegens.
4. **Final link** of native objects.

This day stops after step 1–2’s summary construction; Day 83 is step 3’s import.

## Code map + GitHub links

| Role | Path |
|------|------|
| Build summaries | [ModuleSummaryAnalysis.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/ModuleSummaryAnalysis.cpp) |
| Data structures | [ModuleSummaryIndex.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/ModuleSummaryIndex.h) |
| Emit summary block | [BitcodeWriter.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Bitcode/Writer/BitcodeWriter.cpp) |
| ThinLTO in LTO lib | [llvm/lib/LTO/](https://github.com/llvm/llvm-project/blob/main/llvm/lib/LTO/) (thin link orchestration) |
| Docs | [llvm/docs/ThinLTO.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/ThinLTO.rst), [Clang ThinLTO](https://clang.llvm.org/docs/ThinLTO.html) |

## Worked example

```c
/* a.c */
static int add1(int x) { return x + 1; }
int entry(int x) { return add1(x); }

/* b.c */
int entry(int);
int caller(int x) { return entry(x) * 2; }
```

```bash
clang -flto=thin -O2 -c a.c -o a.o
clang -flto=thin -O2 -c b.o -o b.o
llvm-bcanalyzer -dump a.o 2>/dev/null | head -100
```

Expect summary records naming `entry` / `add1` (linkage affecting eligibility), instruction counts, and a call edge `entry → add1`. `caller → entry` appears in `b`’s summary. The thin link will later decide whether `entry`/`add1` are import-worthy into `b`’s backend.

## Reading order

1. This note.
2. [Day-82-1](Day-82-1-Extra-Summary-DeepDive.md) — `FunctionSummary` fields in depth.
3. [Day-82-2](Day-82-2-Extra-Summary-Examples.md).
4. `ModuleSummaryIndex.h` skimming the class comments.
5. Day 83 import.

## Hands-on

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes a.c -o a.ll
opt -module-summary -S a.ll -o /dev/null  # may still be bitcode out; prefer -o a.sum.bc
opt -module-summary -o a.sum.bc a.ll
llvm-bcanalyzer -dump a.sum.bc | grep -i summary | head
```

Browse `llvm/test/ThinLTO/` for canonical summary tests.

## Pitfalls

- Treating the summary as complete IR — it is not; missing edges mean missed imports, not “function doesn’t call”.
- Forgetting profile data — hotness edges are weaker without PGO/sample PGO.
- Confusing per-module summary with the combined thin-link index.
- Expecting `notEligibleToImport` functions to still import — they will not.

## Neighbors

- Day 81: full LTO merge (no summary import).
- Day 83: `FunctionImport` uses this index.
- Day 89: WPD consumes type-test info from summaries.

## Check yourself

1. **What analysis builds the per-module summary?** `ModuleSummaryAnalysis` in `ModuleSummaryAnalysis.cpp`.
2. **Name three summary kinds.** Function, global variable, alias summaries.
3. **Why is the summary lossy?** Enough for import/liveness/WPD decisions; not a full IR clone.
4. **What does `notEligibleToImport` mean?** Importer must not pull this function into another module.
5. **Which clang flag produces ThinLTO bitcode?** `-flto=thin`.


## GUID naming

ThinLTO edges often key on a **GUID**: a stable 64-bit hash of a global’s name (with target-aware mangling details handled consistently by the summary builders). Debugging “missing edge” problems sometimes means verifying both ends hash the same way—especially for local functions promoted to global names with unique suffixes.

When tests print GUIDs, map them back using the same tools the test uses (often `llvm-lto2` or debug printers) rather than hashing by hand.

## What “enough for import” means in practice

The importer needs to answer:

1. Does this call edge exist?
2. How big is the callee?
3. Is it hot?
4. Is it legal/eligible to clone into another module?
5. Which module bitcode path owns the definition?

Anything else (exact instruction mix, AA facts, full type layouts beyond what’s needed) is left to the backend once IR is imported. That split is why ThinLTO backends still run a full mid-end: the summary only **selects**, it does not **optimize**.

## Summary + PGO

When entry counts and branch weights exist on IR at summary-build time, call edges can carry hotness. That is one reason people run ThinLTO together with PGO (Days 84–86): import budgets spend themselves on callees that matter.

Without profiles, import still works off static size heuristics—useful, but blunter.

## Where WPD reads the index

Whole-program devirtualization (Day 89) uses type-test and vtable references recorded in summaries during the thin link. If those refs are missing from the summary, WPD cannot prove a unique implementation even if the IR would have allowed it after a full merge. Summary completeness for type metadata is therefore part of ThinLTO’s correctness story for C++ optimization, not a niche feature.

## Producing a combined index without a full app

For study:

```bash
clang -flto=thin -O2 -c a.c b.c
llvm-lto2 run -save-temps -o /tmp/out a.o b.o  # plus required -r lines from tests
```

Combined index artifacts and per-module thinlto bitcode appear among temps. Treat upstream ThinLTO tests as the authoritative command dictionary for your LLVM version.

## Summary vs debug info vs remarks

Summaries are not debug info: they do not try to preserve source variable locations. They are also not optimization remarks: remarks fire later in backends when imports and inlines actually happen. Use each tool for its job—`llvm-bcanalyzer` for summary blocks, `-Rpass=inline` for backend inlining, DWARF tools for debugging.

## Check-in with full LTO again

If your program fits comfortably in memory and link time is acceptable, full LTO remains simpler conceptually: no import budget, no eligibility flags, no GUID archaeology. ThinLTO is an engineering response to scale. Knowing when to recommend which is part of being useful with these tools.

## Practical grep targets

In a local llvm-project checkout:

```bash
rg -n "notEligibleToImport" llvm/lib/Analysis/ModuleSummaryAnalysis.cpp
rg -n "class FunctionSummary" llvm/include/llvm/IR/ModuleSummaryIndex.h
rg -n "SUMMARY" llvm/lib/Bitcode/Writer/BitcodeWriter.cpp | head
```

Read only the hit regions; the surrounding functions are your map.

## Minimal glossary

| Term | Meaning |
|------|---------|
| ModuleSummaryIndex | Combined or per-module summary container |
| FunctionSummary | Per-function lossy descriptor |
| GUID | 64-bit stable name hash |
| Thin link | Index-level whole-program analysis before backends |
| `.thinlto.bc` | Per-module index with import/export decisions |

These terms recur constantly in ThinLTO code reviews.
