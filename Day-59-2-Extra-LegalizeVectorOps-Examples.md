# Day 59 Extra: LegalizeVectorOps examples

Commands use opaque pointers and an x86-64 Skylake-like CPU. Expected results describe shapes, not exact register numbers.

## Diagram

```text
   IR:  %r = add <8 x i32> %a, %b

   the target's legal vector is <4 x i32>

   LegalizeVectorOps splits:

   %a.lo = extract <4 x i32> from %a
   %a.hi = extract <4 x i32> from %a
   %r.lo = add <4 x i32> %a.lo, %b.lo
   %r.hi = add <4 x i32> %a.hi, %b.hi
   %r    = concat %r.lo, %r.hi
```

LegalizeVectorOps runs on the SelectionDAG when an operation's vector type is not legal for the target. A too-wide vector is split. A type the target cannot do at all, such as a vector divide on a machine with no vector divide, is scalarized: one scalar operation per lane. This is type and operation legalization for vectors, before the final instruction is chosen.

## Example 1: Widen `<3 x i32>` add

```llvm
; v3add.ll
define <3 x i32> @add3(<3 x i32> %a, <3 x i32> %b) {
  %r = add <3 x i32> %a, %b
  ret <3 x i32> %r
}
```

```bash
llc v3add.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
llc v3add.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=legalize-types -o /dev/null
```

**Expected:** Debug spam mentions widening the `v3i32` result/operands toward `v4i32`. Assembly contains a packed integer add (`paddd` or `vpaddd`), not three separate `addl`s. The ABI still only defines three lanes of the vector return.

## Example 2: `<3 x float>` add is not a legal x86 type

```llvm
define <3 x float> @add3f(<3 x float> %a, <3 x float> %b) {
  %r = fadd <3 x float> %a, %b
  ret <3 x float> %r
}
```

```bash
llc add3f.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=legalize-types -o /dev/null
llc add3f.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** Type legalizer widens toward `v4f32`. Asm shows packed FP add (`addps` / `vaddps`). Confirms `<3 x float>` is handled by widening, not by a mythical 96-bit FP register.

## Example 3: Split a wide vector

```llvm
define <8 x i32> @add8(<8 x i32> %a, <8 x i32> %b) {
  %r = add <8 x i32> %a, %b
  ret <8 x i32> %r
}
```

```bash
# SSE2-only style: force a CPU without AVX if needed
llc add8.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=x86-64 -mattr=+sse2 -o -
llc add8.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** With only 128-bit vectors legal, `v8i32` is split into two `v4i32` adds (two `paddd`s). With AVX2/`skylake`, `v8i32` may be legal as a single `vpaddd` on ymm—compare the two runs to see type legality change with CPU features.

## Example 4: Scalarize `v1` 

```llvm
define <1 x i64> @add1(<1 x i64> %a, <1 x i64> %b) {
  %r = add <1 x i64> %a, %b
  ret <1 x i64> %r
}
```

```bash
llc add1.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=legalize-types -o /dev/null
llc add1.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** Scalarization to `i64` add (`addq` or lea/add equivalent). Debug should mention scalarize rather than widen to `v2i64` (though some paths may promote/widen depending on target preference—read the dump; if you see widen to `v2i64`, note that as the actual action for your revision).

## Example 5 (counterexample): Legal `v4i32` needs no type rewrite

```llvm
define <4 x i32> @add4(<4 x i32> %a, <4 x i32> %b) {
  %r = add <4 x i32> %a, %b
  ret <4 x i32> %r
}
```

```bash
llc add4.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=legalize-types -o /dev/null
```

**Expected:** Little or no widen/split for the add’s type—`v4i32` is already legal with SSE2+. This is the counterexample to “all vectors get legalized heavily”: legal types pass through. (Op legalization may still rewrite other opcodes on `v4i32`.)

## GlobalISel peek (same IR)

```bash
llc v3add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=legalizer -simplify-mir -o -
```

**Expected:** GMIR shows widened or split `G_ADD` forms per AArch64LegalizerInfo—not SelectionDAG nodes. Useful to see the same problem domain on the other ISel path (Days 67–68).

<!-- expanded -->
## Example 6: Promote-like element widening (when it appears)

```llvm
define <8 x i8> @addb(<8 x i8> %a, <8 x i8> %b) {
  %r = add <8 x i8> %a, %b
  ret <8 x i8> %r
}
```

```bash
llc addb.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=legalize-types -o /dev/null
llc addb.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** On SSE/AVX x86, `v8i8` is often already a legal MMX/XMM-related operation path (or handled as part of 128-bit integer vector ops)—you may see little type legalization. Try a target where byte vectors are not legal to observe Promote to wider elements; or compare with an irregular `<7 x i8>` which more reliably forces widen/split.

## Example 7: Store of `<3 x i32>`

```llvm
define void @st(ptr %p, <3 x i32> %v) {
  store <3 x i32> %v, ptr %p, align 4
  ret void
}
```

```bash
llc st.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
llc st.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=legalize-types -o /dev/null
```

**Expected:** Not necessarily one 16-byte store of a widened vector. Often multiple scalar stores or a careful sequence—confirm in asm. This shows memory legalization ≠ arithmetic widen alone.

## Example 8: Compare debug legalize-dag on vector sdiv

```llvm
define <4 x i32> @div4(<4 x i32> %a, <4 x i32> %b) {
  %r = sdiv <4 x i32> %a, %b
  ret <4 x i32> %r
}
```

```bash
llc div4.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=legalize-types -o /dev/null
llc div4.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=legalize-dag -o /dev/null
llc div4.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** Types for `v4i32` are fine (quiet types debug); op legalization expands or custom-lowers divides—asm shows several scalar idivs or a helper sequence, not a single packed idiv (x86 lacks packed integer divide in classic SSE).

## Example 9: AArch64 GISel widen peek

```bash
llc v3add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel   -stop-after=legalizer -simplify-mir -debug-only=legalizer -o -
```

**Expected:** Legalizer messages and MIR where `<3 x s32>` `G_ADD` became a widened/split form per AArch64 rules—pair with Day 67–68 reading.

## Summary table for this day

| IR type | Likely x86-64 + SSE2 action | Likely asm shape |
|---------|-----------------------------|------------------|
| `<3 x i32>` | Widen → v4i32 | paddd/vpaddd |
| `<3 x float>` | Widen → v4f32 | addps/vaddps |
| `<8 x i32>` without AVX2 | Split → 2×v4i32 | two paddd |
| `<8 x i32>` + AVX2 | Legal v8i32 | one vpaddd ymm |
| `<1 x i64>` | Scalarize (or widen—check dump) | addq |

