# Day 74 Extra: MachineScheduler examples

## Diagram

```text
   MachineInstr in one block, before scheduling
   (program order, not issue order):

     %a = load  [%p]
     %b = load  [%q]          independent of %a
     %c = add %a, 1           depends on %a
     %d = add %b, 1           depends on %b

   after MachineScheduler, a better
   issue order might be:

     %a = load [%p]
     %b = load [%q]           both loads issued early
     %c = add %a, 1           so their latency overlaps
     %d = add %b, 1
```

The machine scheduler reorders instructions inside a block to hide latency and respect issue width. Edges in its graph are real dependencies: a use of a register, or a memory order it must not break. It will not move a load above a store that may alias. The schedule changes instruction order only; the register allocation either already happened (post-RA) or has not (pre-RA).

## Example 1: Enable and debug

```llvm
define i32 @lat(ptr %p, i32 %x) {
  %v = load i32, ptr %p
  %a = mul i32 %x, 3
  %b = mul i32 %a, 5
  %r = add i32 %v, %b
  ret i32 %r
}
```

```bash
llc lat.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=machine-scheduler -o /dev/null
```

**Expected:** Scheduler region dumps and pick decisions.

## Example 2: Toggle misched

```bash
llc lat.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -enable-misched -o on.s
llc lat.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -enable-misched=false -o off.s
diff -u off.s on.s | head -n 40
```

**Expected:** Possible instruction reorder differences (not always dramatic for tiny funcs).

## Example 3: Call barrier

```llvm
declare void @foo()
define i32 @barrier(ptr %p) {
  %v = load i32, ptr %p
  call void @foo()
  %r = add i32 %v, 1
  ret i32 %r
}
```

```bash
llc barrier.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=machine-scheduler -o /dev/null
```

**Expected:** Separate regions around the call; load cannot schedule into the post-call region across the call.

## Example 4: Pressure-heavy ILP

Create many independent multiplies feeding one sum; inspect whether scheduler keeps them interleaved or serialized when pressure is high (compare spill counts with Day 71 techniques).

```bash
# use a locally constructed IR with 8 independent chains
llc press.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** Some serialization or later spills if ILP too wide—scheduler/RA interplay.

## Example 5 (counterexample): This is not SelectionDAG scheduling

```bash
llc lat.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-scheduler -o /dev/null
# vs
llc lat.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=isel -o /dev/null
```

**Expected:** Completely different dumps (MI scheduler vs DAG ISel). **Counterexample** to conflating the two schedulers.

## Example 6: Pass-structure confirmation

```bash
echo 'define void @e() { ret void }' > e.ll
llc e.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-pass=Structure -o /dev/null 2>&1 | rg -i 'Scheduler|misched'
```

**Expected:** Pre-RA MachineScheduler (and possibly post-RA sibling) listed among machine passes. Use this before interpreting silence from `-debug-only`.

## Example 7: Filter to one function

```llvm
define i32 @lat(ptr %p, i32 %x) {
  %v = load i32, ptr %p
  %a = mul i32 %x, 3
  %b = mul i32 %a, 5
  %r = add i32 %v, %b
  ret i32 %r
}
define i32 @noise(i32 %x) {
  ret i32 %x
}
```

```bash
llc multi.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=machine-scheduler -filter-print-funcs=lat -o /dev/null
```

**Expected:** Scheduler chatter for `lat` only (when the filter applies to that debug stream in your revision).

## Example 8: CPU model contrast

```bash
llc lat.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o sky.s
llc lat.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=x86-64 -o gen.s
diff -u gen.s sky.s | head -n 40
```

**Expected:** Possible instruction-order differences driven by SchedMachineModel richness—not a different pass algorithm.

## Example 9: Opaque pointer load latency shape

```llvm
define i64 @wide(ptr %p, i64 %x) {
  %v = load i64, ptr %p
  %a = mul i64 %x, %x
  %b = add i64 %a, %x
  %c = xor i64 %b, 7
  %r = add i64 %v, %c
  ret i64 %r
}
```

```bash
llc wide.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
llc wide.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=machine-scheduler -o /dev/null
```

**Expected:** Independent ALU ops eligible to hide load latency; debug shows picks interleaved relative to the load’s SU when the model agrees.

## Example 10: Two stores may-alias serialize

```llvm
define void @alias(ptr %p, ptr %q, i32 %x, i32 %y) {
  store i32 %x, ptr %p
  store i32 %y, ptr %q
  ret void
}
```

```bash
llc alias.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=machine-scheduler -o /dev/null
```

**Expected:** May-alias memory edge can keep stores ordered unless AA proves independence. Contrast with `noalias` parameters when you construct a proven-independent case.

## Example 11: Enable flag documentation check

```bash
llc --help-hidden 2>&1 | rg -i 'misched|machine-sched' | head
```

**Expected:** Flags such as `-enable-misched` (and related hidden knobs) listed—confirm names for your LLVM revision before scripting diffs.

<!-- expanded -->
