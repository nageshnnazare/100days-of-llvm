# Day 106: Dead store elimination

**DSE** deletes stores that cannot be read before being overwritten or before the memory dies. Pass name: **`dse`**. Implementation: [DeadStoreElimination.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp), driven by **MemorySSA**. Volatile and atomic stores are not deleted. Deep dive: [Day-106-1-Extra-DSE-DeepDive.md](Day-106-1-Extra-DSE-DeepDive.md). Examples: [Day-106-2-Extra-DSE-Examples.md](Day-106-2-Extra-DSE-Examples.md).

## Why

Frontends and earlier passes emit stores that are later fully overwritten, or store to allocas that never escape and are never loaded. Killing them shrinks code and can enable further SSA / mem2reg progress. Doing this safely needs MemorySSA’s def-use memory graph, not naive “last store wins” text matching.

## Diagram

```text
KILL (second store makes first dead):

  store i32 1, ptr %p     .... store A
        |
        |  no read of %p
        v
  store i32 2, ptr %p     .... store B  ==>  delete A

COUNTEREXAMPLE (load keeps A alive):

  store i32 1, ptr %p     .... store A  ==>  KEEP
        |
        v
  %v = load i32, ptr %p   .... reads A's bytes
        |
        v
  store i32 2, ptr %p     .... store B
```

The left pattern is the textbook DSE win: same location, full overwrite, no intervening read → first store is dead. The right pattern is the usual counterexample: any observable read (load, capturing call, throwing call that might observe, etc. as MemorySSA/AA model it) between the stores means A is live. Partial overwrites are a middle ground—DSE may *shorten* a store rather than delete it entirely.

## The idea

A store is dead if:

1. A later store **kills** all bytes it wrote, and nothing reads those bytes in between, or
2. The destination is a **dead alloca** (no further reads / lifetime end), or
3. Other MemorySSA-proven “not observable” cases the pass implements.

Partial kills → store shortening. Barriers: `volatile`, atomics, ordered atomics, some intrinsics.

## Pipeline position and opt pass name

| Item | Value |
|------|--------|
| Pass | `dse` |
| File | [DeadStoreElimination.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp) |
| Analysis | MemorySSA (+ AA) |
| Debug | `-debug-only=dse` |

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes=dse -S file.ll -o file.dse.ll
opt -passes=dse -debug-only=dse -S file.ll -o /dev/null 2>dse.log
```

## Core concepts

### MemorySSA

Memory defs/uses/phis form a parallel SSA for memory. DSE walks killer defs and checks intervening uses.

### Full vs partial overwrite

Full kill → delete. Partial → may rewrite earlier store size/offset (shortening).

### Dead alloca

Alloca with no loads and no escape can have all stores deleted (with lifetime rules).

### Volatility / atomics

Not removed by DSE—observable / concurrency semantics.

## Algorithm

High level:

1. Build/use MemorySSA.
2. For candidate stores, find later clobbering stores on the same MemorySSA chain.
3. If no MemoryUse of those bytes in between, delete or shorten.
4. Handle free/lifetime.end as killers for local objects.
5. Update MemorySSA.

## Code map

| Piece | Link |
|-------|------|
| DSE | [llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp) |
| MemorySSA | [llvm/include/llvm/Analysis/MemorySSA.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/MemorySSA.h) |

## Worked example

```c
void twostore(int *p) {
  *p = 1;
  *p = 2;
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes twostore.c -o twostore.ll
opt -passes=dse -S twostore.ll -o twostore.dse.ll
```

Expect only the store of `2` to remain (absent other uses).

## Hands-on

1. Insert a load between stores—DSE should keep the first.
2. Store `i32` then store `i8` into the first byte—observe shortening or keep behavior.
3. Mark store `volatile`—must remain.
4. Read `-debug-only=dse` log on a kill case.

## Pitfalls

- Expecting DSE to delete atomic/volatile stores.
- Ignoring escape via calls.
- Thinking byte-identical stores always kill without AA/MemorySSA agreement.
- Forgetting partial overlap edge cases.
- Running without MemorySSA in a custom pipeline.

## Neighbors

- **MemCpyOpt (Day 107)** — also MemorySSA-heavy.
- **Mem2reg / SROA** — after stores die.
- **AA** — underlying objects.
- **Lifetime** — lifetime markers as killers.

## Check yourself

**Q1.** Pass name?  
**A1.** `dse`.

**Q2.** Key analysis?  
**A2.** MemorySSA.

**Q3.** Why keep store A if a load sits before store B?  
**A3.** The load reads A’s bytes—A is not dead.

**Q4.** Are volatile stores deleted?  
**A4.** No.

**Q5.** What is store shortening?  
**A5.** Reducing an earlier store’s size/bytes when only partially overwritten.

**Q6.** Debug flag?  
**A6.** `-debug-only=dse`.

**Q7.** Implementation file?  
**A7.** `llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp`.

**Q8.** Dead alloca case?  
**A8.** Stores to an alloca that is never read / dies can be removed.

Extras: [DeepDive](Day-106-1-Extra-DSE-DeepDive.md) · [Examples](Day-106-2-Extra-DSE-Examples.md).

## Extra study notes (length)

### MemorySSA vocabulary for DSE

- **MemoryDef:** a clobbering write (store, non-readonly call, …)
- **MemoryUse:** a read
- **MemoryPhi:** merge of memory states

DSE is “delete a MemoryDef when a later MemoryDef kills it and no MemoryUse sits between.”

### Shortening vs deleting

Deleting is the special case of shortening to zero bytes. Partial kills are easy to get wrong in hand-written passes—read the existing shortening logic before inventing your own.

### Practice drill

Write IR with store `i32`, then store `i16` at the same address; run `dse` and explain the remaining memory ops in terms of killed bytes.

## When DSE is “too smart” (miscompile smells)

If DSE deletes a store that a racing thread or a signal handler might observe, the IR was probably missing `volatile`/`atomic`—or attributes lied about a call being `readnone`. Fix the IR contract; do not “disable DSE” as the first response when teaching concurrency.

### Lifetime interaction

```text
lifetime.start
stores
lifetime.end   ; can kill prior stores to that alloca
```

Stack coloring and DSE both care about lifetimes; conflicting mental models cause confusion when reading -O3 dumps.

### Command block to keep

```bash
opt -passes='print<memoryssa>,dse,print<memoryssa>' -S f.ll
```

Compare MemorySSA before and after; the deleted store’s MemoryDef should disappear.

## Appendix: DSE study scenarios

### Scenario A — killed store

Two stores, same pointer, full size, no load between. Expect deletion of the first. Verify with a single-pass `opt -passes=dse` on IR from the disabled-passes recipe.

### Scenario B — observed store

Insert a load or an escaping call between stores. Expect retention. If DSE still deletes, your call attributes may claim `readnone` incorrectly.

### Scenario C — partial overlap

Wide store followed by narrow store at the same base. Inspect whether shortening occurred. Document the remaining bytes in a personal table.

### Scenario D — volatile/atomic

Repeat Scenario A with volatile or atomic stores. Expect no deletion. This scenario exists to burn the exclusion into memory.

### Scenario E — dead alloca

Local alloca, stores only, no escape. Expect stores gone. Add `escape(&x)` and watch them return.
