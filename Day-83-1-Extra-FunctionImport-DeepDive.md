# Day 83 Extra: Function Import — Deep Dive

Pair with [Day-83-0-ThinLTO-Import.md](Day-83-0-ThinLTO-Import.md) and [Day-83-2-Extra-FunctionImport-Examples.md](Day-83-2-Extra-FunctionImport-Examples.md).

## Diagram

```text
   module A                module B
   define @foo {           define @bar {
     call @bar()             ret
   }                       }

   thin link decides:
     import @bar into A

   backend compile of A, after import:

   define @foo {
     call @bar()
   }
   define available_externally @bar {
     ret
   }
   ; the inliner in A's backend
   ; can now inline @bar
```

Function import copies a callee's body into the caller's module so the ordinary inliner can see it. The imported copy is `available_externally`: it is available to optimize, and it is not emitted as the prevailing definition. The real body stays in the original module. Importing everything would turn ThinLTO back into full LTO, so the index only imports bodies that look profitable.

## Two stages in one file

[FunctionImport.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/FunctionImport.cpp) contains both:

1. **Index-only planning** — `computeImportForModule` and helpers that read `ModuleSummaryIndex` and fill import lists / export sets without needing function bodies.
2. **IR materialization** — `FunctionImporter` class that, given a destination `Module` and a list of GUIDs, pulls IR from source modules (via a module loader callback) and links definitions in as `available_externally`.

When debugging “why didn’t I get an import?”, first dump the **plan** (index), then dump **`.import.bc`** (IR). They fail for different reasons.

## `computeImportForModule` logic (conceptual)

While reading the function, keep this checklist:

1. Start from functions defined in the current module that are live.
2. Walk summary call edges to callees defined elsewhere.
3. Skip callees with `notEligibleToImport` or dead linkage failures.
4. Apply thresholds: instruction count vs worklist budget (`-import-instr-limit` and related progressive import heuristics).
5. Prefer hot edges when profile summary data exists.
6. Recursively consider importing callees of imported functions (imports can chain) until budget exhausted.
7. Record exports on the source module side so linkage/promotion will allow references.

Exact heuristics evolve; always confirm threshold names with `opt --help` / LTO plugin options for your version.

## `FunctionImporter`

Responsibilities:

- Invoke the loader to obtain the source `Module` owning a GUID.
- Use IR linker / import utilities to bring the function and necessary referenced globals into the destination.
- Set linkage to `available_externally` for imported functions.
- Handle aliases and promoted locals carefully when the thin link decided a static must become externally referenceable.

Failure modes: missing module path in the index, bitcode parse errors, or attempts to import something the IR linker rejects (signature mismatch across TUs is a corrupted build input problem).

## Why `available_externally` + inliner is the right shape

Alternative designs (always merge IR, or change the linker’s prevailing def) break ThinLTO’s parallelism or correctness. `available_externally` is already the mid-end’s standard “body for IPO only” linkage—same as some header-inlined C++ patterns. The inliner does not need ThinLTO-specific logic beyond seeing a definition.

After inlining:

- Unreferenced `available_externally` functions are deleted.
- Remaining calls keep using the external symbol, satisfied by the original module’s prevailing def at final link.

## Parallel backends and jobs

lld’s `--thinlto-jobs` (and analogous knobs on other linkers) controls how many backend compiles run at once. Each backend:

1. Reads its primary bitcode + thinlto index.
2. Imports.
3. Optimizes.
4. Codegens.

The thin link itself is the serialization point. For huge projects, thin link time is still much smaller than full LTO merge+opt, but it is not zero—index size grows with symbol count.

## Cache keys (practical view)

`--thinlto-cache-dir` stores backend object outputs. Anything that changes optimization input must change the key, including:

- The module’s own bitcode.
- The set of imported bitcode.
- Relevant Config / clang options (CPU, opt level, etc.).

If you tweak `-import-instr-limit` and see “cache hits” that ignore your change, your toolchain may not be threading that option into the cache key—verify before trusting incremental results in experiments.

## `llvm-lto2` and `*.import.bc`

ThinLTO tests use `llvm-lto2 run` extensively. With `-save-temps`, the pipeline writes staged bitcode. The **import** stage file is the one to `llvm-dis` when teaching:

```bash
llvm-dis foo.import.bc -o - | grep available_externally
```

You should see imported callees before the opt stage folds them away.

## Interaction with internalization / promotion

Importing a `static` function into another module requires **promoting** it (giving it a unique external name) and exporting it from the defining module. Summary + thin-link bookkeeping records that. If promotion is skipped incorrectly, backends see unresolved references or duplicate locals.

## Debug strategy

1. Confirm summary edges exist (Day 82).
2. Print import lists from a reduced `llvm-lto2` test.
3. Check eligibility flags and instr limit.
4. Inspect `*.import.bc`.
5. Only then debug the inliner (`-Rpass=inline`) on the backend IR.

## What to read next

- Import-related tests under `llvm/test/ThinLTO/`.
- Day 89 for index-based WPD that runs in the same thin-link phase of life.
- PGO days to see why hotness changes import sets.


## Worklists and progressive import

Import is often implemented as a worklist: start from roots in the destination module, greedily add profitable callees, then consider callees-of-callees until the instruction budget is exhausted. That means:

- Order and hotness thresholds change outcomes.
- A slightly larger limit can unlock a whole chain (A imports B imports C) that a smaller limit cuts off early.

When experimenting, change one knob at a time and dump the import list.

## Module loader callback

`FunctionImporter` does not hardcode filesystem layout. It takes a loader abstraction: GUID/module-path → `Module *`. In-process LTO uses memory buffers already owned by the linker; distributed systems may load from CAS/network. For `llvm-lto2`, loaders map the input files you passed on the command line.

If the loader returns the wrong module, you can “import” a stale body—cache poisoning territory. Deterministic builds care deeply about this.

## IRLinker details (why signatures must match)

Import uses LLVM’s IR linking utilities. Callee type must match the callee type expected at call sites. ODR violations across TUs that somehow linked at the object level can still explode at import time when bitcode types disagree. ThinLTO surfaces some ODR bugs earlier than native linking.

## `available_externally` and GlobalDCE

After opt:

- Inlined-away imports → deleted.
- Non-inlined imports → still `available_externally`; typically discarded before codegen emission of a strong def, leaving an external declaration.

If you still see a heavy `available_externally` function at precodegen, inlining failed; revisit thresholds and call-site costs.

## Competing with full LTO quality

ThinLTO aims for near-full-LTO optimization quality at much lower memory. Gaps appear when:

- Import budgets cut off useful chains.
- Summary lossiness misses a rare edge.
- Cross-module constant prop needs more than imported callees (globals, etc.).

PGO + higher import limits + WPD close much of the gap for C++ apps. Measuring with performance counters beats arguing from theory.

## Reading import tests

Open any `llvm/test/ThinLTO/X86/*import*` test:

1. Note how bitcode is produced (`opt -module-summary`).
2. Note `llvm-lto2` resolutions.
3. Note FileCheck on `available_externally` or on post-opt IR.

Copy that pattern when you write your own regression on Day 91.

## Failure checklist

| Symptom | Check |
|---------|-------|
| No `available_externally` | eligibility, limit, live edge, resolutions |
| Import present, no inline | inliner remarks, `noinline`, size |
| Undefined symbol at end | export/promotion |
| Nondeterministic build | cache key / module paths |
| Slow link | jobs, cache, import limit too high |

## Tie-back to `lto::Config`

Backend option plumbing for import limits and thinlto knobs flows through the same `Config` / lld option channel you met on Day 81. When a clang flag seems ignored, trace whether it actually reached the LTO Config for **thin** backends.

## Lab

Using an upstream ThinLTO import test as a template, flip `-import-instr-limit` between 1 and a large number and FileCheck for the presence/absence of `available_externally`. Record the threshold where import starts succeeding for that test’s callee size.
