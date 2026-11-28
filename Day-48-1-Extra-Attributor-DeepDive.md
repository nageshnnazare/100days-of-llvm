# Day 48 Extra: Attributor Deep Dive

Companion to [Day-48-0-Attributor.md](Day-48-0-Attributor.md). Examples: [Day-48-2-Extra-Attributor-Examples.md](Day-48-2-Extra-Attributor-Examples.md).

## Diagram

```text
   define void @f(ptr %p) {
     %v = load i32, ptr %p
     ret ...
   }

   Attributor abstract attributes, fixed point:

     %p: nonnull?   dereferenceable(4)?   nocapture?
     @f: norecurse? nosync?               memory(read)?

   each attribute is a lattice element.
   A use that might store %p sets nocapture
   to "no". When nothing changes, the IR
   is annotated with the ones that stuck.
```

The Attributor does not run one analysis per attribute. It propagates many attributes together until a fixed point, because `nonnull` helps prove `dereferenceable`, which helps prove a load is safe. The result is annotations on functions and arguments that later passes trust. A single escaping use is enough to keep an attribute at its pessimistic value.

## 1. Framework responsibilities

[`Attributor.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/Attributor.cpp) owns:

- Creating / looking up abstract attributes (`getAAFor`).
- The fixpoint iteration engine and budget.
- Call-graph / deletion updates when manifestation deletes functions.
- Module vs CGSCC modes (`AttributorPass`, `AttributorCGSCCPass`, light variants).

[`AttributorAttributes.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/AttributorAttributes.cpp) hosts the AA class implementations—this file is huge; pick one attribute family per study session.

## 2. Anatomy of an AA

Each abstract attribute roughly provides:

- **State** — lattice / boolean / set of known facts.
- **`initialize`** — seed from IR attributes already present, callees, etc.
- **`updateImpl`** — strengthen or weaken using other AAs and IR inspection.
- **`manifest`** — write LLVM IR attributes or simplify instructions.
- **Statistics / debugging** — `LLVM_DEBUG` under `attributor`.

Dependencies: `AANoUnwind` may query callees’ `AANoUnwind`; memory AAs query arg AAs for `nocapture`. The framework tracks dependencies so updates reschedule dependents.

## 3. Optimistic fixpoint pitfalls

If you start assuming `willreturn` and never find an infinite loop, you keep `willreturn`. If you miss a recursive cycle without progress, you might incorrectly manifest. AAs that are optimistic must either:

- Enumerate all required checks, or
- Fall to pessimistic when IR is too hard.

When reading an AA, always note whether it is optimistic or pessimistic at init.

## 4. Memory effects

Older IR used `readnone` / `readonly` / `writeonly`. Newer LLVM prefers `memory(...)` effect bundles on functions/calls. Attributor’s memory AAs target the current encoding; when reading IR dumps, accept either spelling depending on vintage.

`AAMemoryLocation` / related classes reason about which locations (args, globals, inaccessible mem) are touched.

## 5. Pointer AAs

- **`AANonNull`** — pointer never null at a program point / for an argument.
- **`AANoAlias`** — no alias with other pointers in a set.
- **`AAAlign`** — minimum alignment.
- **`AADereferenceable`** — bytes known dereferenceable.

These unlock vectorization, SROA, and load speculation elsewhere.

## 6. Control / environment AAs

- **`AANoUnwind`** — no throwing.
- **`AAWillReturn`** — must return.
- **`AANoRecurse`** — no recursion.
- **`AANoSync`** — no cross-thread sync.
- **`AANoFree`** — no deallocation.

Together they describe how freely the compiler may move calls.

## 7. Versus `function-attrs`

[`FunctionAttrs.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/FunctionAttrs.cpp) is a specialized, lighter deduction pass that has lived in the default pipeline for years. It deduces a subset of attributes with less framework overhead.

Attributor aims for **more attributes, more precision, shared infrastructure**. Light Attributor modes try to close the gap for pipeline default use without paying full cost—see `-attributor-enable=light` in PassBuilder.

## 8. Versus `inferattrs`

`inferattrs` attaches known attributes to **declared** library functions (`malloc`, `memcpy`, …) from a knowledge table. It does not analyze your IR bodies. Always run it early; Attributor/function-attrs then build on top.

## 9. Enabling in pipelines

From PassBuilder (modern):

```text
-attributor-enable=none|full|light|module|cgscc|module-light|cgscc-light
```

Default is effectively **none** for the full framework, while `function-attrs` still runs. Verify with:

```bash
opt -passes='default<O2>' -print-pipeline-passes /dev/null 2>&1 | tr ',' '\n' | grep -i attr
```

## 10. Debugging

```bash
opt -passes=attributor -debug-only=attributor t.ll -S 2>a.log
```

Look for AA names, fixpoint rounds, and manifestation lines. Remarks may also exist depending on version.

## 11. Manifestation side effects

Besides attributes, some AAs replace values (e.g. known constant ranges / undef folding style simplifications). Treat manifestation as potentially IR-mutating, not annotation-only.

## 12. Suggested study sequence inside Attributes.cpp

1. `AAIsDead` or similar liveness (if present)—shows framework hooks.
2. `AANoUnwind`.
3. `AANonNull`.
4. Memory effect AA.
5. `AANoCapture` / nocapture deduction for args.

Skip around; the file is not linear pedagogy.
