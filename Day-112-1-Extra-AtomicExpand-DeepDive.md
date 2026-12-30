# Day 112 extra: AtomicExpand deep dive

Main note: [AtomicExpand](Day-112-0-AtomicExpand.md) ·
Examples: [AtomicExpand examples](Day-112-2-Extra-AtomicExpand-Examples.md)

## Why this deserves a deep dive

Atomic expansion is a small compiler transformation with a large correctness
surface.
The generated loop must preserve a concurrency protocol, not only an integer
formula.
Ordering, failure behavior, object width, and target primitives all interact.
This note separates those concerns so an IR diff is easier to reason about.

## Diagram

```text
       expected = old_expected
                 |
                 v
        +------------------+
        | cmpxchg [p],     |
        | expected, desired|
        +--------+---------+
                 |
          +------+------+
          |             |
       success        failure
          |             |
          v             v
   publish result   observed != expected
                        |
                        v
                  update expected
                  and retry
```

The compare-exchange loop has two logically different failure cases.
The comparison can fail because another thread stored a different value, and a
target conditional store can fail even after the comparison looked favorable.
The loop must use the observed value to recompute the desired value.
Success returns the old value required by the original RMW operation.

## The semantic contract

An atomic operation has at least four dimensions: address, value type, ordering,
and operation kind.
Expansion may change the representation but cannot change any of those
dimensions.
For compare-exchange there are two orderings, one for success and one for
failure.
This is why replacing all atomics with a generic load and store is invalid.

The `ptr` address is opaque in modern IR:

```llvm
%old = cmpxchg ptr %p, i32 %expected, i32 %desired acq_rel monotonic
```

The value type remains `i32`, while the address type is `ptr`.
The pointer's pointee type is not encoded in the SSA pointer type.

## RMW to cmpxchg

For a commutative operation such as add, a generic expansion can be described as:

1. Load the current value atomically.
2. Compute the new value from that loaded value.
3. Compare-exchange the old value for the new value.
4. Retry when the exchange fails.

The operation-specific computation belongs inside the retry body.
Hoisting it outside would reuse a value derived from an obsolete observation.
For `max` and `min`, signedness is part of the operation and must be preserved.
For `xchg`, the desired value does not depend on the old value, but the retry
protocol still controls atomic replacement.

The first load can be represented by an initial cmpxchg or a target primitive.
The implementation chooses a form that matches target support and avoids
unnecessary synchronization.
Do not assume every target exposes the same generic loop in textual IR.

## LL/SC and spurious failure

LL/SC uses a reservation rather than comparing a value supplied by the program.
An intervening store, reservation conflict, or architectural condition can make
the store-conditional fail.
Therefore the retry branch is necessary even if the loaded value still appears
equal to an expected value.
The target's acquire and release variants or fences implement ordering.

An LL/SC loop can have different progress and performance properties from a
native atomic instruction.
AtomicExpand follows target policy because the target knows its reservation
rules, legal widths, and preferred intrinsics.
The pass must not invent a generic LL/SC sequence for a target that does not
provide the required primitive.

## Ordering expansion

An operation with `acquire` ordering must prevent later memory operations from
moving before the atomic event.
`release` prevents earlier operations from moving after it.
`acq_rel` combines both constraints.
`seq_cst` additionally participates in one global sequentially consistent order.

If a target primitive is only monotonic, fences can surround it to implement a
stronger operation.
The exact fence placement depends on whether the operation reads, writes, or
does both.
The placement also depends on whether the path is success or failure for
compare-exchange.
Inspect the target's lowering rules rather than assuming “fence before” is
always enough.

## Hooks and policy

The central target questions are whether an atomic operation should be expanded
in IR and what form is preferred.
Search [`TargetLowering.h`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/TargetLowering.h)
for `shouldExpandAtomicCmpXchgInIR` and `shouldExpandAtomicRMWInIR`.
Related hooks cover atomic loads, stores, and target-specific details.
The answer can depend on type size, ordering, alignment, and subtarget features.

Then read
[`AtomicExpandPass.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/AtomicExpandPass.cpp)
around the operation-specific expansion helpers.
Follow the builder code that creates blocks and PHIs.
The CFG construction is as important as the arithmetic.

## Review checklist

- Is the original atomic object still addressed by `ptr %p`?
- Is the result's old-value meaning preserved?
- Is the desired computation inside the retry loop?
- Does every failed conditional update retry or return the correct result?
- Are success and failure orderings represented separately?
- Are fences associated with the correct operation?
- Does the chosen width match target support?
- Does `verify` accept the transformed module?

## Questions

**Why is a failed cmpxchg not always a program error?**  
Because another thread can win the race, and the RMW operation must retry.

**Why can target intrinsics be necessary?**  
They carry target-specific atomic semantics and selection patterns not expressible
as a sequence of ordinary generic instructions.

**What is the most dangerous incorrect optimization?**  
Moving the operation-specific computation outside the retry loop, which can apply
an update derived from stale memory.
