# Day 109: Loop predication and IRCE

Two related but different passes:

1. **`loop-predication`** — [LoopPredication.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LoopPredication.cpp): widen in-loop range checks into a **loop-invariant predicate** (often for `llvm.experimental.guard` / implicit checks) using SCEV.
2. **`irce`** — Inductive Range Check Elimination — [InductiveRangeCheckElimination.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/InductiveRangeCheckElimination.cpp): **split** the iteration space into pre/main/post loops so the **main** loop can drop the check.

Both want a computable trip count and an **affine** range check. Deep dive: [Day-109-1-Extra-IRCE-DeepDive.md](Day-109-1-Extra-IRCE-DeepDive.md). Examples: [Day-109-2-Extra-IRCE-Examples.md](Day-109-2-Extra-IRCE-Examples.md).

## Why

Hot loops often contain `if (i < length)` style guards for every iteration. If the check is inductive (true for a whole prefix/suffix of the index space), you can either prove a single invariant predicate (predication) or peel the unsafe iterations into pre/post loops (IRCE). That unlocks vectorization and removes branch noise.

## Diagram

```text
ORIGINAL:

  i = 0
  while (i < N) {
      if (i < Len)    <--- range check each iter
          a[i] = ...
      i++
  }

IRCE SHAPE:

  +----------+    +---------------------+    +-----------+
  | preloop  |--->| mainloop            |--->| postloop  |
  | checks   |    | NO range check      |    | checks    |
  | kept     |    | (safe index region) |    | kept      |
  +----------+    +---------------------+    +-----------+
       ^                     ^                      ^
       |                     |                      |
   maybe-unsafe         fully safe              maybe-unsafe
   iterations           iterations              iterations
```

The original loop pays for a check every iteration. IRCE rewrites the index space: a **main** loop covers only iterations where the affine check is always true, so the branch can go away; **pre** and **post** loops (when needed) handle the leftover iterations that still need the check. Loop predication is a different tactic—same original picture, but instead of splitting, it lifts the check to something like “guard that the whole loop is safe” using SCEV.

## The idea

### loop-predication

Find range checks / guards inside the loop; use SCEV to show they follow from a loop-invariant condition; widen/hoist to an invariant predicate (guard form).

### irce

Find inductive range checks; compute safe iteration intervals; clone/split into pre/main/post; delete the check from main.

## Pipeline position and opt pass name

| Pass | Name | File |
|------|------|------|
| LoopPredication | `loop-predication` | [LoopPredication.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LoopPredication.cpp) |
| IRCE | `irce` | [InductiveRangeCheckElimination.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/InductiveRangeCheckElimination.cpp) |

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes='loop-simplify,lcssa,loop-predication' -S file.ll -o file.lp.ll
opt -passes='loop-simplify,lcssa,irce' -S file.ll -o file.irce.ll
```

## Core concepts

### Affine range check

Condition like `iv < Len` with affine `iv` and loop-invariant `Len`.

### Inductive

Truth of the check evolves monotonically with the IV—enables interval split.

### Guards

`llvm.experimental.guard` / implicit control form used with predication (see LangRef / pass comments).

### Pre/main/post

IRCE’s structural result; main is the optimized one.

## Algorithm

**Predication (sketch):**

1. Find candidate checks/guards.
2. SCEV-prove implied by invariant.
3. Replace per-iter check with invariant widen.

**IRCE (sketch):**

1. Recognize inductive checks.
2. Compute safe IV range intersecting the original trip.
3. Insert pre/post loops for unsafe parts.
4. Remove check in main.

## Code map

| Piece | Link |
|-------|------|
| LoopPredication | [llvm/lib/Transforms/Scalar/LoopPredication.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LoopPredication.cpp) |
| IRCE | [llvm/lib/Transforms/Scalar/InductiveRangeCheckElimination.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/InductiveRangeCheckElimination.cpp) |

## Worked example

```c
void clamp(int *a, int n, int len) {
  for (int i = 0; i < n; ++i) {
    if (i < len)
      a[i] = a[i] + 1;
  }
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes clamp.c -o clamp.ll
opt -passes='loop-simplify,lcssa,irce' -S clamp.ll -o clamp.irce.ll
```

Look for multiple loops / cloned structures when IRCE fires (needs profiles or conditions the pass accepts—read debug if it no-ops).

## Hands-on

1. Run `irce` and `loop-predication` separately; compare IR.
2. Use `-debug-only` matching each file’s `DEBUG_TYPE`.
3. Break affinity (`a[i*i]`)—both should refuse.
4. Ensure LoopSimplify + LCSSA first.

## Pitfalls

- Treating the two passes as the same transform.
- Non-affine checks.
- Unknown trip counts.
- Expecting IRCE always without the right check form / profitability.
- Skipping loop simplify.

## Neighbors

- **SCEV / IndVars** — IV form.
- **LoopVectorize** — benefits from check removal.
- **Guard widening** — related predication ecosystem.
- **Day 108 LAA** — different kind of runtime check (aliasing).

## Check yourself

**Q1.** Pass name for IRCE?  
**A1.** `irce`.

**Q2.** Pass name for predication?  
**A2.** `loop-predication`.

**Q3.** IRCE structural result?  
**A3.** Preloop + mainloop (no check) + postloop.

**Q4.** Shared requirements?  
**A4.** Computable trip + affine range check (typical).

**Q5.** Predication’s main trick?  
**A5.** Widen to a loop-invariant predicate / guard.

**Q6.** IRCE file name?  
**A6.** `InductiveRangeCheckElimination.cpp`.

**Q7.** Why main loop is faster?  
**A7.** Range check eliminated inside it.

**Q8.** Non-affine check?  
**A8.** Both passes generally fail to eliminate.

Extras: [DeepDive](Day-109-1-Extra-IRCE-DeepDive.md) · [Examples](Day-109-2-Extra-IRCE-Examples.md).

## Extra study notes (length)

### Two-sentence distinction

**IRCE** changes the CFG into pre/main/post so the main loop can drop the check. **Loop predication** changes the *predicate* so one invariant condition covers every iteration—without that three-loop shape.

### SCEV homework

Express `i` as an AddRec, solve `i < Len` for the iteration where it becomes false, intersect with `i < N`. That intersection *is* IRCE’s safe main range for the teaching example.

### Practice drill

Run both passes on the same bitcode and write down whether you see cloned loops (IRCE) or widened guards (predication).

## Side-by-side outcomes

| Original | After predication | After IRCE |
|----------|-------------------|------------|
| 1 loop + check | 1 loop + invariant guard | up to 3 loops, main checkless |
| Vectorize? | maybe | main often yes |
| Code size | usually smaller delta | can grow (clones) |

### Failure checklist

Both refuse when:

- Trip count unknown and required
- Check not affine in IV
- Side exits complicate cloning/widening beyond implemented cases
- Loop not simplified

### Debug types

Open each cpp and quote `DEBUG_TYPE` into your personal notes—do not trust memory across LLVM releases.
