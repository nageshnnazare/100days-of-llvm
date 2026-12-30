# Day 113: Assumes, metadata, and operand bundles

Extra notes: [Deep dive](Day-113-1-Extra-Assume-DeepDive.md) · [Examples](Day-113-2-Extra-Assume-Examples.md)

## Why

LLVM IR carries facts that are not ordinary data-flow values.
An `llvm.assume` intrinsic tells optimizers that a condition holds whenever
execution reaches that intrinsic.
Instruction metadata annotates a particular instruction or relationship, while
operand bundles attach structured facts to a call-like instruction.
These mechanisms let later passes exploit alignment, range, aliasing, and
storage assumptions without materializing runtime checks.

The mechanisms are not equally strong.
Metadata is often optional and may be dropped when an instruction is cloned,
rewritten, or no longer has the same meaning.
An assume intrinsic is an executable IR instruction with a semantic contract,
although an optimizer may still remove it when its information is no longer
needed.
Attributes and operand bundles are also interpreted through their own contracts,
so “metadata” is not one uniform reliability level.

## Diagram

```text
  %p = ptr argument
       |
       v
  call void @llvm.assume(i1 true)
      ["align"(ptr %p, i64 16)]
       |
       | fact available to analyses
       v
  %v = load i32, ptr %p, align 4
       |
       +--> alignment-aware reasoning
             BasicAA / InstCombine / load optimization
```

The assume call carries an alignment fact about `%p` without changing `%p`.
An analysis that understands the `align` bundle can use the fact at dominated
program points, subject to the intrinsic's rules.
The load still has its own instruction alignment, and the fact does not make an
invalid pointer valid.
If a transformation removes the relevant use or cannot preserve the fact, it
may remove the assume as dead information.

## The idea

Facts enter LLVM through several channels:

- instruction attributes such as `nonnull`, `noundef`, and `align`;
- metadata such as `!range`, `!nonnull`, `!dereferenceable`, and alias scopes;
- `llvm.assume` conditions;
- operand bundles on `llvm.assume` and other call-like instructions.

The consumer must know which channel it is reading.
`MD_range` on an integer-producing instruction is different from an
`"align"` operand bundle describing a pointer.
An `!alias.scope` / `!noalias` pair describes a scoped aliasing promise, not a
global fact that two pointers can never alias.
The spelling and attachment point are part of the meaning.

Assumes are most useful when a condition is difficult to prove locally but is
known from an API precondition, a preceding check, or front-end semantics.
For example, a front end can state that a pointer is aligned, nonnull, or
belongs to separate storage.
The optimizer may then simplify a branch, choose an aligned load, or prove that
two accesses do not alias.
If the assumption is false at runtime, the input program has violated the
contract and optimization results are not required to preserve the impossible
execution.

## Where in the pipeline

The intrinsic definitions and metadata contracts are described in LLVM IR's
LangRef.
The assumption analysis implementation is
[`llvm/lib/Analysis/AssumptionCache.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/AssumptionCache.cpp).
The declaration and related IR support are in
[`llvm/include/llvm/IR/IntrinsicInst.h`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/IntrinsicInst.h)
and LLVM IR libraries.
Consumers are distributed across analyses and transforms.

Generate IR for a controlled experiment with:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes input.c -o input.ll
```

Run a consumer explicitly, for example:

```bash
opt -passes=instcombine input.ll -S -o combined.ll
opt -passes=aa-eval -disable-output input.ll
```

The exact consumer pipeline depends on the fact.
`AssumptionCache` indexes assumptions for analyses such as ScalarEvolution and
other transforms; it does not itself prove every metadata property.

## Core concepts

### `llvm.assume`

The base intrinsic has an `i1` condition:

```llvm
call void @llvm.assume(i1 %condition)
```

If `%condition` is false on a reachable execution, the input violates the
assumption.
The intrinsic returns no value and normally has no machine-code effect.
It is still semantically relevant to optimization and must not be treated as an
arbitrary comment.

### AssumptionCache

`AssumptionCache` collects and indexes assumptions in a function.
Clients can query assumptions relevant to a value or instruction without
scanning the whole function repeatedly.
The cache tracks invalidation as the function changes.
It is an analysis service, not a replacement for checking dominance and fact
applicability.

### Operand bundles

Modern assume facts can be attached as bundles:

```llvm
call void @llvm.assume(i1 true)
    ["align"(ptr %p, i64 16)]
```

Other modern forms include `"separate_storage"` and `"noundef"` bundles when
their operand and semantic requirements are satisfied.
Bundles are not metadata strings; they are structured operands with an operand
bundle tag and typed values.
Consumers must recognize the specific tag and interpret it according to the
intrinsic contract.

### Range metadata

`!range` describes a set of possible values for an integer or pointer-producing
instruction, using the metadata contract's interval representation.
It is attached to an instruction such as a load or call result.
The range is a promise about the result, not a request to clamp it.
Incorrect range metadata can make otherwise defined executions appear
impossible.

### Nonnull and dereferenceable

`!nonnull` says a pointer result is nonnull at the annotated instruction.
`!dereferenceable` describes a number of bytes that can be safely loaded under
the metadata contract.
Function parameter or return attributes with similar words have attribute
semantics, not automatically identical metadata semantics.
Prefer the strongest explicit IR form that accurately represents the source
contract.

### Invariant groups

`!invariant.group` lets optimization reason about repeated accesses through the
same invariant group under the rules of that metadata.
It is not a universal “this memory never changes” marker.
The intrinsic and metadata contracts determine when loads may be treated as
equivalent.
Use it only when the front end can justify the invariant.

### Alias scopes

`!alias.scope` identifies scopes in which an access is known not to alias
accesses carrying corresponding `!noalias` scopes.
The scopes are intentionally local and composable.
They do not mean that the pointer can never alias every other pointer in the
program.
BasicAA and later memory optimizers consume these relationships.

## Algorithm or walk

When a pass uses an assume, a useful conceptual walk is:

1. Find assumptions and relevant operand bundles in the function.
2. Check that the assumed fact dominates the queried instruction.
3. Check that the value or memory location matches the fact's operands.
4. Translate the fact into the analysis-specific form.
5. Apply the fact only where the intrinsic or metadata contract permits.
6. Invalidate or update analysis state after transformations.

For an alignment bundle, the consumer asks whether the pointer at the use is the
same value or a justified derived value.
It cannot simply apply every alignment fact to every pointer in the function.
For a range, the consumer intersects the promised range with other known facts.
For alias scopes, the consumer checks matching scope domains and access tags.

A pass may simplify an assume:

```llvm
%ok = icmp ne ptr %p, null
call void @llvm.assume(i1 %ok)
```

After proving `%p` is nonnull another pass can delete the redundant condition or
the whole assume.
That does not mean the original fact was ignored; it means its consequence has
been incorporated elsewhere.

## Code map

| Concern | Useful symbol or file |
| --- | --- |
| Assumption cache | [`AssumptionCache.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/AssumptionCache.cpp) |
| Cache interface | [`AssumptionCache.h`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/AssumptionCache.h) |
| Assume instruction class | `CallInst`, `IntrinsicInst`, and assume helpers in IR |
| Intrinsic declaration | [`Intrinsics.td`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/Intrinsics.td) |
| Alignment consumers | InstCombine and memory / value analyses |
| Alias scopes | Alias analysis and memory optimization consumers |
| Metadata definitions | [`LLVMContext.h`](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/LLVMContext.h) and IR metadata support |

Search for `Intrinsic::assume`, `AssumptionCache`, `getAssumptionsFor`, and
metadata kind names when navigating the implementation.
Function and class names are more stable study anchors than source positions.

## Worked example

Input:

```llvm
define i32 @load_aligned(ptr %p) {
entry:
  call void @llvm.assume(i1 true) ["align"(ptr %p, i64 16)]
  %v = load i32, ptr %p, align 4
  ret i32 %v
}
```

The bundle states an alignment fact about `%p`.
An alignment-aware consumer can use it when choosing or rewriting the load,
provided the fact dominates the load and the pointer identity is applicable.
The load's explicit `align 4` remains a property of that instruction; the
assumption supplies a stronger external fact to consumers that understand it.
Do not expect every pass to print the same upgraded alignment immediately.

Try:

```bash
opt -passes=instcombine -S aligned.ll -o aligned.opt.ll
opt -passes=verify aligned.opt.ll -S -o /dev/null
```

The absence of a textual change is not proof that the bundle has no value.
Some facts are consumed only by target lowering or a later analysis.

## Hands-on

1. Write an `llvm.assume(i1 %cond)` and see how InstCombine treats it.
2. Add an `"align"` bundle and compare a load before and after optimization.
3. Attach `!range` to a result and inspect branch simplification.
4. Add `!alias.scope` and `!noalias` to two accesses.
5. Move an assume below its use and observe why dominance matters.
6. Delete the assume and compare optimization, not only textual IR.
7. Run `opt -passes=verify` after every hand edit.
8. Use `-print-after-all` on an assertions build when studying a consumer.

Keep assumptions true for every execution reaching them.
Testing a deliberately false assumption can produce apparently surprising but
valid optimizer output because the input no longer meets the IR contract.

## Pitfalls

- Metadata can be dropped during legal transformations.
- An assume is not a runtime check.
- An operand bundle is structured IR, not a comment or metadata node.
- Dominance and pointer identity control where a fact applies.
- `!range` is a promise, not a saturation operation.
- `!noalias` scopes are not global non-alias declarations.
- `!dereferenceable` does not repair a dangling pointer.
- `noundef` and `nonnull` have distinct contracts.
- `ptr` remains opaque in all bundle operands.

## Neighbors

BasicAA consumes alias facts and can feed load/store optimizations.
InstCombine folds conditions and recognizes assume consequences.
ScalarEvolution and loop passes query `AssumptionCache`.
Attributor can infer or propagate attributes.
`CodeGenPrepare` and target lowering later consume facts that survive to the
backend.

## Check yourself (with answers)

**Q1. Is `llvm.assume` a runtime check?**  
**A1.** No. It states a precondition for optimization; it does not branch or
diagnose a false condition.

**Q2. What does `AssumptionCache` provide?**  
**A2.** An indexed analysis view of assumptions so clients can query relevant
facts efficiently.

**Q3. How does an `"align"` bundle differ from `!range`?**  
**A3.** The bundle is structured operands on an assume call describing pointer
alignment; `!range` is instruction metadata describing possible result values.

**Q4. Why can metadata disappear?**  
**A4.** It is auxiliary to an instruction and may no longer be valid or useful
after cloning, replacement, or other transformations.

**Q5. What do alias scopes express?**  
**A5.** Scoped no-alias relationships between accesses carrying compatible scope
metadata, not universal pointer inequality.
