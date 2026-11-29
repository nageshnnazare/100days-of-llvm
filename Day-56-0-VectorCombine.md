# Day 56: VectorCombine

Extra notes: [DeepDive](Day-56-1-Extra-VectorCombine-DeepDive.md) · [Examples](Day-56-2-Extra-VectorCombine-Examples.md)

## Why

After LV/SLP/legalization, vector IR is often **locally ugly**: shuffle-binop-shuffle, expensive extract chains, a vector op of which only one lane matters. **VectorCombine** is a TTI-aware peephole pass that cleans vector IR—similar in spirit to InstCombine, but focused on vectors.

## Diagram

```text
   %v = load <4 x i32>, ptr %p
   %e = extractelement <4 x i32> %v, i32 0
   %s = add i32 %e, 1
   %w = insertelement <4 x i32> poison, i32 %s, i32 0

   VectorCombine folds the scalar
   op back into the vector, or
   shrinks a shuffle that only
   moves one lane:

   a cheaper shuffle / a scalar load
   when the other lanes are unused
```

VectorCombine cleans up vector IR after the vectorizers and after InstCombine have left awkward extract/insert pairs. It can turn a scalar operation on one lane back into a vector operation, or the other way when a scalar is cheaper. It is a peephole on vector idioms, not a vectorizer: it does not discover a new loop to widen.

## The idea

Pass **`vector-combine`** in [`VectorCombine.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VectorCombine.cpp):

- Fold shuffle ↔ binop patterns.
- Reduce `extractelement` costs (scalarize when profitable).
- Scalarize a vector op if only one lane is demanded and scalar is cheaper.
- Fold `bitcast(build_vector)` patterns.
- Canonicalize shuffles.
- Narrow operations when high lanes are unused.

Every transform asks TTI: profitable on this CPU?

## Pipeline position and `opt -passes=` name

```bash
opt -passes=vector-combine input.ll -S -o out.ll
opt -passes=vector-combine -mcpu=skylake input.ll -S
opt -passes=vector-combine -debug-only=vector-combine input.ll -S
```

Runs near InstCombine in pipelines—after vectorizers produce work for it.

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
# usually feed already-vectorized IR
```

## Core concepts

### Demand-driven scalarization

If the only user of a `<4 x i32> add` is `extractelement …, i32 0`, replacing with a scalar add of lane 0 can win.

### Shuffle canonicalization

Complex shuffle chains → fewer shuffles or forms CodeGen matches better (also helps Day 58 patterns somewhat).

### TTI gating

A fold that helps AVX2 may hurt a RISC-V V config—or vice versa. Always test with `-mcpu`.

## Algorithm

Worklist over vector-ish instructions; try pattern matchers; if TTI says cheaper, replace; push users.

## Code map

| Item | Link |
| --- | --- |
| Pass | [`VectorCombine.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VectorCombine.cpp) |
| Cousin | InstCombine |

## Worked example

```llvm
define i32 @only_lane0(<4 x i32> %a, <4 x i32> %b) {
  %t = add <4 x i32> %a, %b
  %e = extractelement <4 x i32> %t, i32 0
  ret i32 %e
}
```

```bash
opt -passes=vector-combine -mcpu=skylake only.ll -S
```

May become scalar `add` of extracted inputs (TTI-dependent).

## Reading order

1. Pass file structure / fold functions in `VectorCombine.cpp`.
2. One shuffle fold + one scalarize fold.
3. TTI cost queries.
4. [DeepDive](Day-56-1-Extra-VectorCombine-DeepDive.md).

## Hands-on

1. Single-lane extract pattern.
2. Shuffle-binop-shuffle hand IR.
3. Compare `-mcpu=skylake` vs none.
4. Run after `slp-vectorizer`.
5. `-debug-only=vector-combine`.

## Pitfalls

- Expecting it to vectorize scalar code—it peels/cleanups vectors.
- Ignoring TTI.
- Giant hand-shuffles that are still “not profitable.”

## Neighbors

- **Day 54–55** — producers of vector IR.
- **Day 02 InstCombine** — scalar cousin.
- **Day 58** — shuffles may become ldN later in CodeGen.

## When to run it manually

If you are reducing a CodeGen bug with hand vector IR, `vector-combine` is a good pass to run before blaming the backend—many “backend misses” are mid-level shuffle messes that VectorCombine should have cleaned (or that need a new fold there).

## Check yourself

**Q1.** Pass name?  
**A1.** `vector-combine`.

**Q2.** Does it create vectors from scalars like SLP?  
**A2.** No—peepholes existing vector IR (and may scalarize).

**Q3.** Why TTI?  
**A3.** Profitability is target-specific.

**Q4.** Debug flag?  
**A4.** `-debug-only=vector-combine`.

**Q5.** Name one transform class.  
**A5.** e.g. scalarize single-demanded lane; fold shuffle-binop-shuffle; canonicalize shuffles.

## Lane demand, not “vectorize more”

```llvm
define i32 @only0(<4 x i32> %a, <4 x i32> %b) {
  %t = add <4 x i32> %a, %b
  %e = extractelement <4 x i32> %t, i32 0
  ret i32 %e
}
```

Only lane 0 is demanded. [`VectorCombine.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VectorCombine.cpp) may extract lane 0 of `%a` and `%b` and emit a scalar `add`, if TTI says that is cheaper than a vector add plus an extract. If the function also returns lane 1, the vector add usually stays.

## Shuffle peepholes

A shuffle that feeds a binop of two similarly shuffled operands can often become a binop followed by one shuffle, or the shuffles can cancel. The pass also canonicalizes shuffles and folds `bitcast` of a build-vector when the bitcast is noise. These are local. They do not form interleave groups and they do not look at loop-carried dependences.

## Always name the CPU

```bash
opt -passes=vector-combine -mcpu=skylake t.ll -S
opt -passes=vector-combine t.ll -S
```

The two outputs can differ because each fold compares TTI costs. A missed fold on a generic target is not a bug until you repeat it with the CPU you care about. The debug channel is `-debug-only=vector-combine`.

## Patterns worth grepping in the pass

In [`VectorCombine.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VectorCombine.cpp), look for folds that:

- sink a binop through shuffles or fold shuffle-binop-shuffle into fewer shuffles
- scalarize when `extractelement` is the only user
- narrow a vector operation whose high lanes are unused
- canonicalize shuffle masks
- fold a `bitcast` of a `build_vector` / insert chain

Each successful fold should lower TTI cost. If debug output says it considered a fold and rejected it, the cost check failed for that subtarget. Re-run with `-mcpu` before adding a new pattern.

## Where it sits

VectorCombine is a peephole that runs near InstCombine, after LV and SLP have created vector IR. On purely scalar IR it is a no-op. It will not start a vectorization that SLP or LV refused.

## A fold that is profitable on one CPU only

Extracting one lane and doing scalar math avoids a vector ALU op and a cross-lane shuffle, but on a machine where vector adds are cheap and extracts are expensive the opposite is true. VectorCombine asks TTI for both shapes and keeps the cheaper one. That is why the same IR file is a valid test only when the `RUN` line pins `-mcpu` or a triple. InstCombine still folds algebraic identities on vector types (`add x, 0`); VectorCombine is for the profitability-sensitive shuffle and extract cases InstCombine should not guess.

## Narrowing

If a `<8 x i16>` value is shuffled down to four lanes before it is used, the pass can narrow the producing operation when the unused lanes do not affect the demanded ones. Narrowing is a cost decision, not a legality repair. It will not remove a mask that exists to suppress a fault.
