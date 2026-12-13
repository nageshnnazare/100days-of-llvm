# Day 73 Extra: Coalescer examples

## Diagram

```text
   before coalesce                 after

     %1 = COPY %0                    %0 and %1 are the
     %2 = ADD32rr %1, %3             same virtual register
     ; %1 and %0 do not both         %2 = ADD32rr %0, %3
     ; need to be live at once

   if the copy joins two ranges
   that overlap, coalescing is
   illegal and the copy stays
   for the allocator to spill
   or to color differently
```

The coalescer removes copies between two virtual registers by merging their live ranges, when the merged range does not interfere with itself. The copies that two-address conversion inserted are the common case. A successful coalesce is one fewer instruction and one fewer register. A failed coalesce leaves the copy in place.

## Example 1: COPY disappears for simple add

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Destructive add into an arg register or LEA into `%eax`—few or no movs.

## Example 2: Live conflict keeps a move

```llvm
define i32 @add_keep(i32 %a, i32 %b, ptr %p) {
  %r = add i32 %a, %b
  store i32 %a, ptr %p
  ret i32 %r
}
```

```bash
llc add_keep.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Likely an extra mov because `%a` must remain available after a destructive add.

## Example 3: ABI return join

```llvm
define i32 @retadd(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc retadd.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o - | rg 'COPY|ADD'
```

**Expected:** COPYs related to return vreg / physreg may still show pre-RA; after full codegen, result lands in `%eax` without a trailing mov when joined.

## Example 4: Debug join attempts

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null 2>&1 | rg -i 'join|coalesc|copy' | head
```

**Expected:** Log lines about joining/removing copies (wording varies).

## Example 5 (counterexample): Coalescer does not delete non-copy redundancy

```llvm
define i32 @recompute(i32 %a, i32 %b) {
  %r1 = add i32 %a, %b
  %r2 = add i32 %a, %b
  %x = xor i32 %r1, %r2
  ret i32 %x
}
```

```bash
llc recompute.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** May still compute add twice unless MachineCSE/earlier opts folded it—**coalescer only joins COPY-related intervals**, not arbitrary duplicate ADDs. **Counterexample** to “coalescer is CSE.”


<!-- expanded -->

## Example 1 detail: Asm without mov

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -o - | rg -n 'mov|add|lea'
```

**Expected:** Few or no `mov` before the add/lea. Mid-pipeline still had COPYs.

### Why it fires

JoinCopy succeeded for TwoAddress/ABI copies.

---

## Example 2 detail: Conflict keeps COPY

```bash
llc add_keep.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o - | rg COPY
llc add_keep.ll -mtriple=x86_64-unknown-linux-gnu -o - | rg -n 'mov|add|lea|store|mov(l|q).*\[|movl'
```

**Expected:** COPYs survive longer; final asm more likely shows a move because `%a` must live past a destructive add.

### Why it fires

LIS interference between tied dest identity and later use of `%a`.

---

## Example 3 detail: Return physreg

After full codegen, result in `%eax`/`%rax` without trailing mov is the join win. Pre-RA MIR may still show COPY—timing of deletion varies (coalescer vs rewriter).

---

## Example 6: Chain of copies

```llvm
define i32 @chain(i32 %a) {
  %b = add i32 %a, 0
  %c = xor i32 %b, 0
  ret i32 %c
}
```

```bash
llc chain.ll -mtriple=x86_64-unknown-linux-gnu -O2 -o -
```

**Expected:** Mid-end may already fold these; if not, machine COPYs/joins collapse the chain into little or no code. Shows joining + earlier opts cooperating—not coalescer alone.

### Why it matters

Don’t credit coalescer for InstCombine work.

---

## Example 7: Compare triples

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -o - | rg -c mov || true
llc add.ll -mtriple=aarch64-unknown-linux-gnu -o - | rg -c mov || true
```

**Expected:** Different mov aesthetics; AArch64 three-address needs fewer TwoAddress joins. Counts are qualitative.

---

## Example 8: Debug join attempts explicitly

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null 2>&1 | rg -i 'join' | head
llc add_keep.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null 2>&1 | rg -i 'join' | head
```

**Expected:** Different join success/failure stories between the two functions.

---

## Example 5 (counterexample) detail

Duplicate ADDs are **not** JoinCopy’s job—**counterexample** to “coalescer is CSE.” Use MachineCSE / mid-end for that. Coalescer wants a COPY edge (or equivalent joinable relationship).

---

## Example 4 reminder

`-debug-only=regalloc` mixes coalescer and RA logs—filter with `rg` rather than reading everything.

## Command sheet

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o -
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null
llc f.ll -mtriple=x86_64-unknown-linux-gnu -o -
```
