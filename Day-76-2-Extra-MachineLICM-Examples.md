# Day 76 Extra: Machine LICM/CSE examples

## Diagram

```text
   preheader
     |
   header <--+
     |       |
   body:     |
     %t = ADD32rr %r, 1     %r is invariant,
     ... use %t             the add is safe
     +-------+

   MachineLICM hoists the add
   into the preheader so it
   executes once.

   MachineCSE, separately:
     %a = ADD %x, %y
     %b = ADD %x, %y        same inputs, no
                            clobber between
                            -> reuse %a
```

Machine LICM and machine CSE are the same ideas as LICM and EarlyCSE, applied to machine instructions after instruction selection. Hoisting a register-to-register add out of a loop is still worth doing when the IR-level LICM never saw it, because the add was created during legalization. They use machine-level alias info and register defs, not LLVM IR SSA.

## Example 1: Invariant load in a loop (IR → llc)

```c
int sum(int *a, int n, int *p) {
  int s = 0;
  for (int i = 0; i < n; ++i)
    s += a[i] + *p; // *p invariant if noalias
  return s;
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes sum.c -o sum.ll
# Optionally run loop-simplify etc., then:
llc sum.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-licm -o /dev/null
llc sum.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** If aliasing allows, `*p` reload may be hoisted (IR LICM may already have done it—if so, MachineLICM is quiet; try `-Xclang -disable-llvm-passes` carefully and limited opt pipelines to leave the load in-loop for MachineLICM to demonstrate).

## Example 2: MachineCSE on redundant materialization

```llvm
define i32 @cse(i32 %x) {
  %a = mul i32 %x, 100
  %b = mul i32 %x, 100
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc cse.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-cse -o /dev/null
llc cse.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Possibly one imul/lea sequence feeding both uses if CSE/coalescing/folds apply—debug shows CSE when it hits at MI level.

## Example 3: Debug both passes

```bash
llc cse.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-cse -o /dev/null
llc sum.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-licm -o /dev/null
```

**Expected:** Distinct debug streams.

## Example 4: Volatile blocks CSE

```llvm
define i32 @vol(ptr %p) {
  %a = load volatile i32, ptr %p
  %b = load volatile i32, ptr %p
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc vol.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Two loads remain.

## Example 5 (counterexample): Not IR EarlyCSE

```bash
opt -passes=early-cse -S cse.ll -o -
llc cse.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-cse -o /dev/null
```

**Expected:** Different layers. **Counterexample** to “MachineCSE is just EarlyCSE”—same idea, different IR and constraints.

## Example 6: Structure dump

```bash
echo 'define void @e() { ret void }' > e.ll
llc e.ll -mtriple=x86_64-unknown-linux-gnu -debug-pass=Structure -o /dev/null 2>&1 \
  | rg -i 'MachineLICM|MachineCSE|licm|cse'
```

**Expected:** Machine LICM/CSE entries in the llc pipeline (names as registered).

## Example 7: noalias helps hoist teaching

```llvm
define i32 @sum2(ptr noalias %a, ptr noalias %p, i32 %n) {
entry:
  br label %loop
loop:
  %i = phi i32 [0, %entry], [%i2, %loop]
  %s = phi i32 [0, %entry], [%s2, %loop]
  %ap = getelementptr inbounds i32, ptr %a, i32 %i
  %av = load i32, ptr %ap
  %pv = load i32, ptr %p
  %s2 = add i32 %s, %av
  %s3 = add i32 %s2, %pv
  %i2 = add i32 %i, 1
  %c = icmp slt i32 %i2, %n
  br i1 %c, label %loop, label %x
x:
  ret i32 %s3
}
```

```bash
llc sum2.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-licm -o /dev/null
llc sum2.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** `*p` load is a stronger hoist candidate than without `noalias` when stores are absent.

## Example 8: Flags—don’t expect CSE of compares casually

```llvm
define i32 @cmp(i32 %x, i32 %y) {
  %c1 = icmp slt i32 %x, %y
  %c2 = icmp slt i32 %x, %y
  %z = zext i1 %c1 to i32
  %w = zext i1 %c2 to i32
  %r = add i32 %z, %w
  ret i32 %r
}
```

```bash
llc cmp.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=machine-cse -o /dev/null
llc cmp.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** ISel/CSE may still fold at IR or MI, but treat EFLAGS-heavy patterns as the hard case—debug may show fewer CSE hits than pure arithmetic.

## Example 9: Stop point peek

```bash
llc sum2.ll -mtriple=x86_64-unknown-linux-gnu -debug-pass=Structure -o /dev/null 2>&1 \
  | rg -n -i 'MachineLICM'
```

**Expected:** Line showing MachineLICM in the pipeline so you can craft matching `-print-after` / `-stop-after` names for MIR diffs.

<!-- expanded -->
