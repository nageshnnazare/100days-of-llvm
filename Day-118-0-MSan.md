# Day 118: MemorySanitizer

Extras: [deep dive](Day-118-1-Extra-MSan-DeepDive.md) · [examples](Day-118-2-Extra-MSan-Examples.md)

MemorySanitizer, or MSan, finds uses of uninitialized data.  Its LLVM
instrumentation propagates shadow state alongside application values and can
also propagate origins that explain where an uninitialized value came from.
Implementation: [`llvm/lib/Transforms/Instrumentation/MemorySanitizer.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/MemorySanitizer.cpp).

## Why

Reading an uninitialized automatic variable is undefined behavior in common C
and C++ programs.

The bug may appear far from the missing initialization.

A branch, array index, system call argument, or comparison can consume the
uninitialized value.

Ordinary tests often miss the path that exposes it.

MSan makes the hidden state explicit at runtime.

It instruments loads, stores, calls, returns, and checks.

The runtime reports when poisoned data reaches an operation that requires a
defined value.

This is different from checking whether an address is in bounds.

AddressSanitizer focuses on addressability and red zones.

MSan focuses on initialization of the bits in a value.

## Diagram

```text
  application value                 shadow state
  +------------------+              +--------------+
  | %x = load i32    | ------------>| 1111 1111    |
  | actual bits      |              | poisoned     |
  +------------------+              +--------------+
            |                                |
            | icmp / branch                  |
            +------------------------------->|
                                             v
                                  +----------------------+
                                  | MSan report: use of  |
                                  | uninitialized value  |
                                  +----------------------+
```

The application load produces a normal value and a corresponding shadow value.
Shadow bits indicate which value bits are uninitialized, with the precise
encoding handled by the runtime and instrumentation.  Shadow propagates through
ordinary arithmetic and comparisons.  A branch on poisoned state reaches a
check that reports the use.  Origin tracking can attach a history identifier to
the shadow so the report points toward the creation site.

## The idea

MSan inserts shadow operations next to ordinary IR operations.

An initialized value has clean shadow.

A value loaded from uninitialized storage receives poisoned shadow.

Operations combine operand shadows according to the operation's data flow.

A store writes both application data and corresponding shadow state.

A load reads both the application bytes and shadow bytes.

Calls require a boundary policy because the callee may be instrumented or not.

Instrumented functions exchange shadow information through ABI-compatible
conventions selected by the MSan implementation.

The runtime interceptors model important library functions.

Origin tracking adds a second metadata path for diagnostic provenance.

The goal is to report a use, not merely the first moment poison entered memory.

## Where in the pipeline

The main instrumentation source is
[`MemorySanitizer.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/MemorySanitizer.cpp).

Build a program with Clang:

```bash
clang -fsanitize=memory -g -O1 test.c -o test
```

Use `-fsanitize-memory-track-origins=2` when origin diagnostics are needed and
supported by the toolchain.

The sanitizer is normally used during compilation and linking, not by running
MSan over arbitrary already-built machine code.

The optimization level changes the generated code and stack presentation.

Use an instrumented runtime and compatible interceptors.

MSan is typically used on supported 64-bit platforms with a compiler-runtime
build that includes the sanitizer libraries.

For LLVM IR study, the relevant pass can be inspected in the instrumentation
pipeline, but the full runtime behavior requires the linked MSan runtime.

## Core concepts

### Shadow memory

Shadow memory stores definedness information associated with application memory
and register values.

MSan's shadow mapping is different from ASan's addressability mapping.

Do not infer a shared byte-for-byte layout from ASan documentation.

### Poison

Poison means that some or all bits are not known to have been initialized.

Poison is propagated conservatively through data-flow operations.

The report occurs when an operation demands a defined result.

### Origin

An origin identifies a useful history for an uninitialized value.

It may identify an allocation, stack site, or copied origin chain.

Origins consume memory and runtime overhead, so tracking is configurable.

### Interceptors

Library interceptors teach MSan about functions that initialize, copy, or
consume memory.

They are essential at common libc and system interfaces.

### ABI boundary

Instrumented and uninstrumented code do not freely exchange shadow state.

An uninstrumented function can return bytes without the metadata MSan needs.

## Algorithm or walk

The instrumentation pass visits functions and instructions.

It creates shadow values for arguments, results, loads, stores, and relevant
temporaries.

For a load, it computes the application address and shadow address.

It loads the normal value and its shadow.

For a store, it writes the normal value and shadow to their respective
locations.

For arithmetic, it emits shadow propagation matching the operation's semantics.

For a branch condition, it emits a check for poisoned bits.

The check calls the runtime reporting path when the condition is not fully
defined.

At function boundaries, the pass follows MSan ABI rules and attributes.

Special cases model operations such as memcpy, memset, atomic access, and
vector values.

The exact emitted sequence depends on target, optimization, and runtime mode.

## Code map

Start with `MemorySanitizer.cpp` and its pass registration.

Find the visitor or instrumentation routines for loads and stores.

Then inspect the handling of calls, returns, branches, and memory intrinsics.

Look for code that creates shadow and origin values.

Runtime support is in the compiler-rt MSan implementation rather than only in
the LLVM transform.

The sanitizer test suite under `compiler-rt/test/msan` demonstrates reports,
interceptors, origins, and platform assumptions.

The LLVM transform tests under `llvm/test/Instrumentation/MemorySanitizer`
show IR-level expectations.

Use function and class names when navigating moving source; source line numbers
are not stable references.

## Worked example

```c
int choose(void) {
  int x;
  return x ? 7 : 9;
}
```

The automatic object `x` has not been initialized.

Its load receives poisoned shadow.

The comparison and branch condition inherit that shadow.

MSan reports a use of uninitialized value at the control-flow decision.

The report may include an origin when origin tracking is enabled.

Initializing `x` before the branch makes the shadow clean.

```c
int choose(void) {
  int x = 0;
  return x ? 7 : 9;
}
```

The important behavior is the shadow transition, not a particular assembly
sequence.

## Hands-on

Create and compile a deliberately faulty test:

```bash
cat > msan.c <<'EOF'
int main(void) {
  int x;
  return x ? 0 : 1;
}
EOF
clang -fsanitize=memory -g -O1 msan.c -o msan
./msan
```

Expected output is an MSan report about a use of uninitialized value, subject to
toolchain and platform details.

Try origin tracking:

```bash
clang -fsanitize=memory -fsanitize-memory-track-origins=2 -g -O1 msan.c -o msan-origin
./msan-origin
```

Then initialize `x` and confirm the report disappears.

Build all participating source and libraries with MSan when testing a larger
program.

## Pitfalls

MSan is not a drop-in check for a binary built from ordinary system libraries.

You must compile all code, including libc, with MSan instrumentation or use a
compatible instrumented libc build.

Instrumented and uninstrumented code do not mix cleanly at boundaries because
shadow state is missing or mismatched.

This is the source of many false positives and confusing reports.

Do not confuse an uninitialized pointer with an invalid address report; the
tools diagnose different properties.

Inline assembly can hide data flow from the instrumenter.

Custom allocators and foreign runtimes need explicit integration.

Origin tracking costs additional memory and execution time.

Optimization can move instructions and change report locations while leaving
the underlying bug intact.

## Neighbors

AddressSanitizer tracks addressability, red zones, and use-after-free patterns.

UndefinedBehaviorSanitizer checks selected language-level undefined behaviors.

ThreadSanitizer tracks data races.

DataFlowSanitizer, or DFSan, is a different shadow system: it propagates
application-defined labels through data flow rather than MSan definedness
poison.  DFSan answers where data came from, while MSan answers whether data
was initialized.  They are distinct instrumentation modes with different
ABIs, runtimes, and intended analyses.

Valgrind Memcheck also diagnoses undefined values, but it has a different
execution and instrumentation model.

## Check yourself (with answers)

1. What does MSan shadow represent?

   Answer: whether application bits are initialized enough for their use.

2. Why is libc instrumentation important?

   Answer: library code reads and writes application memory; without compatible
   shadow propagation, boundaries can produce false positives or lose state.

3. What does origin tracking add?

   Answer: provenance information that helps identify where poison was created
   or copied.

4. Is MSan the same as ASan?

   Answer: no; MSan tracks initialization, while ASan tracks addressability and
   memory lifetime errors.

5. What should a user do when instrumented and uninstrumented code mix?

   Answer: rebuild the participating code and libraries with MSan or use the
   supported instrumented interfaces; do not assume ordinary binaries preserve
   shadow state.

