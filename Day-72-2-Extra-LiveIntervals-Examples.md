# Day 72 Extra: LiveIntervals examples

## Diagram

```text
   bb.0:
     16B  %0 = COPY $edi          %0 defined at 16
     32B  %1 = ADD32rr %0, %0     %0 used at 32
     48B  $eax = COPY %1

   live interval of %0:   [16, 32)
   live interval of %1:   [32, 48)

   a hole:

     16B  %0 = ...
     32B  store %0 to slot        %0 dead across the call
     48B  call @g                 if @g clobbers the reg
     64B  %0 = reload             a new segment [64, ...)
```

A live interval is the set of instruction indices where a virtual register holds a value that some later use reads. Slots are numbered so a def and a use at the same instruction can be ordered. A hole means the value is not live there, and the allocator may reuse the physical register in the hole. The interval is what "overlap" means in register allocation.

## Example 1: Dump via regalloc debug

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null
```

**Expected:** Interval listings with SlotIndex segments for vregs.

## Example 2: Longer live range

```llvm
define i32 @live(i32 %a, i32 %b, i32 %c) {
  %x = add i32 %a, %b
  %y = mul i32 %c, 7
  %z = xor i32 %x, %y
  ret i32 %z
}
```

```bash
llc live.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null
```

**Expected:** `%x`’s interval spans past the mul to the xor use—longer segment than a dead-after-def temp.

## Example 3: Stop before RA MIR + think about liveness

```bash
llc live.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o -
```

**Expected:** Read MIR and predict which vregs interfere (overlap in time). Then confirm with debug intervals.

## Example 4: Early-clobber curiosity (x86)

```llvm
define void @memcpyish(ptr %d, ptr %s) {
  call void @llvm.memcpy.p0.p0.i64(ptr %d, ptr %s, i64 8, i1 false)
  ret void
}
declare void @llvm.memcpy.p0.p0.i64(ptr, ptr, i64, i1)
```

```bash
llc memcpyish.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o -
```

**Expected:** Expanded string/mov ops may include early-clobber style constraints—inspect instrs; intervals must respect EarlyClobber slots when allocating.

## Example 5 (counterexample): Post-RA passes don’t rely on LIS the same way

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=prologepilog -simplify-mir -o -
```

**Expected:** Physregs everywhere. **Counterexample** to “always debug LiveIntervals”—after RA you’re looking at physreg code; use different analyses/debug for liveness.


<!-- expanded -->

## Example 1 detail: Pair dump with MIR

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o -
llc add.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null
```

Read MIR vregs, then match interval IDs in the log.

### Why it fires

Even tiny functions build LIS for greedy.

---

## Example 2 detail: Segment length intuition

`%x` in `live` must cover from its add def through the xor use—across the mul. If your dump shows it dying earlier, something else rewrote/reused the vreg (look for COPY/coalesce already).

---

## Example 3 detail: Interference prediction

In `live`, does `%x` interfere with `%y`? Usually yes—both live at the xor. RA needs different physregs (or the same only if ranges don’t actually overlap—verify with dumps).

---

## Example 6: Dead-early contrast

```llvm
define i32 @dead_early(i32 %a, i32 %b, i32 %c) {
  %x = add i32 %a, %b
  %unused = mul i32 %x, 0
  %y = mul i32 %c, 7
  ret i32 %y
}
```

```bash
llc dead_early.ll -mtriple=x86_64-unknown-linux-gnu -O2 -debug-only=regalloc -o /dev/null
```

**Expected:** Mid-end may delete dead ops before codegen; if `%x` truly dead, its interval vanishes or never appears. Teaches that IR-level deadness and MIR intervals interact with earlier opts.

### Why it matters

LIS reflects **MIR after opts/ISel**, not original C.

---

## Example 7: Call hole

```llvm
declare void @side()
define i32 @across(i32 %a) {
  call void @side()
  %r = add i32 %a, 1
  ret i32 %r
}
```

```bash
llc across.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o -
```

**Expected:** `%a` live across a call with regmask—interval spans the call; caller-saved assignment will need care (spill or CSR).

### Why it fires

Liveness crosses clobber points.

---

## Example 8: verify + debug

```bash
llc live.ll -mtriple=x86_64-unknown-linux-gnu -verify-machineinstrs -debug-only=regalloc -o /dev/null
```

**Expected:** Clean verification while printing intervals.

---

## Example 5 (counterexample) detail

Post-PEI dumps are physreg code—**counterexample** to “always open LIS.” Use LivePhysRegs thinking / ordinary asm reading there.

---

## Example 4 reminder

Memcpy expansions may stress early-clobber; use them as a curiosity, not the first teaching example.

## Command sheet

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o -
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null
llc f.ll -mtriple=x86_64-unknown-linux-gnu -verify-machineinstrs -o /dev/null
```
