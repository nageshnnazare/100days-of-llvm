# Day 81 Extra: Full LTO — Implementation Deep Dive

Pair with [Day-81-0-LTO.md](Day-81-0-LTO.md) and [Day-81-2-Extra-LTO-Examples.md](Day-81-2-Extra-LTO-Examples.md). This note focuses on `lto::LTO`, `lto::Config`, and `LTOBackend`.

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

## `lto::Config`

Defined with the LTO headers under [llvm/include/llvm/LTO/Config.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/LTO/Config.h). Think of it as the knobs the linker passes into LLVM:

- Optimization level / pipeline selection (mirrors `-O0`…`-O3` / `-Os` / `-Oz` ideas).
- CPU, features, target options for codegen.
- Remark files, stats, save-temps directories.
- Whether to run the optimizer at all (codegen-only paths for tests).
- Hooks for custom pipelines (PassBuilder callbacks).

When you run `clang -flto -O2`, the driver and linker translate those flags into a filled `Config` before constructing `lto::LTO`.

## Class `lto::LTO`

Implementation: [llvm/lib/LTO/LTO.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/LTO/LTO.cpp). Header: [llvm/include/llvm/LTO/LTO.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/LTO/LTO.h).

Responsibilities at a high level:

1. **Ingest modules** — bitcode buffers from the linker, each with a list of symbol resolutions.
2. **Validate / combine** — build the combined module (full LTO) or feed ThinLTO’s summary-based path (same class family also participates in ThinLTO flows; keep modes straight when reading).
3. **Drive backends** — call into backend code that optimizes and codegens, returning native object buffers to the linker.

Symbol resolution records answer, per global:

- Is this the prevailing definition?
- Is the symbol visible outside the LTO unit / exported to the dynamic symbol table?
- Are there previous definitions / unresolved references that constrain internalization?

Reading tip: follow one `add`/`run` path in `LTO.cpp` with a tiny two-file `llvm-lto2` invocation from the test suite open beside you.

## Resolutions and internalization

Internalization is the LTO analogue of marking everything `static` that the linker proves is unused outside the LTO set. Afterward:

- GlobalDCE and friends can delete unreferenced internals.
- The inliner and IPSCCP see private linkage and fewer ABI constraints.
- Symbol names may be renamed; do not rely on `nm` stability for internalized symbols.

If a symbol must remain address-taken from outside (JIT, plugins), the resolution must mark it exported or the link will break at runtime even if it succeeds at build time.

## `LTOBackend.cpp`

[llvm/lib/LTO/LTOBackend.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/LTO/LTOBackend.cpp) is where a (combined or partitioned) `Module` meets PassBuilder and codegen:

1. Optionally run the middle-end pipeline using `Config`.
2. Run the codegen pipeline (or emit bitcode if requested for testing).
3. Produce an object file buffer for the linker.

Partitions: for very large merged modules, codegen can be split so each partition is a separate codegen unit while still having been optimized with whole-program IR knowledge. The exact partitioning strategy is in the LTO library; treat it as an engineering bound on memory, not a second ThinLTO.

## Linker side: lld

[lld/ELF/LTO.cpp](https://github.com/llvm/llvm-project/blob/main/lld/ELF/LTO.cpp) (and COFF/Mach-O counterparts under `lld/`) is the production glue:

- Collects bitcode input files.
- Builds resolutions from lld’s symbol table.
- Constructs `lto::LTO` + `Config` from command-line LTO options.
- Writes temporary objects / feeds results back into the ELF link.

Gold’s LLVMgold plugin historically filled the same role for GNU gold; many modern toolchains prefer lld.

## `llvm-lto2` as a microscope

`llvm-lto2` talks to the same APIs without needing a full program link. LLVM’s LTO tests pass explicit resolution strings on the command line. When debugging “why wasn’t this internalized?”, reproduce with `llvm-lto2` and the resolution flags from a failing test under `llvm/test/LTO/`.

Useful habits:

```bash
llvm-lto2 --help
# Then copy a RUN: line from llvm/test/LTO/ and shrink it
```

## Full LTO vs the ThinLTO cache

ThinLTO backends can hash module + import set + options and reuse objects from `--thinlto-cache-dir` (lld). Full LTO’s merged-module work is different: changing one input bitcode typically invalidates the combined optimization result. Do not document full LTO as “using the ThinLTO cache”; if a linker has generic LTO caching experiments, they are separate from the standard ThinLTO cache design.

## Interaction with pipelines you already know

Once the combined module exists, the mid-end is largely the same PassBuilder pipeline as a normal `-O2` compile: instcombine, inlining, GVN, loop passes, vectorizers, etc. What changes is *visibility*—more callees, more constants, more dead globals. That is why Days 2–40 keep paying rent under LTO.

## Debugging tips

- Save temps / `-Wl,--save-temps` (lld) to inspect preopt / opt / precodegen bitcode when available.
- Remarks: enable optimization remarks in `Config` / clang remark flags to see cross-module inlines.
- Compare `clang -O2` per-TU vs `clang -flto -O2` with `llvm-diff` on extracted IR when studying a single function.

## What to read next

1. `Config.h` field list — know every knob by name.
2. One full-LTO test in `llvm/test/LTO/` end to end.
3. Day 82 — how ThinLTO replaces the merge with summaries.


## Walkthrough: constructing `lto::LTO` (reader’s checklist)

When you open `LTO.cpp`, sketch this sequence in notes:

1. Construct `lto::LTO` with a `Config` and a backend-output callback the linker provides.
2. For each input bitcode buffer, call the add-module API with a parallel array of symbol resolutions.
3. After all modules are added, run the LTO pipeline (`run` or equivalent entry your version exposes).
4. As native objects are produced, the callback gives them back to lld/gold to continue the link.

Do not skim resolutions. A single wrong “exported” bit is the difference between a 10% size win and a plugin that `dlsym`s a now-internal symbol.

## `Config` fields worth memorizing

Skim `Config.h` and mark:

- CPU / Features / Options — must match what non-LTO objects expect or you get exotic ABI mismatches at final link.
- `OptLevel` / pipeline selection — LTO is not “always O3”; the driver passes the user’s `-O`.
- Remark and stats paths — your first tool when “LTO didn’t inline X”.
- Save-temps / intermediate bitcode dumps — essential for teaching.

Hooks that register PassBuilder callbacks are how out-of-tree pipelines customize LTO without forking `LTOBackend.cpp`.

## Internalize pass timing

Internalization must happen **after** resolutions are known and **before** aggressive IPO assumes private linkage. If you experiment with custom pipelines, putting internalization too late leaves interposable symbols that block optimization; too early without resolutions is unsafe.

## Comparing gold plugin vs lld

| | gold plugin | lld |
|--|-------------|-----|
| Integration | Plugin API into GNU gold | Native LTO in lld |
| Options | `-plugin-opt=...` style | lld LTO flags / `-mllvm` threading |
| Modern default | Legacy in many distros | Preferred in LLVM-centric builds |

When a tutorial mentions `LLVMgold.so`, translate the concepts to lld’s `lld/ELF/LTO.cpp` for current practice.

## Testing strategy used upstream

LLVM rarely tests full LTO only through clang end-to-end in unit tests. Prefer:

1. `llvm-lto2` with explicit `-r` resolutions.
2. `lld` tests under `lld/test/ELF/lto/`.
3. Occasional clang driver tests.

Reproduce bugs at the lowest layer that still shows the failure—often `llvm-lto2` is enough and far faster than a full app link.

## Save-temps archaeology

Typical stages you may see (names vary by version):

- preopt bitcode — merged, before heavy opt
- internalize / promote stages
- opt / precodegen bitcode
- native object

Disassemble each with `llvm-dis` and `diff -u` to see which stage deleted your function or altered a call. That habit transfers directly to ThinLTO’s `*.import.bc` temps on Day 83.

## Linkage taxonomy refresher for LTO readers

Re-read LLVM linkage kinds with LTO eyes: `internal`, `private`, `linkonce_odr`, `weak_odr`, `external`, `available_externally`. Full LTO turns many `external` non-exported symbols into `internal`. ThinLTO import invents `available_externally` copies. Mixing those stories is a common source of confusion in code reviews.

## One more lab

Take `llvm/test/LTO`’s smallest test, run it with `llvm-lit -v`, then re-run the `llvm-lto2` command by hand with `-save-temps`. Disassemble the first bitcode temp and identify a symbol that was internalized. That single observation locks the resolution story in place better than another paragraph of prose.
