# Day 100: The Whole Pipeline, and a Capstone

One hundred days, one pipeline. This note walks a single function from source to an object file, names the pass that does each visible change, and gives you a project that uses the pieces together: a pass, a test, and a JIT or a lowering.

The Kaleidoscope tutorial ([llvm/docs/tutorial/MyFirstLanguageFrontend](https://github.com/llvm/llvm-project/tree/main/llvm/docs/tutorial/MyFirstLanguageFrontend), code in [llvm/examples/Kaleidoscope](https://github.com/llvm/llvm-project/tree/main/llvm/examples/Kaleidoscope)) is the frontend version of this walk. The Toy tutorial from Day 99 is the MLIR version. Pick one as the implementation vehicle. Do not start a third.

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

## 1. One function, end to end

```c
int sum(int n) {
  int s = 0;
  for (int i = 0; i < n; ++i)
    s += i;
  return s;
}
```

```bash
clang -S -emit-llvm -O0 -Xclang -disable-O0-optnone sum.c -o sum.ll
opt -passes='default<O2>' -print-changed=quiet -S sum.ll -o sum.opt.ll
llc -filetype=obj sum.opt.ll -o sum.o
```

What you should be able to narrate, in order:

| Stage | Day | What you see |
| --- | --- | --- |
| Clang CodeGen | 92 | Allocas for `n`, `s`, `i`. A branchy loop. No phis. |
| mem2reg / SROA | 5–6 | Phis for `s` and `i`. The allocas are gone. |
| InstCombine, EarlyCSE, reassociate | 1, 2, 8, 9 | The induction add is canonical. Dead code is gone. |
| LoopSimplify, LCSSA, loop rotate | 21, 22, 26 | Preheader, latch, dedicated exit. |
| IndVarSimplify, SCEV | 29, 34, 35 | The trip count is a value. The exit compare is against `n`. |
| Loop deletion? | 25 | Not here: `s` is used. A version that returns 0 deletes the loop. |
| Inliner | 42 | Nothing to inline unless you add a helper. |
| GVN, LICM | 11, 23 | Little to do; the body is already one add. |
| Loop vectorize | 51–53 | May vectorize a widened form, or may refuse because the reduction is a sequential add of the induction variable. Read the remark instead of guessing: `-Rpass-analysis=loop-vectorize`. |
| SimplifyCFG | 18 | Cleans whatever the loop passes split. |
| SelectionDAG or GlobalISel | 61–68 | `add` becomes `ADD32rr` or `G_ADD` then a target add. |
| Register allocation | 71–73 | `s` and `i` get registers. A spill means you still have the frame from Day 75. |
| Prolog, block placement, MC | 75, 78, 80 | A function in `.text`. |

If you cannot point at one row and say which file implements it, that day is the one to reread. The map below is the index.

## 2. Which day answers which question

| Question | Day |
| --- | --- |
| Why did `opt` skip my function? | Setup, `optnone` |
| How does a pass get scheduled? | 0 |
| Where did this constant come from? | 1, 12 |
| Why is this `add` a `shl`? | 2 |
| What is a phi? | 3, 4, 5 |
| Why is this struct still an alloca? | 6, and probably 42 (not inlined) |
| Why is this branch still here? | 7, 10, 18 |
| Why did these two adds become one? | 8, 11 |
| Why did operand order change? | 9 |
| What is a loop in "canonical form"? | 21, 22, 26 |
| Why did this loop disappear? | 25, and `mustprogress` |
| Why did this loop become `memcpy`? | 27 |
| Why are these two pointers "noalias"? | 31, 32 |
| What is the trip count? | 34, 35 |
| Why did the inliner refuse? | 42, and the cost model |
| Why is this call still indirect? | 89, if it was virtual; otherwise the pointer is unknown |
| Why did the vectorizer refuse? | 51, `-Rpass-analysis=loop-vectorize` |
| Why is this `i64` add two instructions? | 62, 63 |
| Why did we spill? | 71, 72 |
| Why is `main` in a different order than the source? | 78 |
| Why does `-flto` inline across files? | 49, 81, 83 |
| Why does the profiled build differ? | 84, 85 |
| How do I test a one-line change? | 91 |
| How do I load my own pass? | 93 |
| Where is the instruction defined? | 94, 95 |
| How do I JIT this? | 97 |
| Why is the variable optimized out? | 98 |

## 3. Kaleidoscope, as a map of days

The tutorial builds a tiny language. Each chapter is a day you already did:

| Chapter | What it adds | Days |
| --- | --- | --- |
| 1–2 | Lexer, parser, AST | not LLVM, but you need it |
| 3 | AST to LLVM IR via `IRBuilder` | 1, 3, 92 |
| 4 | JIT the function with ORC | 97 |
| 5 | Control flow (`if`, `for`) so you emit phis yourself | 3, 4, 5 |
| 6 | User-defined operators | 3 |
| 7 | Mutable variables, then mem2reg | 5 |
| 8 | Debug info | 98 |

Chapter 5 is where people who skipped Day 4 get stuck, because they have to place phis by hand. The compiler you have been reading exists so that frontends do not do that. Kaleidoscope does it anyway, once, so you respect mem2reg.

## 4. The capstone

Spend the day on one of these. Finish it. A finished small pass beats a half-started language.

### Option A — a pass and a test

Implement Day 93's `add x, 0` deletion properly:

1. The pass class in its own file, the plugin wrapper beside it.
2. A FileCheck test that fails if the add remains, and a second function that must not change (`add x, 1`, and a volatile store).
3. `PreservedAnalyses` that preserves CFG analyses and nothing that depends on the deleted instruction.
4. `salvageDebugInfo` if you attach `-g` IR (Day 98).
5. Run it on `sum.ll` and explain, in a short comment at the top of the test, why this pass does or does not change `sum`.

### Option B — explain a real diff

Take a function of about twenty lines from a codebase you know. Compile it with `-O0 -Xclang -disable-O0-optnone` and with `-O2 -S -emit-llvm`. For every difference you care about (a deleted loop, a vectorized body, an inlined call, a disappeared branch), name the pass and the day. Use `-Rpass=inline`, `-Rpass-analysis=loop-vectorize`, and `opt -print-changed` on a copy of the `-O0` IR with one pass at a time when the remark is not enough.

Write it up as `capstone.md` in your own notes. The standard of done: someone who has not read this repo can follow your explanation to the LLVM file you named.

### Option C — Toy or Kaleidoscope chapter 3 through 4

Emit IR or MLIR for arithmetic and `if`. JIT it or `mlir-translate` it. Run `opt -passes=instcombine` on the result and show one fold you did not implement in the frontend, because the frontend should not implement it.

## 5. What this repo did not cover

On purpose, so you know the edges:

- Windows exception handling and funclets.
- The full Attributor attribute list (Day 48 is the framework).
- Every backend. You saw X86 TableGen and the target-independent codegen pipeline. AArch64 and RISC-V are the same shape.
- Flang, Clang's Sema, and the linker proper (LLD), except where LTO touches them.
- A formal proof of the poison rules. When a day said "drops `nsw`", that was the practical rule. The LangRef's poison section is the spec.

## 6. A last reading list

If you do one thing a week after the hundred days:

1. Read one patch from [llvm-project](https://github.com/llvm/llvm-project) in an area you now know, including the test diff.
2. When a pass surprises you, write the smallest `.ll` that shows it and put it next to the day's examples.
3. Prefer `-print-changed` and remarks over reading a pass top to bottom. Read the pass when the experiment disagrees with the day note.

The source of truth is the tree, not these notes. When they disagree, the tree is right, and the note should be fixed.

> [!TIP]
> A chapter-by-chapter Kaleidoscope reading guide is in [Day-100-1-Extra-Kaleidoscope-DeepDive.md](Day-100-1-Extra-Kaleidoscope-DeepDive.md). A concrete `sum` walkthrough and a pass skeleton are in [Day-100-2-Extra-Capstone-Examples.md](Day-100-2-Extra-Capstone-Examples.md).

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

### Study checkpoint 7

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 8

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 9

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 10

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 11

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 12

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 13

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 14

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 15

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 16

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 17

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 18

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 19

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 20

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 21

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.
