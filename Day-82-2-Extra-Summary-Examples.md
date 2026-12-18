# Day 82 Extra: ThinLTO Summaries — Examples

IR for study:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
```

Main note: [Day-82-0-ThinLTO-Summaries.md](Day-82-0-ThinLTO-Summaries.md).

---

## Diagram

```text
   per-module summary (small):

   @foo
     live = true
     refs = { @bar }
     calls = { @bar }
     size  = ...
   @bar
     refs = {}

   the summary is a graph of symbols,
   not the instruction bodies.

   thin link reads only summaries:
     who is live, who should be imported,
     which prevailing definition wins
```

A ThinLTO summary is a compact description of a module: symbols, call edges, and enough size information to decide imports. The thin link builds an index from every summary and writes a decision for each module. It does not load function bodies. That is why the thin link stays cheap when the program is large.

## Example 1: Embed a summary with `opt -module-summary`

### Input

```c
int callee(int x) { return x + 1; }
int caller(int x) { return callee(x) * 2; }
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes t.c -o t.ll
opt -module-summary -o t.sum.bc t.ll
llvm-bcanalyzer -dump t.sum.bc 2>&1 | head -80
```

### Expected result

Bitcode contains a summary block listing `caller` and `callee`, with a call edge from `caller` to `callee`, plus instruction counts.

### Why it fires

`ModuleSummaryAnalysis` walks the module; the bitcode writer emits the summary section.

### Counterexample

```bash
opt -o t.nosum.bc t.ll   # no -module-summary
llvm-bcanalyzer -dump t.nosum.bc 2>&1 | grep -i summary | head
```

Without `-module-summary` (and without a ThinLTO compile pipeline), you should not expect a ThinLTO-ready summary block for import experiments.

---

## Example 2: `clang -flto=thin -c` objects carry summaries

### Input

Same `t.c` as Example 1.

### Commands

```bash
clang -flto=thin -O2 -c t.c -o t.o
file t.o
llvm-bcanalyzer -dump t.o 2>&1 | head -80
```

### Expected result

ThinLTO bitcode object; analyzer dump shows summary-related records for defined functions.

### Why it fires

The ThinLTO compile pipeline runs summary analysis before writing the object.

### Counterexample

```bash
clang -flto=full -O2 -c t.c -o t_full.o
```

Full LTO objects are for merging, not the thin-summary import workflow (though tooling may still show bitcode). Do not feed a full-LTO-only mental model into ThinLTO import tests.

---

## Example 3: `notEligibleToImport` via `noinline`

### Input

```c
__attribute__((noinline)) int locked(int x) { return x ^ 3; }
int user(int x) { return locked(x) + 1; }
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes noimp.c -o noimp.ll
opt -module-summary -o noimp.sum.bc noimp.ll
# Inspect summary flags in dumps / llvm-lto2 tests; look for notEligibleToImport on locked
llvm-bcanalyzer -dump noimp.sum.bc 2>&1 | less
```

### Expected result

`locked` is marked not eligible to import (or otherwise blocked from import in the thin link). `user` may still be importable depending on attributes.

### Why it fires

Importing a `noinline` function’s body into another module does not help the inliner and can violate attribute intent; analysis sets eligibility false.

### Counterexample

Remove `noinline` from a small `locked`—it becomes an import candidate (subject to size limits on Day 83).

---

## Example 4: Two modules, edges only within each summary until thin link

### Input

```c
/* a.c */
int a_fn(int x) { return x + 1; }

/* b.c */
int a_fn(int);
int b_fn(int x) { return a_fn(x) + 2; }
```

### Commands

```bash
clang -flto=thin -O2 -c a.c -o a.o
clang -flto=thin -O2 -c b.c -o b.o
llvm-bcanalyzer -dump a.o 2>&1 | head -40
llvm-bcanalyzer -dump b.o 2>&1 | head -40
```

### Expected result

- `a.o` summary defines `a_fn` with its size/flags.
- `b.o` summary defines `b_fn` and a **reference/call edge** to `a_fn`’s GUID even though `a_fn`’s body lives elsewhere.

The combined index at thin-link time merges these views.

### Why it fires

Per-module summaries record callees by GUID, not by embedding callee IR.

### Counterexample

Expecting `a_fn`’s instruction list to appear inside `b.o`’s bitcode without import—ThinLTO will not put it there until the backend import step (Day 83).

---

## Example 5 (bonus): Static function visibility in summaries

### Input

```c
static int hidden(int x) { return x * 4; }
int pub(int x) { return hidden(x); }
```

### Commands

```bash
clang -flto=thin -O2 -c s.c -o s.o
llvm-bcanalyzer -dump s.o 2>&1 | less
```

### Expected result

Both `pub` and `hidden` appear in the module’s summary; `hidden` has local linkage implications for promotion/import if another module needs it after decisions.

### Why it fires

Locals still need summary entries for intra-module completeness and for promotion when cross-module references appear after import planning.

### Counterexample

Deleting `pub` so nothing is live—thin-link liveness can mark summaries dead and backends may drop work for dead GIDs.
