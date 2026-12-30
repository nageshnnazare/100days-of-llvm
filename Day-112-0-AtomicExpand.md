# Day 112: AtomicExpand

Extra notes: [Deep dive](Day-112-1-Extra-AtomicExpand-DeepDive.md) · [Examples](Day-112-2-Extra-AtomicExpand-Examples.md)

## Why

LLVM IR can express atomic loads, stores, read-modify-write operations, and
compare-and-exchange operations more directly than many targets can execute.
`AtomicExpand` lowers those operations into target-supported primitives before
instruction selection.
Depending on the target and access size, the result can be a native operation,
a load-linked/store-conditional loop, a compare-and-exchange loop, or a target
intrinsic.
The pass preserves the requested memory-ordering semantics while changing the
mechanism used to implement them.

This is a lowering pass, not a license to weaken synchronization.
`monotonic`, `acquire`, `release`, `acq_rel`, and `seq_cst` remain meaningful
after expansion.
An operation that is unsupported directly may need fences around otherwise
weaker primitive operations.
The target's lowering policy determines which expansion is valid and profitable.

## Diagram

```text
  atomicrmw add ptr %p, i32 1 seq_cst
                    |
                    v
       +--------------------------+
       | old = load-linked [p]    |
       +------------+-------------+
                    |
                    v
       +--------------------------+
       | new = old + 1            |
       +------------+-------------+
                    |
                    v
       +--------------------------+
       | ok = store-conditional   |
       |            [p], new      |
       +-------+-------------+----+
               |             |
             fail           success
               |             |
               +----back-----+----> result old

  Target may use fences or target intrinsics for the ordering.
```

The loop reads the old value, computes the new value, and conditionally stores
only if no competing thread changed the location.
On failure it retries, so the operation has one atomic update even though the IR
contains several ordinary-looking steps.
The load-linked/store-conditional names describe a target capability; the final
IR may use target intrinsics or another target-specific representation.
Ordering fences are added when the primitive sequence needs them.

## The idea

AtomicExpand asks how to implement an IR atomic operation using the target's
available atomic building blocks.
Native support is preferred because it is usually smaller and faster.
If native support is unavailable, a read-modify-write can often be expressed as
a retrying `cmpxchg` loop.
Some targets instead expose LL/SC or special library-call conventions through
target lowering.

The transformation must preserve both the value result and synchronization
behavior.
For `atomicrmw`, the result is the value loaded before the update.
For `cmpxchg`, the result includes the observed value and a success indicator,
with the exact aggregate shape determined by the IR operation.
The loop must not accidentally recompute a side effect or report success after a
failed conditional store.

The pass also deals with atomic load and store expansion when a target needs a
different sequence.
A sequentially consistent operation can become a fence plus a monotonic
operation if that sequence supplies the required global ordering.
The fence placement is part of correctness, not an optional optimization.

## Where in the pipeline

The implementation is in
[`llvm/lib/CodeGen/AtomicExpandPass.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/AtomicExpandPass.cpp).
The pass runs late enough to use target lowering information and before
instruction selection turns the remaining IR into machine operations.
The exact surrounding pipeline depends on the target and optimization level.

The pass is commonly invoked by its pipeline name:

```bash
opt -passes=atomic-expand input.ll -S -o expanded.ll
```

Generate source IR without running ordinary optimization with:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes atomic.c -o atomic.ll
```

Then run AtomicExpand explicitly.
An IR-only run is most informative when the module has a useful target triple
and data layout; target hooks can make the result differ across targets.

## Core concepts

### Atomic ordering

`monotonic` provides atomicity but no inter-thread ordering beyond that atomic
operation.
`acquire` constrains later operations, `release` constrains earlier operations,
and `acq_rel` combines both directions.
`seq_cst` adds the strongest ordering and participates in the sequentially
consistent total order.
Expansion must preserve the requested level.

### Atomic read-modify-write

An `atomicrmw` combines a read and update as one indivisible operation.
Its result is the old value, even for operations such as `add`, `and`, `xchg`,
or `max`.
When no direct implementation exists, the update is computed from the value
observed by the retry loop.
The loop must retry only after a failed conditional update.

### Compare-and-exchange

`cmpxchg` compares memory with an expected value and stores a desired value only
when equal.
It has separate success and failure orderings, and the failure ordering cannot
be stronger than the rules permit.
Expansion must preserve both paths and return the observed value.
The success result is not equivalent to “the comparison was initially true” if
another thread wins the race.

### LL/SC

Load-linked records a reservation and store-conditional succeeds only if the
reservation remains valid.
Spurious failure is possible on many LL/SC architectures, so the retry loop is
required even when no competing update is visible.
The target may encode these operations as intrinsics until instruction
selection.
Fences or acquire/release variants provide the requested ordering.

### Fences

A fence orders memory operations without reading or writing the atomic object.
AtomicExpand may add fences around a monotonic operation to model a stronger
ordering unavailable on the target primitive.
Moving or deleting such a fence changes semantics.
Look at ordering operands and fence placement together.

### Size and alignment

Targets support only some widths and alignments natively.
An odd width or an oversized integer may require a loop, a library call, or a
different lowering.
Alignment can affect legality and performance even when the type size is
supported.
The pass consults target policy rather than assuming every integer width is
lock-free.

## Algorithm or walk

For each function, a simplified walk is:

1. Find atomic instructions and inspect their ordering, type, size, and address.
2. Ask target lowering whether the operation should remain or expand in IR.
3. Choose a native form, target intrinsic, library strategy, or generic loop.
4. Build the control flow and PHIs needed by a retry loop.
5. Insert fences or ordered primitives required by the memory ordering.
6. Replace uses with the expanded result and remove the original atomic.
7. Verify that the resulting CFG and types are valid.

For an `atomicrmw add`, the generic shape is:

1. Atomically load an old value.
2. Compute `old + operand`.
3. Attempt an atomic compare-and-exchange.
4. Branch back on failure.
5. Return the successful old value.

The actual expansion may use a target intrinsic rather than spelling all these
operations as ordinary IR.
That distinction matters because an intrinsic can carry semantics that generic
loads and stores cannot.
Read the target hook's contract before interpreting a particular result.

## Code map

| Concern | Useful symbol or file |
| --- | --- |
| Main implementation | [`AtomicExpandPass.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/AtomicExpandPass.cpp) |
| Pass implementation | `AtomicExpand` and its function-pass entry |
| RMW expansion | `expandAtomicRMW` and the cmpxchg-loop helpers |
| Compare-exchange | `expandAtomicCmpXchg` and related helpers |
| Load/store policy | Atomic load and store expansion helpers |
| Target policy | `TargetLowering::shouldExpandAtomicCmpXchgInIR` |
| RMW target policy | `TargetLowering::shouldExpandAtomicRMWInIR` |
| Target interface | [`TargetLowering.h`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/TargetLowering.h) |

Function names and helper decomposition can change.
Search by the operation name and target hook rather than invented source
locations.
The atomic IR definitions and ordering rules are also documented in LLVM's
LangRef and are a useful companion when checking semantics.

## Worked example

Source:

```c
int increment(_Atomic int *p) {
  return __c11_atomic_fetch_add(p, 1, __ATOMIC_SEQ_CST);
}
```

A representative IR operation is:

```llvm
%old = atomicrmw add ptr %p, i32 1 seq_cst
ret i32 %old
```

On a target with native atomic add, AtomicExpand may leave a form that selection
maps directly to the target instruction.
On a target without one, it can create a compare-exchange retry loop or use the
target's LL/SC intrinsics.
For `seq_cst`, the target may need fences around a monotonic primitive.
The returned value remains the value observed before the successful increment.

Run:

```bash
opt -passes=atomic-expand -S increment.ll -o increment.expanded.ll
opt -passes=verify increment.expanded.ll -S -o /dev/null
```

Do not decide whether the expansion is correct solely by counting instructions.
Check the orderings, retry edge, and value returned on success.

## Hands-on

1. Generate IR for atomic add, exchange, and compare-exchange.
2. Run `opt -passes=atomic-expand` with a generic target triple.
3. Repeat for AArch64 and a target with different atomic width support.
4. Compare `monotonic` and `seq_cst` input.
5. Inspect whether fences or target intrinsics appear.
6. Force an unusual integer width and observe target policy.
7. Compile with `llc` and inspect the selected loop or native operation.
8. Verify the result with `opt -passes=verify`.

A useful contrast is:

```llvm
%a = atomicrmw add ptr %p, i32 1 monotonic
%b = atomicrmw add ptr %p, i32 1 seq_cst
```

The operations have the same update but not the same synchronization contract.
Any extra fence in the second expansion has semantic purpose.

## Pitfalls

- Atomicity and memory ordering are separate properties.
- A cmpxchg loop must retry after a failed conditional update.
- LL/SC store-conditional failure can be spurious.
- The failure ordering of `cmpxchg` has its own restrictions.
- Opaque pointers mean the atomic address is `ptr`, not a typed pointer.
- A target intrinsic is not an ordinary load/store replacement.
- Native support is target- and width-dependent.
- Instruction counts do not prove ordering correctness.

## Neighbors

The IR atomic definitions and LangRef specify the source semantics.
`TargetLowering` describes target policy and legal expansion choices.
Instruction selection lowers target intrinsics and generic operations to machine
instructions.
The register allocator and scheduler later affect the loop's performance.
Sanitizers and concurrency tests are useful when validating behavior beyond IR
shape.

## Check yourself (with answers)

**Q1. What does AtomicExpand preserve?**  
**A1.** The atomic operation's value result, atomicity, and requested memory
ordering.

**Q2. Why does an RMW expansion need a retry loop?**  
**A2.** Another thread can change the value between the read and conditional
write, so the update must be recomputed from a new observed value.

**Q3. Can `seq_cst` become a monotonic operation?**  
**A3.** It can be part of a target-valid sequence with fences that supply the
required sequentially consistent ordering.

**Q4. Name two target policy hooks.**  
**A4.** `shouldExpandAtomicCmpXchgInIR` and `shouldExpandAtomicRMWInIR`.

**Q5. What does `cmpxchg` return on failure?**  
**A5.** The observed memory value and a failure indication, represented in the
IR result aggregate.
