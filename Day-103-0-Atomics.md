# Day 103: Atomics and the memory model

LLVM IR exposes atomics with **orderings**, **`AtomicRMW`**, **`cmpxchg`**, **`fence`**, and **`syncscope`**. **`volatile` is not atomic.** Conflicting atomic and non-atomic accesses are a **data race (UB)** in the LLVM memory model. Deep dive: [Day-103-1-Extra-Atomics-DeepDive.md](Day-103-1-Extra-Atomics-DeepDive.md). Examples: [Day-103-2-Extra-Atomics-Examples.md](Day-103-2-Extra-Atomics-Examples.md).

## Why

Multithreaded code needs a contract weaker than “all accesses are fully ordered” but stronger than “optimizer may tear and reorder freely.” IR atomics mirror C++/C11-style orders so mid-end and codegen can lower to target instructions (`lock`, `ldar`/`stlr`, etc.). Day 112 covers `AtomicExpandPass` in depth—today only know it exists for targets lacking native ops.

## Diagram

```text
Thread A                         Thread B
---------                        ---------
  store atomic ... release
         |
         |  happens-before
         |  (release-acquire sync)
         v
                              load atomic ... acquire
                              // sees A's writes before the release

Contrast — DATA RACE (no sync edge):

Thread A                         Thread B
---------                        ---------
  store i32 %v, ptr %p          load i32, ptr %p
  (non-atomic)                  (non-atomic)
         \                      /
          \---- conflict ------/
               NO happens-before arrow
               => data race => UB
```

The first picture is the release–acquire handshake: the release store synchronizes with the acquire load, building a happens-before edge so B cannot see a stale view of data A wrote *before* the release. The second picture is two plain accesses to the same location with no atomic ordering and no other sync—AA and LangRef treat that concurrent conflict as UB, so the optimizer may transform as if the race never happens. Volatile does not add the missing arrow.

## The idea

Orderings (weak → strong, informal):

| Ordering | Role |
|----------|------|
| `unordered` | Racy-tolerant weirdness (limited; not C++ `memory_order_relaxed`) |
| `monotonic` | ~ relaxed atomic |
| `acquire` | Load-side sync |
| `release` | Store-side sync |
| `acq_rel` | RMW both sides |
| `seq_cst` | Total order among seq_cst ops |

Ops: `load atomic`, `store atomic`, `atomicrmw`, `cmpxchg`, `fence`. Optional `syncscope("…")` restricts which agents sync (e.g. singlethread).

## Pipeline position and opt pass name

Semantics live in LangRef + [Atomics.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/Atomics.rst). Lowering: `AtomicExpandPass` ([AtomicExpandPass.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/AtomicExpandPass.cpp))—**Day 112**; mention only today.

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
# C11 _Atomic / std::atomic often becomes load atomic / store atomic
opt -passes=instcombine -S file.ll -o file.out.ll
```

## Core concepts

### Atomic vs volatile

- **Atomic:** concurrency + ordering.
- **Volatile:** “don’t delete / don’t invent,” hardware / setjmp-ish; **not** a race fix.

### Data races

If two accesses conflict (same location, at least one write), are not both atomic, and are not ordered by happens-before → UB. AA can assume races do not occur.

### RMW and cmpxchg

`atomicrmw add/sub/…` and `cmpxchg` provide read-modify-write. `cmpxchg` returns `{ ty, i1 }` (value, success). Ordering operands can differ for success/failure on cmpxchg (LangRef).

### Fences

Standalone `fence` inserts ordering without a location—used when sync is via other means or for codegen patterns.

### syncscope

Default system scope vs narrower scopes (GPU, singlethread). Wrong scope → missing synchronization.

## Algorithm

Mental model for reading concurrent IR:

1. List shared locations.
2. Mark each access atomic/non-atomic + ordering.
3. Find release/acquire (or seq_cst) pairs that could sync.
4. Without a sync edge, treat concurrent conflict as UB—optimizer may float loads, CSE, etc.
5. At codegen time (later day), expand unsupported widths/orders.

## Code map

| Piece | Link |
|-------|------|
| Atomics guide | [llvm/docs/Atomics.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/Atomics.rst) |
| LangRef memory model | [llvm/docs/LangRef.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.rst) |
| Atomic expand (preview) | [llvm/lib/CodeGen/AtomicExpandPass.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/AtomicExpandPass.cpp) |

## Worked example

```c
#include <stdatomic.h>
void publish(atomic_int *f, int *data, int v) {
  *data = v;
  atomic_store_explicit(f, 1, memory_order_release);
}
int consume(atomic_int *f, int *data) {
  while (atomic_load_explicit(f, memory_order_acquire) == 0)
    ;
  return *data;
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes pub.c -o pub.ll
grep -E 'atomic|store|load' pub.ll
```

Expect `store atomic … release` and `load atomic … acquire` on the flag; plain stores/loads on `*data` that become ordered via the sync edge.

## Hands-on

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes atom.c -o atom.ll
# Compare memory_order_relaxed vs acquire/release in IR
```

1. Write `atomicrmw add` IR by hand; verify.
2. Replace atomic flag with non-atomic `int`—recognize race UB.
3. Read Atomics.rst tables for orderings.

## Pitfalls

- Using `volatile` for threads.
- Mixing atomic and non-atomic on the same memory without sync.
- Assuming `monotonic` gives acquire semantics.
- Ignoring `syncscope`.
- Thinking IR `unordered` is C++ relaxed (it is not a 1:1 teaching synonym).
- Expanding atomics yourself today—wait for Day 112 / AtomicExpand.

## Neighbors

- **Day 101 poison** — separate from races; races are UB.
- **AA** — race freedom assumptions.
- **Day 112 AtomicExpand** — lowering.
- **Fences in codegen** — target barriers.

## Check yourself

**Q1.** List the IR orderings.  
**A1.** unordered, monotonic, acquire, release, acq_rel, seq_cst.

**Q2.** Is volatile atomic?  
**A2.** No.

**Q3.** Atomic vs non-atomic conflicting concurrent access?  
**A3.** Data race → UB.

**Q4.** What syncs a producer/consumer flag pattern?  
**A4.** release store + acquire load (or stronger).

**Q5.** Docs file for atomics?  
**A5.** `llvm/docs/Atomics.rst`.

**Q6.** RMW instruction name?  
**A6.** `atomicrmw`.

**Q7.** What is `syncscope`?  
**A7.** Restricts which threads/agents participate in synchronization.

**Q8.** AtomicExpandPass role?  
**A8.** Lower/expand atomics for targets (Day 112).

Extras: [DeepDive](Day-103-1-Extra-Atomics-DeepDive.md) · [Examples](Day-103-2-Extra-Atomics-Examples.md).

## Extra study notes (length)

### Ordering ladder (study mnemonic)

- **monotonic:** atomicity without sync
- **acquire:** lock-take / consume-side sync
- **release:** lock-release / publish-side sync
- **acq_rel:** RMW combine
- **seq_cst:** stronger total order (costly on some targets)

### AA one-liner

Race freedom is an assumption, not something AA “checks.” If you write racy IR, “optimizations broke my threads” is still on the program.

### cmpxchg return value

Always remember the pair: old value and success bit. Retry loops use both. Lowering may expand to LL/SC (Day 112) even when IR looks like one instruction.

### Practice drill

Transcribe a C11 acquire/release publish example to IR by hand, then compare to Clang’s output. Label the happens-before edge on paper matching the main diagram.

## Reading checklist before codegen day

1. Can you name all six orderings without looking?
2. Can you draw the release/acquire arrow for a flag+payload publish?
3. Can you explain why `volatile int` is not a mutex?
4. Do you know where AtomicExpand lives for Day 112?

If yes, you are ready to leave IR semantics and study lowering.

### IR opcode drill

Write from memory (then verify):

```llvm
%old = atomicrmw add ptr %p, i32 1 acquire
%pair = cmpxchg ptr %p, i32 %exp, i32 %new seq_cst seq_cst
fence release
```

### Module flags / target notes

Some targets lower seq_cst very expensively; mid-end should still preserve the IR ordering even if you “know” a weaker order would work on one CPU—portability is the point of IR atomics.
