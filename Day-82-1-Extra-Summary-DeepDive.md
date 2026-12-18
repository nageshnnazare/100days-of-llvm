# Day 82 Extra: Module Summaries — Deep Dive

Pair with [Day-82-0-ThinLTO-Summaries.md](Day-82-0-ThinLTO-Summaries.md) and [Day-82-2-Extra-Summary-Examples.md](Day-82-2-Extra-Summary-Examples.md).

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

## Where the analysis runs

[ModuleSummaryAnalysis.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/ModuleSummaryAnalysis.cpp) implements the analysis that walks a `Module` and fills a `ModuleSummaryIndex`. In the ThinLTO compile pipeline it runs so the bitcode writer can emit a summary block alongside function IR.

When reading the file, follow:

1. Per-function entry: create a `FunctionSummary` with instruction count / block count style metrics.
2. Reference discovery: which globals does this function touch (`refs`)?
3. Call-graph edges: direct calls, and enough information for indirect/virtual patterns when type metadata is present.
4. Flag setting: eligibility, DSO-local, etc.

The analysis must stay cheap relative to a full IPO pass—another reason the summary is lossy.

## `ModuleSummaryIndex` shape

Header: [ModuleSummaryIndex.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/ModuleSummaryIndex.h).

Conceptual layout:

- Map from GUID (64-bit name hash) → list of summary records (a symbol can have multiple defs across modules; the thin link reconciles them).
- Module path table: which bitcode file owns which definitions.
- Global value summary subclasses:
  - **`FunctionSummary`** — the workhorse for import and inlining decisions.
  - **`GlobalVarSummary`** — variables, including which functions reference them.
  - **`AliasSummary`** — points at aliasee summaries.

GUIDs let the thin link name edges without carrying full strings everywhere; debugging often means mapping GUID back via `llvm-lto2` dumps or tests that print names.

## `FunctionSummary` fields that matter day-to-day

Exact member names evolve; read the header for your tree. Semantically expect:

| Concept | Why it exists |
|---------|----------------|
| Instruction count | Import cost vs `-import-instr-limit` |
| Call edges + hotness | Prefer importing hot callees |
| Refs | Accuracy for dead stripping / promotion |
| Type test / vtable refs | WPD on the index |
| `live` | Reachability from roots |
| `dsoLocal` | Interposability |
| `notEligibleToImport` | Hard block on import |
| Profile / entry counts | When PGO present |

Hotness on edges typically comes from branch-weight / entry-count metadata produced by PGO use (Day 85) or sample PGO (Day 86). Without profiles, edges still exist but lack strong hot/cold discrimination.

## Setting `notEligibleToImport`

Common reasons a function becomes ineligible (confirm against current analysis code):

- `noinline` / certain optnone-related attributes.
- AlwaysInline is a different story—often you *want* import; eligibility interacts with linkage and attributes carefully.
- Functions that are unsafe to clone into another module (unusual linkages, some interposable cases).

If import is mysteriously skipped, dump the summary and check this flag before tuning `-import-instr-limit`.

## Bitcode summary block

[BitcodeWriter.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Bitcode/Writer/BitcodeWriter.cpp) serializes the index into the bitcode container. Readers reconstruct `ModuleSummaryIndex` without necessarily materializing all function bodies.

During the thin link, the linker may also emit **per-module thinlto index files** (often named like `*.thinlto.bc`) that record the import/export decisions for that backend. Those are derived indices, not the raw per-TU compile summary alone.

## `opt -module-summary`

For teaching and tests:

```bash
opt -module-summary -o out.bc in.ll
```

embeds a summary computed from `in.ll`. Useful when you have textual IR and want to feed `llvm-lto2` without a full clang ThinLTO compile.

## Combined index algorithms (preview)

Even though import is Day 83, summary consumers on the combined index include:

- Liveness analysis from exported/preserved roots.
- Dead stripping of guid entries.
- Import calculation (`computeImportForModule`).
- WPD index passes.
- Localization / internalization decisions analogous to full LTO but recorded as linkage changes for backends.

## Debugging dump tools

```bash
llvm-bcanalyzer -dump file.o | less
llvm-dis file.o -o -          # if the wrapper is disassemblable
# ThinLTO tests often print summaries via llvm-lto2 options — copy from llvm/test/ThinLTO
```

When `llvm-dis` does not show summaries as IR comments, prefer `llvm-bcanalyzer` or test-only printers.

## Relationship to full LTO

Full LTO may still compute summaries for some analyses, but the defining ThinLTO idea is: **summary first, selective IR second**. If you find yourself needing every function body at link time, you have left the ThinLTO happy path and are drifting toward full LTO costs.

## Pitfalls specific to summary authors / readers

- GUID collisions are astronomically unlikely but name mangling mistakes in tests are not—use the same triple/mangling as production.
- Local (`static`) functions have module-scoped identities; import/export logic must handle promoted locals when they become externally referenced across modules after decisions.
- Editing IR by hand without regenerating the summary yields stale edges—always re-run `-module-summary` after IR edits in experiments.

## Reading checklist

1. Skim `FunctionSummary` in `ModuleSummaryIndex.h`.
2. Read the top of `ModuleSummaryAnalysis.cpp` until you see where call edges are recorded.
3. Find one `llvm/test/ThinLTO` test that dumps summary information and run it with `llvm-lit -v`.
4. Proceed to Day 83 with a clear picture of what the importer is allowed to know.


## Reading `ModuleSummaryAnalysis.cpp` productively

Do not read the file top-to-bottom in one sitting. Instead, search for:

1. Where a `FunctionSummary` is constructed for a `Function &F`.
2. Where instruction counting / metrics accumulate.
2. Where a call is recorded toward a callee GUID.
4. Where attributes set `notEligibleToImport`.
5. Where type metadata / `type.test` users are noted for WPD.

Write the function names you find in your own margin notes—the analysis is large because C++ IR has many corners (aliases, ifuncs, intrinsics, invokes, musttail, etc.).

## Multiple definitions per GUID

Across modules, the same symbol name (linkonce ODR, weak) can appear multiple times. The index stores a list of summaries per GUID. The thin link then picks prevailing-style semantics consistent with linker resolutions. Import must pull from the **right** module path—the one that owns the prevailing body.

## Module path strings

Each summary points at a module identifier (path or synthetic id). Backend import loaders use that to open the correct bitcode. If paths are wrong after distributed builds / thin archives, import fails in confusing ways. Distributed ThinLTO systems spend real engineering on getting module paths and caches right.

## Alias summaries

Aliases complicate import: importing through an alias may require importing the aliasee and preserving alias semantics for references. When a thin-link decision involves aliases, read the alias summary path in both the analysis and the importer before assuming a plain function import.

## Bitcode block evolution

Summary bitcode records gain fields over time (new flags, new edge kinds). Older bitcode still loads with conservative defaults. If you write tools that parse summaries, prefer LLVM’s own bitcode reader APIs over hand-rolled parsers.

## `opt -module-summary` vs clang ThinLTO pipeline

`opt -module-summary` is perfect for lit tests and teaching. Production `clang -flto=thin -O2 -c` may run additional passes before summary creation, so instruction counts in summaries reflect **post-early-opt** IR, not raw `-O0` clang emit. When comparing sizes for import thresholds, match the pipeline stage.

## Printing and asserting in tests

Upstream tests assert summary contents with `llvm-lto2` and FileCheck on dumps. When you add a regression (Day 91), copy an existing ThinLTO summary test rather than inventing a new dump format.

## Performance note

Summary analysis must be fast enough to run on every TU in large builds. That constraint explains missing fancy analyses in the summary: if it needs Andersen’s AA, it does not belong here. Keep that design pressure in mind if you ever propose “just add X to the summary.”

## Bridging to Day 83

Take one function with a known call edge from a dump. Predict whether Day 83 will import it given a tiny `-import-instr-limit`. Then run an import-enabled `llvm-lto2` and check your prediction. That single exercise connects summary fields to importer behavior better than passive reading.

## Lab

Build two TUs where `b` calls `a`, embed summaries, and confirm `b`’s dump references `a`’s GUID without containing `a`’s instructions. Then proceed to Day 83 and watch `a` appear as `available_externally` in `b`’s import bitcode.
