# Day 47 Extra: GlobalOpt Deep Dive

Companion to [Day-47-0-GlobalOpt.md](Day-47-0-GlobalOpt.md). Examples: [Day-47-2-Extra-GlobalOpt-Examples.md](Day-47-2-Extra-GlobalOpt-Examples.md).

## Diagram

```text
   @g = internal global i32 0
   define void @set() { store i32 1, ptr @g }
   define i32 @get()  { %v = load i32, ptr @g
                        ret i32 %v }

   if @set is the only store and it stores
   the constant 1 before any load:

   the global becomes constant 1, the store
   disappears, and @get returns 1
```

GlobalOpt looks at internal globals whose stores it can fully see. A global that is stored once, with a constant, before any load, becomes a constant and the memory goes away. A global that is only used as a flag can collapse to a boolean SSA value. The pass will not touch a global that another module might write, which is why internal linkage matters.

## 1. A toolkit pass

[`GlobalOpt.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/GlobalOpt.cpp) is large because it hosts many independent transforms sharing use-analysis of `GlobalVariable`s. When debugging, identify *which* transform you expect, then search for its helper name rather than reading the file top-to-bottom once.

## 2. Localization mechanics

Curriculum goal: when only one function uses a global, GlobalOpt may **replace the global with an `alloca`** in that function.

Semantic catch: a `static` global **persists across calls**; a plain `alloca` does **not**. Therefore the pass only localizes when it can prove equivalence—for example the value is always redefined before it is read on every entry, or other case-specific proofs inside `processInternalGlobal` (name may vary; search the file). If persistence matters and cannot be modeled with an alloca, GlobalOpt keeps a global (possibly still optimizing loads/stores another way).

When studying a missed localization, check:

- Uses in more than one function?
- Address escapes (`store ptr @G`, passed to unknown callee)?
- Value must survive from one call to the next without a dominating store at each entry?

## 3. Making a global `constant`

Requires no non-initializer stores, or only stores of the same constant value that can be folded into the initializer, without concurrent mutation concerns the pass cares about. After marking `constant`, loads can fold.

## 4. Ctor evaluation

`EvaluateStaticConstructor`-style logic interprets a ctor function with a small IR interpreter: allow stores of constants to globals, reject calls to unknown functions, reject loops that don’t prove bound, etc. On success:

- Update global initializers.
- Remove the ctor from `@llvm.global_ctors`.

`externally_initialized` on a GV means the environment may mutate it before user code—folding a ctor into an initializer may still be OK for *that* ctor’s stores, but assumptions that “initializer is the true cold start value forever” are weaker; the attribute primarily blocks optimizations that assume the initializer alone is complete.

## 5. Shrink / split

Global SROA: if fields are accessed independently and never taken address as a whole in blocking ways, replace one aggregate GV with scalars. This reduces traffic and helps further constant folding.

## 6. Heap SROA / malloc-to-global

`OptimizeGlobalAddressOfMalloc` looks for:

```llvm
%m = call ptr @malloc(i64 N)  ; N constant
store ptr %m, ptr @slot
; loads/stores only through loads of @slot, bounded
```

When escape analysis of the heap object is strong enough, replace with:

```llvm
@object = internal global [N x i8] zeroinitializer
; @slot replaced by uses of @object
```

This is fragile and intentional narrow—do not expect it on arbitrary mallocs.

## 7. Thread conservatism

Multiple storing functions ⇒ do not mark the global constant. Even without `thread_local`, the pass avoids optimistic “last store wins at compile time.”

## 8. Debugging

```bash
opt -passes=globalopt -debug-only=globalopt g.ll -S 2>go.log
```

## 9. Ordering with GlobalDCE

GlobalOpt may leave an unused internal global after deleting stores; GlobalDCE removes it. Always consider them a pair in mental pipelines.

## 10. Source reading guide

Search symbols (approximate): `processGlobal`, `processInternalGlobal`, ctor evaluation, `OptimizeGlobalAddressOfMalloc`, SROA-like helpers. Use the curriculum list, not invented line numbers.

## 11. Failure checklist

| Symptom | Check |
| --- | --- |
| Global not localized | Multiple functions? Persistence? Escape? |
| Ctor not folded | Side effect? Loop? `externally_initialized`? |
| Not constant | Any store? Multiple writers? |
| Malloc not promoted | Size non-constant? Escape? |

## 12. Takeaway

GlobalOpt is **many small semantics-preserving rewrites** on globals+ctors, each heavily gated. Read the gate for the transform you care about.
