# Day 57 Extra: Vector Predication Deep Dive

Companion to [Day-57-0-VectorPredication.md](Day-57-0-VectorPredication.md). Examples: [Day-57-2-Extra-VP-Examples.md](Day-57-2-Extra-VP-Examples.md).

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

## 1. Why portable predication IR?

Targets disagree on masking:

- AVX-512: opmask registers, fixed width.
- SVE / RISC-V V: scalable vectors + `vl`.
- Older SSE: often blend/select after the fact (not true fault-suppressing masks for loads).

`llvm.vp.*` gives mid-level passes one representation; backends expand or match natively.

## 2. LangRef rules (study method)

Open [`LangRef.rst`](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.rst) and search “Vector Predication”. For each intrinsic class note:

- Passthru behavior for inactive lanes (if any).
- Whether memory ops may fault on inactive lanes (**must not**).
- How EVL and mask interact when both disable a lane.

Do not rely on blog posts over LangRef.

## 3. Intrinsic generation

[`Intrinsics.td`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/Intrinsics.td) describes VP families; TableGen emits declarations. Overloaded types appear as mangled names like `llvm.vp.add.v4i32`.

## 4. ExpandVectorPredication

[`ExpandVectorPredication.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/ExpandVectorPredication.cpp):

- Runs in the codegen pipeline when targets request expansion.
- Uses TTI hooks to decide *how* to expand (selects, splits, scalar loops).
- Goal: leave IR the SelectionDAG/GlobalISel can legalize without VP nodes.

Exact `opt` pipeline spelling varies; in full clang `-c` builds you observe expansion indirectly via assembly without VP libcalls.

## 5. Connection to VPlan tail folding

When LV tail-folds, it must emit masked loads/stores for the last iteration. That may be:

- `llvm.masked.load` / `llvm.masked.store` (older/common),
- VP intrinsics,
- or target masked ISD via other IR forms.

Conceptually all are predication; VP is the most general IR vocabulary (mask+EVL).

## 6. `llvm.masked.*` vs `llvm.vp.*`

`llvm.masked.load` predates the full VP set and is still pervasive. VP aims at a uniform scheme across arithmetic *and* memory *and* reductions with EVL. When reading IR, recognize both.

## 7. Clang AVX-512 builtins

```c
#include <immintrin.h>
__m512i f(__m512i a, __m512i b, __mmask16 m) {
  return _mm512_mask_add_epi32(a, m, a, b);
}
```

Emit IR with `clang -mavx512f -S -emit-llvm`. You will typically see x86-specific intrinsics or LLVM intrinsics named for x86—**not necessarily** `llvm.vp.add`. Teaching point: portable VP ≠ architecture C intrinsics.

## 8. Scalable vectors

Types like `<vscale x 4 x i32>` pair naturally with EVL. VP is part of making scalable codegen express partial vectors without fixing VF at compile time.

## 9. Debugging / inspection

```bash
grep -E 'llvm\.vp\.|llvm\.masked\.' t.ll
# confirm expand pass name:
opt -print-passes 2>/dev/null | grep -i -E 'vp|predic'
```

## 10. Source reading order

1. LangRef VP.
2. One arithmetic + one load VP in Intrinsics.td.
3. ExpandVectorPredication.cpp header + one expand path.
4. VPlan masked recipes.

## 11. Miscompile magnets

- Expanding masked loads into unmasked loads + select **incorrectly** (faulting).
- Ignoring EVL and only honoring mask (or vice versa).
- Mixing passthru conventions across transforms.

## 12. Takeaway

VP = **portable mask+EVL vector ops**; ExpandVP = **TTI-shaped lowering**; C mask builtins = **separate frontend story**.
