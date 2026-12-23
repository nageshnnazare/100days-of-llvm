# Day 100 Extra: Capstone Examples

---

## Diagram

```text
   int f(int n) {
     int s = 0;
     for (int i = 0; i < n; ++i) s += i;
     return s;
   }

   clang -O0-ish IR     mem2reg/SROA     loop passes      ISel / RA
   alloca s, alloca i   phi for s and i  canonical loop   ADD, registers
        |                    |            maybe closed     prologue
        v                    v            form             |
   Day 3, 5, 6          Day 4, 5       Day 21-35        Day 61-80

   one function, read at each stage,
   and name the pass that made the
   change you are looking at
```

The capstone is one function walked through the pipeline these days covered. Early IR is allocas. After SSA construction it is phis. Loop passes rewrite the recurrence. Code generation turns the IR into machine instructions and registers. When something disappeared, the earlier day that owns that transform is the place to look.

## Example 1: Watch `sum` change, one pass at a time

`sum.c`:

```c
int sum(int n) {
  int s = 0;
  for (int i = 0; i < n; ++i)
    s += i;
  return s;
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes sum.c -o sum.ll
opt -passes=mem2reg -S sum.ll -o 1.ll
opt -passes=loop-simplify,lcssa -S 1.ll -o 2.ll
opt -passes=indvars -S 2.ll -o 3.ll
opt -passes='default<O2>' -S sum.ll -o full.ll
```

**Expected:**

- `1.ll` has phis, no allocas for `s` and `i`.
- `2.ll` has a preheader and LCSSA phis at the exit if any value escapes. `s` escapes, so the exit uses an LCSSA phi.
- `3.ll` may rewrite the exit test. Read it; do not assume the source compare survived.
- `full.ll` may compute the closed form `n*(n-1)/2` and delete the loop. SCEV can do that when the reduction is affine. If your LLVM version does, that is LoopDeletion plus SCEV exit-value rewriting, and it is the correct answer. If it leaves a loop, the closed form was not profitable or not proven. Both are worth writing down.

**Counterexample:** change the body to `s += a[i]` with an unknown array. The closed form is gone. The loop remains, and it is a vectorizer candidate. `-Rpass-analysis=loop-vectorize` tells you why it did or did not vectorize. "The compiler should have vectorized this" is not a diagnosis. The remark is.

---

## Example 2: A loop that must disappear

```c
int dead(int n) {
  int s = 0;
  for (int i = 0; i < n; ++i)
    s += i;
  return 0;
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes dead.c -o dead.ll
opt -passes='default<O2>' -S dead.ll
```

**Expected:** no loop. The return is 0. `mustprogress` (Clang puts it on C functions) lets the compiler delete an infinite loop that has no side effect; a finite loop with an unused result is the easy case.

**Counterexample:** `return s;` brings the loop back, or brings the closed form back. The deletion was not "loops are optional". It was "this loop's value is unused".

---

## Example 3: Remarks

```bash
clang -O2 -Rpass=inline -Rpass-missed=inline \
  -Rpass-analysis=loop-vectorize sum.c -c -o /dev/null
```

**Expected:** a line about the loop, even if it is "not vectorized". Missed remarks are the useful ones.

**Counterexample:** `-Rpass=inline` on a file with no calls says nothing. That is not a broken flag. Add a `static` helper and call it. You should get an inlined remark or a missed remark with a reason (cost, `noinline`, or `optnone`).

---

## Example 4: The capstone pass, tested

`add0.ll`:

```llvm
; RUN: opt -load-pass-plugin=./HelloPass.so -passes=hello -S < %s | FileCheck %s

define i32 @fold(i32 %x) {
; CHECK-LABEL: define i32 @fold(
; CHECK-NEXT:    ret i32 %x
  %a = add i32 %x, 0
  ret i32 %a
}

define i32 @keep(i32 %x) {
; CHECK-LABEL: define i32 @keep(
; CHECK-NEXT:    [[R:%.*]] = add i32 [[X:%.*]], 1
; CHECK-NEXT:    ret i32 [[R]]
  %a = add i32 %x, 1
  ret i32 %a
}
```

**Expected:** `FileCheck` passes after the plugin is built (Day 93).

**Counterexample:** returning `PreservedAnalyses::all()` is not caught by this test. Add a second `RUN` line that runs `hello` and then a pass that would miscompile if the CFG analyses were stale, only if your pass edits the CFG. This pass does not. A test that matches the IR is necessary and not sufficient. Day 0's preservation rules are the other half, and they are a code review comment, not a check line.

---

## Example 5: Narrate a real instruction

```bash
llc -mtriple=x86_64-unknown-linux-gnu full.ll -o sum.s
```

Pick one `add` or `lea` in `sum.s`. Name the TableGen record you expect (`ADD32rr`, `LEA64_32r`, …) using Day 95's procedure. If the closed form was selected, you may see an `imul` instead. The record is then `IMUL32rr` or a multiply-by-constant sequence. The exercise is the same: assembly mnemonic to `.td` def.

**Counterexample:** doing this on `-O0` assembly tests FastISel (Day 66), not the patterns you read. Use the optimized IR.

---

## Example 6: JIT the closed form

Take `full.ll` from Example 1 and run it with `lli` (Day 97), after giving it a `main` that calls `sum(10)` and returns the result. The closed form and the loop must return the same integer. If they do not, you have a miscompile, and the way you find it is the one-pass-at-a-time diff from Example 1, not a reading of the register allocator.

**Expected for `sum(10)`:** `0+1+...+9 = 45`.

**Counterexample:** `sum` of a negative `n` never enters the loop and returns 0. A closed form that returns `n*(n-1)/2` for a negative `n` is wrong unless it is guarded. If `full.ll` has a guard, the compiler was careful. If you "simplify" the IR by deleting the guard, you have introduced the bug Day 25 and the poison notes warned you about. Leave the guard in.

### Study checkpoint 1

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 2

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 3

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 4

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 5

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 6

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.
