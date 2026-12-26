# Day 101: Poison, undef, freeze, noundef

LLVM’s undefined-behavior story in SSA is carried by **poison**, legacy **undef**, **`freeze`**, and attributes like **`noundef`**. Getting these wrong makes InstCombine, GVN, and codegen “optimizations” look like bugs. Deep dive: [Day-101-1-Extra-Poison-DeepDive.md](Day-101-1-Extra-Poison-DeepDive.md). Examples: [Day-101-2-Extra-Poison-Examples.md](Day-101-2-Extra-Poison-Examples.md).

## Why

Compilers need a value that means “this computation stepped outside the abstract machine,” without immediately exploding every use. Poison fills that role: it propagates through most arithmetic and selects. Branching on poison is undefined behavior, and so is using poison as an address. Storing a poison value is defined: the memory holds poison, and a later load reads poison back. Overflow flags (`nsw`/`nuw`), `inbounds` GEP, and many LangRef rules produce poison rather than wrapping or trapping. Transforms must either preserve poison correctly or drop flags so they do not invent poison that source IR never had.

## Diagram

```text
  %x = ...          %y = ...
        \            /
         \          /
          v        v
       +---------------+
       | add nsw %x,%y | ---- produces poison on signed overflow
       +-------+-------+
               |
               | poison flows
               v
       +---------------+         +------------------+
       |  br i1 %cmp   | ----UB->|  (control use)   |
       +---------------+         +------------------+

  Same add, but cut with freeze:

       +---------------+
       | add nsw %x,%y |  -->  %p  (maybe poison)
       +-------+-------+
               |
               v
       +---------------+
       | freeze %p     |  -->  %f  (one concrete bit pattern, not poison)
       +-------+-------+
               |
               v
       +---------------+
       |  br i1 %f     |  ---- OK: branch sees a defined i1
       +---------------+
```

Poison from `add nsw` is still a data value. Branching on it is undefined behavior. Using it as the address of a load or store is undefined behavior. Storing it as the value being written is defined, and the load of that memory is poison. `freeze` picks one concrete bit pattern so a later branch or address use is no longer a use of poison. Transforms that speculate a value into a branch, or that form an address from it, insert `freeze` when they cannot prove the value is not poison.

## The idea

- **`undef`** (legacy): a set of bit patterns; each *use* may independently pick a different member of the set. Modern LLVM prefers modeling new UB with **poison** instead.
- **`poison`**: a single “bad” value that infects most SSA ops. Arithmetic on poison is poison. Comparing poison is usually poison. Control/memory uses are restricted.
- **`freeze`**: stops propagation by materializing one concrete pattern (non-deterministic across runs is fine; within the IR it is a normal value).
- **`noundef`**: parameter/return/load attribute meaning “not undef and not poison.” Callers/callees and AA can rely on that.
- **`nsw` / `nuw`**: signed/unsigned overflow of the op yields **poison**, not wrap. InstCombine often **drops** these flags rather than introduce poison when rewriting.

## Pipeline position and opt pass name

There is no single “poison pass.” Poison/`freeze`/`noundef` are **IR semantics** consumed everywhere:

| Concern | Where |
|---------|--------|
| Spec | [LangRef.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.rst) (poison / undef / freeze) |
| Inst | `FreezeInst` in [Instructions.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/Instructions.h) |
| Analysis | `isGuaranteedNotToBePoison` in ValueTracking |
| Folding | InstCombine, SimplifyCFG, GVN, SROA, etc. |

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes=instcombine -S file.ll -o file.ic.ll
# Inspect nsw/nuw survival, freeze insertion, noundef on args
```

## Core concepts

### Poison vs undef

Treat new reasoning as poison-first. `undef` still appears in IR and bitcode; many docs say “undef or poison.” Prefer asking ValueTracking “guaranteed not poison?” rather than hand-waving “undefined.”

### Propagation

Typical rule of thumb: if all operands of a pure op are poison, or an op’s LangRef says overflow/OOB → poison, the result is poison. Select with a poison condition is poison. Phi of poison along a taken edge yields poison.

### Dangerous uses

A branch condition and an address used by a load or store cannot be poison: those uses are undefined behavior. The value operand of a store can be poison. The fix in a transform is to insert `freeze` before the dangerous use, or to prove the value is not poison (`noundef`, or `isGuaranteedNotToBePoison`).

### Flags that create poison

`nsw`, `nuw`, `exact`, `inbounds` (GEP), and many intrinsics document poison on violation. Dropping a flag **weakens** the IR (allows wrap) and is the safe InstCombine default when a rewrite is not poison-safe.

### `noundef` and ABI

Clang frequently marks arguments `noundef`. Passing poison into a `noundef` parameter is UB. That lets mid-end assume loads used as such args are defined.

## Algorithm

Mental algorithm for reading a transform:

1. Ask: can any input be poison?
2. Does the rewrite **introduce** a new poison source (new `nsw`, new `inbounds`) that the old IR lacked?
3. If yes: either prove operands non-poison, drop flags, or insert `freeze`.
4. If the rewrite moves a value into a branch condition or into an address: freeze it, or prove it is not poison. Moving a poison value into the stored operand of a `store` does not by itself introduce undefined behavior.
5. Prefer LangRef wording over folklore about “UB means we can do anything” at every SSA edge—poison is more structured than full UB until a bad use.

## Code map

| Piece | Link |
|-------|------|
| LangRef poison/undef/freeze | [llvm/docs/LangRef.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.rst) |
| `FreezeInst` | [llvm/include/llvm/IR/Instructions.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/Instructions.h) |
| ValueTracking | [llvm/include/llvm/Analysis/ValueTracking.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/ValueTracking.h) (`isGuaranteedNotToBePoison`) |
| InstCombine | [llvm/lib/Transforms/InstCombine/](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/InstCombine) |

## Worked example

```c
int f(int x, int y) {
  int s = x + y; /* may be nsw in IR depending on language rules */
  if (s)
    return 1;
  return 0;
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes f.c -o f.ll
# Look for add with nsw and icmp/br on the sum
opt -passes=instcombine -S f.ll -o f.ic.ll
```

**Reading the IR:** if `add nsw` can overflow to poison, branching on an `icmp` of that sum is only sound if language rules forbid the overflow case or the optimizer freezes/drops flags. C signed overflow is UB in the source language, which LLVM often encodes with `nsw`—so poison on overflow matches “you promised no overflow.”

Contrast a transform that reassociates `nsw` adds: InstCombine may drop `nsw` on the new form rather than claim overflow is still poison.

## Hands-on

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes poison.c -o poison.ll
opt -passes=instcombine -S poison.ll -o poison.ic.ll
# Hand-write a small .ll with:
#   %p = add nsw i32 %a, %b
#   %f = freeze i32 %p
#   %c = icmp ne i32 %f, 0
#   br i1 %c, label %t, label %f
```

Exercises:

1. Replace `freeze` with a direct `icmp`/`br` on `%p` and argue legality under LangRef.
2. Add `noundef` to a function parameter and pass a poison-producing expression—note UB at the call boundary.
3. Find an InstCombine test that drops `nsw` (search `llvm/test/Transforms/InstCombine` for `nsw`).

## Pitfalls

- Treating poison like “immediate UB at the producing instruction”—usually wrong; UB is at certain uses.
- Assuming each use of `undef` sees the same bits—old model allows different choices per use.
- Adding `nsw` because “C would UB” when the IR values are not proven to match C provenance.
- Deleting `freeze` as “noop”—it is a semantic barrier for poison.
- Confusing `poison` with `unreachable`—different tools.
- Believing volatile loads are automatically `noundef`—check attributes.

## Neighbors

- **Day 102 GEP / `inbounds`** — another common poison source.
- **InstCombine / GVN** — flag dropping and freeze insertion.
- **Speculation** — freeze before speculative loads/branches.
- **Sanitizers** — runtime checks vs poison model.
- **LangRef memory model (Day 103)** — races are UB; distinct from poison arithmetic.

## Check yourself

**Q1.** What does `freeze` do to poison?  
**A1.** Picks one concrete bit pattern so the result is not poison and does not propagate poison.

**Q2.** What do `nsw`/`nuw` mean for overflow?  
**A2.** Overflow yields poison (not wrap).

**Q3.** What does `noundef` claim?  
**A3.** The value is neither undef nor poison.

**Q4.** Why does InstCombine drop flags?  
**A4.** To avoid introducing poison that the original IR did not produce.

**Q5.** Is branching on poison OK?  
**A5.** No—control use of poison is UB (freeze or prove non-poison first).

**Q6.** Prefer poison or undef for new reasoning?  
**A6.** Poison; undef is legacy multi-choice semantics.

**Q7.** Where is the authoritative write-up?  
**A7.** LangRef poison/undef/freeze sections in `llvm/docs/LangRef.rst`.

**Q8.** Name a ValueTracking query for safety.  
**A8.** `isGuaranteedNotToBePoison`.

Extras: [DeepDive](Day-101-1-Extra-Poison-DeepDive.md) · [Examples](Day-101-2-Extra-Poison-Examples.md).

## Extra study notes (length)

### Poison refinement cheat sheet

When comparing two IR programs for “is this optimization correct?”, ask whether every possible poison behavior of the original is allowed in the result. Introducing a new poison for inputs that were defined before is illegal. Removing poison (making a value defined when it was poison) is often OK as a refinement, but removing `freeze` without a non-poison proof is not “removing poison”—it re-enables poison propagation into a use that freeze had sanitized.

### Common instruction cheat sheet

| Situation | Typical result |
|-----------|----------------|
| `add` without flags, poison op | poison |
| `add nsw`, overflow | poison |
| `freeze` of poison | some defined bits |
| `br` on poison | UB |
| call arg `noundef` with poison | UB |
| `select` poison cond | poison (see LangRef) |

### How to read InstCombine diffs

1. Did flags appear that were not there? Justify or reject.
2. Did a `freeze` disappear? Prove non-poison or reject.
3. Did a compare move above an op that can poison? Check speculation rules.

### Mini glossary

- **Poison:** SSA bad-value that propagates.
- **UB:** program has no meaning; optimizer may assume it never happens.
- **Freeze:** barrier from poison to defined.
- **noundef:** contract of definedness.
- **Flag drop:** safe weakening.

### Practice drill

Write three `.ll` functions: (1) `nsw`+`br`, (2) `nsw`+`freeze`+`br`, (3) `noundef` param. Predict which are UB under overflowing inputs, then confirm against LangRef wording—not against “what hardware does.”
