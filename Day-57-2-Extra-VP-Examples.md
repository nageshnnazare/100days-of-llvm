# Day 57 Extra: Vector Predication Examples

Companion to [Day-57-0-VectorPredication.md](Day-57-0-VectorPredication.md). Deep dive: [Day-57-1-Extra-VP-DeepDive.md](Day-57-1-Extra-VP-DeepDive.md).

```bash
# Hand-written VP IR study; confirm expand pass name on your build:
opt -print-passes | grep -i vp
opt -S t.ll -o - | grep vp
```

---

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

## Example 1: VP add with full EVL

**Input:**

```llvm
declare <4 x i32> @llvm.vp.add.v4i32(<4 x i32>, <4 x i32>, <4 x i1>, i32)
define <4 x i32> @f(<4 x i32> %a, <4 x i32> %b) {
  %all = shufflevector <4 x i1> insertelement (<4 x i1> poison, i1 true, i32 0), <4 x i1> poison, <4 x i32> zeroinitializer
  ; simpler: pass <i1 true, true, true, true> as constant mask in real IR
  %m = call <4 x i32> @llvm.vp.add.v4i32(<4 x i32> %a, <4 x i32> %b, <4 x i1> <i1 true, i1 true, i1 true, i1 true>, i32 4)
  ret <4 x i32> %m
}
```

Prefer writing the mask as a constant `<4 x i1> <i1 true, i1 true, i1 true, i1 true>` (as in the call above).

**Commands:** parse/verify with `opt -S`; expand if pass available.

**Expected result:** Valid VP IR; after expand, ordinary `add` + selects or plain `add` if mask all-ones.

**Why:** Full predication disabled effectively.

**Counterexample:** EVL=`i32 2` — only first two lanes active.

---

## Example 2: Short EVL

**Input:** same as above but EVL = `2` and mask all true.

**Commands:** expand / interpret per LangRef.

**Expected result:** Only lanes 0–1 participate; lanes 2–3 inactive per VP rules.

**Why:** EVL truncates active length.

**Counterexample:** EVL=4 — all lanes.

---

## Example 3: VP load fault safety (conceptual)

**Input:** VP load near end of buffer with mask/EVL clearing OOB lanes.

**Commands:** reason with LangRef; compare to unmasked `<4 x i32> load` which may fault.

**Expected result:** VP/masked form is the legal tool for speculative wide loads; unmasked is not.

**Why:** Inactive lanes must not touch memory.

**Counterexample:** Unmasked load of 4 elements when only 1 remains—UB/fault risk.

---

## Example 4: Expand on non-VP target

**Input:** Example 1.

**Commands:** run ExpandVectorPredication when registered; inspect IR for disappearance of `llvm.vp.add`.

**Expected result:** VP intrinsic replaced by non-VP vector IR.

**Why:** Expand pass purpose.

**Counterexample:** Target that keeps VP until ISel—may still see VP later into MIR.

---

## Example 5: Clang AVX-512 builtin IR ≠ VP guarantee

**Input:** `_mm512_mask_add_epi32` C snippet from Day 57 main notes.

**Commands:**

```bash
clang -mavx512f -S -emit-llvm -O1 -Xclang -disable-llvm-passes m.c -o m.ll
grep -E 'vp\.|avx512|mask' m.ll | head
```

**Expected result:** x86-oriented intrinsics/mask patterns; not necessarily `llvm.vp.add`.

**Why:** Separate lowering paths.

**Counterexample:** Hand-written `llvm.vp.add`—portable form.

---

## Example 6: Tail-folded LV masks

**Input:** legal map loop; enable tail folding on a supporting path/CPU.

**Commands:** `loop-vectorize` with folding enabled; `grep masked\|vp\.` output.

**Expected result:** Masked memory ops or selects guarding tails.

**Why:** Predication in LV/VPlan.

**Counterexample:** Scalar remainder mode—no masked main-loop loads for the tail.
