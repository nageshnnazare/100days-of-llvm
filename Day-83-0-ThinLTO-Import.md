# Day 83: ThinLTO Function Import

After the thin link builds a combined module summary index (Day 82), it computes an **import list** per module: which functions should be copied into this TU’s backend compile so the inliner can see them. Importing materializes callees as `available_externally`; after inlining, those copies are dropped. Extras: [Day-83-1-Extra-FunctionImport-DeepDive.md](Day-83-1-Extra-FunctionImport-DeepDive.md), [Day-83-2-Extra-FunctionImport-Examples.md](Day-83-2-Extra-FunctionImport-Examples.md).

## Why this exists

ThinLTO backends optimize one module at a time for parallelism. Without import, a call to `foo` defined in another `.o` remains an external call forever—no cross-module inlining. Import is the selective alternative to full LTO’s merge: pull in only the profitable callees.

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

## The idea

1. Thin link: `computeImportForModule` (and related) walks summary call edges, respects hotness and `-import-instr-limit`, skips `notEligibleToImport`, and records imports/exports.
2. Backend: `FunctionImporter` loads IR for those GUIDs from their source modules into the destination module as **`available_externally`** definitions (plus necessary referenced globals).
3. Normal inliner runs; inlined `available_externally` bodies are no longer needed.
4. GlobalDCE / elimination of unused `available_externally` functions cleans up.

`available_externally` means: “here is a body for optimization, but this is not the prevailing definition for the linker.” The original module still provides the real definition if any call remains.

## Where it sits (tools and pass names)

| Item | Value |
|------|--------|
| Pass / logic | [llvm/lib/Transforms/IPO/FunctionImport.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/FunctionImport.cpp) |
| Key APIs | `computeImportForModule`, `FunctionImporter` |
| User flags | `clang -flto=thin`; link with ThinLTO-capable linker |
| Jobs | lld `--thinlto-jobs=N` (parallel backends) |
| Cache | lld `--thinlto-cache-dir=PATH` (pass as `-Wl,--thinlto-cache-dir=PATH`) |
| Temps | `llvm-lto2 run` with `-save-temps` → look for `*.import.bc` |
| Limit | `-import-instr-limit` (backend / LTO option; also surface via plugin opts) |

Clang enables ThinLTO caching through **linker** options (official ThinLTO docs). For ELF lld:

```bash
clang -flto=thin -O2 a.c b.c -o prog -Wl,--thinlto-cache-dir=/tmp/thinlto.cache
```

## Core concepts

### Thin link vs backend

| Phase | Work | Parallelism |
|-------|------|-------------|
| Thin link | Summaries → combined index → import/export maps | Mostly serial on the index (fast compared to full IR merge) |
| Backend | Import IR → optimize → codegen per module | Highly parallel (`--thinlto-jobs`) |

### Cost model

- **Instruction limit**: do not import huge functions by default (`-import-instr-limit`).
- **Hotness**: prefer hot edges from profiles.
- **Eligibility**: honor `notEligibleToImport`.
- **Export**: if module A imports F from B, B must export F (linkage adjustments / promotion of statics as needed).

### Cache

Backend outputs are keyed by module contents + import set + options. Unchanged modules with the same imports hit `--thinlto-cache-dir` and skip re-opt/codegen. Full LTO does not use this cache the same way (Day 81).

## Algorithm / pipeline walk

```bash
clang -flto=thin -O2 -c a.c -o a.o
clang -flto=thin -O2 -c b.c -o b.o
clang -flto=thin -O2 a.o b.o -o prog -Wl,--thinlto-jobs=8
```

Internally:

1. lld reads summaries from `a.o` / `b.o`.
2. Combined index: liveness, then import sets (e.g. `b` imports `a_fn` if small/hot).
3. For each module, backend runs with a thinlto index describing imports.
4. `FunctionImporter` creates `available_externally` copies.
5. Inliner + rest of `-O2` pipeline.
6. Native `.o` results linked (or fetched from thinlto cache).

Inspect:

```bash
llvm-lto2 run -save-temps ...   # from llvm/test/ThinLTO patterns
# Examine *.import.bc with llvm-dis — imported bodies appear available_externally
```

## Code map + GitHub links

| Role | Path |
|------|------|
| Import computation + importer | [FunctionImport.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/FunctionImport.cpp) |
| Headers | [llvm/include/llvm/Transforms/IPO/FunctionImport.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Transforms/IPO/FunctionImport.h) |
| ThinLTO orchestration | [llvm/lib/LTO/](https://github.com/llvm/llvm-project/blob/main/llvm/lib/LTO/) |
| lld ThinLTO | [lld/ELF/LTO.cpp](https://github.com/llvm/llvm-project/blob/main/lld/ELF/LTO.cpp) |
| Docs | [llvm/docs/ThinLTO.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/ThinLTO.rst) |

## Worked example

```c
/* a.c */
int add1(int x) { return x + 1; }

/* b.c */
int add1(int);
int twice(int x) { return add1(x) + add1(x); }
```

```bash
clang -flto=thin -O2 -c a.c b.c
clang -flto=thin -O2 a.o b.o -o prog -Wl,--save-temps
# disassemble import temp for b if present; expect add1 as available_externally then likely inlined
```

Without ThinLTO, `twice` calls external `add1` twice. With import+inline, expect fewer calls / folded arithmetic subject to thresholds.

## Reading order

1. This note.
2. [Day-83-1](Day-83-1-Extra-FunctionImport-DeepDive.md).
3. [Day-83-2](Day-83-2-Extra-FunctionImport-Examples.md).
4. `computeImportForModule` in `FunctionImport.cpp`.
5. One test in `llvm/test/ThinLTO/X86/import.ll` style files.

## Hands-on

```bash
# Parallelism + cache
mkdir -p /tmp/tcache
clang -flto=thin -O2 a.c b.c -o prog \
  -Wl,--thinlto-jobs=4 \
  -Wl,--thinlto-cache-dir=/tmp/tcache
# Second build should be faster if inputs unchanged
clang -flto=thin -O2 a.c b.c -o prog2 \
  -Wl,--thinlto-cache-dir=/tmp/tcache
ls /tmp/tcache | head
```

## Pitfalls

- Import without enough instr limit → missed inlines; too high → fat backends / longer compiles.
- Forgetting exports when debugging with `llvm-lto2` resolutions.
- Assuming cache helps when compiler flags or import sets change—the key includes those.
- Confusing `available_externally` leftover with linker multiply-defined errors—if cleanup fails, something else is wrong.
- Mixing thin and full objects.

## Neighbors

- Day 82: summaries feed this pass.
- Day 81: full merge alternative.
- Day 85–86: profiles improve import hotness.
- Day 89: WPD also uses the thin index.

## Check yourself

1. **What linkage do imported functions get?** `available_externally`.
2. **What computes the import set?** `computeImportForModule` (and thin-link drivers using it) in `FunctionImport.cpp`.
3. **Name the ELF lld cache flag.** `--thinlto-cache-dir`.
4. **What temp suffix shows imports?** `*.import.bc` with `-save-temps` / `llvm-lto2 -save-temps`.
5. **Why drop available_externally after inlining?** The prevailing definition remains in the original module; the copy existed only for IPO.


## Export lists are first-class

Import into module B from module A implies **export** from A. The thin link records both directions. Export may require:

- Promoting a local (`static`) function to a unique hidden/global name.
- Preventing internalization of that symbol in A’s backend.
- Ensuring the final link sees a single prevailing definition.

When debugging unresolved symbols after ThinLTO, check export promotion before blaming the importer’s IR linker.

## Distributed ThinLTO (awareness)

Large orgs sometimes split thin link and backends across machines: the thin link emits import decisions + indices; remote workers perform backend compiles; objects return for the final link. The algorithm is the same as local ThinLTO; the engineering is cache + path + determinism. `--thinlto-cache-dir` is the local incarnation of “do not redo backends.”

## Import vs inline: separate steps

People say “ThinLTO inlined across TUs.” Mechanically it is two steps:

1. Import → `available_externally` definition visible.
2. Inline → call removed; copy may die.

If import succeeds but inline fails (size, `noinline`, call-site cost), you still paid import cost for little gain. Remarks (`-Rpass=inline`) on the **backend** compile diagnose that. Import-limit tuning without looking at inline remarks is incomplete.

## Interaction with CFI / WPD

Type tests and vtables may be referenced from imported functions. ThinLTO’s index passes for WPD/CFI (Days 89–90) run with whole-program summary visibility; backends then see updated IR (direct calls after devirt, lowered type tests, etc.). Import is one client of the index; WPD is another—do not collapse them into one mental box.

## Flags cheat sheet

| Flag | Where | Role |
|------|-------|------|
| `-flto=thin` | clang compile+link | Enable ThinLTO |
| `--thinlto-jobs=N` | lld | Backend parallelism |
| `--thinlto-cache-dir=DIR` | lld | Backend object cache |
| `--thinlto-cache-policy=...` | lld | Cache pruning policy |
| `-import-instr-limit` | LLVM/LTO options | Import size budget |
| `-save-temps` / `--save-temps` | llvm-lto2 / linker | Dump `*.import.bc` etc. |

Clang documents ThinLTO caching as a **linker** option (`-Wl,--thinlto-cache-dir=...` on ELF lld). Prefer that spelling over remembering unofficial clang driver aliases.

## When import is the wrong tool

- Callee is huge and cold → importing wastes backend time.
- Callee is `interposable` in ways summaries cannot legalize → eligibility blocks you; use full LTO only if you truly have closed-world control.
- Debug builds with `-O0` / `optnone` → little benefit.

## Capstone preview

Day 100 asks you to explain IR deltas. A ThinLTO delta that suddenly shows a callee body is almost certainly **import**, not a mysterious clang CodeGen change. Annotate `available_externally` appearances as Day-83 artifacts in your mental map.

## Extra lab

Dump an `*.import.bc` from an upstream ThinLTO test and confirm `available_externally` before the opt stage deletes it.

### Study checkpoint 1

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 2

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 3

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 4

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.
