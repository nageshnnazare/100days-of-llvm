# Day 68 Extra: IRTranslator examples

## Diagram

```text
   IR                         generic MIR

   %t = add i32 %a, %b        %t:gpr(s32) = G_ADD %a, %b
   store i32 %t, ptr %p       G_STORE %t, %p :: (store 4)

   a phi becomes a COPY between
   virtual registers at the
   block boundary, not a G_PHI
   that lives forever:

   %x = phi i32 [%a, %bb1], [%b, %bb2]

        bb1:  %x.bb1 = COPY %a
        bb2:  %x.bb2 = COPY %b
        join uses one vreg the
        translator defined for %x
```

IRTranslator is the front of GlobalISel. It walks IR and emits generic machine instructions. Constants become `G_CONSTANT`. Calls become the target's call sequence, lowered far enough to mention argument registers, but not yet register-allocated. The mapping from each IR value to its virtual register is the translator's main data structure.

## Example 1: G_ADD MIR

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o -
```

**Expected:** `G_ADD` between two vregs; return sequence.

## Example 2: G_CONSTANT

```llvm
define i32 @inc(i32 %x) {
  %y = add i32 %x, 42
  ret i32 %y
}
```

```bash
llc inc.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o -
```

**Expected:** `G_CONSTANT` with 42 (or equivalent materialization) feeding `G_ADD`.

## Example 3: Debug irtranslator

```bash
llc add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -debug-only=irtranslator -o /dev/null
```

**Expected:** Per-instruction translation log.

## Example 4: Call ABI copies

```llvm
declare i32 @g(i32)
define i32 @f(i32 %x) {
  %r = call i32 @g(i32 %x)
  ret i32 %r
}
```

```bash
llc f.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o -
```

**Expected:** Copies into argument physical registers (e.g. `w0`) before a call; result copy from return reg—ABI visible already at translator output.

## Example 5 (counterexample): Without GlobalISel there is no IRTranslator stop

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=irtranslator -simplify-mir -o -
```

**Expected:** Error or empty/irrelevant—IRTranslator isn’t in the default SDISel pipeline. **Counterexample** to “every llc pipeline has irtranslator.” Add `-global-isel` (and a supporting triple) for Example 1 to work.


<!-- expanded -->

## Example 1 detail: Anatomy of `G_ADD` MIR

From Example 1, label three regions in the dump:

1. **Prologue of the BB:** copies from live-in physregs → arg vregs.
2. **Body:** `G_ADD`.
3. **Return:** copy to return physreg + return instruction.

### Why it fires

Straight-line scalar add is the translator’s simplest success path.

---

## Example 2 detail: Constant cache

```bash
llc inc.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o - | rg 'G_CONSTANT|G_ADD'
```

**Expected:** One materialization of 42 feeding `G_ADD` (or a foldable form). Re-run with two uses of the same constant in one BB to see reuse vs duplicate constants.

---

## Example 3 detail: What debug-only prints

`-debug-only=irtranslator` typically logs which IR instruction is being translated. Use it when a function “mysteriously” falls back—find the last IR op mentioned.

---

## Example 4 detail: Regmasks

In the call example dump, look for register mask operands on the call MI (printed as masks / clobber notes). Those exist so RA knows caller-saved regs die across the call (Day 69/71).

---

## Example 6: Alloca + store (opaque ptr)

```llvm
define i32 @local(i32 %x) {
  %p = alloca i32, align 4
  store i32 %x, ptr %p, align 4
  %v = load i32, ptr %p, align 4
  ret i32 %v
}
```

```bash
llc local.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o -
```

**Expected:** `G_FRAME_INDEX` (or FI operand) for the alloca, `G_STORE`/`G_LOAD` with MMOs—opaque `ptr`, no typed pointer bitcasts.

### Why it fires

Alloca/load/store translation + MMO attachment.

---

## Example 7: Branch / phi

```llvm
define i32 @absish(i32 %x) {
  %c = icmp slt i32 %x, 0
  br i1 %c, label %neg, label %pos
neg:
  %n = sub i32 0, %x
  br label %end
pos:
  br label %end
end:
  %r = phi i32 [ %n, %neg ], [ %x, %pos ]
  ret i32 %r
}
```

```bash
llc absish.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o -
```

**Expected:** Multiple MBBs, `G_ICMP`, branches, and a phi / phi-equivalent at `end`.

### Why it fires

CFG + phi translation paths.

---

## Example 8: Compare SDISel absence (extends counterexample)

Example 5 showed missing IRTranslator without GISel. Also compare:

```bash
llc add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o - | rg G_ADD
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o - | rg ADD
```

**Expected:** First line GMIR `G_ADD`; second line target x86 ADD—from an entirely different ISel pipeline.

---

## Example 5 (counterexample) — keep front-of-mind

Without `-global-isel` (and on pipelines that do not default to GISel), `-stop-after=irtranslator` is the wrong tool. That is the counterexample to “IRTranslator is always present in llc.”

---

## FileCheck-oriented snippet

```text
; RUN: llc -mtriple=aarch64-unknown-linux-gnu -global-isel -stop-after=irtranslator -simplify-mir -o - %s | FileCheck %s
; CHECK: G_ADD
```

Match opcodes, not source line numbers.

## Command sheet

```bash
llc f.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -stop-after=irtranslator -simplify-mir -o -
llc f.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -debug-only=irtranslator -o /dev/null
```
