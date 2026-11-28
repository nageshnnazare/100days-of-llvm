# Day 48: Attributor

Extra notes: [DeepDive](Day-48-1-Extra-Attributor-DeepDive.md) · [Examples](Day-48-2-Extra-Attributor-Examples.md)

## Why

Almost every IPO and inlining decision improves when functions declare **`nocapture`**, **`readonly`**, **`noreturn`**, **`willreturn`**, **`nounwind`**, etc. The **Attributor** is a fixpoint framework that deduces many such facts as *abstract attributes* (AA*) and **manifests** them as real LLVM IR attributes.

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

## The idea

1. Create abstract attribute instances for functions, arguments, return values, call sites.
2. Initialize them **optimistic** or **pessimistic** depending on the AA.
3. Iteratively **update** until fixpoint (each AA reads others’ states).
4. **Manifest**: write LLVM attributes / sometimes simplify IR.

Examples of AAs (implemented mainly in [`AttributorAttributes.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/AttributorAttributes.cpp)):

- `AANonNull`, `AANoAlias`, `AAAlign`, `AADereferenceable`
- `AAMemoryLocation` / memory effects (`readnone`, `readonly`, `writeonly`, …)
- `AANoUnwind`, `AANoFree`, `AANoRecurse`, `AAWillReturn`, `AANoSync`

Framework core: [`Attributor.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/Attributor.cpp).

## Pipeline position and `opt -passes=` name

```bash
opt -passes=attributor input.ll -S -o out.ll
# Also: attributor-cgscc, attributor-light, attributor-light-cgscc (version-dependent)
opt -passes=attributor -debug-only=attributor input.ll -S
```

### Honest pipeline status

The **default** `default<O#>` pipelines rely primarily on:

- **`function-attrs`** ([`FunctionAttrs.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/FunctionAttrs.cpp)) — classical deduction
- **`inferattrs`** — known libcall attributes

The **full Attributor** is a more powerful framework and is **not enabled by default** in typical pipelines. Enable via hidden PassBuilder flag (modern spelling):

```bash
opt -passes='default<O3>' -attributor-enable=full input.ll -S
# values include: full, light, module, cgscc, module-light, cgscc-light, none
```

There is also a direct pass name `attributor`. Clang driver flags for forcing it have **not** been a stable public interface historically—prefer `opt` flags for study. Older docs mentioned `-fattributor`-like ideas; do not rely on a specific Clang `-f` flag without checking *your* Clang `--help`.

## Core concepts

### Abstract attribute lifecycle

`initialize` → repeated `update` → `manifest` / `indicatePessimisticFixpoint` when seeds fail.

### Optimistic vs pessimistic

- Optimistic: assume the best (e.g. `nounwind`) until a counterexample appears.
- Pessimistic: assume the worst until proven otherwise.

Different AAs choose differently for soundness/speed.

### Manifestation

Deduced facts become `Function` / `Argument` / return attributes visible to the inliner, AA, InstCombine, etc.

## Algorithm

```
seed AA instances for seed functions (module or SCC)
repeat until fixpoint or budget:
  for each AA: updateImpl()
manifest all AAs
```

## Code map

| Piece | Link |
| --- | --- |
| Framework | [`Attributor.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/Attributor.cpp) |
| AA implementations | [`AttributorAttributes.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/AttributorAttributes.cpp) |
| Headers | [`llvm/include/llvm/Transforms/IPO/Attributor.h`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Transforms/IPO/Attributor.h) |
| Classical attrs | [`FunctionAttrs.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/FunctionAttrs.cpp) |
| Libcall infer | `inferattrs` pass |

## Worked example

```llvm
define internal i32 @id(i32 %x) {
  ret i32 %x
}
define i32 @wrap(i32 %x) {
  %y = call i32 @id(i32 %x)
  ret i32 %y
}
```

Attributor / function-attrs can deduce `@id` is `readnone`/`nofree`/`willreturn`/`nounwind`-family facts (exact set depends on pass), helping `@wrap` and inlining.

Pointer example:

```llvm
define internal i32 @ld(ptr nocapture readonly %p) {
  %v = load i32, ptr %p
  ret i32 %v
}
```

Even without attributes on the formal, Attributor tries to prove `nocapture` + readonly memory effects.

## Reading order

1. `Attributor.h` conceptual comments.
2. One simple AA (e.g. `AANonNull` or `AANoUnwind`) in `AttributorAttributes.cpp`.
3. Contrast `FunctionAttrs.cpp`.
4. [DeepDive](Day-48-1-Extra-Attributor-DeepDive.md).

## Hands-on

1. `opt -passes=function-attrs` vs `opt -passes=attributor` on the same IR.
2. `-attributor-enable=full` with `default<O2>`.
3. `-debug-only=attributor`.
4. Argument `nonnull` deduction from dominating loads/GEPs.

## Pitfalls

- Assuming Attributor always runs at `-O2`.
- Confusing it with `inferattrs` (libcalls only).
- Expecting Clang `-f...` without verifying.
- Optimistic AAs need careful invalidation—reading one AA in isolation misleads.

## Neighbors

- **Day 42 Inliner** — consumes attributes.
- **Day 45 ArgPromotion** — wants `nocapture`/readonly.
- **Day 41 CGSCC** — `attributor-cgscc` variant.

## Attribute vocabulary (IR)

| IR attr | Informal meaning |
| --- | --- |
| `nocapture` | Pointer not stored where it escapes the callee |
| `readnone` / memory none | No memory access |
| `readonly` | No writes |
| `writeonly` | No reads of pre-existing memory (approx.) |
| `nounwind` | Doesn’t throw |
| `willreturn` | Returns eventually (no infinite loop) |
| `norecurse` | Doesn’t call itself directly/indirectly in ways defined by LLVM |
| `nofree` | Doesn’t `free` memory |
| `nosync` | No thread synchronization |

Exact memory-effect encoding has been migrating toward `memory(...)` effects; read LangRef for the spelling your version emits.

## Check yourself

**Q1.** Main pass name?  
**A1.** `attributor` (plus light/cgscc variants).

**Q2.** Where do AA classes live?  
**A2.** `AttributorAttributes.cpp` (+ headers).

**Q3.** Default pipeline: Attributor or function-attrs?  
**A3.** Primarily `function-attrs` / `inferattrs`; full Attributor opt-in via `-attributor-enable=...` or explicit pass.

**Q4.** Debug flag?  
**A4.** `-debug-only=attributor`.

**Q5.** Name three AAs.  
**A5.** e.g. `AANonNull`, `AANoUnwind`, `AAWillReturn` (many more).

## Fixpoint in miniature

For an internal function that only returns its argument plus one, Attributor can seed optimistic `willreturn` / `nounwind` / memory-none facts, fail to find a contradicting call or loop, and manifest them. Introduce `call void @unknown()` and the memory and unwind AAs move to a pessimistic state for the caller. The iteration is the point: each AA’s `updateImpl` reads other AAs rather than re-scanning the module from scratch every time.

## What you should see in IR

```llvm
define internal i32 @add(i32 %a, i32 %b) {
  %t = add i32 %a, %b
  ret i32 %t
}
```

After `opt -passes=attributor`, expect attributes in the `memory(...)` / `readnone` family plus `nounwind` and `willreturn` (exact spellings follow your LLVM version). `function-attrs` often agrees on this tiny case. Divergence shows up on larger internal call graphs where Attributor’s lattice is finer.

## Pipeline honesty, restated with a command

```bash
opt -passes='default<O2>' -print-pipeline-passes /dev/null -disable-output 2>&1 \
  | tr ',' '\n' | grep -E 'attr|infer'
opt -passes='default<O2>' -attributor-enable=full -print-pipeline-passes /dev/null \
  -disable-output 2>&1 | tr ',' '\n' | grep attributor
```

The first listing normally shows `function-attrs` and `inferattrs`, not the full Attributor. The second shows `attributor` and/or `attributor-cgscc` because `-attributor-enable` defaults to off. There is no stable Clang `-fattributor` flag to memorize; use `opt` for study.

## AA list you should be able to point at in source

Search [`AttributorAttributes.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/AttributorAttributes.cpp) for these class names: `AANonNull`, `AANoAlias`, `AAMemoryLocation`, `AANoUnwind`, `AANoFree`, `AANoRecurse`, `AAWillReturn`, `AANoSync`, `AAAlign`, `AADereferenceable`. Each one has an `updateImpl` and a `manifest`. Manifest writes IR attributes (`nonnull`, `align`, `dereferenceable`, `nounwind`, `willreturn`, `nosync`, `nofree`, memory effects). `inferattrs` never looks at your function bodies; it only decorates known library declarations such as `malloc`.

## Module versus CGSCC mode

`AttributorPass` may look at the whole module and modify functions outside the initial set when that is required to optimize the seeds. `AttributorCGSCCPass` must not change functions outside the SCC it was given. The flag `-attributor-enable=cgscc` versus `module` selects which of those the default pipeline inserts. Light variants (`attributor-light`, `attributor-light-cgscc`) exist to deduce attributes with less IR rewriting. `function-attrs` still runs in the default pipeline either way; Attributor is additive when enabled, not a silent replacement, unless you build a custom pipeline that drops `function-attrs`.
