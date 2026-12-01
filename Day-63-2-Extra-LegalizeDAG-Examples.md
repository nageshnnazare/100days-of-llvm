# Day 63 Extra: LegalizeDAG examples

## Diagram

```text
   a legal type can still have an illegal op

   i32 = sdiv a, b          target has no divide

   LegalizeDAG expands it:

   call __divsi3(a, b)      a compiler-rt helper
        or a short inline sequence

   i32 = ctpop x            target has POPCNT?
        yes -> one machine op later
        no  -> expand to shifts and masks
```

Operation legalization runs after types are legal. `TargetLowering` marks each opcode as Legal, Promote, Expand, or Custom. Expand replaces the node with a sequence of simpler nodes or a library call. Custom hands the node to target code. Legal means instruction selection is allowed to see it as-is.

## Example 1: CTPOP with and without POPCNT

```llvm
define i32 @pop(i32 %x) {
  %r = call i32 @llvm.ctpop.i32(i32 %x)
  ret i32 %r
}
declare i32 @llvm.ctpop.i32(i32)
```

```bash
llc pop.ll -mtriple=x86_64-unknown-linux-gnu -mattr=+popcnt -o -
llc pop.ll -mtriple=x86_64-unknown-linux-gnu -mattr=-popcnt -o -
llc pop.ll -mtriple=x86_64-unknown-linux-gnu -mattr=-popcnt -debug-only=legalize-dag -o /dev/null
```

**Expected:** `+popcnt` → `popcntl`. Without → expanded bit tricks or library-ish sequence; debug shows Expand/Custom.

## Example 2: 64-bit sdiv on x86_64

```llvm
define i64 @sdiv64(i64 %a, i64 %b) {
  %r = sdiv i64 %a, %b
  ret i64 %r
}
```

```bash
llc sdiv64.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** Hardware `idiv` sequence (with sign-extend of rax into rdx), not `__divdi3`, on typical x86_64.

## Example 3: 64-bit sdiv on i386 (libcall-ish)

```bash
llc sdiv64.ll -mtriple=i386-unknown-linux-gnu -o -
```

**Expected:** Call to `__divdi3` (or similar) because 64/64 divide expands to compiler-rt—types may also expand; op legalization completes the story.

## Example 4: Custom call lowering visibility

```llvm
declare void @g(i32)
define void @f(i32 %x) {
  call void @g(i32 %x)
  ret void
}
```

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=legalize-dag -o /dev/null
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
```

**Expected:** Call sequence with physreg argument copies; MIR shows `CALL64pcrel32` (or similar) after ISel. Custom lowering builds the call DAG nodes.

## Example 5 (counterexample): Legal ADD needs no op legalization

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=legalize-dag -o /dev/null
```

**Expected:** Essentially nothing interesting to expand for `ISD::ADD` on `i32`—already Legal. **Counterexample** to “LegalizeDAG rewrites every node.”

<!-- expanded -->

## Example 6: CTLZ with BMI vs without

```llvm
define i32 @lz(i32 %x) {
  %r = call i32 @llvm.ctlz.i32(i32 %x, i1 false)
  ret i32 %r
}
declare i32 @llvm.ctlz.i32(i32, i1)
```

```bash
llc lz.ll -mtriple=x86_64-unknown-linux-gnu -mattr=+bmi -o -
llc lz.ll -mtriple=x86_64-unknown-linux-gnu -mattr=-bmi -o -
llc lz.ll -mtriple=x86_64-unknown-linux-gnu -mattr=-bmi -debug-only=legalize-dag -o /dev/null
```

**Expected:** With BMI, `lzcnt`-family opcode; without, expand/bsr-based sequence. Mirrors the CTPOP lesson for a different bit-counting op.

---

## Example 7: SREM companion to SDIV

```llvm
define i64 @srem64(i64 %a, i64 %b) {
  %r = srem i64 %a, %b
  ret i64 %r
}
```

```bash
llc srem64.ll -mtriple=x86_64-unknown-linux-gnu -o -
llc srem64.ll -mtriple=i386-unknown-linux-gnu -o -
```

**Expected:** x86_64 uses `idiv` and takes remainder from `rdx`; i386 likely `__moddi3` / related. Same IR opcode family as SDIV, shared legalize themes.

---

## Example 8: Vector SDIV scalarization pressure

```llvm
define <4 x i32> @vdiv(<4 x i32> %a, <4 x i32> %b) {
  %r = sdiv <4 x i32> %a, %b
  ret <4 x i32> %r
}
```

```bash
llc vdiv.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=legalize-dag -o /dev/null
llc vdiv.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** No single SSE “packed signed divide” in classic SSE—legalize expands/scalarizes into multiple `idiv`s or helper calls. Types `v4i32` stay legal; **ops** expand. Ties Day 59/62/63 together.

---

## Example 9: Atomic RMW visibility

```llvm
define i32 @atm(ptr %p) {
  %r = atomicrmw add ptr %p, i32 1 seq_cst
  ret i32 %r
}
```

```bash
llc atm.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=legalize-dag -o /dev/null
llc atm.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** `lock xadd` or equivalent; debug shows Custom/Expand growth. Good stress test for chain handling.

---

## Example 10 (counterexample): Already-legal ADD

(See also Example 5.) Strengthen the point with a vector legal add:

```llvm
define <4 x i32> @vadd(<4 x i32> %a, <4 x i32> %b) {
  %r = add <4 x i32> %a, %b
  ret <4 x i32> %r
}
```

```bash
llc vadd.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=legalize-dag -o /dev/null
llc vadd.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** Quiet legalize for the add itself; asm `paddd`/`vpaddd`. **Counterexample** to “vector ops always expand in LegalizeDAG.”

---

## Command card

| Goal | Command fragment |
|------|------------------|
| Op legalize debug | `-debug-only=legalize-dag` |
| Feature off | `-mattr=-popcnt` |
| Soft div on 32-bit | `-mtriple=i386-unknown-linux-gnu` |
| After select MIR | `-stop-after=finalize-isel` |
