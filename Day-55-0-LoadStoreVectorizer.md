# Day 55: Load-Store Vectorizer

Extra notes: [DeepDive](Day-55-1-Extra-LSV-DeepDive.md) · [Examples](Day-55-2-Extra-LSV-Examples.md)

## Why

Some targets—especially **GPUs** (AMDGPU historically)—want **wide loads/stores** even when the surrounding arithmetic stays scalar. The **Load-Store Vectorizer (LSV)** merges consecutive scalar memory ops in the same basic block into one wider memory op. It does **not** try to vectorize the arithmetic (that’s SLP/LV).

## Diagram

```text
   %v0 = load i32, ptr %p
   %v1 = load i32, ptr %p1     ; %p1 = %p + 4
   %v2 = load i32, ptr %p2     ; %p2 = %p + 8
   %v3 = load i32, ptr %p3

   no other memory op between them
   that may alias

   LoadStoreVectorizer:

   %v = load <4 x i32>, ptr %p
   ; then extractelements if the
   ; four scalars are still needed
```

The load/store vectorizer groups consecutive loads or stores in one block into a single wider access. It does not search for arithmetic to widen; SLP does that. A call or a possible aliasing store between the loads blocks the group. The pass is aimed at targets, such as GPUs, where a wide load is much cheaper than four narrow ones.

## The idea

Pass **`load-store-vectorizer`** in [`LoadStoreVectorizer.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp):

- Find chains of loads or stores with **constant stride equal to element size** (adjacent).
- Same basic block; alignment OK; no wrapping issues.
- AA: chain members don’t interfere unsafely; no side effects breaking the chain.
- Replace with a single wide load/store (possibly via vector type or integer iN bitcast patterns depending on target preferences).

## Pipeline position and `opt -passes=` name

```bash
opt -passes=load-store-vectorizer input.ll -S -o out.ll
opt -passes=load-store-vectorizer -debug-only=load-store-vectorizer input.ll -S
```

More important on AMDGPU/NVPTX pipelines; still usable on CPU for adjacent ops.

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
```

## Core concepts

### Adjacent chains only

`p[0], p[1], p[2], p[3]` yes. Stride 2 chain may be out of scope (interleaved access is LV’s problem).

### Memory-only

```
load a0; load a1;  →  load <2 x i32>
add a0, x; add a1, y;  # still scalar unless SLP runs
```

### Differences

| Pass | Merges memory? | Merges arithmetic? | Needs loop? |
| --- | --- | --- | --- |
| LSV | yes | no | no |
| SLP | yes (as part of tree) | yes | no |
| LV | yes | yes | yes |

## Algorithm

1. Scan BB for load/store instructions.
2. Grow longest legal adjacent chain.
3. Check AA, alignment, volatility, atomics.
4. Emit wide op; extract/insert elements or bitcast as needed for users.
5. Delete scalars.

## Code map

| Item | Link |
| --- | --- |
| Pass | [`LoadStoreVectorizer.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp) |

## Worked example

```llvm
define void @copy2(ptr %p, ptr %q) {
  %a = load i32, ptr %p, align 4
  %p1 = getelementptr i8, ptr %p, i64 4
  %b = load i32, ptr %p1, align 4
  store i32 %a, ptr %q, align 4
  %q1 = getelementptr i8, ptr %q, i64 4
  store i32 %b, ptr %q1, align 4
  ret void
}
```

```bash
opt -passes=load-store-vectorizer copy2.ll -S
```

Expect a `<2 x i32>` (or i64) load/store when legal.

## Reading order

1. Pass header in `LoadStoreVectorizer.cpp`.
2. Chain formation + legality checks.
3. Target hooks if present.
4. [DeepDive](Day-55-1-Extra-LSV-DeepDive.md).

## Hands-on

1. Adjacent loads—merge.
2. Misaligned / align 1—may refuse.
3. Intervening store aliasing—refuse.
4. Compare to `slp-vectorizer` on the same IR.
5. `-debug-only=load-store-vectorizer`.

## Pitfalls

- Expecting arithmetic vectorization.
- Chains broken across basic blocks.
- Volatile/atomic members.
- Confusing with interleaved ld2 (Day 58).

## Neighbors

- **Day 54 SLP** — broader bundling.
- **Day 58** — structured interleaved access.
- GPU CodeGen courses later.

## Alignment note

Wide loads need sufficient alignment or target support for unaligned wide ops. If `align 4` on an i32 chain of four, a `<4 x i32>` load wants `align 16` ideally; LSV consults TTI/target rules and may still emit with lower align when legal.

## Check yourself

**Q1.** Pass name?  
**A1.** `load-store-vectorizer`.

**Q2.** Does it vectorize adds?  
**A2.** No—memory only.

**Q3.** Why GPUs?  
**A3.** Wide memory ops are critical for bandwidth; arithmetic may stay scalar per lane model.

**Q4.** Debug flag?  
**A4.** `-debug-only=load-store-vectorizer`.

**Q5.** Needs a loop?  
**A5.** No.

## Chain legality in one block

```llvm
define void @copy2(ptr align 8 %p, ptr align 8 %q) {
  %a = load i32, ptr %p, align 8
  %p1 = getelementptr i8, ptr %p, i64 4
  %b = load i32, ptr %p1, align 4
  store i32 %a, ptr %q, align 8
  %q1 = getelementptr i8, ptr %q, i64 4
  store i32 %b, ptr %q1, align 4
  ret void
}
```

`load-store-vectorizer` can turn the two loads into one `<2 x i32>` (or a wide integer) load and the two stores into one wide store. The arithmetic between them, if you insert `add`s, stays scalar. That is the whole distinction from SLP.

## What breaks the chain

- A second basic block between the accesses.
- A stride that is not the element size (offset 0 and 8 for `i32` leaves a gap).
- An intervening store that may alias the loaded addresses.
- `volatile` or atomic accesses.
- Alignment the target refuses for the wide op.

`-debug-only=load-store-vectorizer` names the failed check. The pass was built for GPU targets such as AMDGPU, where a wide memory instruction matters even when math stays scalar, but the same matcher runs on other targets when the pipeline includes it.

## Not interleaved access

`a[2*i]` and `a[2*i+1]` across loop iterations are an interleave group (Day 58), not an LSV chain. LSV wants accesses that are already adjacent in one block with a constant gap equal to the access size.

## Users of a widened load

After merging two `i32` loads, scalar users need the lanes back. The pass inserts `extractelement` or splits a wide integer with shifts, depending on the target’s preference. Stores are the inverse: scalar values are inserted into a vector (or packed into an integer) and stored once. If the only users were the stores you also merged, the extracts disappear.

## Pipeline contrast

Run the same IR through `load-store-vectorizer` and through `slp-vectorizer -mcpu=skylake`. LSV’s output still has scalar `add`s. SLP’s output has a vector `add` when the tree is profitable. Neither pass requires a loop. `loop-vectorize` is the one that does, and it is also the one that forms strided interleave groups rather than only element-adjacent chains.

## Same-block, constant stride, element size

The pass groups loads or stores whose addresses differ by a constant equal to the access width: 4 bytes for `i32`, 8 for `i64` or `ptr` on a 64-bit target. A chain that jumps by twice the element size is a gap, not a chain, and belongs to interleaved-access analysis if it is inside a loop. The chain must sit in one basic block because the pass does not move loads across branches.

## AA between members

A store between two loads of the chain is legal only when AA says it cannot alias those addresses. A store of an unrelated local is fine. A store through a pointer that may alias `%p` splits or rejects the chain. Volatility and atomics are rejected outright. The maximum chain length comes from TTI, which is why AMDGPU pipelines care about this pass more than a generic x86 pipeline does: wide memory operations are part of the ISA’s performance model even when the ALU work stays scalar.
