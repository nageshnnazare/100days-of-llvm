# Day 49 Extra: Linkage Deep Dive

Companion to [Day-49-0-Linkage-and-Internalize.md](Day-49-0-Linkage-and-Internalize.md). Examples: [Day-49-2-Extra-Linkage-Examples.md](Day-49-2-Extra-Linkage-Examples.md).

## Diagram

```text
   before internalize (LTO, this is the only module
   that references @helper):

   define void @helper()    ; external linkage
   define void @main() { call void @helper() }

   after `internalize`:

   define internal void @helper()
   define void @main() { call void @helper() }

   @main stays external. It is a root.
   @helper can now be inlined, DCE'd, or
   have its arguments promoted.
```

Internalize gives internal linkage to symbols that the linker says are not referenced outside this link. External linkage would block DeadArgElim, GlobalDCE, and the inliner from rewriting the function. The pass does not inline anything itself. It only changes linkage so those passes are allowed to.

## 1. `GlobalValue` is the common base

Functions, global variables, aliases, and ifuncs inherit linkage from [`GlobalValue`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/GlobalValue.h). When an IPO pass asks `F.hasLocalLinkage()` / `F.isInterposable()`, it is reading this taxonomy.

Useful queries (names stable in spirit):

- `hasLocalLinkage()` — `internal` or `private`
- `hasExternalLinkage()`
- `isWeakForLinker()`
- `isInterposable()` — another definition might prevail at runtime/link
- `canBeOmittedFromSymbolTable()` — discardable patterns

Always prefer these helpers over re-encoding linkage rules in your head.

## 2. Linkage gallery with IR

### external

```llvm
define i32 @api(i32 %x) { ret i32 %x }
```

Default for non-static C functions.

### internal / private

```llvm
define internal i32 @helper(i32 %x) { ret i32 %x }
define private void @anon() { ret void }
```

`static` in C → usually `internal`. `private` is even less address-significant (often unnamed).

### available_externally

```llvm
define available_externally i32 @inlined_me(i32 %x) {
  ret i32 %x
}
```

Optimizers may inline; codegen emits **no** strong copy (the real copy lives elsewhere).

### linkonce_odr

```llvm
define linkonce_odr i32 @_Z3fooi(i32 %x) { ret i32 %x }
```

C++ inline/template style. COMDAT often attached so the linker picks one.

### weak / weak_odr

```llvm
define weak i32 @hook(i32 %x) { ret i32 0 }
```

Replaceable by a strong definition. Do not constant-propagate across as if unique unless `dso_local` / LTO prove it.

### appending

```llvm
@llvm.global_ctors = appending global [0 x { i32, ptr, ptr }] zeroinitializer
@llvm.used = appending global [1 x ptr] [ptr @keep], section "llvm.metadata"
```

Sections get concatenated across TUs.

### extern_weak

```llvm
declare extern_weak void @maybe()
```

Address may be null if unresolved—rare but important for optional symbols.

### common

```llvm
@common_g = common global i32 0
```

C tentative definitions.

## 3. Internalize pass details

[`Internalize.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/Internalize.cpp):

- Builds a set of **must preserve** names from flags / exported symbol lists in LTO.
- Skips symbols that must stay non-internal (`appending`, certain specials).
- Sets local linkage on the rest.

Without a preserve set in a standalone `opt` experiment, you can accidentally internalize `main` and break the mental model of an executable entry—hence `-internalize-public-api-list=main`.

## 4. Why signature IPO needs local linkage

Callers outside this module (or in another copy of a `linkonce_odr` function) expect a stable type. Changing `i32 (i32, i32)` to `i32 (i32)` would miscompile those callers. Local linkage ⇒ all callers are in *this* module and will be rewritten together (DAE, argpromotion).

## 5. Inlining vs deletion

| Action | `internal` | `linkonce_odr` | `available_externally` |
| --- | --- | --- | --- |
| Inline body | yes | yes | yes |
| Delete after no uses | yes (DCE) | maybe if unreferenced + discardable rules | drop without emitting |
| Change signature | yes | **no** | no (not emitted anyway) |

## 6. ThinLTO summary for this day

1. Summaries decide which functions to import.
2. Imported copies often arrive `available_externally`.
3. Backend internalizes non-exported symbols.
4. IPO + GlobalDCE clean aggressively.

You can study pieces with `opt` without a full ThinLTO setup by hand-writing `available_externally` and running `internalize`.

## 7. `llvm.used` vs internalization

Internalize may mark a used symbol `internal`, but GlobalDCE still treats `llvm.used` as a root—so the symbol remains. Used-lists are about **liveness**, not export. A symbol can be `internal` and still non-deletable.

## 8. Visibility and `dso_local`

At `-fPIC`, calls might go through PLT to an interposable symbol. `dso_local` / hidden visibility restore direct calls and enable IP constprop in more cases. Linkage and visibility interact; read both when a PIC opt seems “mysteriously” blocked.

## 9. Debugging linkage issues

```bash
# Show functions and linkage-ish lines
grep -E '^define|^declare|^@' m.ll | head
opt -passes=internalize -internalize-public-api-list=main m.ll -S | grep '^define'
```

## 10. Not CFI

Cross-DSO CFI instruments indirect calls with type checks across DSOs. It may *mention* visibility, but it is a **security hardening pass**, not the linkage tutorial. If your notes mix them, split them again.

## 11. Reading order

1. LangRef linkage.
2. `GlobalValue.h` enums + helpers.
3. `Internalize.cpp`.
4. One ThinLTO doc section on import + available_externally.

## 12. Takeaway

**Linkage is the permission system for IPO.** Internalize is how LTO mints permissions; `available_externally` is how LTO loans bodies without owning emission.
