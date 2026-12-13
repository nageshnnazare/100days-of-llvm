# Day 71 Extra: RegAlloc examples

## Diagram

```text
   live ranges                allocation

   %a  |####|                 %a -> $eax
   %b      |####|             %b -> $eax   (reuse, no overlap)
   %c  |##########|           %c -> $ecx   (overlaps both)

   a spill, if nothing is free:

   %c  |####|    |####|
            STORE   RELOAD
            to a stack slot between the two live segments
```

Greedy register allocation assigns physical registers to virtual ones by splitting and spilling live ranges. Two ranges that overlap cannot share a register. A range that does not overlap can reuse one, which is why shortening a live range in the IR often saves a register. A spill is a store to a stack slot and a reload later; it is correct, and it is what the allocator does when the register file runs out.

## Example 1: Debug greedy decisions

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -regalloc=greedy \
  -debug-only=regalloc -o /dev/null
```

**Expected:** Assignments for a few intervals; likely no spills.

## Example 2: Force -O0 FastRA

```bash
llc add.ll -O0 -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null
```

**Expected:** Fast allocator messages; different strategy than greedy.

## Example 3: Compare spilliness

Use the `many` function from Day-71-0.

```bash
llc many.ll -mtriple=x86_64-unknown-linux-gnu -O2 -o - | rg '\[' | head
llc many.ll -mtriple=x86_64-unknown-linux-gnu -O0 -o - | rg '\[' | head
```

**Expected:** Both may touch stack; -O0 often worse (more moves and spills). Focus on greedy -O2 for intentional spill demos.

## Example 4: Select allocator explicitly

```bash
llc many.ll -mtriple=x86_64-unknown-linux-gnu -regalloc=basic -o - | head
llc many.ll -mtriple=x86_64-unknown-linux-gnu -regalloc=greedy -o - | head
```

**Expected:** Both correct; spill placement may differ.

## Example 5 (counterexample): Enough registers ⇒ no spill

```llvm
define i32 @tiny(i32 %a, i32 %b) {
  %r = xor i32 %a, %b
  ret i32 %r
}
```

```bash
llc tiny.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null 2>&1 | rg -i spill || echo "no spills"
```

**Expected:** No spilling. **Counterexample** to “RA always spills.”


<!-- expanded -->

## Example 1 detail: No-spill baseline

On `add`, debug should show assigns without “spilling” lines. If you see spills, your build may include unexpected surrounding code or a different ABI—recheck the IR.

### Why it fires

Tiny live ranges fit easily in GPRs.

---

## Example 2 detail: FastRA messages

`-O0` logs differ in tone (local assignment). Use this to calibrate so you do not misread FastRA as greedy when following tutorials.

---

## Example 3 detail: Count stack traffic qualitatively

```bash
llc many.ll -mtriple=x86_64-unknown-linux-gnu -O2 -o - | rg -c 'rsp|rbp|\[' || true
llc many.ll -mtriple=x86_64-unknown-linux-gnu -O0 -o - | rg -c 'rsp|rbp|\[' || true
```

**Expected:** Different counts; -O0 typically noisier. Numbers are not golden FileCheck material across LLVM revs.

---

## Example 6: Force greedy at -O0 (experiment)

```bash
llc many.ll -O0 -mtriple=x86_64-unknown-linux-gnu -regalloc=greedy -debug-only=regalloc -o /dev/null 2>&1 | rg -i 'spill|assign' | head
```

**Expected:** Greedy decision spam even at -O0 IR shape—shows flag override vs PassConfig default. Still target-dependent which other passes ran before RA.

### Why it matters

Separates “optimizer level” from “which allocator class.”

---

## Example 7: Pre-RA MIR pressure eyeballing

```bash
llc many.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o - | rg -c '^ *[A-Z]' 
```

Rough instruction/vreg density before RA—use as intuition, then confirm with debug spills.

---

## Example 8: Hint from argument COPY

```llvm
define i32 @inc_arg(i32 %a) {
  %r = add i32 %a, 1
  ret i32 %r
}
```

```bash
llc inc_arg.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o - | rg 'COPY|ADD'
llc inc_arg.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Pre-RA may show COPY from arg physreg; final asm often `addl $1, %edi` style when joins/hints work—destructive update of the arg reg.

### Why it fires

ABI live-in + TwoAddress + coalescer/RA hints align.

---

## Example 5 (counterexample) detail

`tiny` has no spill—**counterexample** to “RA always spills.” Spills are a last resort in the cascade when colors run out under interference.

---

## Example 4 reminder

`basic` vs `greedy` both correct; compare only for curiosity about spill placement, not correctness.

## Command sheet

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -regalloc=greedy -debug-only=regalloc -o /dev/null
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o pre.mir
llc f.ll -O0 -mtriple=x86_64-unknown-linux-gnu -o -
```
