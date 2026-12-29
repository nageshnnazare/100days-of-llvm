# Day 106 Extra: DSE — Examples

See [Day-106-0-DSE.md](Day-106-0-DSE.md). Deep dive: [Day-106-1-Extra-DSE-DeepDive.md](Day-106-1-Extra-DSE-DeepDive.md).

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes=dse -S file.ll -o file.out.ll
```

## Diagram

```text
BEFORE DSE:

  store i32 1, ptr %p
  store i32 2, ptr %p
  ret void

AFTER DSE:

  store i32 2, ptr %p
  ret void
```

Before/after IR shape for the canonical full overwrite: the first store disappears; the second remains. If your opt output still shows both, check for intervening reads, `optnone`, or that you actually ran `dse`.

---

## Example 1: Full overwrite

### Input

```c
void f(int *p) { *p = 1; *p = 2; }
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes f.c -o f.ll
opt -passes=dse -S f.ll -o f.dse.ll
grep store f.dse.ll
```

### Expected result

Only one `store` of `2`.

### Why

Later store kills earlier; no read between.

### Counterexample

```c
int g(int *p) { *p = 1; int x = *p; *p = 2; return x; }
```
—first store must stay (or equivalent).

---

## Example 2: Load between

### Input

Counterexample from Example 1.

### Commands

```bash
opt -passes=dse -S g.ll -o g.dse.ll
grep -E 'store|load' g.dse.ll
```

### Expected result

Store of `1` remains (unless a stronger pass combination rewrites the whole function differently—run **only** `dse` on freshly disabled-passes IR).

### Why

Load observes the first store.

### Counterexample

Remove the load—falls back to Example 1.

---

## Example 3: Volatile store

### Input

```c
void v(volatile int *p) { *p = 1; *p = 2; }
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes v.c -o v.ll
opt -passes=dse -S v.ll -o v.dse.ll
grep store v.dse.ll
```

### Expected result

Both volatile stores remain.

### Why

DSE does not delete volatile stores.

### Counterexample

Non-volatile `int *`—first store can die.

---

## Example 4: Dead alloca stores

### Input

```c
void local(void) {
  int x;
  x = 1;
  x = 2;
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes local.c -o local.ll
opt -passes=dse -S local.ll -o local.dse.ll
```

### Expected result

Stores to the alloca can disappear entirely (dead object / killed stores); function may become empty `ret`.

### Why

No load; alloca does not escape.

### Counterexample

`escape(&x)` opaque call—stores must remain for the callee.

---

## Example 5: Atomic store

### Input

```llvm
define void @a(ptr %p) {
  store atomic i32 1, ptr %p monotonic, align 4
  store atomic i32 2, ptr %p monotonic, align 4
  ret void
}
```

### Commands

```bash
opt -passes=dse -S a.ll -o a.dse.ll
grep store a.dse.ll
```

### Expected result

Atomic stores kept (DSE conservative).

### Why

Atomics are not ordinary dead-store candidates.

### Counterexample

Same with non-atomic stores—first can be removed.

---

## Example 6: Partial overwrite awareness

### Input

```c
void p(int *p) {
  *p = 0x01020304;
  *((char *)p) = 0;
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes p.c -o p.ll
opt -passes=dse -S p.ll -o p.dse.ll
```

### Expected result

May shorten / rewrite the wide store rather than delete it entirely; exact IR varies—observe whether the full `i32` store remains unchanged.

### Why

Only part of the bytes are killed by the later `i8` store.

### Counterexample

Second store also `i32` full overwrite—full kill of the first.

---

## Pitfalls

- Use opaque `ptr` in hand-written IR.
- Pipeline beyond `dse` may mem2reg away everything—isolate the pass when studying.
- Do not invent source line numbers in notes.
