# Day 54: SLP Vectorizer

Extra notes: [DeepDive](Day-54-1-Extra-SLP-DeepDive.md) · [Examples](Day-54-2-Extra-SLP-Examples.md)

## Why

Loop vectorization needs a loop. Lots of SIMD opportunity is **straight-line**: four independent `a+b` ops, a chain of inserts, a store of adjacent fields. The **SLP vectorizer** (Superword-Level Parallelism) bundles isomorphic scalar instructions into vectors **without** requiring loop structure.

## Diagram

```text
   scalar straight-line code:

     %a0 = load i32, ptr %p0
     %b0 = load i32, ptr %q0
     %c0 = add i32 %a0, %b0
     store i32 %c0, ptr %r0
     %a1 = load i32, ptr %p1      ; adjacent address
     %b1 = load i32, ptr %q1
     %c1 = add i32 %a1, %b1
     store i32 %c1, ptr %r1

   SLP bundles the pairs:

     %a = load <2 x i32>, ptr %p0
     %b = load <2 x i32>, ptr %q0
     %c = add <2 x i32> %a, %b
     store <2 x i32> %c, ptr %r0
```

SLP vectorizes straight-line code, not a loop. It looks for isomorphic instruction chains whose operands are adjacent in memory or are already vectors, and packs them into one vector instruction. A chain that is profitable as a bundle of two might be unprofitable as a bundle of four if the inputs have to be gathered. There is no trip count; the savings are inside one basic block.

## The idea

Pass **`slp-vectorizer`** in [`SLPVectorizer.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp), driven by class **`BoUpSLP`** (bottom-up SLP):

1. **Seed** from stores, `insertelement` chains, reductions, PHIs.
2. Build a **tree/graph** of scalar ops that can form vector lanes.
3. Cost via TTI; bail if not profitable.
4. Schedule the bundle (`ScheduleData`) preserving def-use order.
5. Emit vector ops; **extract** for external scalar uses; **gather** when operands aren’t consecutive/vectorizable.

## Pipeline position and `opt -passes=` name

```bash
opt -passes=slp-vectorizer input.ll -S -o out.ll
opt -passes=slp-vectorizer -mcpu=skylake input.ll -S
opt -passes=slp-vectorizer -debug-only=SLP input.ll -S
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
```

Often runs after loop vectorization / late in the pipeline to catch leftover scalar bundles.

## Core concepts

### Bottom-up seeding

Starting from stores of consecutive addresses is classic: if you store four adjacent `i32`s computed similarly, walk defs upward building a vector tree.

### External uses → extracts

If one lane’s value is also used by scalar code, SLP inserts `extractelement` after the vector op.

### Gathers

When operands aren’t available as a matching vector (discontiguous loads), SLP may emit gather-like sequences or bail on cost.

### Horizontal reductions

Patterns like `a+b+c+d` can become a vector reduce.

### Scheduling

`ScheduleData` ensures the vector instruction is placed where all scalar defs dominate and uses are correct—bundle isn’t a free reorder.

## Algorithm

1. Find seeds in a basic block / function region.
2. Grow vectorizable tree bottom-up.
3. Compute SLP cost vs scalar cost (TTI).
4. If profitable, vectorize + extract/gather as needed.
5. Repeat until no profitable trees.

## Code map

| Piece | Link |
| --- | --- |
| Pass | [`SLPVectorizer.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp) |
| BoUpSLP | same file |

## Worked example

```c
void sink(int *p, int a0, int a1, int a2, int a3,
          int b0, int b1, int b2, int b3) {
  p[0] = a0 + b0;
  p[1] = a1 + b1;
  p[2] = a2 + b2;
  p[3] = a3 + b3;
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes s.c -o s.ll
opt -passes=slp-vectorizer -mcpu=skylake s.ll -S
```

Expect a `<4 x i32>` add and a wide store (or vector store sequence) when profitable.

## Reading order

1. File header comment in `SLPVectorizer.cpp`.
2. Seed collection.
3. Cost + vectorize tree.
4. [DeepDive](Day-54-1-Extra-SLP-DeepDive.md).

## Hands-on

1. Four adjacent stores—SLP fires.
2. Same with `-mcpu` vs generic.
3. One external extract use—see `extractelement`.
4. Discontiguous stores—often no SLP.
5. `-debug-only=SLP`.

## Pitfalls

- Expecting SLP to vectorize carried loop deps (that’s LV).
- Ignoring TTI/cpu.
- Tiny bundles not profitable.
- Confusing with LoadStoreVectorizer (Day 55)—SLP bundles compute too.

## Neighbors

- **Day 51–53** — loops.
- **Day 55** — memory-only merging.
- **Day 56** — cleanup after SLP.

## Straight-line vs loop (table)

| | LV | SLP |
| --- | --- | --- |
| Needs loop | yes | no |
| Cross-iteration deps | analyzes | N/A |
| Seeds | IV/memory in loop | stores/inserts/reduces |
| Pass name | `loop-vectorize` | `slp-vectorizer` |

## Check yourself

**Q1.** Pass name?  
**A1.** `slp-vectorizer`.

**Q2.** Core class nickname?  
**A2.** `BoUpSLP`.

**Q3.** Does SLP need a loop?  
**A3.** No.

**Q4.** What happens to scalar external uses?  
**A4.** `extractelement` from the vector result.

**Q5.** Debug flag?  
**A5.** `-debug-only=SLP`.

## Bottom-up tree, one concrete seed

```llvm
define void @f(ptr %p, ptr %a, ptr %b) {
  %a0 = load i32, ptr %a
  %b0 = load i32, ptr %b
  %s0 = add i32 %a0, %b0
  store i32 %s0, ptr %p
  ; similarly %a1/%b1 at +4, +8, +12 and matching stores
  ret void
}
```

The four stores are the seed. `BoUpSLP` walks each stored value’s def and demands a matching `add`, then matching loads. If the loads are consecutive, the tree includes them. If one lane’s add is used by a later `ret`, that lane becomes an `extractelement` after the vector add. If the four addresses are not consecutive, the tree may still exist but the operand bundle is a gather, and TTI often says the gather costs more than four scalar loads.

## Scheduling is part of correctness

The scalar adds may be interleaved with unrelated calls. `ScheduleData` places the vector instruction only where every lane’s operands are available and every former user is dominated by the new def. A profitable tree that cannot be scheduled is not emitted. That is why SLP debug logs (`-debug-only=SLP`) talk about schedule failures separately from cost failures.

## SLP does not replace the loop vectorizer

A counted loop of `c[i] = a[i] + b[i]` is LV’s job. SLP may still bundle a fully unrolled four-iteration copy of that body, because that copy is straight-line. If you only run `slp-vectorizer` on an unrolled-looking loop that is still a loop, expect little or no change.

## Cost sign convention

`BoUpSLP`’s tree cost is “vector bundle minus the scalars it replaces,” plus extracts and gathers. A negative cost is a win; zero or positive is a bail-out. Extracts are not free: returning one lane of a four-wide add can erase the savings on a small tree. Gathers (building a vector from non-consecutive scalars) are often the term that flips the sign on x86.

## Seeds besides stores

An `insertelement` chain that already builds `<4 x i32>` is a seed. A horizontal reduction (`a+b+c+d`) is a seed. A phi whose incoming values match across lanes can be a seed. All of them still go through the same cost and `ScheduleData` checks. Debug with `-debug-only=SLP` and `-mcpu=skylake`; without a CPU, TTI may price every vector op as a scalarization and the pass will look idle.

## External uses and gathers, in the IR you should expect

A bundle that is stored and also returned needs `extractelement` on the returned lane. A bundle whose operands are four independent scalar arguments, not four adjacent loads, needs a `insertelement`/`shufflevector` gather to build the vector operand. Either one can make `getTreeCost` non-negative, in which case `vectorizeTree` does not run. The debug log distinguishes “cost not profitable” from “cannot schedule.”

## Class and pass names

The pass you run is `slp-vectorizer`. The class that builds the tree is `BoUpSLP` inside [`SLPVectorizer.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp). `SLPVectorizerPass` is the New PM wrapper. Debug type string is `SLP`, so the flag is `-debug-only=SLP`, not `slp`.
