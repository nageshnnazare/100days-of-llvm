# Day 67 Extra: GlobalISel examples

## Diagram

```text
   LLVM IR
      |
      v
   IRTranslator          IR inst -> generic MachineInstr
      |                  (G_ADD, G_LOAD, G_STORE, ...)
      v
   Legalizer             widen / narrow / libcall until
      |                  every generic opcode is legal
      v
   RegBankSelect         pick GPR or FPR (or a vector bank)
      |                  for each virtual register
      v
   InstructionSelect     G_ADD -> ADDWrr / ADDXrr / ...
      |
      v
   machine code, same MIR other backends consume
```

GlobalISel is four passes, not one class. The translator emits generic opcodes that are still target-independent. The legalizer is where types and operations become legal. Register bank selection chooses a bank before the final opcode exists, because the opcode often depends on the bank. Instruction selection is the last step. AArch64 uses this path at `-O0`; if a generic instruction cannot be selected, `-global-isel-abort=0` falls back to SelectionDAG.

## Example 1: Stop after IRTranslator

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

**Expected:** MIR containing `G_ADD` on virtual registers; arguments via live-in / copies from physregs per ABI.

## Example 2: Stop after legalizer

```bash
llc add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=legalizer -simplify-mir -o -
```

**Expected:** Still `G_ADD` for legal `s32` add—legalizer mostly no-ops here. Use an `i8` add to see widen.

## Example 3: i8 add widens

```llvm
define i8 @add8(i8 %a, i8 %b) {
  %r = add i8 %a, %b
  ret i8 %r
}
```

```bash
llc add8.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=legalizer -simplify-mir -o -
```

**Expected:** Widen to 32-bit `G_ADD` with extends/truncs around it (exact shape varies).

## Example 4: InstructionSelect result

```bash
llc add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=instruction-select -simplify-mir -o -
```

**Expected:** Target `ADD*` instruction; `G_ADD` gone.

## Example 5 (counterexample): Without -global-isel on x86_64 optimized builds

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -O2 -stop-after=finalize-isel -simplify-mir -o -
```

**Expected:** SelectionDAG path MIR (`ADD32rr`), not a GISel phase dump. **Counterexample** to “all llc output is GlobalISel.” Enable `-global-isel` explicitly to compare.


<!-- expanded -->

## Example 1 (detail): Reading the translator dump

After Example 1’s command, skim for:

1. `liveins:` / copies from argument physregs into vregs.
2. One `G_ADD` with LLT `s32`.
3. Return path copies into the ABI return register.

Opaque `ptr` is irrelevant here (scalar add only)—keep the same habits for memory examples below.

### Why it fires

IRTranslator’s `translateAdd` path emits `G_ADD` before any target pattern runs.

---

## Example 2 (detail): Legalizer mostly idle on `s32`

On AArch64, `s32` add is typically already legal. The interesting check is **diffing** `-stop-after=irtranslator` vs `-stop-after=legalizer`:

```bash
llc add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o tr.mir
llc add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=legalizer -simplify-mir -o leg.mir
diff -u tr.mir leg.mir | head
```

**Expected:** Little or no change for plain `i32` add. Large diffs mean unexpected combines or target-specific early rewrites—still useful to notice.

---

## Example 3 (detail): Widen path for `i8`

Extend Example 3 by also dumping translator output:

```bash
llc add8.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o -
llc add8.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=legalizer -simplify-mir -o -
```

**Expected:** Translator may still show narrow `G_ADD`; legalizer rewrites toward wider legal forms with extends/truncs. Exact helper opcodes (`G_ANYEXT`, `G_TRUNC`, …) depend on LegalizerInfo rules.

### Why it fires

Target declares narrow add illegal → widen morphism.

---

## Example 4 (detail): Select removes generics

```bash
llc add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=instruction-select -simplify-mir -o - | rg 'G_ADD|ADD'
```

**Expected:** `G_ADD` absent; `ADDWrr` / `ADDXrr` (or similar) present.

### Why it fires

InstructionSelect matched a banked legal `G_ADD` to an AArch64 pattern.

---

## Example 6: RegBankSelect on integer-only code

```llvm
define i32 @only_int(i32 %a, i32 %b) {
  %r = mul i32 %a, %b
  ret i32 %r
}
```

```bash
llc only_int.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=regbankselect -simplify-mir -o -
```

**Expected:** Operands on GPR bank; still generic mul/`G_MUL` until select. Shows banks even when no FPR is involved.

### Why it fires

RegBankSelect assigns banks for every generic reg operand before select.

---

## Example 7: Load/store with opaque pointers

```llvm
define i32 @ld(ptr %p) {
  %v = load i32, ptr %p, align 4
  ret i32 %v
}
```

```bash
llc ld.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o -
```

**Expected:** `G_LOAD` from `p0` producing `s32`, MMO reflecting size/align—no `i32*` typed pointer in IR.

### Why it fires

Translator maps `load` through DataLayout into LLT + MMO.

---

## Example 8: Fallback / abort experiment on x86_64

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -global-isel \
  -global-isel-abort=0 -stop-after=instruction-select -simplify-mir -o - | head
```

**Expected:** Either GISel-selected MIR or a path that fell back depending on coverage/opt. Use this to practice reading fallback diagnostics rather than assuming AArch64-clean behavior on every triple.

### Why it matters

Coverage and PassConfig differ by target—TargetPassConfig order is target-dependent.

---

## Example 5 (counterexample) reminder

Example 5 remains the key counterexample: **without** `-global-isel`, optimized x86_64 llc uses SelectionDAG-style ISel. GlobalISel is not “whatever llc always does.”

### Extra counter-check

```bash
llc add.ll -mtriple=aarch64-unknown-linux-gnu -O0 -stop-after=irtranslator -simplify-mir -o - | head
```

On AArch64 -O0 you may already be in GISel by **default** (confirm for your version). Same stop on an SDISel-only configuration fails or skips—defaults are target-dependent.

---

## Commands cheat sheet

```bash
# Phase ladder
llc f.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -stop-after=irtranslator -simplify-mir -o -
llc f.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -stop-after=legalizer -simplify-mir -o -
llc f.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -stop-after=regbankselect -simplify-mir -o -
llc f.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -stop-after=instruction-select -simplify-mir -o -

# Debug
llc f.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -debug-only=gisel -o /dev/null
```

## What to FileCheck in tests

In-tree GISel tests often CHECK for `G_ADD` at early stops and target opcodes after select. Prefer `-simplify-mir` to stabilize formatting. Do not CHECK invented line numbers—match opcodes and operand shapes.
