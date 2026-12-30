# Day 113 extra: assumptions and metadata examples

Main note: [Assumes and metadata](Day-113-0-Assumes-and-Metadata.md) ·
Deep dive: [Assume deep dive](Day-113-1-Extra-Assume-DeepDive.md)

## Setup

Generate baseline IR with:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes input.c -o input.ll
```

Run a consumer and verify:

```bash
opt -passes=instcombine input.ll -S -o output.ll
opt -passes=verify output.ll -S -o /dev/null
```

Hand-written examples are useful because front ends may canonicalize or remove
facts before the pass being studied.
The expected results describe valid opportunities, not guaranteed textual diffs.

## Diagram

```text
  fact source                 fact consumer
  +------------------+        +----------------------+
  | assume / metadata|-------> | dominated use        |
  | ptr, range, alias|        | simplify / reorder   |
  +------------------+        +----------+-----------+
                                         |
                              fact may be dropped
                              after use is rewritten
```

The fact flows to a dominated consumer through an analysis query.
It is not a runtime data value and does not automatically travel to every
derived pointer.
Once a transform has incorporated the fact, the original annotation may be
removed without losing the optimization.
The counterexamples below emphasize where the flow is invalid.

## Example 1: conditional assume

Input:

```llvm
define i32 @bounded(i32 %x) {
entry:
  %ok = icmp ult i32 %x, 10
  call void @llvm.assume(i1 %ok)
  %y = add i32 %x, 1
  ret i32 %y
}
```

Command:

```bash
opt -passes=instcombine -S bounded.ll -o bounded.opt.ll
```

Expected result: a consumer may use `%x < 10` when simplifying dominated
operations, although the assume itself may remain or disappear.
Why: the condition is a path-local contract after the call.
Counterexample: moving the assume before `%ok` is defined or using it in a
non-dominated predecessor is invalid.

Verify:

```bash
opt -passes=verify bounded.opt.ll -S -o /dev/null
```

## Example 2: alignment bundle

Input:

```llvm
define i32 @aligned_read(ptr %p) {
entry:
  call void @llvm.assume(i1 true) ["align"(ptr %p, i64 16)]
  %v = load i32, ptr %p, align 4
  ret i32 %v
}
```

Command:

```bash
opt -passes=instcombine -S aligned.ll -o aligned.opt.ll
```

Expected result: an alignment-aware consumer can treat `%p` as 16-byte aligned
at the dominated load, or a later target pass can exploit the fact.
Why: the bundle is a structured assertion about the specific pointer operand.
Counterexample: attaching the bundle to `%q` while loading through unrelated
`%p` does not justify `%p`'s alignment.

Try the backend-facing path:

```bash
llc -mtriple=x86_64-unknown-linux-gnu -O2 aligned.opt.ll -o aligned.s
```

Do not require the load's printed `align` operand to change for the fact to be
useful to a later cost or selection decision.

## Example 3: range metadata

Input:

```llvm
define i1 @is_small(ptr %p) {
entry:
  %x = load i32, ptr %p, align 4, !range !0
  %r = icmp ult i32 %x, 10
  ret i1 %r
}

!0 = !{i32 0, i32 10}
```

Command:

```bash
opt -passes=instcombine -S range.ll -o range.opt.ll
```

Expected result: a consumer may simplify the comparison because the load result
is promised to be in the half-open range `[0, 10)`.
Why: `!range` describes possible result values; it is not an instruction to
clamp or check the loaded value.
Counterexample: using `!0 = !{i32 0, i32 100}` cannot prove `%x < 10`, and
claiming `[0,10)` for a value that can be 20 makes the input invalid.

Check metadata preservation:

```bash
opt -passes=verify range.opt.ll -S -o /dev/null
```

## Example 4: alias scopes

Input:

```llvm
define void @copy(ptr %dst, ptr %src) {
entry:
  %a = load i32, ptr %src, align 4, !alias.scope !1, !noalias !2
  store i32 %a, ptr %dst, align 4, !alias.scope !2, !noalias !1
  ret void
}

!1 = !{!3}
!2 = !{!4}
!3 = distinct !{!3, !"src-scope"}
!4 = distinct !{!4, !"dst-scope"}
```

Command:

```bash
opt -passes=instcombine -S copy.ll -o copy.opt.ll
```

Expected result: memory optimization can use the scoped relationship when
analyzing the two accesses.
Why: matching `!alias.scope` and `!noalias` metadata expresses a local
independence claim.
Counterexample: copying the same noalias scope to accesses that may overlap
creates a false memory fact and can miscompile.

Metadata syntax is easy to get wrong; always run the verifier.

## Example 5: separate storage bundle

Input:

```llvm
define void @separate(ptr %a, ptr %b) {
entry:
  call void @llvm.assume(i1 true)
      ["separate_storage"(ptr %a, ptr %b)]
  store i32 1, ptr %a, align 4
  store i32 2, ptr %b, align 4
  ret void
}
```

Command:

```bash
opt -passes=verify,instcombine -S separate.ll -o separate.opt.ll
```

Expected result: consumers that understand the bundle can use the separate
storage fact when reasoning about the two pointers.
Why: the assertion is attached to an assume call with typed pointer operands.
Counterexample: using it for two pointers into the same allocated object when
they may overlap violates the precondition.

## Before and after reasoning

Before optimization, a condition may be explicit:

```llvm
%ok = icmp ne ptr %p, null
call void @llvm.assume(i1 %ok)
br i1 %ok, label %nonnull, label %null
```

After a consumer uses the assumption, the null branch may become unreachable or
the check may be folded.
That is a semantic consequence, not proof that `llvm.assume` performs a branch.
The branch was ordinary control flow; the assume supplied the precondition.

## Counterexample checklist

- An assume after a use cannot justify that earlier use.
- `nonnull` does not imply alignment.
- Alignment does not imply dereferenceability.
- `!range` does not insert a runtime check.
- Alias scopes must match their intended access regions.
- Bundle tags and operand types must match the intrinsic contract.

## Questions

**What is the safest way to test a fact?**  
Use a true precondition, run `verify`, and compare the consumer's output with and
without the fact.

**Why might output not change?**  
The consumer may not understand that fact, or another analysis may already know
the same property.

**Does deleting metadata always change semantics?**  
Optional metadata is often safely discardable, but deleting it can reduce
optimization; deleting a stronger contract attribute may not be equivalent.
