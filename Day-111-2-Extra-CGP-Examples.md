# Day 111 extra: CodeGenPrepare examples

Main note: [CodeGenPrepare](Day-111-0-CodeGenPrepare.md) ·
Deep dive: [CGP deep dive](Day-111-1-Extra-CGP-DeepDive.md)

## How to run these

The examples use opaque pointers and the requested IR recipe:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes input.c -o input.ll
opt -passes=codegenprepare input.ll -S -o prepared.ll
```

Add a target triple when comparing real addressing modes:

```bash
llc -mtriple=x86_64-unknown-linux-gnu -O2 prepared.ll -o prepared.s
```

The exact textual diff is target- and version-dependent.
The expected results below describe the property to look for, not invented
source line numbers or a guaranteed instruction mnemonic.

## Diagram

```text
  before                                 after
  +----------------------+              +----------------------+
  | %off = mul %i, 4     |              | load [base + i*4]    |
  | %p = gep i8, base,off|              | (GEP/address folded)  |
  +----------+-----------+              +----------^-----------+
             |                                     |
             v                                     |
       +-----------+                        +------+------+
       | load %p   |                        | value       |
       +-----------+                        +-------------+

  CGP exposes a complete address expression to instruction selection.
```

The before form materializes arithmetic and then names the pointer separately.
The after form is a conceptual target view: the IR may still contain a GEP, but
its placement and operands let selection fold the address.
The transformation is useful only when the target supports the scale and the
cost is acceptable.
Always inspect both prepared IR and assembly when validating the claim.

## Example 1: direct indexed load

Source:

```c
int get_i32(int *base, long i) {
  return base[i];
}
```

Command:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes get.c -o get.ll
opt -passes=codegenprepare get.ll -S -o get.prepared.ll
```

Expected result: the load remains an `i32` load whose address uses an opaque
`ptr`, and CGP can preserve or expose a scaled GEP suitable for the target.
Why: the index, element size, and memory use are already adjacent, so this is
the simple shape that selectors commonly match.
Counterexample: if the target cannot fold the scale or the target information is
generic, the result can retain a separate address computation.

Inspect with:

```bash
llc -mtriple=x86_64-unknown-linux-gnu -O2 get.ll -o get.s
llc -mtriple=aarch64-unknown-linux-gnu -O2 get.ll -o get-arm.s
```

Do not infer that two different assembly forms mean CGP was wrong.
They can reflect different legal addressing modes after the same IR preparation.

## Example 2: address computation in a predecessor

Input IR:

```llvm
define i32 @conditional_read(ptr %base, i1 %take, i64 %i) {
entry:
  %p = getelementptr i32, ptr %base, i64 %i
  br i1 %take, label %read, label %skip
read:
  %v = load i32, ptr %p, align 4
  ret i32 %v
skip:
  ret i32 0
}
```

Command:

```bash
opt -passes=codegenprepare conditional.ll -S -o conditional.prepared.ll
```

Expected result: CGP may move or retain `%p` depending on target cost and
whether computing the address on the untaken path is undesirable.
Why: sinking it into `read` can localize the address and help folding, while
leaving it in `entry` computes it even when `%take` is false.
Counterexample: if `%p` has another use in `skip`, or if operands do not
dominate the read block, sinking or duplication may be rejected.

Check control flow and PHIs after the pass:

```bash
opt -passes=verify,codegenprepare,verify conditional.ll -S -o /dev/null
```

The verifier checks structural correctness; it does not prove a target-specific
address mode was profitable.

## Example 3: extension and index scaling

Input IR:

```llvm
define i32 @read_u32(ptr %base, i32 %i) {
entry:
  %idx = zext i32 %i to i64
  %p = getelementptr i32, ptr %base, i64 %idx
  %v = load i32, ptr %p, align 4
  ret i32 %v
}
```

Command:

```bash
opt -passes=codegenprepare read_u32.ll -S -o read_u32.prepared.ll
llc -mtriple=x86_64-unknown-linux-gnu -O2 read_u32.prepared.ll -o read_u32.s
```

Expected result: the extension and GEP remain semantically equivalent, and CGP
may choose a form in which the selector can use the index in an address mode.
Why: the target may have a cheap zero-extended index form, but the extension's
placement affects live ranges and register width.
Counterexample: replacing `zext` with `sext`, or using a target whose address
calculation does not accept that index width, can prevent the same opportunity.

The important comparison is signedness:

```llvm
%sidx = sext i32 %i to i64
%p = getelementptr i32, ptr %base, i64 %sidx
```

CGP cannot silently substitute one for the other.

## Example 4: shared address and multiple loads

Input IR:

```llvm
define i32 @sum_two(ptr %base, i64 %i) {
entry:
  %p = getelementptr i32, ptr %base, i64 %i
  %a = load i32, ptr %p, align 4
  %q = getelementptr i32, ptr %p, i64 1
  %b = load i32, ptr %q, align 4
  %sum = add i32 %a, %b
  ret i32 %sum
}
```

Command:

```bash
opt -passes=codegenprepare sum.ll -S -o sum.prepared.ll
```

Expected result: the shared `%p` can remain because it feeds two nearby loads;
the second GEP may be combined with the first address or left as a useful
offset, depending on the target.
Why: duplicating an address expression is less attractive when sharing already
gives short live ranges and two consumers.
Counterexample: place the second load in a distant cold successor; sinking a
separate address there may then be better than keeping `%p` live across the CFG.

Compare target output:

```bash
llc -mtriple=x86_64-unknown-linux-gnu -O2 sum.prepared.ll -o sum.s
```

The goal is not a prescribed number of `lea` instructions.
The goal is to understand why use count and block placement change the decision.

## Example 5: critical-edge boundary

Input IR:

```llvm
define i32 @edge_read(ptr %base, i1 %c, i64 %i) {
entry:
  br i1 %c, label %left, label %right
left:
  br label %join
right:
  br label %join
join:
  %p = getelementptr i32, ptr %base, i64 %i
  %v = load i32, ptr %p, align 4
  ret i32 %v
}
```

Command:

```bash
opt -passes=codegenprepare -S edge.ll -o edge.prepared.ll
```

Expected result: a local address opportunity can require an insertion block, and
CGP may split an edge or leave the expression in `join`.
Why: a critical edge has multiple possible predecessors and successors, so an
instruction inserted “on the edge” needs a real block.
Counterexample: if no target-oriented transform needs edge-local placement, CGP
has no reason to split the edge merely for normalization.

Verify any changed CFG:

```bash
opt -passes=verify edge.prepared.ll -S -o /dev/null
```

## Reading results and counterexamples

Use `diff -u input.ll prepared.ll` to find the IR change.
Use `llc` only after choosing the same triple and CPU for both inputs.
If there is no diff, check whether the input already had a selector-friendly
shape.
If there is a diff but no assembly change, a later backend stage may have made
the same choice independently.

A robust counterexample is a volatile load:

```llvm
%v = load volatile i32, ptr %p, align 4
```

Volatile semantics constrain memory transformation and should not be treated as
a normal foldable load.
An atomic access is another boundary; address preparation must not weaken its
ordering or atomicity.

## Questions

**What should every experiment keep fixed?**  
The LLVM version, target triple, data layout, CPU features, and pass pipeline.

**What proves that an address was folded?**  
Target assembly is the strongest practical evidence, while prepared IR explains
why folding was possible.

**Why can a no-op be the correct result?**  
The original expression may already be optimal, or duplication and live-range
cost may outweigh a possible fold.
