# Day 48 Extra: Attributor Examples

Companion to [Day-48-0-Attributor.md](Day-48-0-Attributor.md). Deep dive: [Day-48-1-Extra-Attributor-DeepDive.md](Day-48-1-Extra-Attributor-DeepDive.md).

```bash
opt -passes=attributor in.ll -S -o out.ll
opt -passes=function-attrs in.ll -S -o fa.ll
opt -passes=inferattrs in.ll -S -o ia.ll
opt -passes=attributor -debug-only=attributor in.ll -S
opt -passes='default<O2>' -attributor-enable=full in.ll -S
```

---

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

## Example 1: readnone leaf

**Input:**

```llvm
define internal i32 @add(i32 %a, i32 %b) {
  %t = add i32 %a, %b
  ret i32 %t
}
```

**Commands:** `opt -passes=attributor` and `opt -passes=function-attrs`

**Expected result:** Function gains memory-`none` / `readnone`-class attributes, `nounwind`, `willreturn`, etc. (exact set varies).

**Why:** No memory, no calls, no throws.

**Counterexample:** Insert `call void @unknown()` — memory/unwind facts weaken.

---

## Example 2: nocapture readonly argument

**Input:**

```llvm
define internal i32 @sum3(ptr %p) {
  %p0 = getelementptr inbounds i8, ptr %p, i64 0
  %p1 = getelementptr inbounds i8, ptr %p, i64 4
  %p2 = getelementptr inbounds i8, ptr %p, i64 8
  %a = load i32, ptr %p0
  %b = load i32, ptr %p1
  %c = load i32, ptr %p2
  %t1 = add i32 %a, %b
  %t2 = add i32 %t1, %c
  ret i32 %t2
}
```

**Commands:** `opt -passes=attributor e2.ll -S`

**Expected result:** `%p` annotated `nocapture` (and readonly-style memory on the function/arg).

**Why:** Only loaded; pointer not stored.

**Counterexample:** `store ptr %p, ptr @g` — capture; no `nocapture`.

---

## Example 3: function-attrs vs attributor

**Input:** a medium function with several internal callees, some readonly.

**Commands:**

```bash
opt -passes=function-attrs m.ll -S -o fa.ll
opt -passes=attributor m.ll -S -o at.ll
diff -u fa.ll at.ll | head
```

**Expected result:** Attributor often attaches **more** attributes (or more precise memory effects). Sometimes they agree.

**Why:** Framework depth vs classical pass.

**Counterexample:** Tiny `add` leaf—both may agree completely.

---

## Example 4: inferattrs on libcalls

**Input:**

```llvm
declare ptr @malloc(i64)
define ptr @wrap(i64 %n) {
  %p = call ptr @malloc(i64 %n)
  ret ptr %p
}
```

**Commands:** `opt -passes=inferattrs e4.ll -S`

**Expected result:** `@malloc` declaration gains known attributes (`allockind`, `allocsize`, `inaccessiblememonly`-class facts—spellings evolve).

**Why:** Knowledge table, not IP analysis of a body.

**Counterexample:** `declare void @my_malloc(i64)` unknown name—no inference.

---

## Example 5: Pipeline enable flag

**Input:** any module.

**Commands:**

```bash
opt -passes='default<O2>' -print-pipeline-passes e5.ll -disable-output 2>&1 | tr ',' '\n' | grep -i attributor
opt -passes='default<O2>' -attributor-enable=full -print-pipeline-passes e5.ll -disable-output 2>&1 | tr ',' '\n' | grep -i attributor
```

**Expected result:** First command often shows **no** `attributor` (only `function-attrs`). Second shows `attributor` / `attributor-cgscc` (and possibly light forms depending on value).

**Why:** Opt-in via `-attributor-enable`.

**Counterexample:** `-attributor-enable=none` — explicitly off.

---

## Example 6: nounwind deduction

**Input:**

```llvm
define internal void @leaf() {
  ret void
}
define void @caller() {
  call void @leaf()
  ret void
}
```

**Commands:** `opt -passes=attributor e6.ll -S`

**Expected result:** Both marked `nounwind` (and likely `willreturn`).

**Why:** No throw sites; callee nounwind propagates.

**Counterexample:** `call void @maythrow()` external without attrs—caller cannot gain `nounwind`.
