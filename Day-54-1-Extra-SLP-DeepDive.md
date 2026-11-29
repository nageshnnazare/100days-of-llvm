# Day 54 Extra: SLP Deep Dive

Companion to [Day-54-0-SLP.md](Day-54-0-SLP.md). Examples: [Day-54-2-Extra-SLP-Examples.md](Day-54-2-Extra-SLP-Examples.md).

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

## 1. BoUpSLP architecture

[`SLPVectorizer.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp) implements `SLPVectorizerPass` which constructs `BoUpSLP` for regions of the function (often per basic block with multi-block awareness for some seeds).

Bottom-up means: start from a **root** that must become a vector (store of consecutive values), then demand that each operand lane’s defining instruction also vectorizes, recursively.

## 2. Seed kinds

- **Stores** to consecutive addresses (most important).
- **InsertElement** chains building a vector already.
- **PHI** nodes with matching incoming structures.
- **Reductions** (horizontal).
- Sometimes returns / other roots depending on version.

Seeds that don’t grow a profitable tree are abandoned cheaply.

## 3. Tree / graph

Nodes are scalar instructions; edges are operand relationships aligned by lane. The same scalar used in multiple lanes becomes a **splat** or reuse. Diamond patterns and reuse make costing interesting—common subtrees are handled carefully to avoid double-counting.

## 4. Cost model

For each tree:

```
cost = cost(vector ops) + cost(extracts) + cost(gathers/buildvectors)
       - savings(eliminated scalar ops)
```

If `cost >= 0` (or above threshold wording in code), skip. TTI provides shuffle/extract/vector op costs—**CPU matters**.

## 5. Scheduling (`ScheduleData`)

Scalars being bundled may be interleaved with unrelated instructions. SLP finds a point where:

- All defs of the bundle are available.
- The vector instruction dominates all former scalar uses (replaced).

It may move instructions within a block within scheduling freedom. Incorrect scheduling would break SSA or introduce use-before-def—this is a delicate part of the pass.

## 6. Gathers and extracts

- **Extract**: vector result → scalar user.
- **Gather / build vector**: scalar operands → vector operand when loads aren’t consecutive.

Gather-heavy trees often lose the cost contest on CPUs without fast gathers.

## 7. Interaction with LV

Order in pipelines: LV first (loops), SLP later (straight-line leftovers). Sometimes SLP vectorizes the scalar remainder or post-LV scalarized bits. They are complementary, not competitors for the same loop body usually.

## 8. Debugging

```bash
opt -passes=slp-vectorizer -mcpu=skylake -debug-only=SLP t.ll -S 2>slp.log
```

`DEBUG_TYPE` is `SLP` (capitalization matters for `-debug-only`).

## 9. Limitations

- Different opcodes across lanes → no tree.
- Non-matching types.
- Volatile / ordered atomics.
- Too-small width vs overhead.

## 10. Source landmarks

Search: `BoUpSLP`, `buildTree`, `getTreeCost`, `vectorizeTree`, `ScheduleData`, seed collection functions.

## 11. Microarchitecture note

On x86, SLP shines when it creates SSE/AVX ops that match what a human would write with intrinsics for adjacent data. On GPUs, other passes (LSV) often matter more for memory.

## 12. Takeaway

SLP = **bottom-up bundling of straight-line isomorphic scalars**, cost-gated by TTI, scheduled carefully, with extracts/gathers at the boundaries.
