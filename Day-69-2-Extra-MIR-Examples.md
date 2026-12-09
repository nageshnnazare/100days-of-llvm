# Day 69 Extra: MIR examples

## Diagram

```text
   MachineFunction @foo
     bb.0.entry:
       liveins: $edi
       %0:gr32 = COPY $edi
       %1:gr32 = ADD32rr %0, %0
       $eax = COPY %1
       RET  implicit $eax

   one MachineInstr:
     opcode ADD32rr
     operands: dest %1, src %0, src %0
     the register class gr32 is on the vreg
```

MIR is the machine-level IR. Each instruction has an opcode from the target's TableGen and a list of operands: virtual registers, physical registers, immediates, and block labels. Virtual registers carry a register class. Liveness of physical registers is explicit (`liveins`, implicit defs). `llc -stop-after=finalize-isel -simplify-mir` prints this form, and tests match it with FileCheck.

## Example 1: Dump after finalize-isel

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

**Expected:** Function with `ADD32rr` / copies / ret; vregs with classes.

## Example 2: Stop before regalloc

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu \
  -stop-before=regalloc -simplify-mir -o pre.mir
```

**Expected:** Still vregs; two-address copies may already be present if TwoAddress ran.

## Example 3: After RA physregs

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu \
  -stop-after=prologepilog -simplify-mir -o -
```

**Expected:** Physical registers (`$eax`, `$edi`, …); frame setup if needed.

## Example 4: MIR test style FileCheck

Conceptual test fragment:

```
; RUN: llc -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir < %s | FileCheck %s
; CHECK: ADD32rr
```

**Expected:** This is how in-tree tests lock MIR shapes.

## Example 5 (counterexample): Not all stages accept arbitrary MIR

```bash
# Hand-written MIR missing required MF properties may fail:
llc -run-pass=greedy -simplify-mir incomplete.mir -o -
```

**Expected:** Errors from verifier/pass about missing live intervals or malformed input. **Counterexample** to “any text MIR runs any pass.” Prefer MIR dumped from `-stop-before=regalloc` for RA experiments.


<!-- expanded -->

## Example 1 detail: Annotate classes

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o - | rg 'registers:|%[0-9]+:|ADD'
```

**Expected:** Register class annotations and an ADD opcode. Note which vregs feed the ADD.

### Why it fires

ISel selected a two-address-capable x86 add form (ties may already be present or appear after TwoAddress—stop-dependent).

---

## Example 2 detail: Pre-RA vs finalize-isel

Diff the two stops:

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o a.mir
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o b.mir
diff -u a.mir b.mir | head -n 60
```

**Expected:** Extra COPYs / phi-elim artifacts / scheduling moves depending on TargetPassConfig path. This teaches that “MIR” is a moving target across stops.

---

## Example 3 detail: Physreg naming

After PEI, grep for `$` regs:

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=prologepilog -simplify-mir -o - | rg '\$[a-z]+' | head
```

**Expected:** `$edi`/`$esi`/`$eax` style names (SysV) or Windows equivalents on that triple.

---

## Example 6: Regmask on call

```llvm
declare void @g(i32)
define void @f(i32 %x) {
  call void @g(i32 %x)
  ret void
}
```

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
```

**Expected:** Call with regmask; arg copy into ABI reg before call.

### Why it fires

Call lowering attaches clobber masks—MIR modeling for RA.

---

## Example 7: Frame index

```llvm
define i32 @stackslot(i32 %x) {
  %p = alloca i32, align 4
  store i32 %x, ptr %p
  %v = load i32, ptr %p
  ret i32 %v
}
```

```bash
llc stackslot.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o -
```

**Expected:** `%stack.0` (or similar FI) in store/load addresses before PEI rewrites to `$rsp` offsets.

### Why it fires

Alloca → MachineFrameInfo object → FI operands in MIR.

---

## Example 8: verify-machineinstrs clean run

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -verify-machineinstrs -o /dev/null
```

**Expected:** Silent success. Introduce a deliberate MIR edit later in your own tests to see verifier diagnostics—do not skip this tool.

---

## Example 5 (counterexample) detail

Incomplete MIR for `greedy` fails because LiveIntervals / MRI state are missing or inconsistent. **Counterexample** to unconstrained `-run-pass` fantasy. Fix: dump from `-stop-before=regalloc` on real IR.

---

## Example 4 reminder (FileCheck)

Keep CHECKs opcode-centric:

```text
; CHECK: ADD32rr
; CHECK: RET
```

Avoid absolute instruction counts unless stable.

## Command sheet

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
llc f.ll -mtriple=x86_64-unknown-linux-gnu -stop-before=regalloc -simplify-mir -o pre.mir
llc f.ll -mtriple=x86_64-unknown-linux-gnu -verify-machineinstrs -o /dev/null
```
