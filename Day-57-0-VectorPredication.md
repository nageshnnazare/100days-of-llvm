# Day 57: Vector Predication (VP)

Extra notes: [DeepDive](Day-57-1-Extra-VP-DeepDive.md) · [Examples](Day-57-2-Extra-VP-Examples.md)

## Why

SIMD loops rarely have trip counts divisible by VF. **Predication** executes a vector op under a mask / explicit vector length so inactive lanes do nothing architecturally harmful. LLVM’s **VP intrinsics** (`llvm.vp.*`) give a portable IR form: every op takes a **mask** and an **EVL** (explicit vector length).

## Diagram

```text
   predicated add, vector length 4:

   %r = call <4 x i32> @llvm.vp.add.v4i32(
          <4 x i32> %a,
          <4 x i32> %b,
          <4 x i1>  %mask,     ; which lanes are active
          i32 %evl)            ; explicit vector length

   lanes where %mask is false, or
   indices >= %evl, do not compute
   and do not trap
```

Vector predication intrinsics take a mask and an explicit length so a single instruction can represent a partial vector. That is the IR for targets with a real predicate register and for tail folding, where the last iteration is masked instead of peeled into a scalar remainder. Lowering turns them into the target's masked operations, or into a scalar loop if the target has none.

## The idea

Defined via [`llvm/include/llvm/IR/Intrinsics.td`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/Intrinsics.td) (and generated intrinsic headers) and documented in [`llvm/docs/LangRef.rst`](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.rst) under **Vector Predication**.

Examples:

- `llvm.vp.add.*`
- `llvm.vp.load.*` / `llvm.vp.store.*`
- `llvm.vp.reduce.add.*`

Semantics:

- First `%evl` lanes are the operating length (for scalable-friendly / RISC-V-like styles).
- Mask further disables lanes within that length.
- Inactive lanes: arithmetic shouldn’t trap; masked-off **loads/stores** do not architecturally touch those addresses (per LangRef VP rules).

### Lowering

If the target lacks native VP, **`ExpandVectorPredication`** ([`llvm/lib/CodeGen/ExpandVectorPredication.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/ExpandVectorPredication.cpp)) expands VP intrinsics to ordinary vector IR using TTI.

VPlan (Day 53) uses predication recipes for tail folding—may emit masks/selects or VP forms depending on path/target.

### Not the same as C intrinsics

AVX-512 C intrinsics like `_mm512_mask_add_epi32` are **Clang target builtins**. They lower toward native ISD/mask nodes or sometimes toward portable patterns—**do not** assume they always become `llvm.vp.add` in IR. VP is the **portable IR** story; target builtins are the **C API** story.

## Pipeline position and `opt -passes=` name

Expand pass lives in CodeGen pipelines (not always a mid-level `opt` pass you type daily). For study:

```bash
# Inspect IR containing vp intrinsics (hand-written or from experimental paths)
opt -S t.ll -o - | grep vp.
# Expand when the pass is available in your opt build:
opt -passes=expand-vp t.ll -S   # confirm exact pass name in your PassRegistry
```

Verify the registered name with `opt -print-passes | grep -i vp` on your binary—don’t invent if unsure; the cpp file name is authoritative for *what* happens.

Debug-ish: search `DEBUG_TYPE` in `ExpandVectorPredication.cpp`.

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
```

Ordinary C won’t emit VP; use hand IR or targets/pipelines that do.

## Core concepts

### Mask + EVL

Both appear on VP ops. Fixed-width AVX-512 style often uses all-ones EVL with masks; scalable/RISC-V V leans on EVL.

### Safety

Masked-off lanes must not fault on loads/stores. This is why tail folding is legal for speculative wide loads when masks clear the tail.

### Expand vs native

- Native: pattern-match VP to predicated ISD nodes.
- Expand: convert to unpredicated vectors + selects / scalarized tails per TTI.

## Algorithm (ExpandVectorPredication sketch)

1. Find VP intrinsic calls.
2. Ask TTI if the target prefers expansion.
3. Replace with equivalent non-VP vector IR (selects, splits, etc.).
4. Let later Legalize finish.

## Code map

| Piece | Link |
| --- | --- |
| LangRef VP | [`LangRef.rst`](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.rst) |
| Intrinsics | [`Intrinsics.td`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/Intrinsics.td) |
| Expand | [`ExpandVectorPredication.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/ExpandVectorPredication.cpp) |
| VPlan predication | [`VPlanRecipes.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanRecipes.cpp) |

## Worked example (hand IR)

```llvm
define <4 x i32> @add_m(<4 x i32> %a, <4 x i32> %b, <4 x i1> %m) {
  %r = call <4 x i32> @llvm.vp.add.v4i32(<4 x i32> %a, <4 x i32> %b, <4 x i1> %m, i32 4)
  ret <4 x i32> %r
}
declare <4 x i32> @llvm.vp.add.v4i32(<4 x i32>, <4 x i32>, <4 x i1>, i32)
```

On a target without VP, expand lowers this toward something like selecting between `add` result and a passthru/safe value per lane (exact expansion is TTI-defined).

## Reading order

1. LangRef Vector Predication section.
2. A few `llvm.vp.*` defs in Intrinsics.td / IR docs.
3. `ExpandVectorPredication.cpp` overview.
4. VPlan masked memory recipes (cross-link Day 53).
5. [DeepDive](Day-57-1-Extra-VP-DeepDive.md).

## Hands-on

1. Write a small VP add; run expand if available; inspect.
2. VP load with a short EVL—reason about which addresses touch.
3. Compare to AVX-512 builtin IR from Clang (`-mavx512f`)—note differences.
4. Tail-folded LV dump—spot masks.
5. Read LangRef inactive-lane rules carefully.

## Pitfalls

- Equating `_mm512_mask_*` with `llvm.vp.*` always.
- Inventing expand pass names without checking.
- Assuming inactive lanes retain old register values unless passthru specified—read the specific intrinsic’s LangRef.

## Neighbors

- **Day 53 VPlan** — recipes for predication.
- **Day 52** — tail folding choice.
- **Day 58** — another structured vector memory topic.

## EVL vs VF mental model

VF is the IR vector *type* width (or vscale×min). EVL is the *runtime* number of lanes currently active ≤ VF. Mask clears lanes among those EVL lanes. Both are needed for portable predication across fixed and scalable vectors.

## Check yourself

**Q1.** Where are VP ops documented?  
**A1.** LangRef Vector Predication; defs in `Intrinsics.td`.

**Q2.** What two predicates control lanes?  
**A2.** Mask and EVL.

**Q3.** Which pass expands VP when unsupported?  
**A3.** `ExpandVectorPredication` (`ExpandVectorPredication.cpp`).

**Q4.** Does Clang `_mm512_mask_add_epi32` always become `llvm.vp.add`?  
**A4.** No—not necessarily; builtins may lower differently.

**Q5.** Why do masked loads matter for tails?  
**A5.** Inactive lanes must not fault on out-of-bounds tail elements.

## Mask and EVL together

```llvm
%r = call <4 x i32> @llvm.vp.add.v4i32(
  <4 x i32> %a, <4 x i32> %b,
  <4 x i1> <i1 true, i1 true, i1 false, i1 false>,
  i32 3)
```

EVL `3` means lanes 0..2 are in range; the mask then turns lane 2 off as well. Lanes 0 and 1 compute the add. Lanes 2 and 3 do not architecturally produce a trapping result. For `llvm.vp.load` / `llvm.vp.store`, inactive lanes must not access memory. That is why a tail-folded vector loop can issue a wide load near the end of an array.

Read the exact passthru rules in LangRef’s Vector Predication section before assuming inactive lanes keep the old register value. Arithmetic and memory intrinsics are not identical.

## Expand versus native

[`ExpandVectorPredication.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/ExpandVectorPredication.cpp) rewrites VP intrinsics into ordinary vector operations when TTI says the target has no VP support. A correct expansion of a masked load is not “load everything, then select”: the inactive addresses must not be touched. Confirm the pass name on your `opt` with `opt -print-passes | grep -i vp` rather than guessing a pipeline string.

## C builtins are a different front door

`_mm512_mask_add_epi32` is an AVX-512 intrinsic in C. Clang may emit an x86 intrinsic or a native masked op. It is not required to emit `llvm.vp.add`. Use VP intrinsics when you want the portable IR; use the C intrinsic when you want that CPU’s C API.

## `llvm.masked.load` is related but older

You will see `llvm.masked.load` and `llvm.masked.store` in tail-folded loops more often than `llvm.vp.load`. Masked intrinsics take a mask and a passthru value; they do not take an EVL. VP intrinsics add the explicit length so the same IR can describe fixed AVX-512-style masks and scalable/RISC-V-style `vl`. Both families must not fault on inactive lanes. VPlan’s predication recipes can lower to either, depending on the path.

## Expansion is a codegen concern

`ExpandVectorPredication` uses TTI to choose a lowering when the target has no native VP. Mid-level `opt -passes=loop-vectorize` may never emit `llvm.vp.*` at all and still be predicated via selects or `llvm.masked.*`. Do not treat “no vp intrinsic in the IR” as “no predication.”

## Where the intrinsics are defined

Search [`Intrinsics.td`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/Intrinsics.td) for `vp.add`, `vp.load`, `vp.store`, and `vp.reduce`. The corresponding LangRef section is “Vector Predication.” Each overload takes the usual operands, then a mask, then an `i32` EVL. `%evl` lanes are candidates; mask bits select among them. For a fixed `<4 x i32>`, EVL is between 0 and 4.

## Tail folding uses the same idea

VPlan’s predicated recipes exist so the last loop iteration can run with some lanes off. Whether the emitted IR is `llvm.vp.load` or `llvm.masked.load` is a lowering choice. Both exist so that a wide access does not fault on the tail. Expanding VP (`ExpandVectorPredication.cpp`) must preserve that fault-suppression property when it rewrites to unpredicated operations plus selects; a naïve “load then blend” is only legal when every address in the vector is in-bounds.
