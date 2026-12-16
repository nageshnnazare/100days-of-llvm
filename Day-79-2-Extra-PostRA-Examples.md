# Day 79 Extra: Post-RA scheduling examples

## Diagram

```text
   post-RA schedule

   physical registers are already chosen,
   so the scheduler must not extend a
   live range into a register that is
   occupied:

     $eax = MOV ...
     $ecx = ADD $eax, ...
     ; a later instruction that wants to
     ; move above this ADD cannot clobber
     ; $eax if $eax is still live

   two implementations:
     PostRASchedulerList     (list scheduler)
     MachineScheduler        (post-RA mode)
   the target's TargetPassConfig picks one
```

After register allocation, scheduling can still hide latency, but it can no longer rename registers. Any move that would overwrite a physical register that is still live is illegal. Some targets use the older post-RA list scheduler; others run MachineScheduler in its post-RA mode. Both are post-RA schedulers. Which one runs is a target choice.

## Example 1: Discover which pass runs

```bash
echo 'define void @e() { ret void }' > e.ll
llc e.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-pass=Structure -o /dev/null 2>&1 | rg -i 'postra|post.?ra|MachineScheduler'
```

**Expected:** Lines naming the post-RA scheduling pass(es) for that triple/CPU.

## Example 2: Legacy debug type

```llvm
define i32 @hide(ptr %p, i32 %x, i32 %y) {
  %v = load i32, ptr %p
  %a = mul i32 %x, %y
  %b = add i32 %a, %y
  %r = add i32 %v, %b
  ret i32 %r
}
```

```bash
llc hide.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=post-RA-sched -o /dev/null
```

**Expected:** Either scheduling traces or silence (if legacy pass absent). Interpret with Example 1.

## Example 3: Machine scheduler debug late

```bash
llc hide.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=machine-scheduler -o /dev/null 2>&1 | tail -n 50
```

**Expected:** May include post-RA regions if that mode is enabled—compare timestamps/banners to pre-RA scheduling earlier in the log.

## Example 4: Asm order sanity

```bash
llc hide.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** Load’s use may not be the immediate next instruction—ALU ops can sit between load and add that consumes it when independent.

## Example 5 (counterexample): Cannot ignore WAR on same physreg

If two ops must use `$eax` back-to-back with a WAR between them, post-RA **must not** overlap them as if they were still vregs. **Counterexample** to applying pre-RA schedules unchanged after RA—anti-deps block that freedom.

## Example 6: Pre vs post banners in machine-scheduler

```bash
llc hide.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=machine-scheduler -o /dev/null 2>&1 | rg -i 'post|Prioritize|Region' | head -n 40
```

**Expected:** Clues separating early (pre-RA) regions from late (post-RA) runs when both exist—read surrounding lines, don’t rely on a single keyword.

## Example 7: EFLAGS-heavy serialization

```llvm
define i32 @flags(i32 %x, i32 %y, ptr %p) {
  %v = load i32, ptr %p
  %c = icmp eq i32 %x, %y
  %z = zext i1 %c to i32
  %r = add i32 %v, %z
  ret i32 %r
}
```

```bash
llc flags.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** Compare/test that sets flags stays ordered relative to consumers; less freedom than pure mul chains—post-RA respects EFLAGS edges.

## Example 8: Help-hidden archaeology (verify locally)

```bash
llc --help-hidden 2>&1 | rg -i 'post.?ra|postra|misched' | head
```

**Expected:** Current flag names for your binary—use those for bisect; don’t trust outdated blog flag lists.

## Example 9: Opaque pointer load chain

```llvm
define i64 @hide64(ptr %p, i64 %x, i64 %y) {
  %v = load i64, ptr %p
  %a = mul i64 %x, %y
  %b = add i64 %a, %y
  %c = xor i64 %b, 3
  %r = add i64 %v, %c
  ret i64 %r
}
```

```bash
llc hide64.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
llc hide64.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-pass=Structure -o /dev/null 2>&1 | rg -i 'postra|PostMachine|Scheduler'
```

**Expected:** Same latency-hiding shape as i32; structure dump names the active post-RA scheduler.

## Example 10: Side-by-side mental check vs Day 74

```bash
llc hide64.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=machine-scheduler -o /dev/null 2>&1 | head -n 20
llc hide64.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=post-RA-sched -o /dev/null 2>&1 | head -n 20
```

**Expected:** Pre-RA MI debug likely verbose; legacy post-RA debug may be empty if unused—interpret with Example 1’s structure dump.

## Example 11: Call barrier still applies late

```llvm
declare void @foo()
define i32 @barrier(ptr %p, i32 %x) {
  %v = load i32, ptr %p
  call void @foo()
  %r = add i32 %v, %x
  ret i32 %r
}
```

```bash
llc barrier.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** Load stays before the call; post-call add uses the preserved value—scheduler won’t hide the load *across* `foo`.

## Example 12: Filter-print-funcs clutter control

```bash
llc hide64.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake   -debug-only=machine-scheduler -filter-print-funcs=hide64 -o /dev/null
```

**Expected:** Scheduler debug limited to `hide64` when the filter applies—easier to read than whole-TU noise.

<!-- expanded -->
