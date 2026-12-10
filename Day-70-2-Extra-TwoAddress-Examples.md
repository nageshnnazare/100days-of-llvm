# Day 70 Extra: TwoAddress examples

## Diagram

```text
   before two-address conversion

     %2 = ADD32rr %0, %1
     ; three registers: the add reads %0
     ; and %1 and writes a new %2

   x86 ADD32rr is two-address:
     the destination is also a source

   after:

     %2 = COPY %0
     %2 = ADD32rr %2, %1
     ; %0 is not clobbered
     ; tied operand: dest %2 is tied to src %2
```

Many x86 instructions write one of their inputs. SSA MIR uses three registers. Two-address instruction conversion inserts a copy so the tied operand is the same virtual register as the destination. The register coalescer later tries to delete that copy by giving both virtual registers the same physical register.

## Example 1: x86 add needs a tied dest

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -print-after-all -filter-print-funcs=add -o /dev/null 2>&1 | rg -n 'TwoAddress|ADD32|COPY' | head
```

**Expected:** Evidence of COPY + tied ADD in a post-twoaddress dump (exact banner names vary).

## Example 2: Final asm may hide the COPY

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Often `addl %esi, %edi` / `leal (%rdi,%rsi), %eax` without an obvious separate mov—if coalescing joined the COPY. The COPY still existed mid-pipeline.

## Example 3: Keep both inputs live (forces a move)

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

**Expected:** A move is more likely because `%a` must survive the ADD’s destructive destination—coalescing cannot always merge.

## Example 4: AArch64 three-address contrast

```bash
llc add.ll -mtriple=aarch64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
```

**Expected:** `ADDWrr` with distinct dest vs two sources—no mandatory COPY for tying.

## Example 5 (counterexample): Not every x86 op is two-address

```llvm
define i32 @lea(i32 %a, i32 %b) {
  %t = mul i32 %a, 2
  %r = add i32 %t, %b
  ret i32 %r
}
```

```bash
llc lea.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Possible `leal (%rsi,%rdi,2), %eax`—LEA is three-address style. **Counterexample** to “all x86 arithmetic destroys a source.”


<!-- expanded -->

## Example 1 detail: Isolate the pass banner

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -print-after-all -filter-print-funcs=add \
  -o /dev/null 2>&1 | rg -n 'TwoAddress|twoaddress' | head
```

**Expected:** A print-after banner for the TwoAddress pass (wording varies). Inspect nearby MIR for COPY+ADD.

### Why it fires

Tied x86 ADD selected from IR add.

---

## Example 2 detail: Asm hides successful joins

Final asm without mov does **not** mean TwoAddress skipped—it means coalescer succeeded. Mid-pipeline MIR is the ground truth.

---

## Example 3 detail: Prove `%a` is live

In `add_keep`, the store uses `%a` after the add. LIS will show overlap preventing join of tied dest with `%a`.

```bash
llc add_keep.ll -mtriple=x86_64-unknown-linux-gnu -o - | rg -n 'mov|add|lea'
```

**Expected:** A move more often than in plain `add`.

---

## Example 6: Sub instead of add (still tied)

```llvm
define i32 @sub(i32 %a, i32 %b) {
  %r = sub i32 %a, %b
  ret i32 %r
}
```

```bash
llc sub.ll -mtriple=x86_64-unknown-linux-gnu -print-after=twoaddressinstruction -o /dev/null
llc sub.ll -mtriple=aarch64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o - | rg SUB
```

**Expected:** x86 destructive SUB needing tie/COPY story; AArch64 three-address SUB with distinct dest.

### Why it fires

Same two-address ISA pattern as ADD on x86.

---

## Example 7: Commute opportunity

```llvm
define i32 @add_commute(i32 %a, i32 %b, ptr %p) {
  store i32 %a, ptr %p, align 4
  %r = add i32 %b, %a
  ret i32 %r
}
```

```bash
llc add_commute.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=twoaddressinstruction -o /dev/null
llc add_commute.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Pass may prefer tying to `%b` (dies) rather than `%a` (stored earlier / live considerations depend on schedule). Debug log shows commute decisions; asm often destructive-add into `%b`’s reg.

### Why it fires

Commutable tied ops + liveness preferences.

---

## Example 8: Stop-before-regalloc COPY census

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o - | rg COPY
llc add_keep.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o - | rg COPY
```

**Expected:** Both may show COPYs; after full llc, `add` loses more of them to coalescing than `add_keep`.

---

## Example 5 (counterexample) detail

LEA/`imul` expansions can be three-address style—**counterexample** to “all x86 arithmetic destroys a source.” Always read the selected opcode’s ties in MCInstrDesc / MIR flags.

---

## Example 4 reminder

AArch64 finalize-isel ADD with three distinct regs is the architectural contrast that makes TwoAddress’s purpose obvious on x86.

## Command sheet

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=twoaddressinstruction -o /dev/null
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o -
llc f.ll -mtriple=aarch64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
```
