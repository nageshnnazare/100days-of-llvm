# Day 65 Extra: ISel examples

## Diagram

```text
   SelectionDAG node          TableGen pattern

   (set GR32:$dst,            def ADD32rr :
     (add GR32:$src1,           [(set GR32:$dst,
           GR32:$src2))              (add GR32:$src1, GR32:$src2))]

   matcher walks the DAG,
   binds $src1 and $src2,
   emits one MachineInstr:

       ADD32rr %dst, %src1, %src2
```

Instruction selection matches DAG fragments against patterns written in TableGen. A match binds operands and emits one or more machine instructions. The matcher runs after legalization, so it only sees types and opcodes the target claimed were legal. A node with no pattern is a compile-time failure, not a silent scalarization.

## Example 1: add → ADD32rr

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -stop-after=finalize-isel -simplify-mir -o -
```

**Expected:** `ADD32rr` (or `LEA64_32`/`LEA`) in MIR.

## Example 2: Memory fold ADD32rm

```llvm
define i32 @addrm(ptr %p, i32 %b) {
  %a = load i32, ptr %p
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc addrm.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -stop-after=finalize-isel -simplify-mir -o -
llc addrm.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** Often a single `add` from memory (`ADD32rm` / `addl mem, reg` style)—ComplexPattern addr matched. Asm shows memory operand.

## Example 3: Debug selection trace

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=isel -o /dev/null 2>&1 | head -n 100
```

**Expected:** Textual DAG dumps and selection messages; morph from ISD add to machine opcode.

## Example 4: Feature-gated opcode

```llvm
define <4 x float> @f(<4 x float> %a, <4 x float> %b) {
  %r = fadd <4 x float> %a, %b
  ret <4 x float> %r
}
```

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -mattr=+sse2 -o -
llc f.ll -mtriple=x86_64-unknown-linux-gnu -mattr=+avx -o -
```

**Expected:** `addps` vs `vaddps` (VEX). Same DAG ISD, different selected opcodes from feature-specific patterns.

## Example 5 (counterexample): Illegal node never selects

```llvm
define <3 x i32> @bad(<3 x i32> %a, <3 x i32> %b) {
  %r = add <3 x i32> %a, %b
  ret <3 x i32> %r
}
```

```bash
llc bad.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** Still succeeds—because **legalization** widened before ISel. The counterexample point: ISel does **not** pattern-match raw `v3i32`; if you somehow forced an illegal node to ISel, you’d get `CannotYetSelect`. Legalize is what makes Example 5 work.

<!-- expanded -->

## Example 6: Immediates — ADD32ri

```llvm
define i32 @addi(i32 %a) {
  %r = add i32 %a, 5
  ret i32 %r
}
```

```bash
llc addi.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
llc addi.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** `ADD32ri` / `addl $5, …` (or LEA with displacement). Shows immediate-folding patterns distinct from `ADD32rr`.

---

## Example 7: Compare + branch selection

```llvm
define i32 @cmpbr(i32 %a, i32 %b) {
  %c = icmp slt i32 %a, %b
  br i1 %c, label %t, label %f
t:
  ret i32 1
f:
  ret i32 0
}
```

```bash
llc cmpbr.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
llc cmpbr.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** `CMP`/`TEST` + conditional jump (`JL`/`JGE` family); MIR shows compare defining EFLAGS and a branch consuming it.

---

## Example 8: Load folding into CMP

```llvm
define i32 @cmpm(ptr %p, i32 %b) {
  %a = load i32, ptr %p
  %c = icmp eq i32 %a, %b
  %z = zext i1 %c to i32
  ret i32 %z
}
```

```bash
llc cmpm.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Often `cmpl reg, mem` style—addr ComplexPattern again. Compare to separate load+cmp when volatile.

---

## Example 9: Cross-check debug morph lines

```bash
llc addi.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=isel -o /dev/null 2>&1 \
  | rg -i 'ADD32|morphed|Select' | head
```

**Expected:** Lines showing selection of the add into an X86 machine opcode. Good regression oracle when editing patterns locally.

---

## Example 10 (counterexample): FastISel may not use TableGen DAG patterns

```bash
llc addi.ll -O0 -mtriple=x86_64-unknown-linux-gnu -debug-only=fastisel -o /dev/null
llc addi.ll -O0 -mtriple=x86_64-unknown-linux-gnu -fast-isel=0 -debug-only=isel -o /dev/null
```

**Expected:** FastISel path does not exercise `X86GenDAGISel.inc` the same way; disabling FastISel forces DAG pattern matching. **Counterexample** to “all -O0 adds are chosen by TableGen DAG ISel.”

---

## Table

| Example | Likely MI theme |
|---------|-----------------|
| add rr | ADD32rr / LEA |
| add rm | ADD32rm |
| add ri | ADD32ri |
| fadd SSE/AVX | addps / vaddps |
| cmpbr | CMP + Jcc |
