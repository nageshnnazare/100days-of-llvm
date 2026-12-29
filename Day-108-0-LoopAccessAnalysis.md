# Day 108: LoopAccessAnalysis

**LoopAccessAnalysis** builds **`LoopAccessInfo`**: dependence distances, symbolic strides, invariance, and **runtime pointer checks** (memchecks) for loop vectorization and friends. Code: [LoopAccessAnalysis.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/LoopAccessAnalysis.cpp). Debug via `-debug-only=loop-accesses` (vectorizer / LAA logging); the analysis name is `LoopAccessAnalysis`—printer pass names evolve (`print<access-info>` may exist; if unsure, rely on debug + LV logs). Deep dive: [Day-108-1-Extra-LAA-DeepDive.md](Day-108-1-Extra-LAA-DeepDive.md). Examples: [Day-108-2-Extra-LAA-Examples.md](Day-108-2-Extra-LAA-Examples.md).

## Why

LoopVectorize, LoopLoadElimination, and LoopVersioning need a shared answer to: “do these memory accesses overlap across iterations?” Computing that once in LAA keeps SCEV dependence logic consistent across consumers.

## Diagram

```text
  Two pointers in a loop, runtime no-overlap check (memcheck):

      %A ----------------------> |  region A (n elements)  |
      %B ----------------------> |  region B (n elements)  |

  Distance / order test (sketch):

      +---------------------------+
      | icmp ult (B-A), VF*size   |--+
      +---------------------------+  |
                                     |  if may overlap
                                     v
                              vectorize unsafe
                              unless versioned

      No-overlap region (safe for vectorization):

      [---- A ----]              [---- B ----]
                   ^ gap large enough vs VF*sizeof
                   (runtime check proves this)
```

LAA often cannot prove pointers distinct at compile time. It emits **runtime checks**: compare bases/distances against a threshold involving vector factor and element size. If the check passes at run time, the vector loop’s no-overlap assumption holds; if not, a scalar version runs. The diagram is that contract—distance vs `VF * sizeof`, and the geometric “no-overlap” layout of the two arrays.

## The idea

`LoopAccessInfo` for a loop:

1. Collect memory accesses; classify invariant vs strided.
2. Query SCEV for dependence distances.
3. If unsafe but checkable, build **memcheck** predicates.
4. Report symbolic strides / uniform addresses (`isInvariant` style queries).
5. Clients (LV, etc.) consume the report.

## Pipeline position and opt pass name

Analysis, not a transforming pass:

| Item | Value |
|------|--------|
| Analysis | `LoopAccessAnalysis` / class `LoopAccessInfo` |
| File | [LoopAccessAnalysis.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/LoopAccessAnalysis.cpp) |
| Debug | `-debug-only=loop-accesses` |
| Consumers | LoopVectorize, LoopLoadElimination, LoopVersioning |

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes=loop-vectorize -debug-only=loop-accesses -S file.ll -o /dev/null 2>laa.log
```

## Core concepts

### Memchecks

Runtime `icmp` predicates ensuring pointer regions do not overlap for the chosen VF/UF.

### Dependence distance

SCEV distance between sink and source; determines if vectorization needs checking or is safe.

### Symbolic strides

Non-constant strides complicate dependence; LAA tracks them for checks / bailouts.

### Invariance

`isInvariant` / invariant address queries—loads of loop-invariant addresses matter for gathering vs broadcasting.

## Algorithm

1. Require simplified loop + SCEV.
2. Scan loads/stores in the loop.
3. Pairwise dependence analysis via SCEV.
4. Accumulate unsafe but runtime-checkable cases into RtCheck.
5. Cache `LoopAccessInfo` on the analysis manager.

## Code map

| Piece | Link |
|-------|------|
| LAA | [llvm/lib/Analysis/LoopAccessAnalysis.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/LoopAccessAnalysis.cpp) |
| Header | [llvm/include/llvm/Analysis/LoopAccessAnalysis.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/LoopAccessAnalysis.h) |

## Worked example

```c
void add(float *a, float *b, float *c, int n) {
  for (int i = 0; i < n; ++i)
    c[i] = a[i] + b[i];
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes add.c -o add.ll
opt -passes='loop-simplify,loop-vectorize' -debug-only=loop-accesses -S add.ll -o add.lv.ll 2>laa.log
```

Expect memchecks between `a`/`b`/`c` when no `restrict`/noalias; with `restrict`, checks may vanish.

## Hands-on

1. Compare `float *` vs `__restrict` on all pointers.
2. Read `laa.log` for dependence / check lines.
3. Try a dependent store `a[i+1]=a[i]`—see unsafe dependence.
4. Note consumers beyond LV.

## Pitfalls

- Assuming LAA always proves no overlap at compile time.
- Forgetting runtime checks cost (code size / compile time).
- Irreducible / non-simplified loops → weak results.
- Confusing printer pass names across LLVM versions—use debug logs.

## Neighbors

- **LoopVectorize** — primary consumer.
- **SCEV** — distances.
- **LoopVersioning** — uses checks.
- **LoopLoadElimination** — uses LAA results.
- **Days 52–54** — cost models / vectorizer context.

## Check yourself

**Q1.** Class name?  
**A1.** `LoopAccessInfo`.

**Q2.** File?  
**A2.** `llvm/lib/Analysis/LoopAccessAnalysis.cpp`.

**Q3.** What are memchecks?  
**A3.** Runtime pointer overlap checks for safe vectorization.

**Q4.** Debug flag commonly used?  
**A4.** `-debug-only=loop-accesses`.

**Q5.** Name two consumers.  
**A5.** LoopVectorize; LoopLoadElimination (also LoopVersioning).

**Q6.** Role of SCEV?  
**A6.** Dependence distance / stride reasoning.

**Q7.** Is LAA a transform?  
**A7.** No—analysis.

**Q8.** Why `__restrict` helps?  
**A8.** Noalias lets LAA omit some runtime checks.

Extras: [DeepDive](Day-108-1-Extra-LAA-DeepDive.md) · [Examples](Day-108-2-Extra-LAA-Examples.md).

## Extra study notes (length)

### Who consumes LAA

- LoopVectorize — legality + memchecks
- LoopVersioning — check scaffolding for other opts
- LoopLoadElimination — safe forwarding across iterations

### Memcheck geometry

Think in bytes: if two regions of length `n*sizeof(T)` might overlap, the runtime test ensures their separation is enough for the chosen VF. The main diagram’s `icmp ult` sketch is that geometry.

### Practice drill

Vectorize a three-pointer add loop with and without `restrict`; diff the preheader checks.

## Report reading tips

When `-debug-only=loop-accesses` prints:

- **Safe** — vectorize without checks (for that memory)
- **Unsafe but checkable** — expect memchecks / versioning
- **Unsafe** — bail or special handling

Do not panic at the word “unsafe”; it often means “needs runtime help,” not “miscompile.”

### SCEV addrec reminder

Unit-stride `a[i]` looks like `{%base,+,4}` on i32 arrays (byte step 4). LAA uses that to reason about distances between `a[i]` and `a[i+k]`.

### Neighbor: dependence analysis historically

Older LLVM had separate LoopDependenceAnalysis ideas; modern LV leans on LAA. Prefer LAA APIs in new work.

## Appendix: LAA study scenarios

### Scenario A — may-alias trio

`c[i]=a[i]+b[i]` without restrict. Collect memcheck-related IR/log lines after LV.

### Scenario B — restrict trio

Same with restrict/noalias. Diff checks against Scenario A.

### Scenario C — dependence distance 1

`a[i]=a[i-1]+1`. Confirm vectorization refusal or special handling in logs.

### Scenario D — invariant broadcast

Multiply by `*p` invariant. Confirm uniform/invariant remarks if present.

### Scenario E — printer uncertainty

Try `print<access-info>` once; if unknown, fall back to `-debug-only=loop-accesses` and record what your build supports.
