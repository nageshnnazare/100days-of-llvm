# Day 116: LLD and the LTO handoff

Extras: [deep dive](Day-116-1-Extra-LLD-DeepDive.md) · [examples](Day-116-2-Extra-LLD-Examples.md)

## Why

Linking normally combines native object files, resolves symbols, lays out sections, and writes an executable.
LTO changes the handoff when an input contains LLVM bitcode: the linker can ask LLVM’s LTO library to compile IR before final native linking.
This makes cross-module optimization possible while preserving the linker’s responsibility for symbol and object-file semantics.
LLD is the linker; it is not an LLVM IR pass.
The key boundary is the transition from input symbol resolution to an LTO plan and then to backend-generated native objects.

Full LTO and ThinLTO use different planning shapes.
Full LTO can merge modules into a larger optimization unit.
ThinLTO builds a compact index during a thin link, then runs parallel backends with import and optimization decisions.
The LLD options `--lto-O`, `--thinlto-jobs`, and `--thinlto-cache-dir` tune this workflow.

## Diagram

```text
+----------------+       +----------------------+       +-------------------+
| .o with        | ----> | LLD symbol           | ----> | ThinLTO index      |
| LLVM bitcode   |       | resolution           |       | prevailing/imports |
+----------------+       +----------+-----------+       +---------+---------+
                                      |                           |
                                      | native or LTO plan        | parallel
                                      v                           v
+----------------+       +----------------------+       +-------------------+
| native .o      | <---- | LLVM LTO backend     | <---- | backend compiles   |
| generated code |       | code generation     |       | each partition     |
+--------+-------+       +----------------------+       +---------+---------+
         |                                                          |
         +-------------------------+--------------------------------+
                                   v
                         +----------------------+
                         | LLD final link       |
                         | sections/relocs     |
                         | executable or dylib |
                         +----------------------+

+----------------+       no IR read       +----------------------+
| native .o only | ---------------------> | LLD ordinary link   |
+----------------+                         | final image        |
                                           +----------------------+
```

Bitcode-bearing inputs enter LLD’s LTO path after the linker has learned their symbols and resolutions.
ThinLTO creates an index and then schedules backend compilations, often in parallel.
Those backends produce native object material that LLD can feed into its final link.
An ordinary native-object-only link has no LLVM IR to open and follows the lower path.
The diagram is a handoff model: exact scheduling and temporary-file details depend on mode and platform.

## The idea

An object file can contain LLVM bitcode plus symbol-table information suitable for the linker.
LLD first needs to understand definitions, references, visibility, linkage, and prevailing choices.
LTO then receives a set of modules and a resolution description rather than an unqualified pile of IR.
The resolution tells the optimizer which symbols are prevailing, which are externally visible, and which are available for internalization.
This information prevents an optimizer from making a local assumption that conflicts with final link semantics.

In ThinLTO, the thin link builds a summary index over the participating modules.
The index guides import decisions and distributes backend work.
Each backend reads its module, applies the plan, runs optimization and code generation, and emits native output.
LLD then performs the ordinary final-link responsibilities on the generated and non-bitcode inputs.

In full LTO, the optimizer can operate on a combined view with broader visibility.
The exact partitioning, caching, and code-generation behavior is implementation-defined.
Both modes preserve the distinction between link resolution and the LLVM pass pipeline.

## Where in the pipeline

A typical build compiles source to native objects or LLVM bitcode-bearing objects.
The linker driver examines inputs and identifies which need ordinary handling and which can use LTO.
LLD’s ELF driver parses command-line options, target settings, libraries, and input files.
Its LTO support constructs or configures an LLVM LTO object and feeds it module inputs and resolutions.
LLVM’s `lib/LTO` performs the LTO planning, optimization, and backend orchestration.
The resulting native object files return to the linker’s normal section, relocation, and output stages.

`--lto-O` controls the optimization level used by LTO.
`--thinlto-jobs` controls or constrains parallel ThinLTO backend jobs.
`--thinlto-cache-dir` enables a cache location for reusable ThinLTO backend results when supported by the workflow.
These options do not convert a non-LTO native link into an IR pass pipeline unless bitcode inputs are present.

## Core concepts

**LLD.** LLVM’s linker family; this note focuses on its ELF driver and final link behavior.

**Bitcode input.** An object-like input whose contents can be consumed by LLVM’s LTO library.

**Resolution.** Linker-provided facts about definitions, references, visibility, and prevailing symbols.

**Prevailing symbol.** The definition selected by link semantics when multiple inputs provide a symbol.

**Internalization.** Restricting visibility of symbols that no longer need to remain externally available.

**Full LTO.** A mode with a broad combined optimization view, subject to implementation planning.

**ThinLTO.** An indexed mode that plans imports and compiles modules in parallel backends.

**Thin link.** The planning stage that creates or consumes cross-module summary information.

**Backend.** The LLVM compilation stage that optimizes a partition/module and emits native code.

**LTO cache.** Reusable backend results and associated metadata keyed by relevant inputs and options.

**Final link.** LLD’s native object processing, layout, relocation, and output construction after LTO material.

## Algorithm or walk

1. The driver parses the target, input paths, libraries, and LTO-related options.
2. LLD reads enough of each input to classify object format and collect symbol information.
3. It creates resolutions describing prevailing definitions, visibility, and participation in the link.
4. Native-only inputs remain in the ordinary linker path.
5. Bitcode inputs are handed to the LLVM LTO library through LLD’s LTO integration.
6. Full LTO forms its optimization unit according to the selected mode and options.
7. ThinLTO performs a thin link and builds an index from module summaries.
8. The plan determines imports, exports, internalization, partitions, and backend work.
9. Backends run LLVM optimization and code generation, commonly in parallel for ThinLTO.
10. Each backend emits native object material and may consult the ThinLTO cache.
11. LLD combines generated objects with ordinary native inputs.
12. The final ELF link resolves remaining references, lays out sections, applies relocations, and writes the output.

The exact ownership of a step can move between LLD and `llvm/lib/LTO` as the implementation evolves.
The durable boundary is that LLD supplies link facts and consumes native output, while LLVM performs IR compilation.

## Code map

The ELF LTO integration is in
[LTO.cpp](https://github.com/llvm/llvm-project/blob/main/lld/ELF/LTO.cpp).
The ELF driver and command-line/input setup are in
[Driver.cpp](https://github.com/llvm/llvm-project/blob/main/lld/ELF/Driver.cpp).
The LLVM-side LTO implementation lives under
[llvm/lib/LTO](https://github.com/llvm/llvm-project/tree/main/llvm/lib/LTO).
Follow the driver’s input classification into LTO configuration, resolution construction, and backend invocation.
Then follow the LTO library’s full-link and thin-link paths into code generation.
Use class and function names such as the LTO object and driver entry points rather than line numbers.

For source-level experiments, search for `--lto-O`, `--thinlto-jobs`, and `--thinlto-cache-dir`.
Then inspect how those options reach LTO configuration.
Use debug output and generated temporary artifacts carefully; their names and exact locations are implementation details.

## Worked example

Compile a pair of translation units to bitcode-bearing objects:

```bash
clang -flto=thin -c a.c -o a.o
clang -flto=thin -c b.c -o b.o
ld.lld a.o b.o -o app --thinlto-jobs=2 --thinlto-cache-dir=.thinlto-cache
```

The compile commands put LLVM IR into the object-like inputs.
The LLD invocation can create a ThinLTO plan, run backend jobs, and perform the final link.
The cache may retain reusable backend results when the inputs and configuration permit reuse.
The exact executable requirements and system libraries depend on the target environment.

Compare with:

```bash
clang -c a.c -o a-native.o
clang -c b.c -o b-native.o
ld.lld a-native.o b-native.o -o app-native
```

The second link receives native objects only, so it does not open LLVM IR or run LTO backends.
Both links still perform symbol resolution and final native layout.

## Hands-on

Use the requested IR recipe to inspect the front-end boundary:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes a.c -o a.ll
llvm-as a.ll -o a.bc
```

For an actual LTO link, prefer the compiler driver because it supplies compatible runtime and target options:

```bash
clang -flto=thin a.c b.c -O2 -fuse-ld=lld \
  -Wl,--thinlto-jobs=2 -Wl,--thinlto-cache-dir=.thinlto-cache -o app
```

Inspect the command’s diagnostics and the cache directory rather than assuming every backend writes a permanent `.o`.
Use `-Wl,--lto-O,1` or the driver’s supported spelling to experiment with LTO optimization level.
Option forwarding is driver-specific, so verify the resulting linker command when in doubt.

## Pitfalls

Do not describe LLD as an LLVM IR optimization pass.
Do not assume a native `.o` contains bitcode merely because it came from Clang.
Do not skip resolution facts when explaining LTO; prevailing symbols affect optimization legality.
Do not confuse a ThinLTO index with compiled machine code.
Do not assume `--thinlto-jobs` changes the final link’s ordinary relocation work.
Do not assume the cache is valid across all compiler, target, option, and input changes.
Do not treat full LTO and ThinLTO as identical pipelines.
Do not assume a linker command using `-flto` is portable across every driver and platform.
Do not invent source line numbers for LLD or LTO internals; cite function/class names and repository paths.

## Neighbors

LLVM’s `lib/LTO` is the immediate library neighbor of LLD’s ELF integration.
The bitcode reader supplies modules to LTO, while the native object writer supplies backend output.
The symbol table and ELF linker model determine prevailing and visibility resolutions.
The pass manager runs inside the LTO backend after the handoff, not as a replacement for LLD.
ThinLTO summaries connect bitcode serialization to distributed optimization planning.
The object cache, filesystem, and job scheduler affect performance and reproducibility.
The final ELF writer, relocation resolver, and dynamic linker model complete the native-linking side.

## Check yourself (with answers)

1. Is LLD itself an LLVM IR pass?

   **Answer:** No. It is a linker that integrates with LLVM LTO when inputs and options require it.

2. What does a resolution communicate?

   **Answer:** Linker facts such as prevailing definitions, references, visibility, and availability.

3. What is the ThinLTO index for?

   **Answer:** Planning imports, exports, internalization, partitions, and parallel backend work.

4. What does a ThinLTO backend emit?

   **Answer:** Native object material that can be consumed by the final linker.

5. What does `--lto-O` control?

   **Answer:** The optimization level used by the LTO compilation path.

6. What does `--thinlto-jobs` influence?

   **Answer:** The parallelism or job count for ThinLTO backend work.

7. What does `--thinlto-cache-dir` provide?

   **Answer:** A location for reusable ThinLTO backend cache data when the workflow supports it.

8. What happens in a native-only link?

   **Answer:** LLD performs ordinary native linking and never opens LLVM IR for LTO.
