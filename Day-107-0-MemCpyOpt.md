# Day 107: MemCpyOpt

**MemCpyOpt** (`memcpyopt`) forms and improves `llvm.memcpy` / `llvm.memset` idioms: load/store pairs → memcpy, memset merging, and **eliding** memcpy when the destination is dead. File name is **`MemCpyOptimizer.cpp`** (not `MemCpyOpt.cpp`). Uses **MemorySSA** and **AA**. Deep dive: [Day-107-1-Extra-MemCpyOpt-DeepDive.md](Day-107-1-Extra-MemCpyOpt-DeepDive.md). Examples: [Day-107-2-Extra-MemCpyOpt-Examples.md](Day-107-2-Extra-MemCpyOpt-Examples.md).

## Why

Aggregate copies lower to many scalar loads/stores. Targets often have efficient memcpy/memset expansion. Conversely, a memcpy into a temporary that nobody reads is pure waste—delete it. Centralizing these patterns beats hoping InstCombine catches every aggregate shape.

## Diagram

```text
STRUCT COPY (loop-free) becoming memcpy:

  BEFORE:
    %t0 = load i32, ptr %src
    store i32 %t0, ptr %dst
    %p1 = gep ... field1
    %t1 = load i32, ptr %p1
    store i32 %t1, ptr %q1
         ...
  AFTER:
    call void @llvm.memcpy.p0.p0.i64(ptr %dst, ptr %src, i64 N, i1 false)

DEAD DESTINATION elision:

  BEFORE:
    alloca %tmp
    memcpy(%tmp, %src, N)
    ; tmp never read
  AFTER:
    ; memcpy gone (and tmp may die)
```

The first picture is formation: adjacent field copies coalesce into one intrinsic with a byte count from DataLayout. The second is elimination: if the memcpy’s destination is an unescaped alloca (or otherwise dead), the copy itself is dead. MemCpyOpt handles both directions of “make memory idioms better”—create memcpy when profitable, delete it when useless.

## The idea

Pass **`memcpyopt`** in [MemCpyOptimizer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp):

1. Detect store sequences / load-store pairs that are a contiguous copy.
2. Emit `llvm.memcpy` / widen memsets / merge memsets.
3. Remove memcpy/memmove when destination not observed.
4. Rely on MemorySSA to prove no clobber/read issues.

## Pipeline position and opt pass name

| Item | Value |
|------|--------|
| Pass | `memcpyopt` |
| File | [MemCpyOptimizer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp) |
| Analyses | MemorySSA, AA, DominatorTree (as required) |

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes=memcpyopt -S file.ll -o file.mco.ll
```

## Core concepts

### Formation vs elimination

Formation: scalar aggregate copy → intrinsic. Elimination: dead dest / redundant copy.

### Memset merging

Overlapping or adjacent memsets of the same value may merge into one larger memset.

### Alignment / size

Sizes from DL; alignments affect intrinsic args and profitability.

### Volatility

Volatile memory ops are left alone.

## Algorithm

Sketch:

1. Walk MemorySSA / instructions for candidate stores.
2. Grow a contiguous copied region from a base.
3. If region looks like memcpy/memset, replace the scalar ops.
4. Separately, find memcpy whose dest has no subsequent reads → erase.
5. Update MemorySSA.

## Code map

| Piece | Link |
|-------|------|
| Pass | [llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp) |
| Intrinsics | LangRef `llvm.memcpy` / `llvm.memset` |

## Worked example

```c
struct T { int a, b, c, d; };
void copy(struct T *dst, struct T *src) { *dst = *src; }
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes copy.c -o copy.ll
opt -passes=memcpyopt -S copy.ll -o copy.mco.ll
grep memcpy copy.mco.ll
```

Clang may already emit memcpy for aggregate assignment even before memcpyopt—compare disabled-passes IR vs after `memcpyopt`. If IR is already a memcpy, try a hand-built load/store field sequence.

## Hands-on

1. Build field-by-field copy IR; run `memcpyopt`.
2. memcpy into dead alloca—confirm deletion.
3. Two memsets to same region—see merge.
4. Note the real filename `MemCpyOptimizer.cpp`.

## Pitfalls

- Looking for `MemCpyOpt.cpp` (wrong name).
- Expecting formation when Clang already emitted memcpy.
- Overlapping src/dst (memmove territory).
- Ignoring opaque pointer + DL size math.
- Volatile copies.

## Neighbors

- **DSE (Day 106)** — kills stores; interplay.
- **InstCombine** — also folds memory intrinsics.
- **Lowering** — codegen expands memcpy.
- **SROA** — may eliminate aggregates before memcpy forms.

## Check yourself

**Q1.** Pass name?  
**A1.** `memcpyopt`.

**Q2.** Actual source file name?  
**A2.** `MemCpyOptimizer.cpp`.

**Q3.** Analyses used?  
**A3.** MemorySSA and AA (among others).

**Q4.** Two big jobs of the pass?  
**A4.** Form memcpy/memset idioms; elide dead copies.

**Q5.** Dead alloca + memcpy?  
**A5.** Memcpy can disappear if dest unobserved.

**Q6.** Load/store field copy becomes?  
**A6.** Often `llvm.memcpy`.

**Q7.** Volatile safe to merge?  
**A7.** No—leave volatile alone.

**Q8.** Size of copy from?  
**A8.** DataLayout / type alloc sizes.

Extras: [DeepDive](Day-107-1-Extra-MemCpyOpt-DeepDive.md) · [Examples](Day-107-2-Extra-MemCpyOpt-Examples.md).

## Extra study notes (length)

### Filename trap (again)

**`MemCpyOptimizer.cpp`** implements **`memcpyopt`**. Commit this once; it saves grep time forever.

### Formation checklist

1. Contiguous offsets
2. Same element sizes / no holes (or holes handled)
3. No aliasing hazards (memcpy vs memmove)
4. Non-volatile
5. MemorySSA agrees no clobber in the middle

### Elimination checklist

1. Dest not read
2. Dest not escaped in a way that makes the copy observable
3. Intrinsic itself not volatile

### Practice drill

Hand-write an 8-byte load/store pair copy; run `memcpyopt`; then add a load of the dest and show the memcpy returns.

## Intrinsic signatures (opaque pointers)

```llvm
declare void @llvm.memcpy.p0.p0.i64(ptr noalias nocapture writeonly, ptr noalias nocapture readonly, i64, i1 immarg)
declare void @llvm.memset.p0.i64(ptr nocapture writeonly, i8, i64, i1 immarg)
```

Attribute details vary; the `i1` is volatile. Address-space variants use different suffix spellings.

### SROA rivalry

If SROA scalarizes an aggregate, MemCpyOpt may never see a memcpy opportunity—or may see the opposite (rebuild). Knowing which pass ran first explains surprising dumps.

### Related Day 106

A memcpy that becomes dead is cousin to a dead store. Sometimes DSE alone is enough; sometimes MemCpyOpt’s intrinsic-aware elimination is the one that fires.

## Appendix: MemCpyOpt study scenarios

### Scenario A — formation

Hand-written contiguous i32 field copies totaling 16 bytes. Run `memcpyopt`. Note whether one memcpy appears and what size argument DL implies.

### Scenario B — elision

Alloca temporary + memcpy + no read. Expect elimination. Add a load; expect retention.

### Scenario C — memset merge

Two adjacent zero memsets. Expect one larger memset when legal.

### Scenario D — volatile

Volatile load/store copy. Expect no non-volatile memcpy formation.

### Scenario E — filename

In an llvm-project tree, `ls` the Scalar directory and confirm only `MemCpyOptimizer.cpp` matches. Write that path once in your notebook.
