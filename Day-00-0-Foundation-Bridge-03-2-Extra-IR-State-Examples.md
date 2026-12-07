# Bridge 3 extra: IR state progression examples

Companion to [Bridge 3](Day-00-0-Foundation-Bridge-03-0-IR-State-Before-Optimizations.md). Deep dive: [pipeline stages and canonicalization passes](Day-00-0-Foundation-Bridge-03-1-Extra-IR-State-DeepDive.md).

## Diagram

```text
  Raw IR (allocas) ---> SROA/Mem2Reg (SSA phis) ---> Inliner + InstCombine ---> LoopSimplify + LICM
```

## Example 1: Scalar pass blocked on Stage 0 IR

```c
int add_locals(int x) {
  int a = 10;
  int b = 20;
  return x + a + b;
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes ex1.c -o ex1.raw.ll
opt -passes=reassociate -S ex1.raw.ll -o ex1.reassoc_only.ll
```

**What you see:** `reassociate` cannot combine `10 + 20` because `a` and `b` are `LoadInst`s from `%a` and `%b`. Now run `sroa` first:

```bash
opt -passes='sroa,reassociate,instcombine' -S ex1.raw.ll -o ex1.clean.ll
```

**Result:** `add i32 %x, 30`.

## Example 2: Loop pass blocked without `sroa` and `loop-simplify`

```c
int sum_invariant(int n, int k) {
  int s = 0;
  for (int i = 0; i < n; ++i)
    s += (k * 3 + 1);
  return s;
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes ex2.c -o ex2.raw.ll
```

1. **Refusal on raw IR:** `opt -passes=licm -S ex2.raw.ll` cannot hoist `k * 3 + 1` cleanly while `s` and `i` are memory `alloca`s and there is no dedicated preheader.
2. **Unlocked after promotion + loop canonicalization:**
   ```bash
   opt -passes='sroa,loop-simplify,lcssa,licm' -S ex2.raw.ll -o ex2.licm.ll
   ```
   **Result:** `k * 3 + 1` is hoisted out of the loop into `entry` (the preheader).

## Example 3: Inlining unlocks `SROA` and `InstCombine` in the caller

```c
static int square(int x) { return x * x; }
int f() { return square(5); }
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes ex3.c -o ex3.raw.ll
opt -passes='default<O2>' -print-changed -S ex3.raw.ll -o ex3.opt.ll
```

**What to watch in `-print-changed`:**
1. Before `InlinerPass`: `@f` just has `call i32 @square(i32 5)`.
2. After `InlinerPass`: `@f` has `mul i32 5, 5` (or `alloca`/`store 5` if not yet promoted).
3. After `InstCombinePass`: `@f` collapses to `ret i32 25`.

## Example 4: Address-taken `alloca` refuses `SROA` promotion

```c
void escape(int *);
int keep_alloca(int x) {
  int y = x + 1;
  escape(&y);
  return y;
}
```

**What you see after `opt -passes='sroa,instcombine'`:** `%y = alloca i32` **stays** in the IR, because `&y` escapes into `escape(ptr)`. Every pass downstream (`GVN`, `LICM`, `DSE`) must now ask `AliasAnalysis` whether `escape` could have modified `%y`.
