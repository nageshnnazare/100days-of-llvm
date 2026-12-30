# Day 118 Extra: MemorySanitizer shadow and origins

Main note: [Day-118-0-MSan.md](Day-118-0-MSan.md). Examples: [Day-118-2-Extra-MSan-Examples.md](Day-118-2-Extra-MSan-Examples.md).

This note follows the value, shadow, and origin paths through instrumentation.
MSan is a compiler/runtime system, so reading only the LLVM pass is not enough
to understand library boundaries or reports.

## Implementation map

The LLVM transform is
[`llvm/lib/Transforms/Instrumentation/MemorySanitizer.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/MemorySanitizer.cpp).

The runtime implementation is in compiler-rt's MSan sources.

LLVM IR instrumentation establishes data-flow operations.

The runtime provides reporting, shadow mapping support, interceptors, and
process-level initialization.

Clang's sanitizer options select the instrumentation and link the runtime.

Compiler-rt tests are therefore as important as LLVM IR tests.

## Diagram

```text
              function boundary
       +-------------------------------+
       | value ABI   | shadow ABI      |
caller +------------>|-----------------+ callee
       | origin id   | origin metadata |
       +-------------------------------+
              |                 |
              v                 v
       [application state] [MSan runtime]
              |                 |
              +------ report -+
```

An instrumented call has both an application-value story and a metadata story.
The shadow ABI carries definedness that ordinary machine values do not carry.
Origin metadata is a diagnostic supplement rather than the definedness itself.
The runtime consumes the metadata when a check detects poisoned data.  An
uninstrumented callee can preserve ordinary bytes while dropping the metadata,
which explains why mixed builds are unreliable.

## Shadow semantics

MSan models definedness at the granularity required by the target and IR value.

A scalar can have a clean shadow, a fully poisoned shadow, or partially
poisoned bits.

The pass propagates shadow through instructions rather than trying to recover
source-level variable initialization.

An operation's shadow transfer is chosen to conservatively model whether its
result depends on undefined input.

Loads fetch shadow from the shadow mapping associated with the address.

Stores write shadow as well as the application bytes.

Memintrinsics need special treatment because they move ranges of bytes.

Vector operations carry vector-shaped value and shadow information.

Branches and selected sinks invoke checks when definedness is required.

Not every use is equally dangerous; reporting policy is part of the sanitizer
design.

## Origin semantics

An origin is a compact identifier for the history of poison.

The shadow answers “is this value defined?”

The origin answers “where did this undefinedness likely come from?”

Copying poison can copy or combine origins.

Origin tracking has levels that trade detail for overhead.

An origin is not a proof of the exact source-level cause.

It is a debugging aid that narrows the search.

Reports can show a stack associated with the origin allocation or store.

The runtime maintains origin metadata using target-specific mapping strategies.

## Instrumentation walk

The function pass establishes the shadow state for incoming arguments.

It instruments allocas and initializes their shadow according to language and
sanitizer rules.

It instruments loads by loading both value and shadow.

It instruments stores by storing both value and shadow.

It lowers or models memory intrinsics.

It propagates metadata through arithmetic, casts, selects, and PHIs.

It inserts checks at branches, returns, calls, and other sinks as required.

It handles exceptional control-flow edges conservatively.

It emits function entry and exit support for the MSan ABI.

It preserves enough debug information for useful diagnostics when possible.

## Stack and heap state

An uninitialized alloca begins poisoned unless code initializes it.

Partial stores can clear only portions of the shadow.

Heap allocation interceptors mark fresh memory as uninitialized.

Initialization routines clear shadow for bytes they define.

Deallocation and reuse require runtime cooperation to avoid stale metadata.

Stack lifetime intrinsics can affect when the instrumenter treats storage as
active.

Placement and optimization can merge, split, or eliminate operations, so the
shadow transformation follows IR semantics rather than source variable names.

## Calls and ABI

An instrumented caller and callee exchange shadow through MSan conventions.

The ordinary return register alone cannot communicate whether returned bits are
defined.

Arguments likewise need associated metadata.

Interceptors wrap common libc routines and model their effects.

An interceptor may mark an output buffer initialized after a successful read,
or preserve poison for a copying operation.

An ordinary prebuilt library does not automatically do this.

This is why “compile the program with `-fsanitize=memory`” is not sufficient for
every dependency graph.

Foreign-function interfaces and inline assembly need explicit annotations or
careful wrappers.

## Diagnostics

At a report site, the runtime prints the kind of use and a stack trace.

With origins, it prints additional history for the poisoned bits.

The first reported use is not necessarily where the bug began.

Read backward through the origin and data flow.

Optimization can obscure source correspondence, so `-g` and a moderate
optimization level are useful during diagnosis.

Suppressions and ignore lists should be narrow and justified.

Silencing a library boundary without understanding its shadow contract can hide
real bugs.

## Runtime boundary failure

Suppose an uninstrumented function returns an uninitialized byte.

The caller receives the byte but not a trustworthy shadow value.

The caller may see false poison, missing poison, or an ABI mismatch.

Suppose an uninstrumented function initializes a buffer.

MSan may still consider the buffer poisoned because no shadow store occurred.

An interceptor or instrumented implementation fixes this by updating shadow.

This is a correctness limitation, not merely a performance inconvenience.

## Relation to DFSan

DFSan also propagates metadata beside values, but its metadata is a label for
taint or data provenance.

MSan's metadata is definedness and origin.

DFSan can answer whether a value came from an input source.

MSan can answer whether a value was initialized before use.

Their runtimes and ABI conventions differ.

Do not use a DFSan label as a substitute for MSan poison.

## Source navigation checklist

Read pass registration and command-line option handling.

Find the routines that build shadow values for instructions.

Find call and return lowering.

Find alloca, load, store, and intrinsic visitors.

Then inspect compiler-rt interceptors for the library routine in question.

Use sanitizer tests to learn the supported diagnostic contract.

Function and class names are durable navigation anchors; line numbers are not.

## Practical trade-offs

MSan can impose substantial memory overhead because shadow and origins are
maintained in addition to application state.

Origin level increases diagnostic detail and cost.

Optimization can reduce overhead but complicate diagnosis.

Instrumented builds should be kept consistent across the tested process.

The cleanest workflow is a dedicated MSan build configuration.

## Review questions

Check whether every new IR memory path has shadow semantics.

Check whether a new interceptor marks outputs with the correct definedness.

Check whether call ABI changes are coordinated with compiler-rt.

Check whether diagnostics remain useful with and without origins.

Check whether tests exercise partial initialization and boundary behavior.

## Summary

MSan is a coupled LLVM pass and runtime.

The pass shadows values and memory; the runtime maps metadata and reports
violations.

Origins supplement shadow with diagnostic history.

The instrumented boundary is part of the correctness model.

