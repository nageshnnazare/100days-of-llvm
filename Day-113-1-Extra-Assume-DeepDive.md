# Day 113 extra: assumptions deep dive

Main note: [Assumes and metadata](Day-113-0-Assumes-and-Metadata.md) ·
Examples: [Assume examples](Day-113-2-Extra-Assume-Examples.md)

## Why this deserves a deep dive

The hard part of assumptions is not spelling `llvm.assume`.
It is proving that the fact applies at a use, choosing the correct fact
representation, and preserving it through transformations.
This is especially important for pointer facts because pointer identity,
provenance, dominance, and memory validity are separate questions.
The following model keeps those questions distinct.

## Diagram

```text
  entry
    |
    v
  +-----------------------------+
  | %q = gep ..., ptr %p        |
  | assume align(%p, 16)        |
  +--------------+--------------+
                 |
        +--------+---------+
        |                  |
        v                  v
  load through %p     load through %q
  fact matches        derived-value reasoning
```

The assumption names `%p`, while the second load uses `%q`.
A consumer must decide whether the alignment fact transfers through that GEP.
That transfer is not a textual substitution and depends on the operation and
analysis rules.
Dominance is necessary, but dominance alone does not prove applicability.

## Assumption discovery

`AssumptionCache` records `llvm.assume` calls in a function.
Clients can ask for assumptions associated with a value or inspect relevant
assumptions while walking the function.
The cache is maintained through analysis invalidation and updates.
It reduces repeated scans, but each client still interprets the condition.

For a plain condition:

```llvm
%ok = icmp ult i32 %x, 10
call void @llvm.assume(i1 %ok)
```

Scalar reasoning can use `%x < 10` after the call's position.
A transform must not use the fact before the call unless it independently proves
the same condition.
If control flow makes the assume unreachable on some path, only dominated paths
inherit its fact.

## Operand-bundle semantics

Modern assume bundles encode facts with typed operands:

```llvm
call void @llvm.assume(i1 true)
    ["align"(ptr %p, i64 16)]
```

The tag identifies the contract and the operands identify the subject.
The `true` condition makes the bundle-only form unconditional at that point.
The bundle does not alter `%p` or insert an alignment check.
The consumer must understand the tag; an unknown consumer cannot safely invent
its meaning.

The same principle applies to `"separate_storage"` and `"noundef"` bundles.
Their modern syntax is preferable to treating arbitrary metadata as if it were
an assume fact.
An `"noundef"` assertion concerns whether a value is poison or undef under the
intrinsic's contract; it is not interchangeable with `nonnull`.
`"separate_storage"` describes a relation between storage objects, not merely
different pointer bit patterns.

## Metadata strength and loss

Metadata is attached to an instruction or operation and commonly travels with
that operation.
When the instruction is cloned, split, folded, or replaced, a pass must decide
whether the metadata remains true.
Dropping a stale fact is conservative; copying a stale fact can miscompile.
This is why metadata is often described as permissive or discardable.

Attributes can be more structural.
For example, a function parameter `nonnull` attribute participates in the
function contract, while a `!nonnull` result annotation is attached to an
instruction.
They may have related optimizer effects without being interchangeable syntax.
Always consult the exact IR contract for the form being used.

## Pointer facts

Alignment, nonnull, and dereferenceability are independent:

- alignment says an address meets a boundary;
- nonnull says the pointer is not null under the contract;
- dereferenceability says a specified byte range can be accessed.

A nonnull pointer can still be unaligned.
An aligned pointer can still point to inaccessible memory.
A dereferenceable pointer can have a required alignment that is weaker than a
target's preferred alignment.
Combining facts is useful only when each fact is independently justified.

Opaque pointers make this separation visible:

```llvm
%p = phi ptr [ %a, %left ], [ %b, %right ]
```

The type says `ptr`; it does not tell the optimizer that `%p` points to an
`i32`. Load/store types, GEP source types, attributes, and assumptions provide
the relevant facts.

## Alias scopes

Alias scopes create a local vocabulary for memory independence.
One access can carry `!alias.scope !S`, while another carries `!noalias !S`.
The relation is interpreted by alias analysis and memory optimizers under the
scope domain.
It is stronger and more precise than a vague “these pointers look different.”

Scopes must be propagated carefully when cloning loops or outlining code.
Copying a scope to an access that no longer belongs to the same source-level
region can make a false no-alias claim.
The fact is useful precisely because it is scoped.
Do not replace it with a function-wide no-alias assertion.

## Consumer walk

When reviewing a transform that uses an assumption, ask:

1. What exact IR object carries the fact?
2. What value or memory access does it name?
3. Does the assume dominate the use?
4. Is the value unchanged, or is there a justified derived-value rule?
5. Can the transform preserve the fact after rewriting?
6. What happens if the metadata is dropped?

For a load alignment decision, also check the access size and target legality.
For a range decision, check signedness and interval endpoints.
For alias scopes, inspect both the scope and noalias attachments.
For `noundef`, check poison and undef propagation rather than only nullness.

## Code map

Start with
[`AssumptionCache.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/AssumptionCache.cpp)
and its header.
Search for `AssumptionCache`, `AssumptionCacheTracker`, and intrinsic-assume
queries in consumers.
Then inspect the IR intrinsic definitions in
[`Intrinsics.td`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/Intrinsics.td).
Metadata kind definitions and verifier checks complete the picture.

Do not use source line numbers as API references.
The stable reading path is intrinsic name, metadata kind, analysis class, and
consumer query.

## Review checklist

- The assumption is true on all reachable paths that use it.
- The fact is placed before and dominates its intended uses.
- The operand bundle tag and operand types are correct.
- A derived pointer receives a fact only under a justified rule.
- Metadata is preserved only when still true.
- Alias scopes are paired and scoped consistently.
- `opt -passes=verify` accepts the result.

## Questions

**Does an assume make a null pointer nonnull?**  
No. It states that the condition or bundle fact holds; it does not repair the
pointer.

**Why is `true` used with a bundle?**  
It makes the condition itself unconditional while the operand bundle carries
the structured assertion.

**Can metadata be dropped safely?**  
Usually dropping an unsupported or stale optional fact is conservative, but
dropping it may reduce optimization. Copying a false fact is unsafe.
