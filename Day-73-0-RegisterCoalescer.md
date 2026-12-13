# Day 73: Register coalescer

[RegisterCoalescer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/RegisterCoalescer.cpp) joins live intervals connected by `COPY` when they do not interfere, deleting the copy and merging vregs (or aligning with physregs). This cleans TwoAddress and ABI copies. Extras: [Day-73-1-Extra-Coalescer-DeepDive.md](Day-73-1-Extra-Coalescer-DeepDive.md), [Day-73-2-Extra-Coalescer-Examples.md](Day-73-2-Extra-Coalescer-Examples.md).

## Why this exists

Codegen inserts many COPY instructions (two-address, phis, argument moves). Leaving them all for RA would waste issue slots and registers. Coalescing merges the intervals so one physreg serves both sides—COPY becomes identity and dies.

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

## The idea

```
  %1 = COPY %0          ; if Live(%0) ∩ Live(%1) (adjusted) is empty after join rules
  join %0 and %1 into one interval → DELETE COPY
```

`JoinCopy` is the heart. Interference checked via LiveIntervals. Subregister copies and physreg copies (argument registers) have extra rules. Rematerialization during splitting is related but primarily LiveRangeEdit/spiller territory—not the coalescer’s main job.

## Where in the codegen pipeline

Typically after TwoAddress / PHIElimination-ish region and before greedy RA (target-dependent TargetPassConfig). Debug often under `-debug-only=regalloc` (coalescer logs mixed with RA debug types—also search help for coalescer-specific types in your build).

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null
llc f.ll -stop-before=regalloc -simplify-mir -o -
```

## Core concepts

### JoinCopy

Attempts to merge source and dest intervals of a COPY.

### Interference

If both values are live simultaneously in a conflicting way, join fails—COPY remains for RA to allocate (maybe same reg via careful coloring, maybe not).

### Physreg copies

Copy into `$edi` for an argument tries to join the vreg with the physreg interval—implements ABI hinting.

### Inflate register classes

Joining may require a larger class that satisfies all instructions using either vreg.

### Subregs

Joining subreg copies must not clobber sibling lanes incorrectly.

## Algorithm

1. Collect COPY instructions.
2. For each, try JoinCopy with profitability checks.
3. Update LIS; remove dead COPY.
4. Iterate until no progress.

## Code map

1. RegisterCoalescer.cpp — JoinCopy
2. LiveIntervals — interference
3. TwoAddressInstructionPass — COPY producer (Day 70)

## Worked example

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

TwoAddress may insert `%r = COPY %a` before tied ADD. If `%a` is dead after, coalescer joins `%r` with `%a` and deletes COPY—final asm is a destructive `addl` into the register holding `%a`.

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Often no separate mov before add when join succeeds.

## Reading order

1. JoinCopy outline in RegisterCoalescer.cpp.
2. Day 70 producers of COPY.
3. Day 71 how leftover COPYs become hints.
4. Day 72 interference definition.

## Hands-on

```bash
llc add_keep.ll -mtriple=x86_64-unknown-linux-gnu -o -   # from Day 70 examples, %a kept live
llc add.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

Compare mov counts.

## Pitfalls

- **Coalescer ≠ remat pass:** remat is separate tooling during split/spill.
- **Assuming all COPYs die:** live conflicts keep them.
- **Class inflation blowups:** joining can force rarer registers.
- **Debug type confusion:** look carefully in `-debug-only=regalloc` spam.

## Neighbors

Day 70 TwoAddress · Day 71 RA · Day 72 LIS · PHIElimination · copy propagation ideas.

## Check yourself

1. **Q:** Main join routine? **A:** `JoinCopy`.
2. **Q:** When join fails? **A:** Interference / constraints.
3. **Q:** Why good for x86? **A:** Removes TwoAddress COPYs.
4. **Q:** Physreg COPY purpose? **A:** Join with ABI registers.
5. **Q:** Analysis used? **A:** LiveIntervals.
6. **Q:** File? **A:** RegisterCoalescer.cpp.


<!-- expanded -->

## JoinCopy success criteria (practical)

A COPY `%dst = COPY %src` joins when:

1. Register classes can be reconciled (possibly inflate).
2. LiveIntervals would not create illegal overlap after merge.
3. Subreg/lane constraints are satisfied.
4. Policy heuristics still consider the join profitable.

Failure leaves the COPY for RA—often still helpful as a **hint**.

## TwoAddress ↔ coalescer contract

```text
TwoAddress:  %r = COPY %a;  %r = ADD %r, %b
Coalescer:   join %r with %a if %a dead after → delete COPY
Asm:         addl %b_reg, %a_reg
```

If `%a` stays live (store later), join fails → asm keeps a mov. Day 70 examples are coalescer demos in disguise.

## Physreg joins (ABI)

Incoming `$edi` copied to a vreg wants to join so the vreg **is** `$edi`’s interval. Outgoing return COPY to `$eax` wants the defining op to write `$eax` directly. These joins are high value for code size/speed.

## Inflate register classes

Merging a tight class with a wider-needed class produces a class that satisfies both instruction sets. Sometimes that class is scarce → join refused as unprofitable/illegal. Inflation is a double-edged sword.

## Remat is not coalescing

| Mechanism | Deletes | How |
| --- | --- | --- |
| JoinCopy | COPY | Merge intervals |
| Remat | Reload | Recompute cheap def |
| MachineCSE | Redundant MI | CSE on MIR |

Keep the vocabulary separate when reading debug logs.

## Where it sits (again)

Typically after COPY-producing passes (TwoAddress, PHIElimination) and before greedy RA. Exact order is **TargetPassConfig-dependent**—some targets schedule extra copy-prop-like passes nearby.

## Debugging surviving movs

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -o - | rg mov
llc add_keep.ll -mtriple=x86_64-unknown-linux-gnu -o - | rg mov
llc add.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=regalloc -o /dev/null 2>&1 | rg -i 'join|coalesc' | head
```

**Expected:** More mov pressure on `add_keep`; join-related debug on simple `add`.

## Opaque pointers

Coalescer joins register intervals—pointer-class vregs join like integers. Opaque `ptr` already disappeared into machine pointer regs by this stage.

## Worked: terminal return join

```llvm
define i32 @retadd(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

Goal state: defining ADD writes the return physreg (or LEA into it) without a trailing mov. Achieved by joining the return COPY’s vreg with the ADD dest interval / physreg interval.

## More pitfalls

- **Calling coalescer “copyprop for memory”:** it joins COPY-connected intervals, not arbitrary recomputation.
- **Forgetting subregs:** partial joins are subtle.
- **Ignoring profitability refuses:** legal ≠ always joined.
- **Reading -O0 asm:** FastRA / fewer joins.

## Extended check yourself

7. **Q:** What analysis decides interference? **A:** LiveIntervals.
8. **Q:** What remains if join fails? **A:** The COPY (maybe as RA hint).
9. **Q:** Inflate means? **A:** Enlarge class to satisfy both sides.
10. **Q:** Remat vs join? **A:** Remat recomputes; join merges intervals.
11. **Q:** Main file? **A:** RegisterCoalescer.cpp.
12. **Q:** Order vs RA fixed globally? **A:** No—TargetPassConfig-dependent.


## Neighbor table

| Day | Relationship |
| --- | --- |
| 70 | COPY producer (ties) |
| 71 | Consumer of leftover COPYs / hints |
| 72 | Interference oracle |

## Extended hands-on

```bash
# 1) Simple join win
llc add.ll -mtriple=x86_64-unknown-linux-gnu -o - | rg mov || echo "few movs"

# 2) Forced conflict
cat > add_keep.ll <<'EOF'
define i32 @add_keep(i32 %a, i32 %b, ptr %p) {
  %r = add i32 %a, %b
  store i32 %a, ptr %p, align 4
  ret i32 %r
}
EOF
llc add_keep.ll -mtriple=x86_64-unknown-linux-gnu -o - | rg mov || true

# 3) Pre-RA COPY view
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o - | rg COPY
```

**Expected:** Contrast mov counts; pre-RA still shows COPY even when final asm is clean.
