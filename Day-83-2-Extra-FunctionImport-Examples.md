# Day 83 Extra: ThinLTO Import — Examples

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
```

Concepts: [Day-83-0-ThinLTO-Import.md](Day-83-0-ThinLTO-Import.md).

---

## Diagram

```text
   module A                module B
   define @foo {           define @bar {
     call @bar()             ret
   }                       }

   thin link decides:
     import @bar into A

   backend compile of A, after import:

   define @foo {
     call @bar()
   }
   define available_externally @bar {
     ret
   }
   ; the inliner in A's backend
   ; can now inline @bar
```

Function import copies a callee's body into the caller's module so the ordinary inliner can see it. The imported copy is `available_externally`: it is available to optimize, and it is not emitted as the prevailing definition. The real body stays in the original module. Importing everything would turn ThinLTO back into full LTO, so the index only imports bodies that look profitable.

## Example 1: Small callee imported and inlined

### Input

```c
/* a.c */
int add1(int x) { return x + 1; }

/* b.c */
int add1(int);
int use(int x) { return add1(x); }
```

### Commands

```bash
clang -flto=thin -O2 -c a.c -o a.o
clang -flto=thin -O2 -c b.c -o b.o
clang -flto=thin -O2 a.o b.o -o prog -Wl,--save-temps
# Locate thinlto temp for b and disassemble import stage when present
find . -name '*.import.bc' 2>/dev/null | head
```

Alternatively copy a `RUN:` line from `llvm/test/ThinLTO` that uses `llvm-lto2 -save-temps` for deterministic names.

### Expected result

Backend for `b` imports `add1` as `available_externally`; inliner folds `use` toward `x+1`. Final binary likely has no call to `add1` from `use`.

### Why it fires

Small eligible callee, live edge, under import instr limit.

### Counterexample

```c
__attribute__((noinline)) int add1(int x) { return x + 1; }
```

`notEligibleToImport` / noinline prevents useful import+inline.

---

## Example 2: Huge callee skipped by `-import-instr-limit`

### Input

```c
/* big.c */
int big(int x) {
  int s = x;
  /* repeat enough statements to exceed default import limit in real IR */
  s ^= 1; s += 2; s ^= 3; s += 4; s ^= 5; s += 6; s ^= 7; s += 8;
  s ^= 9; s += 10; s ^= 11; s += 12; s ^= 13; s += 14; s ^= 15; s += 16;
  /* ... grow until summary instr count is large ... */
  return s;
}

/* call.c */
int big(int);
int wrap(int x) { return big(x); }
```

### Commands

```bash
clang -flto=thin -O2 -c big.c call.c
# Force a tiny limit via plugin / mllvm as supported by your clang+lld:
clang -flto=thin -O2 big.o call.o -o prog -Wl,-mllvm,-import-instr-limit=5
```

(Exact flag threading varies; `llvm-lto2` tests show reliable spellings.)

### Expected result

With a very small limit, `big` is not imported; `wrap` remains an external call.

### Why it fires

Cost model refuses large imports by default.

### Counterexample

Raise the limit high enough—or shrink `big`—and import resumes.

---

## Example 3: Cache hit with `--thinlto-cache-dir`

### Input

Same as Example 1.

### Commands

```bash
mkdir -p /tmp/thinlto.cache
clang -flto=thin -O2 a.c b.c -o prog1 -Wl,--thinlto-cache-dir=/tmp/thinlto.cache
ls /tmp/thinlto.cache | wc -l
clang -flto=thin -O2 a.c b.c -o prog2 -Wl,--thinlto-cache-dir=/tmp/thinlto.cache
# Second link should reuse cached native objects (watch wall time / cache files)
```

### Expected result

Cache directory populates; incremental link does less codegen work when inputs and imports are unchanged.

### Why it fires

ThinLTO backend cache keys match.

### Counterexample

Edit `a.c` → cache entries for dependents miss; expect recompile of affected backends.

---

## Example 4: `llvm-lto2` shows `available_externally`

### Input

Bitcode with summaries (from `-flto=thin -c` or `opt -module-summary`).

### Commands

```bash
# Adapt resolutions from llvm/test/ThinLTO; illustrative only:
llvm-lto2 run -save-temps -o out a.o b.o \
  -r a.o,add1,plx \
  -r b.o,use,plx \
  -r b.o,add1,l
llvm-dis out*.import.bc -o - 2>/dev/null | grep -E 'available_externally|add1' | head
```

### Expected result

Import-stage bitcode contains `define available_externally ... @add1`.

### Why it fires

`FunctionImporter` materializes the planned GUID.

### Counterexample

Wrong `-r` resolutions (symbol not live / not prevailing) → no import or tool error.

---

## Example 5: Parallel jobs smoke test

### Commands

```bash
clang -flto=thin -O2 a.c b.c -o prog -Wl,--thinlto-jobs=1
clang -flto=thin -O2 a.c b.c -o progj -Wl,--thinlto-jobs=8
```

### Expected result

Same functional binary behavior; jobs affect wall time, not semantics.

### Why it fires

Backends are independent after the thin link.

### Counterexample

Expecting `--thinlto-jobs` to parallelize **full** LTO merged optimization—it is a ThinLTO knob.
