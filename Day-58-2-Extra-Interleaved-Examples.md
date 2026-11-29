# Day 58 Extra: Interleaved Access Examples

Companion to [Day-58-0-InterleavedAccess.md](Day-58-0-InterleavedAccess.md). Deep dive: [Day-58-1-Extra-Interleaved-DeepDive.md](Day-58-1-Extra-Interleaved-DeepDive.md).

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes aos.c -o aos.ll
opt -passes='loop-simplify,lcssa,loop-vectorize' -force-vector-width=4 aos.ll -S -o aos.lv.ll
grep -E 'shufflevector|interleave|deinterleave' aos.lv.ll
```

---

## Diagram

```text
   struct { int a; int b; } A[n];

   for i:  s += A[i].a;

   the loads of `.a` are 8 bytes apart
   (a, b, a, b, ...), not a contiguous
   <4 x i32> load.

   Loop vectorizer forms an interleave
   group: factor 2, index 0.

   InterleavedAccessPass then lowers it
   to a wide load plus a shuffle that
   keeps every other lane:

   load <8 x i32>        ; a0 b0 a1 b1 a2 b2 a3 b3
   shuffle               ; a0 a1 a2 a3
```

Interleaved access is how the vectorizer handles a strided field in an array of structs. The group is formed during loop vectorization. A later CodeGen pass lowers the group intrinsic into a wide load and a shuffle, or into several loads, whichever the target prefers. A stride that is not a small constant factor never becomes a group.

## Example 1: AoS factor-2 scale

**Input:**

```c
typedef struct { float x, y; } P;
void scale(P * restrict a, int n) {
  for (int i = 0; i < n; i++) {
    a[i].x *= 2.f;
    a[i].y *= 3.f;
  }
}
```

**Commands:** LV with VF=4; inspect shuffles / deinterleave.

**Expected result:** Wide loads/stores with even/odd lane splits for `x` and `y`.

**Why:** Interleave group factor 2.

**Counterexample:** SoA `float *x, *y` loops—contiguous loads, no deinterleave.

---

## Example 2: SoA control

**Input:**

```c
void scale_soa(float * restrict x, float * restrict y, int n) {
  for (int i = 0; i < n; i++) {
    x[i] *= 2.f;
    y[i] *= 3.f;
  }
}
```

**Commands:** same LV flags.

**Expected result:** Two independent contiguous vector streams; no interleave shuffles required.

**Why:** Already contiguous.

**Counterexample:** Example 1.

---

## Example 3: Factor 3 (RGB-like)

**Input:**

```c
typedef struct { float r,g,b; } Pix;
void brighten(Pix * restrict a, int n) {
  for (int i = 0; i < n; i++) {
    a[i].r *= 1.1f; a[i].g *= 1.1f; a[i].b *= 1.1f;
  }
}
```

**Commands:** LV VF=4; look for factor-3 grouping / shuffles.

**Expected result:** May form factor-3 interleaved groups if profitable; otherwise gather-like or scalarized fields.

**Why:** Factor 3 supported but cost-sensitive.

**Counterexample:** Only touch `r`—incomplete group may not pay off.

---

## Example 4: AArch64 ld2 lowering

**Input:** Example 1.

**Commands:**

```bash
clang --target=aarch64-linux-gnu -O2 -S aos.c -o - | grep -E '\bld2\b|\bst2\b' | head
```

**Expected result:** Often `ld2`/`st2` in asm when CodeGen interleaved pass matches.

**Why:** Layer-2 lowering.

**Counterexample:** Same source targeting older x86—expect shuffles/`movups`, not `ld2`.

---

## Example 5: Formation without lowering (IR only)

**Input:** Example 1 → `aos.lv.ll` from `opt` on host triple.

**Commands:** inspect IR only (no llc).

**Expected result:** Shuffles or interleave intrinsics visible even if host isn’t AArch64.

**Why:** Formation is mid-level; ld2 is target-specific.

**Counterexample:** Assuming absence of `ld2` in IR means interleave failed—check shuffles first.

---

## Example 6: Unprofitable / blocked stride

**Input:** irregular stride `a[i*2 + (i&1)]` or opaque index.

**Commands:** LV remarks-analysis.

**Expected result:** No clean interleave group; may fail vectorize or use gathers.

**Why:** Group analysis needs regular SCEV strides.

**Counterexample:** Constant stride `2*i` and `2*i+1`—groupable.
