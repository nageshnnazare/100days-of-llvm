# Bridge 1 extra: C-to-PassManager examples

Companion to [Bridge 1](Day-00-0-Foundation-Bridge-01-0-From-C-to-PassManager.md). Deep dive: [Clang CodeGen to PassBuilder internals](Day-00-0-Foundation-Bridge-01-1-Extra-From-C-to-PassManager-DeepDive.md).

## Diagram

```text
  C input                  Which stage handles it?
  -------                  -----------------------
  int arr[2 + 3];      --> Clang Sema / AST (before IR exists)
  return 4 * 5;        --> IRBuilder ConstantFolder (during CodeGen)
  int a = 2; a + 3;    --> PassManager (SROA + InstCombine)
  clang -O0 ...        --> PassManager skips function (`optnone`)
```

## Example 1: Three stages on one tiny C file

```c
int global_sz = 2 + 3;

int f(int x) {
  int lit = 4 * 5;
  int local = 2;
  return x + lit + local;
}
```

Run Clang without LLVM passes:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes ex1.c -o ex1.raw.ll
```

**What to look for in `ex1.raw.ll`:**
- `@global_sz = global i32 5` — folded by Clang Sema/AST before IRBuilder.
- `store i32 20, ptr %lit` — `4 * 5` was folded by `IRBuilder`'s `ConstantFolder` during CodeGen.
- `%local` still has `alloca`, `store i32 2`, `load`, and `add` — waiting for the Pass Manager (`SROA` + `InstCombine`).

## Example 2: Comparing `clang -O2` vs `clang` + `opt`

```bash
# Path A: Clang hands in-memory Module directly to PassBuilder
clang -O2 -S -emit-llvm ex1.c -o ex1.clang_o2.ll

# Path B: Clang serializes raw IR, then opt parses and runs PassBuilder
opt -passes='default<O2>' -S ex1.raw.ll -o ex1.opt_o2.ll
```

**What to look for:** Both produce `add i32 %x, 22` and `ret`. The `.ll` file is just a serialization format between tools; `clang -O2` never writes `.ll` to disk unless you ask.

## Example 3: Counterexample — the `optnone` trap

```bash
clang -O0 -S -emit-llvm ex1.c -o ex1.o0.ll
opt -passes='default<O2>' -S ex1.o0.ll -o ex1.o0_opt.ll
```

**What happens:** `ex1.o0_opt.ll` is unchanged! `clang -O0` attached `optnone` to `@f`, so `PassManager` skips every optimization pass on `@f`.

## Example 4: Watching `PassBuilder` construct and run the pipeline

```bash
clang -O2 -fdebug-pass-manager -c ex1.c -o /dev/null
```

**What to look for:** Lines showing `Running pass: SROAPass on f`, `Running pass: InstCombinePass on f`, and `Running analysis: DominatorTreeAnalysis on f` — proving Clang is running the exact same New Pass Manager as `opt`.
