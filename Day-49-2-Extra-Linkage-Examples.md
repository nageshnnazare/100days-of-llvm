# Day 49 Extra: Linkage Examples

Companion to [Day-49-0-Linkage-and-Internalize.md](Day-49-0-Linkage-and-Internalize.md). Deep dive: [Day-49-1-Extra-Linkage-DeepDive.md](Day-49-1-Extra-Linkage-DeepDive.md).

```bash
opt -passes=internalize -internalize-public-api-list=main in.ll -S -o out.ll
opt -passes='internalize,deadargelim,globaldce' -internalize-public-api-list=main in.ll -S
```

---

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

## Example 1: Internalize keeps only listed API

**Input:**

```llvm
define i32 @helper(i32 %x, i32 %dead) {
  ret i32 %x
}
define i32 @main(i32 %x) {
  %r = call i32 @helper(i32 %x, i32 0)
  ret i32 %r
}
```

**Commands:**

```bash
opt -passes=internalize -internalize-public-api-list=main e1.ll -S -o e1.int.ll
opt -passes='internalize,deadargelim' -internalize-public-api-list=main e1.ll -S -o e1.dae.ll
```

**Expected result:** `@helper` becomes `internal`; DAE can remove `%dead`. `@main` stays externally visible.

**Why:** Local linkage unlocks ABI change.

**Counterexample:** Omit `-internalize-public-api-list` or forget DAE—either `main` wrongly internalized or signature unchanged.

---

## Example 2: Without internalize, DAE refuses

**Input:** same as Example 1 but skip internalize.

**Commands:** `opt -passes=deadargelim e1.ll -S`

**Expected result:** `@helper` still has two parameters.

**Why:** External linkage ABI lock.

**Counterexample:** Write `define internal` from the start—DAE works without internalize.

---

## Example 3: `available_externally` inlining without emission

**Input:**

```llvm
define available_externally i32 @lib(i32 %x) {
  %y = add i32 %x, 1
  ret i32 %y
}
define i32 @main(i32 %x) {
  %r = call i32 @lib(i32 %x)
  ret i32 %r
}
```

**Commands:** `opt -passes='cgscc(inline)' e3.ll -S`

**Expected result:** `@main` contains `add`; `@lib` may remain `available_externally` or be dropped later—**codegen would not emit a competing strong `@lib`** from this copy.

**Why:** Loan body for IPO.

**Counterexample:** `define i32 @lib` external strong—inlining still works, but this TU would emit `@lib` unless deleted by other rules.

---

## Example 4: `linkonce_odr` survives local inlining

**Input:**

```llvm
define linkonce_odr i32 @odr(i32 %x) {
  ret i32 %x
}
define i32 @main(i32 %x) {
  %r = call i32 @odr(i32 %x)
  ret i32 %r
}
```

**Commands:** `opt -passes='cgscc(inline),globaldce' e4.ll -S`

**Expected result:** Call inlined into `@main`, but `@odr` may still exist for linker ODR/comdat reasons depending on remaining refs; DAE must **not** change `@odr`’s type casually.

**Why:** Other TUs may reference the same ODR symbol.

**Counterexample:** `internal` `@odr` with no remaining uses—GlobalDCE deletes.

---

## Example 5: `llvm.used` prevents deletion

**Input:**

```llvm
define internal void @keep() { ret void }
@llvm.used = appending global [1 x ptr] [ptr @keep], section "llvm.metadata"
define i32 @main() { ret i32 0 }
```

**Commands:**

```bash
opt -passes='internalize,globaldce' -internalize-public-api-list=main e5.ll -S
```

**Expected result:** `@keep` remains.

**Why:** used-list root.

**Counterexample:** Remove `@llvm.used` — `@keep` deleted by GlobalDCE.

---

## Example 6: Public API list with multiple roots

**Input:** `@main`, `@plugin_init`, `@helper`.

**Commands:**

```bash
opt -passes=internalize -internalize-public-api-list=main,plugin_init e6.ll -S
```

**Expected result:** `@main` and `@plugin_init` external; `@helper` internal.

**Why:** Multi-entry preserve sets model libraries/plugins.

**Counterexample:** List only `main`—`plugin_init` becomes internal and may break dlsym-style use.
