# Day 102 Extra: GEP and DataLayout — Examples

See [Day-102-0-GEP-and-DataLayout.md](Day-102-0-GEP-and-DataLayout.md). Deep dive: [Day-102-1-Extra-GEP-DeepDive.md](Day-102-1-Extra-GEP-DeepDive.md).

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes=instcombine -S file.ll -o file.out.ll
```

## Diagram

```text
BEFORE (field access as separate typed idea):

  %p  ->  [ i8 | pad pad pad | i32     ]
           load i8 from field0
           load i32 from field1  (two GEPs)

AFTER (byte offset view often used by folds):

  %p  ->  base
           gep i8, ptr %p, i64 0   -> field0
           gep i8, ptr %p, i64 4   -> field1  (DL offset 4)

  Same addresses; second form makes "offset = 4" explicit.
```

Before/after is about **IR shape**, not changing layout. Typed field GEPs are what Clang emits; many mid-end rewrites speak in `i8` byte GEPs once offsets are constant. Both must agree with DataLayout. If byte offset 4 does not match field GEP index 1 for your DL, your mental model (or DL) is wrong.

---

## Example 1: Struct field GEP

### Input

```c
struct S { char c; int x; };
int getx(struct S *p) { return p->x; }
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes getx.c -o getx.ll
grep getelementptr getx.ll
```

### Expected result

A `getelementptr` into the struct type with final index selecting the `i32` field, then `load i32`. Opaque `ptr` parameters.

### Why

Field projection is pure address math; load is separate.

### Counterexample

Packed attribute / different triple where layout changes—offset and IR struct may differ; never hardcode offsets without DL.

---

## Example 2: Array index GEP

### Input

```c
int at(int *a, int i) { return a[i]; }
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes at.c -o at.ll
grep getelementptr at.ll
```

### Expected result

`getelementptr inbounds i32, ptr %a, i64 %idx` (sext/zext of `%i` as needed) + load.

### Why

First (only) index steps `i32` elements.

### Counterexample

`getelementptr i8, ptr %a, i64 %i` with `%i` equal to the element index—wrong scale (bytes vs elements) unless `%i` already accounts for `sizeof(int)`.

---

## Example 3: Constant offset folding

### Input

```llvm
%S = type { i8, i32 }
@g = global %S zeroinitializer
define ptr @field() {
  %p = getelementptr %S, ptr @g, i32 0, i32 1
  ret ptr %p
}
```

### Commands

```bash
opt -passes=instcombine -S foldgep.ll -o foldgep.out.ll
```

### Expected result

Still a GEP (or equivalent) selecting field 1 of `@g`; constant folder / instcombine may simplify form but address of field 1 remains.

### Why

`accumulateConstantOffset` can see offset 4 under common DL.

### Counterexample

Variable field index (illegal for static struct field in this form) or opaque type without body—cannot fold field offsets.

---

## Example 4: `inbounds` poison

### Input

```llvm
define ptr @oob(ptr %p, i64 %n) {
  %q = getelementptr inbounds i32, ptr %p, i64 %n
  ret ptr %q
}
```

### Commands

```bash
opt -passes=verify -disable-output oob.ll
```

### Expected result

IR verifies. Semantically, if `%p` points at one `i32` and `%n` is 1000, `%q` is poison under inbounds rules (object-bounds violation).

### Why

`inbounds` documents object-relative indexing.

### Counterexample

Same GEP **without** `inbounds`: address math may wrap/OOB without that poison rule (still not a valid C lvalue—but LLVM poison story differs).

---

## Example 5: Packed vs padded

### Input

```c
struct P { char c; int x; } __attribute__((packed));
int getp(struct P *p) { return p->x; }
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes packed.c -o packed.ll
grep -A2 'type' packed.ll | head
grep getelementptr packed.ll
```

### Expected result

IR uses a packed struct type; field `x` typically at offset 1; load may be misaligned relative to ABI align of `i32`.

### Why

Packed suppresses padding between `char` and `int`.

### Counterexample

Same source without `packed`—offset 4 diagram from the main notes.

---

## Example 6: Alloca + GEP local

### Input

```c
int local(void) {
  struct S { char c; int x; } s;
  s.x = 7;
  return s.x;
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes local.c -o local.ll
opt -passes=mem2reg,instcombine -S local.ll -o local.out.ll
```

### Expected result

Before mem2reg: `alloca` + GEP field + store/load. After heavier opts: often collapses toward `ret i32 7`.

### Why

GEP selects the `i32` slot inside the alloca object.

### Counterexample

Escape `&s` to an opaque function—alloca must remain; GEP/store cannot be deleted as dead.

---

## Pitfalls

- Inventing source line numbers when citing Clang output—paste IR without fake `!dbg` lines.
- Mixing typed pointer examples from old blogs.
- Forgetting to check `target datalayout` when offsets surprise you.
