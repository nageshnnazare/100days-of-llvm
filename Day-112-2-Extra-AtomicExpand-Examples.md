# Day 112 extra: AtomicExpand examples

Main note: [AtomicExpand](Day-112-0-AtomicExpand.md) ·
Deep dive: [AtomicExpand deep dive](Day-112-1-Extra-AtomicExpand-DeepDive.md)

## Setup

Generate input IR with:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes atomic.c -o atomic.ll
opt -passes=atomic-expand atomic.ll -S -o expanded.ll
```

Use `opt -passes=verify` after hand-written experiments.
A target triple and CPU can change whether the operation stays native or expands.
The expected results below describe semantic shapes, not fixed line numbers.

## Diagram

```text
  atomic RMW                         expanded protocol
  +-------------+                    +------------------+
  | old + 1     |                    | load old        |
  +------+------+                    +--------+---------+
         |                                    |
         v                                    v
  one indivisible event              +------------------+
                                     | compute old + 1 |
                                     +--------+---------+
                                              |
                                              v
                                     +------------------+
                                     | conditional     |
                                     | store new       |
                                     +----+--------+----+
                                          |        |
                                        retry    done
```

The left side is the source-level atomic contract.
The right side is a conceptual implementation when no direct atomic RMW exists.
The conditional store prevents a lost update.
Ordering fences or target intrinsics may surround the conceptual steps.

## Example 1: monotonic atomic add

Input:

```llvm
define i32 @inc(ptr %p) {
entry:
  %old = atomicrmw add ptr %p, i32 1 monotonic
  ret i32 %old
}
```

Command:

```bash
opt -passes=atomic-expand -S inc.ll -o inc.expanded.ll
```

Expected result: on a target without native atomic add, the output contains a
target-supported retry protocol or a cmpxchg-based expansion.
Why: `atomicrmw add` must update the object only if the value used to compute
the new value is still current.
Counterexample: a plain load followed by a plain store loses concurrent updates
and is not an equivalent expansion.

Verify:

```bash
opt -passes=verify inc.expanded.ll -S -o /dev/null
```

## Example 2: sequentially consistent add

Input:

```llvm
define i32 @inc_sc(ptr %p) {
entry:
  %old = atomicrmw add ptr %p, i32 1 seq_cst
  ret i32 %old
}
```

Command:

```bash
opt -passes=atomic-expand -S inc-sc.ll -o inc-sc.expanded.ll
```

Expected result: the target may keep a native sequentially consistent operation
or add fences around a weaker atomic primitive.
Why: `seq_cst` requires stronger ordering than `monotonic`, even though the
integer update is identical.
Counterexample: replacing it with `monotonic` solely because the target has a
monotonic LL/SC primitive changes the program's synchronization semantics.

Compare:

```bash
diff -u inc.expanded.ll inc-sc.expanded.ll
```

The diff is target-dependent, but a lack of visible fence in one target does not
prove the operations are equivalent; a native instruction may carry ordering.

## Example 3: compare-exchange

Input:

```llvm
define i1 @try_set(ptr %p, i32 %expected, i32 %desired) {
entry:
  %r = cmpxchg ptr %p, i32 %expected, i32 %desired acquire monotonic
  %ok = extractvalue { i32, i1 } %r, 1
  ret i1 %ok
}
```

Command:

```bash
opt -passes=atomic-expand -S cas.ll -o cas.expanded.ll
```

Expected result: an unsupported compare-exchange becomes a target sequence that
returns success only when the conditional update succeeds.
Why: the success ordering is `acquire`, while the failure ordering is
`monotonic`; expansion must preserve both paths.
Counterexample: using an acquire operation on failure or returning the initial
comparison result ignores a race and can report false success.

Inspect the result:

```bash
opt -passes=verify cas.expanded.ll -S -o /dev/null
```

## Example 4: atomic load and store

Input:

```llvm
define i32 @read(ptr %p) {
entry:
  %v = load atomic i32, ptr %p acquire, align 4
  ret i32 %v
}

define void @write(ptr %p, i32 %v) {
entry:
  store atomic i32 %v, ptr %p release, align 4
  ret void
}
```

Command:

```bash
opt -passes=atomic-expand -S load-store.ll -o load-store.expanded.ll
```

Expected result: the target may retain native acquire/release operations or
expand them with target primitives and fences.
Why: atomic load and store have ordering even without a read-modify-write loop.
Counterexample: changing the load or store to an ordinary operation removes
inter-thread synchronization and is not a valid “simplification.”

Compile for a concrete target:

```bash
llc -mtriple=aarch64-unknown-linux-gnu -O2 load-store.expanded.ll -o load-store.s
```

## Example 5: unsupported width

Input:

```llvm
define i128 @wide(ptr %p) {
entry:
  %v = load atomic i128, ptr %p seq_cst, align 16
  ret i128 %v
}
```

Command:

```bash
opt -passes=atomic-expand -S wide.ll -o wide.expanded.ll
```

Expected result: a target lacking native 128-bit atomic support may use a
library call, a target-specific sequence, or retain an operation for later
lowering.
Why: width and alignment are part of atomic legality.
Counterexample: assuming that every integer type has a lock-free atomic
implementation produces an invalid target lowering.

## What to compare

Run the same input with different triples:

```bash
opt -mtriple=x86_64-unknown-linux-gnu -passes=atomic-expand -S atomic.ll -o x86.ll
opt -mtriple=aarch64-unknown-linux-gnu -passes=atomic-expand -S atomic.ll -o arm.ll
```

Look for retry edges, target intrinsics, fences, and preserved result extraction.
Do not use an assembly difference alone to infer a semantic difference.
The key evidence is the ordering and atomic primitive selected for each path.

## Counterexample checklist

- Plain load plus store is not an atomic RMW.
- A cmpxchg loop without retry is not an RMW.
- A stronger success ordering does not automatically authorize a stronger
  failure ordering.
- A `seq_cst` source cannot be casually changed to `monotonic`.
- Opaque pointer syntax is `ptr %p`, even for an `i128` object.

## Questions

**What result does `atomicrmw` return?**  
The value read before the successful update.

**Why can two orderings appear in one cmpxchg?**  
Success and failure have different synchronization requirements.

**What should a hand-written test include?**  
A target triple, explicit alignment, an ordering, and a `verify` check.
