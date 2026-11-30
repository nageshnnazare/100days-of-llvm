# Day 62 Extra: LegalizeTypes examples

## Diagram

```text
   IR type i24  on a target with i32 registers

        i24
         |
    legalize type
         |
        i32          promote: the value lives in an
                     i32 register, and operations are
                     widened (and the extra bits are
                     masked when the high bits matter)

   i64 on a 32-bit target:

        i64
       /   \
     i32   i32       expand: two legal halves
```

Type legalization makes every type in the DAG one the target can put in a register. Promoting widens a small type. Expanding splits a large type into several legal ones. Integer and floating-point promotions are different: an `i1` compare result often becomes an `i32`, while an `f16` may become an `f32` soft-float or a legal half operation. The bits that promotion added must not change the result the IR defined.

## Example 1: i64 expand on i386

```llvm
define i64 @addi64(i64 %a, i64 %b) {
  %r = add i64 %a, %b
  ret i64 %r
}
```

```bash
llc addi64.ll -mtriple=i386-unknown-linux-gnu -o -
llc addi64.ll -mtriple=i386-unknown-linux-gnu -debug-only=legalize-types -o /dev/null
```

**Expected:** `addl` + `adcl` (or equivalent). Debug shows integer expansion of `i64`.

## Example 2: Same IR on x86_64 — already legal

```bash
llc addi64.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Single `addq`. Minimal type rewriting for the add itself.

## Example 3: Soften float (soft-float feature)

```llvm
define float @faddf(float %a, float %b) {
  %r = fadd float %a, %b
  ret float %r
}
```

```bash
llc faddf.ll -mtriple=arm-unknown-linux-gnueabi -mattr=+soft-float -o -
# or another soft-float triple your llc supports
```

**Expected:** Call to `__addsf3` (or ABI variant), not an `vadd`/`fadds` hardware op. If your chosen triple still has HW FP, force soft-float attrs or pick a soft target—adjust until you see the libcall.

## Example 4: Vector widen (ties to Day 59)

```llvm
define <3 x i32> @w(<3 x i32> %a, <3 x i32> %b) {
  %r = add <3 x i32> %a, %b
  ret <3 x i32> %r
}
```

```bash
llc w.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=legalize-types -o /dev/null
```

**Expected:** Widen toward `v4i32` messages; asm packed add.

## Example 5 (counterexample): Legal types still need LegalizeDAG

```llvm
define i64 @sdivi(i64 %a, i64 %b) {
  %r = sdiv i64 %a, %b
  ret i64 %r
}
```

```bash
llc sdivi.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=legalize-types -o /dev/null
llc sdivi.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=legalize-dag -o /dev/null
llc sdivi.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** On x86_64, `i64` type is legal—type legalizer is quiet about expansion. Op legalization / ISel still turns `sdiv` into `idiv` or a libcall depending on settings. **Counterexample** to “type legalization finished codegen lowering.”

<!-- expanded -->

## Example 6: Variable i64 shift on i386

```llvm
define i64 @shl64(i64 %v, i64 %s) {
  %r = shl i64 %v, %s
  ret i64 %r
}
```

```bash
llc shl64.ll -mtriple=i386-unknown-linux-gnu -o - | less
llc shl64.ll -mtriple=i386-unknown-linux-gnu -debug-only=legalize-types -o /dev/null
```

**Expected:** Much larger than `addi64`—multi-instruction shift sequence or helper. Debug narrates expand of shift. Teaching contrast: same type action class (Expand), wildly different cost.

---

## Example 7: i8 promote on AArch64-style expectations

```llvm
define i8 @add8(i8 %a, i8 %b) {
  %r = add i8 %a, %b
  ret i8 %r
}
```

```bash
llc add8.ll -mtriple=aarch64-unknown-linux-gnu -debug-only=legalize-types -o /dev/null
llc add8.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** AArch64 often promotes narrow ops to 32-bit W registers in the DAG story; x86 may keep `addb`-like forms. Compare dumps—promotion is target policy, not an IR rule.

---

## Example 8: f64 soften

```llvm
define double @faddd(double %a, double %b) {
  %r = fadd double %a, %b
  ret double %r
}
```

```bash
llc faddd.ll -mtriple=arm-unknown-linux-gnueabi -mattr=+soft-float -o -
```

**Expected:** `__adddf3` (or ABI variant), not a hardware `vadd.f64`. If you still see FP opcodes, soft-float feature did not apply—fixattrs / triple.

---

## Example 9: Split-friendly wide vector

```llvm
define <8 x i64> @wadd(<8 x i64> %a, <8 x i64> %b) {
  %r = add <8 x i64> %a, %b
  ret <8 x i64> %r
}
```

```bash
llc wadd.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=x86-64 -mattr=-avx -debug-only=legalize-types -o /dev/null
llc wadd.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** Without wide vector ISAs, splits/scalarization-ish paths appear; with AVX2/AVX-512 feature sets, fewer splits. Pin features explicitly when teaching.

---

## Example 10 (counterexample): Types legal, op still soft

```llvm
define float @frem(float %a, float %b) {
  %r = frem float %a, %b
  ret float %r
}
```

```bash
llc frem.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=legalize-types -o /dev/null
llc frem.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=legalize-dag -o /dev/null
llc frem.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** `f32` type is legal with SSE; type debug is calm. Op legalization / libcall or x87 path still rewrites `frem`. **Counterexample** to “legal float type means hardware frem exists.”

---

## Table

| IR | Triple / attrs | Type action theme |
|----|----------------|-------------------|
| `add i64` | x86_64 | Legal |
| `add i64` | i386 | Expand |
| `fadd float` | soft-float ARM | Soften |
| `add <3 x i32>` | x86 SSE | Widen |
| `sdiv i64` | x86_64 | Type Legal; op may Expand/Legal |
