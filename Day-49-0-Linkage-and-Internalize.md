# Day 49: Linkage and Internalization

Extra notes: [DeepDive](Day-49-1-Extra-Linkage-DeepDive.md) · [Examples](Day-49-2-Extra-Linkage-Examples.md)

**This day is about linkage—not Cross-DSO CFI.** CrossDSOCFI is a control-flow integrity mechanism; here we study how `GlobalValue` linkage controls IPO legality.

## Why

Every IPO transform that **changes a signature**, **deletes a symbol**, or **assumes “this is the only definition”** is gated by linkage. If you do not know `internal` vs `linkonce_odr` vs `available_externally`, Days 42–48 become a haze of “sometimes the pass does nothing.”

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

## The idea

Linkage answers:

1. May the linker merge this with another TU’s symbol?
2. Must this definition be emitted?
3. May optimizers treat the body as **final** for this module?

**Internalize** ([`Internalize.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/Internalize.cpp)) flips non-exported symbols to `internal` during LTO so DAE/argpromotion/GlobalDCE can fire.

## Pipeline position and `opt -passes=` name

```bash
opt -passes=internalize -internalize-public-api-list=main input.ll -S -o out.ll
# Comma-separated roots to keep external:
opt -passes=internalize -internalize-public-api-list=main,api_entry input.ll -S
```

There is also `-internalize-public-api-file=path`.

## Core concepts — linkage kinds

| Linkage | Emit? | Merge? | IPO change signature? |
| --- | --- | --- | --- |
| `external` | yes (def) | unique strong def | **no** |
| `available_externally` | **no** (body for opt only) | def elsewhere | no emit; local opts yes |
| `linkonce` | yes, discardable | pick one | careful / usually no ABI change |
| `linkonce_odr` | yes, discardable | ODR same | inline ok; don’t change ABI |
| `weak` | yes | weak replaceable | **no** assume unique |
| `weak_odr` | yes | ODR weak | like weak + ODR |
| `appending` | special arrays | concatenate | used lists, ctors |
| `internal` | yes, hidden | TU-private | **yes** |
| `private` | yes, unnamed_addr-ish private | more private | **yes** |
| `extern_weak` | declaration may be null | weak ref | n/a body |
| `common` | tentative C common | merge commons | treat carefully |

### Visibility vs linkage

- **Linkage** — how symbols combine at link time / discardability.
- **Visibility** (`default`, `hidden`, `protected`) — dynamic shared object export rules.
- **`dso_local`** — this DSO’s definition is definitive (enables more opts).

### `available_externally`

ThinLTO/LTO imports a function **body** for inlining without emitting a second copy. After inlining, the available_externally copy can be dropped. Perfect for “I need IR to inline, object file already has the real def.”

### `linkonce_odr` / COMDAT

C++ inline functions / template instantiations: multiple TUs emit the same ODR body; linker keeps one. The inliner **may inline**, but the compiler **must not rewrite the ABI** as if it owned the only copy—another TU’s call must still match.

### `llvm.used` and internalization

Internalize + GlobalDCE: `llvm.used` keeps symbols live (and typically prevents treating them as dead). Do not expect internalization alone to delete used-listed symbols.

## Algorithm (Internalize)

1. Parse public API list / file / “all non-exported” LTO policy.
2. For each GlobalValue not on the keep list and not must-preserve: set linkage to `internal` (with exceptions for `available_externally`, appending, etc.).
3. Later GlobalDCE / DAE / argpromotion exploit the new privacy.

## Code map

| Item | Link |
| --- | --- |
| Internalize | [`Internalize.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/Internalize.cpp) |
| Linkage enums | [`llvm/include/llvm/IR/GlobalValue.h`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/GlobalValue.h) |
| LangRef | [`llvm/docs/LangRef.rst`](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.rst) (Linkage Types) |

## Worked example

```llvm
define i32 @helper(i32 %x) {  ; external by default
  ret i32 %x
}
define i32 @main(i32 %x) {
  %r = call i32 @helper(i32 %x)
  ret i32 %r
}
```

```bash
opt -passes=internalize -internalize-public-api-list=main in.ll -S
```

`@helper` becomes `internal`; `@main` stays external. Then:

```bash
opt -passes='internalize,deadargelim,globaldce' -internalize-public-api-list=main …
```

can reshape `@helper` freely.

Without the public API list, `internalize` may keep nothing external or behave unexpectedly—**always** pass the list in experiments.

## Reading order

1. LangRef linkage section.
2. `GlobalValue::LinkageTypes` in `GlobalValue.h`.
3. `Internalize.cpp` keep-list logic.
4. [DeepDive](Day-49-1-Extra-Linkage-DeepDive.md).

## Hands-on

1. Internalize with `main` public; inspect linkages.
2. Try DAE before vs after internalize on an “unused” arg of `@helper`.
3. Inspect ThinLTO bitcode for `available_externally` (if you have an LTO build).
4. Show `linkonce_odr` undead after inlining all local calls (symbol may remain for linker).
5. Add `llvm.used` entry and try to DCE.

## Pitfalls

- Confusing this day with CrossDSOCFI.
- Running `internalize` without `-internalize-public-api-list`.
- Changing `linkonce_odr` signatures.
- Assuming inlined ⇒ deletable for ODR symbols.

## Neighbors

- **Days 44–46** — need `internal`.
- **Day 42** — inlining vs deleting symbols.
- LTO chapters later in the 100-day plan.

## `dso_local` micro-note

```llvm
define dso_local i32 @f(i32 %x) { ret i32 %x }
```

`dso_local` means calls from this module can assume they hit *this* definition, not an interposable symbol from another DSO. Combined with appropriate linkage, this restores some IPO power at `-fPIC` without full LTO.

## Check yourself

**Q1.** Which linkages allow signature-changing IPO?  
**A1.** Primarily `internal` and `private` (after internalization during LTO).

**Q2.** What is `available_externally` for?  
**A2.** Provide a body for inlining/opt without emitting the function.

**Q3.** How do you keep `main` external when internalizing?  
**A3.** `-internalize-public-api-list=main`.

**Q4.** Can the inliner inline `linkonce_odr`?  
**A4.** Yes, but it must not assume it can delete/rewrite the only copy’s ABI.

**Q5.** Is this CrossDSOCFI?  
**A5.** No—linkage/internalize only.

## Permission table applied to one function

```llvm
define linkonce_odr i32 @odr(i32 %a, i32 %dead) {
  ret i32 %a
}
define i32 @main(i32 %x) {
  %r = call i32 @odr(i32 %x, i32 0)
  ret i32 %r
}
```

`cgscc(inline)` may copy `@odr` into `@main`. `deadargelim` must not drop `%dead` from `@odr`, because another TU’s `linkonce_odr` copy and its callers still use the two-argument type. Change the linkage to `internal` (by hand or via `internalize` with `@main` on the public API list) and DAE may remove `%dead` and rewrite the only call.

## `available_externally` emission rule

```llvm
define available_externally i32 @lib(i32 %x) {
  %y = add i32 %x, 1
  ret i32 %y
}
```

The body exists so the inliner can splice it. Codegen must not emit a second strong definition of `@lib`. After inlining, the available_externally function can disappear from this module without changing the object file’s exported set.

## `dso_local` and interposition

Without `dso_local`, a default-visibility external symbol may be interposed by another DSO. That blocks some constant propagation across the call even when this file contains a body. `dso_local` (often implied by hidden visibility or by non-PIC executables) says “this definition is the one.” It is not a substitute for `internal` when you need to change the signature.

## `appending`, `common`, `extern_weak`

`appending` is for arrays the linker concatenates: `@llvm.used`, `@llvm.compiler.used`, `@llvm.global_ctors`. Internalize must not turn those into ordinary internal globals or the concatenation rule breaks. `common` is the IR form of a C tentative definition; merging is a linker decision. `extern_weak` is a declaration that may resolve to null; optimizers must not assume the symbol exists.

## Public API list is part of the experiment

```bash
opt -passes=internalize -internalize-public-api-list=main,plugin_init in.ll -S
```

Names on the list stay externally visible. Everything else that is eligible becomes `internal`, after which DAE, argument promotion, and GlobalDCE may proceed. `llvm.used` still prevents GlobalDCE from deleting a now-internal symbol. Forgetting the list is the usual reason `main` disappears from the external symbol table in a toy file.

## COMDAT and ODR in one sentence

`linkonce_odr` and `weak_odr` definitions are placed in a COMDAT so the linker keeps one copy and discards the rest. The copies must be equivalent (ODR). Inlining from the copy in this module is fine. Deleting the symbol is not fine if any other module might still reference it. Changing the type is not fine. `internal` has no such sibling copy, which is why signature-changing IPO is gated on it.

## Visibility is not linkage

`hidden` / `protected` / `default` visibility controls dynamic export. A `hidden` `linkonce_odr` function can still be merged with other hidden copies inside the same DSO. It is not `internal`. `dso_local` is the IR flag that says a call in this module binds to this definition. Use all three words—linkage, visibility, `dso_local`—when you explain why an IPO pass skipped a function.
