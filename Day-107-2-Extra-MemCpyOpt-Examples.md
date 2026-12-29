# Day 107 Extra: MemCpyOpt — Examples

See [Day-107-0-MemCpyOpt.md](Day-107-0-MemCpyOpt.md). Deep dive: [Day-107-1-Extra-MemCpyOpt-DeepDive.md](Day-107-1-Extra-MemCpyOpt-DeepDive.md).

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes=memcpyopt -S file.ll -o file.out.ll
```

## Diagram

```text
BEFORE (scalar field copies):

  load/store field0
  load/store field1
  load/store field2

AFTER (one intrinsic):

  llvm.memcpy(dst, src, size)
```

Before/after IR shape for formation: many memory ops collapse to one intrinsic. If Clang already produced memcpy at `-O1 -Xclang -disable-llvm-passes`, construct the before shape by hand with opaque `ptr` GEPs.

---

## Example 1: Aggregate assignment

### Input

```c
struct T { int a, b, c, d; };
void copy(struct T *d, struct T *s) { *d = *s; }
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes copy.c -o copy.ll
grep -E 'memcpy|load|store' copy.ll
opt -passes=memcpyopt -S copy.ll -o copy.out.ll
```

### Expected result

Often already `llvm.memcpy` from Clang; memcpyopt may keep/refine it. If scalar loads/stores appear, memcpyopt may form memcpy.

### Why

Aggregate copy is the canonical memcpy pattern.

### Counterexample

Field-by-field with intervening calls that clobber—formation blocked.

---

## Example 2: Hand-written load/store copy

### Input

```llvm
define void @f(ptr %d, ptr %s) {
  %v0 = load i32, ptr %s
  store i32 %v0, ptr %d
  %s1 = getelementptr i8, ptr %s, i64 4
  %d1 = getelementptr i8, ptr %d, i64 4
  %v1 = load i32, ptr %s1
  store i32 %v1, ptr %d1
  ret void
}
```

### Commands

```bash
opt -passes=memcpyopt -S ls.ll -o ls.out.ll
grep memcpy ls.out.ll
```

### Expected result

May become a single `llvm.memcpy` of 8 bytes (profitability thresholds permitting).

### Why

Contiguous 8-byte copy with no clobber.

### Counterexample

Store to `%d1` before loading `%s1` when pointers may overlap—unsafe for memcpy.

---

## Example 3: Dead destination elision

### Input

```llvm
declare void @llvm.memcpy.p0.p0.i64(ptr, ptr, i64, i1)
define void @dead(ptr %s) {
  %t = alloca [8 x i8]
  call void @llvm.memcpy.p0.p0.i64(ptr %t, ptr %s, i64 8, i1 false)
  ret void
}
```

### Commands

```bash
opt -passes=memcpyopt -S dead.ll -o dead.out.ll
```

### Expected result

Memcpy removed; alloca may disappear later or become unused.

### Why

Destination never read.

### Counterexample

`load` from `%t` after memcpy—copy must stay.

---

## Example 4: Memset merge

### Input

```llvm
declare void @llvm.memset.p0.i64(ptr, i8, i64, i1)
define void @m(ptr %p) {
  call void @llvm.memset.p0.i64(ptr %p, i8 0, i64 4, i1 false)
  %q = getelementptr i8, ptr %p, i64 4
  call void @llvm.memset.p0.i64(ptr %q, i8 0, i64 4, i1 false)
  ret void
}
```

### Commands

```bash
opt -passes=memcpyopt -S memset.ll -o memset.out.ll
```

### Expected result

Often one memset of 8 bytes at `%p`.

### Why

Adjacent same-value memsets merge.

### Counterexample

Different fill bytes (`0` vs `0xFF`)—no merge into one memset of a single value.

---

## Example 5: Volatile blocks

### Input

```c
void v(volatile int *d, volatile int *s) { *d = *s; }
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes v.c -o v.ll
opt -passes=memcpyopt -S v.ll -o v.out.ll
```

### Expected result

Volatile load/store remain; not turned into a non-volatile memcpy.

### Why

Volatility must be preserved.

### Counterexample

Non-volatile pointers—copy may become memcpy.

---

## Example 6: Filename sanity

### Input

None—repo search.

### Commands

```bash
# In an llvm-project checkout:
ls llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp
ls llvm/lib/Transforms/Scalar/MemCpyOpt.cpp  # should fail
```

### Expected result

Only `MemCpyOptimizer.cpp` exists.

### Why

Naming trap called out in the facts.

### Counterexample

Assuming old blog filename is current.

---

## Pitfalls

- Opaque `ptr` only.
- Size arguments must match DL.
- Do not invent source line numbers.
