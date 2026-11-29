# Day 52: Loop Vectorizer Cost Model

Extra notes: [DeepDive](Day-52-1-Extra-LV-Cost-DeepDive.md) · [Examples](Day-52-2-Extra-LV-Cost-Examples.md)

## Why

A loop can be legal to vectorize at VF=2,4,8,16 yet only some widths win on a given CPU. The **cost model** picks **VF** (vectorization factor) and **UF** (interleave/unroll factor) by comparing scalar cost vs vector cost using **TTI** (TargetTransformInfo).

## Diagram

```text
   scalar body cost, per iteration:     3
   trip count:                              n

   scalar total ~ 3n

   vector VF=4:
     body cost per vector iteration:    4
     plus a remainder loop:             3 * (n % 4)
     plus runtime checks, once:         C

   vector total ~ 4*(n/4) + 3*(n%4) + C
                = n + ... + C

   pick VF=4 when that is below 3n
```

The cost model compares the scalar loop against each feasible vector factor. A vector add is not free: TTI returns a cost, and a remainder loop still costs the scalar body. Runtime alias checks are paid once, so they only win on a long enough trip count. The cheapest legal VF, if it beats scalar, is the one the vectorizer uses.

## The idea

Class **`LoopVectorizationCostModel`** in [`LoopVectorize.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/LoopVectorize.cpp):

- `computeMaxVF` — upper bound from TTI legal widths **and** dependence distance (max safe VF from Day 51).
- `selectVectorizationFactor` — search candidate VFs.
- `expectedCost` — estimate cycle/size cost for scalar and vectorized versions.
- Invalid cost ⇒ treat as illegal/unusable candidate.

Also decides:

- **Scalar remainder** vs **tail folding** (predicated main loop).
- **Epilogue vectorization** (`-enable-epilogue-vectorization`) — vectorize the remainder with a smaller VF.
- Register pressure heuristics that limit UF/VF.

## Pipeline position and `opt -passes=` name

```bash
opt -passes=loop-vectorize -mcpu=skylake input.ll -S
opt -passes=loop-vectorize -force-vector-width=4 -force-vector-interleave=2 input.ll -S
opt -passes=loop-vectorize -enable-epilogue-vectorization input.ll -S
opt -passes=loop-vectorize -debug-only=loop-vectorize input.ll -S
```

Target matters: without `-mcpu`/`-march`, TTI may assume a generic CPU where vectors look expensive → LV picks VF=1 even when legal.

## Core concepts

### VF vs UF

- **VF**: lanes in each vector SSA value (`<4 x i32>` ⇒ VF=4 for i32 elements).
- **UF** (interleave count): how many vector iterations’ worth of work are scheduled in one body (independent chains) to hide latency.

### Cost comparison

Roughly: choose argmin over candidates of `vector_cost / VF` (throughput style) vs scalar cost. Exact formula lives in the cost model—read `expectedCost` / related helpers.

### Max safe VF

Even if AVX-512 could do 16, a dependence distance of 2 may cap VF at 2. `computeMaxVF` intersects architecture capability with safety.

### Invalid

A recipe/op with no sensible lowering ⇒ `InstructionCost::getInvalid()` ⇒ candidate discarded.

### Tail strategies

| Strategy | Idea |
| --- | --- |
| Scalar remainder | Vector main loop for `n/VF*VF`, scalar loop for tail |
| Tail folding | Masked vector loop covering the tail |
| Epilogue vectorization | Smaller VF vector loop for remainder |

## Algorithm

1. From legality, get max safe VF and constraints.
2. Enumerate powers-of-two VFs (and others TTI suggests) up to max.
3. For each, compute cost; pick best VF.
4. Choose UF given register pressure / TTI.
5. Decide tail/epilogue strategy.
6. Proceed to VPlan/codegen with those decisions.

## Code map

| Piece | Link |
| --- | --- |
| Cost model class | [`LoopVectorize.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/LoopVectorize.cpp) |
| TTI | [`TargetTransformInfo`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/TargetTransformInfo.h) |

## Worked example

Same `add` loop as Day 51:

```bash
opt -passes=loop-vectorize t.ll -S -o generic.ll
opt -passes=loop-vectorize -mcpu=skylake t.ll -S -o sky.ll
```

`sky.ll` more likely contains `<8 x float>` or similar; `generic.ll` may stay scalar if costs don’t win.

Force:

```bash
opt -passes=loop-vectorize -force-vector-width=4 -force-vector-interleave=1 t.ll -S
```

## Reading order

1. `LoopVectorizationCostModel` in `LoopVectorize.cpp`.
2. `selectVectorizationFactor` / `expectedCost`.
3. Epilogue / tail folding options.
4. [DeepDive](Day-52-1-Extra-LV-Cost-DeepDive.md).

## Hands-on

1. Compare no-cpu vs `-mcpu=skylake`.
2. Force VF/UF; ignore profitability.
3. Enable epilogue vectorization; inspect remainder.
4. Tiny trip count—cost may refuse.
5. `-debug-only=loop-vectorize` cost dumps.

## Pitfalls

- Testing without a CPU target.
- Forcing huge VF on dependence-limited loops (illegal/invalid).
- Mistaking “not profitable” remarks for legality failures.
- Assuming tail folding always on—target/flag dependent.

## Neighbors

- **Day 51** — max safe VF input.
- **Day 53** — VPlan built for chosen VF/UF.
- **Day 56** — VectorCombine cleans vector IR later.

## Cost remark reading

Missed vectorization remarks often say “not beneficial” or show scalar vs vector costs. That is Day 52 territory. “Cannot vectorize due to …” is Day 51.

## Check yourself

**Q1.** What are VF and UF?  
**A1.** Vectorization factor (lanes); interleave/unroll factor (parallel vector iters in the body).

**Q2.** Which class owns the cost model?  
**A2.** `LoopVectorizationCostModel`.

**Q3.** What does Invalid cost mean?  
**A3.** Candidate illegal/unlowerable—discarded.

**Q4.** Why does `-mcpu=skylake` change results?  
**A4.** TTI reports cheaper/legal vector ops for that CPU.

**Q5.** What is epilogue vectorization?  
**A5.** Vectorizing the scalar remainder with a smaller VF.

## What the debug dump is for

On an asserts build:

```bash
opt -passes=loop-vectorize -mcpu=skylake -debug-only=loop-vectorize t.ll -S 2>lv.log
```

Search the log for candidate VFs and their costs, then for the selected VF and interleave count. A line that discards a VF as invalid is a legality/TTI-legal-width failure for that width, not a “slightly slower” choice. A line that keeps VF=1 because scalar cost wins is the cost model doing its job.

## Tail folding vs epilogue vs scalar tail

Three different leftovers:

- Scalar tail: vector loop for `n - (n % VF)`, then a scalar loop.
- Epilogue vectorization (`-enable-epilogue-vectorization`): another vector loop at a smaller VF before any scalar tail.
- Tail folding: one masked loop whose last iteration has inactive lanes (Day 57).

Forcing `-force-vector-width=8` does not by itself enable tail folding or epilogue vectorization. Those are separate decisions inside `LoopVectorizationCostModel`.

## Register pressure is a heuristic

UF multiplies live vector values. The cost model estimates pressure; it does not run the register allocator. If forced interleave (`-force-vector-interleave=8`) looks good in IR and bad in assembly, spills are the usual explanation. Drop UF before blaming the vector ISA.

## `computeMaxVF` is the intersection

The widest type the subtarget can do (TTI) is one cap. The longest dependence distance that is still safe is another. `computeMaxVF` takes a VF that satisfies both. `-force-vector-width=16` on a distance-2 dependence does not create a legal 16-wide plan; the cost model drops that candidate, often as an invalid cost.

## Scalar cost is the baseline

`expectedCost` estimates the scalar loop and each vector candidate. The winner is the candidate whose cost per element beats scalar, unless a force flag skips the comparison. A target with no cheap vector ops still *can* represent `<4 x i32>` in IR; TTI marks those ops expensive, so LV refuses unless you force the width. Compare:

```bash
opt -passes=loop-vectorize t.ll -S -o generic.ll
opt -passes=loop-vectorize -mcpu=skylake t.ll -S -o sky.ll
```

If only `sky.ll` contains vector types, the cost model—not legality—was the difference.

## UF is not VF

VF is how many scalar iterations one vector instruction covers (`<4 x float>` has VF 4 for `float`). UF, the interleave factor, is how many such vector chunks are in the body at once, with induction offsets 0, VF, 2*VF, and so on. `-force-vector-interleave=2` with `-force-vector-width=4` asks for eight scalar iterations of work per vector-loop trip, in two independent chains. Register pressure heuristics normally pick a smaller UF than the maximum the target allows.

## Invalid versus expensive

`InstructionCost` has a normal numeric cost and an invalid state. Invalid means “do not consider this VF,” often because an opcode has no legal vector form at that width. A large numeric cost means “legal but a bad idea.” Force flags can override the second. They should not override the first when the limitation is a dependence distance rather than a profitability guess.
