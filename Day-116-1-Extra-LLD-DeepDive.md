# Day 116 Extra: LLD and LTO handoff deep dive

Related notes: [main LLD note](Day-116-0-LLD.md) · [examples](Day-116-2-Extra-LLD-Examples.md)

## Why this deserves a deeper look

The difficult part of LTO is not simply “run optimization at link time.”
The linker has already established facts about symbol ownership, visibility, and reachability.
LLVM must receive those facts before it inlines, internalizes, imports, or discards definitions.
ThinLTO then separates global planning from per-module compilation so work can scale across cores or machines.
Following this handoff prevents the common mistake of assigning every LTO behavior to either LLD or one IR pass.

## Diagram

```text
                 +---------------------+
                 | input files         |
                 | native + bitcode    |
                 +----------+----------+
                            |
                            v
                 +---------------------+
                 | ELF driver           |
                 | parse/classify       |
                 +----------+----------+
                            |
                            v
                 +---------------------+
                 | symbol resolutions   |
                 | prevailing/visible   |
                 +-----+-----------+-----+
                       |           |
             native    |           | bitcode
                       v           v
              +--------+--+   +---+----------------+
              | normal     |   | llvm::lto::LTO    |
              | linker     |   | full or thin mode |
              +--------+---+   +---+----------------
                       |           |
                       |           v
                       |    +------+-------+
                       |    | summary/index |
                       |    +------+-------+
                       |           |
                       |           v
                       |    +------+-------+
                       |    | backend jobs |
                       |    | opt + codegen|
                       |    +------+-------+
                       |           |
                       +-----------v
                            +------+------+
                            | final ELF   |
                            | layout/link |
                            +-------------+
```

This diagram follows ownership and input classification rather than showing a simple file conversion.
Resolutions fan out to both ordinary native handling and the LLVM LTO path.
ThinLTO’s index sits between global facts and backend jobs, while full LTO may use a broader combined unit.
The final ELF stage reunites native inputs and backend-generated material.
No edge implies that LLD itself implements every LLVM optimization.

## Input classification

LLD must recognize object format and inspect enough of an input to find symbols.
An LTO input carries bitcode in a container that still participates in link-level symbol resolution.
Native objects already carry machine code and relocation information.
Archives add lazy extraction rules, so input order and symbol demand can affect which members participate.
The LTO path cannot ignore those rules without changing link semantics.

The driver also collects target options and linker policy.
Those settings need to reach code generation so an LTO-produced object agrees with the final link target.
Mismatched target features can change both legality and the generated ABI.

## Resolutions and prevailing definitions

When multiple inputs define a symbol, the linker determines which definition prevails.
The LTO interface receives a resolution for each relevant symbol in each bitcode module.
Flags can communicate whether a symbol is visible outside the link, whether it is used, and whether it can be internalized.
The optimizer can then make cross-module decisions with knowledge of the final link boundary.
Without this handoff, deleting or privatizing a symbol could break an unresolved reference or dynamic export.

Prevailing does not mean “the optimizer may do anything.”
Weak, common, hidden, protected, and externally visible symbols have different semantics.
The exact resolution fields and names are API details, but the principle is stable: link semantics constrain IR transformation.

## Full LTO

Full LTO gives the optimizer a broad view of participating modules.
It can expose calls and definitions that separate compilation would keep apart.
The LTO library creates the compilation unit and invokes the appropriate LLVM pipeline and backend.
The result is native object material for LLD’s ordinary final stages.
Memory and compile-time costs can be higher because more IR is considered together.

Full LTO still needs the linker's resolution facts.
Whole-program visibility is not identical to “all symbols are private.”
Runtime boundaries, exports, interposition, and platform ABI rules remain relevant.

## ThinLTO

ThinLTO stores compact summaries of cross-module facts instead of merging every function body during the planning step.
The thin link builds an index and uses it to decide which definitions should be imported.
Backend jobs then read individual modules and apply those decisions locally.
This allows parallel compilation and can reduce peak memory compared with one monolithic unit.
The result is still subject to the final link’s symbol and ABI requirements.

The ThinLTO cache is keyed by enough configuration and input state to avoid reusing an incompatible backend result.
Changing optimization options, target features, module content, or relevant resolutions can invalidate a cache entry.
Cache hits improve time; they do not change the semantic role of the final link.

## Option flow

`--lto-O` is an LLD option that affects the LTO optimization level.
`--thinlto-jobs` controls backend concurrency, subject to available resources and implementation policy.
`--thinlto-cache-dir` names a directory for ThinLTO cache data.
The compiler driver may pass these options using `-Wl,` syntax.
The driver’s spelling and defaults should be verified for the installed toolchain.

Job parallelism can change wall time and resource pressure without changing the intended IR semantics.
The cache can change whether a backend executes, which means tracing one build may not represent a cold build.
For performance experiments, record cache state and job count.

## Reading the implementation

Start with
[Driver.cpp](https://github.com/llvm/llvm-project/blob/main/lld/ELF/Driver.cpp)
to see input setup, option handling, and the transition into the linker’s internal model.
Then inspect
[LTO.cpp](https://github.com/llvm/llvm-project/blob/main/lld/ELF/LTO.cpp)
for resolution transfer, module collection, and backend result handling.
Follow calls into
[llvm/lib/LTO](https://github.com/llvm/llvm-project/tree/main/llvm/lib/LTO)
to see where full and thin planning diverge.
Search for option names and resolution structures rather than relying on source positions.

A productive trace has three checkpoints:
the symbols LLD resolved, the LTO plan/index, and the native objects returned to the linker.
If the first checkpoint is wrong, the later optimizer behavior may be perfectly consistent with bad inputs.
If the first two are right but output is surprising, inspect backend options and target features.

## Diagnostic strategy

1. Confirm that the input really contains bitcode and not native machine code.
2. Confirm that the link uses the intended LLD and that `-fuse-ld=lld` reached the driver.
3. Compare a native-only build with `-flto` using the same source and target options.
4. Record `--lto-O`, job count, cache directory, and cache warm/cold state.
5. Use linker diagnostics for symbol errors and LLVM diagnostics for IR/LTO errors.
6. Inspect generated artifacts only as implementation evidence, not as a stable file contract.

An undefined symbol is usually a resolution or ordinary-link issue, even when LTO is enabled.
A failed IR read is an LTO/bitcode compatibility issue.
A different performance result can come from imports, cost modeling, target features, or cache reuse.
Keep those categories separate.

## Takeaways

LLD supplies link context; LLVM LTO supplies IR compilation and code generation.
Resolutions and prevailing symbols are the contract between those components.
ThinLTO adds a summary/index planning phase before parallel backends.
The final link consumes native objects whether they came from ordinary compilation or LTO.
Option flow and cache state are essential to reproducible LTO experiments.
