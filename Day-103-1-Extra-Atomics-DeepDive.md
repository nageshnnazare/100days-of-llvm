# Day 103 Extra: Atomics — Deep Dive

Companion to [Day-103-0-Atomics.md](Day-103-0-Atomics.md). Examples: [Day-103-2-Extra-Atomics-Examples.md](Day-103-2-Extra-Atomics-Examples.md). Docs: [Atomics.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/Atomics.rst).

## Diagram

```text
  IR instruction                 Mid-end view              Codegen (later)
  --------------                 ------------              ---------------
  load atomic acquire  ----->  may not hoist above    -->  LDAR / lock xchg /
                               release sync partner         fence+load, etc.

  atomicrmw acq_rel   ----->  RMW as single atomic   -->  AtomicExpand?
                               location access              libcalls / LL/SC

  fence seq_cst       ----->  order surrounding       -->  MFENCE / DMB …
                               atomics without addr

  Call flow for lowering (preview of Day 112):

  CodeGenPrepare / SelectionDAG
           |
           v
  +---------------------+
  | AtomicExpandPass    |  (llvm/lib/CodeGen/AtomicExpandPass.cpp)
  +----------+----------+
             |
             +--> expand cmpxchg width
             +--> insert LL/SC loops
             +--> replace with __atomic_* libcalls
```

This deep-dive diagram is a **pipeline / call-flow** picture: IR carries portability; mid-end respects ordering constraints when moving memory ops; AtomicExpand (Day 112) rewrites what the target cannot do natively. Studying atomics only as C++ `memory_order` enums without this split leads to confusion when IR still shows `atomicrmw` but assembly shows a libcall.

## 1. Happens-before in LLVM’s model

LLVM’s model is aligned with C++ for teaching purposes: acquire/release create synchronizes-with edges; happens-before is the transitive closure with program order. Seq_cst adds a global total order over seq_cst operations. Read LangRef’s memory model section alongside Atomics.rst—do not rely on blog posts alone.

## 2. Monotonic vs unordered

- **monotonic:** atomic, no tearing, no “out of thin air” weirdness beyond relaxed-style limits; no acquire/release.
- **unordered:** even weaker, historically for racy Java-like bit patterns; rarely what you want from C frontends.

Frontends for C11 typically emit `monotonic` for `memory_order_relaxed`.

## 3. cmpxchg details

```llvm
%pair = cmpxchg ptr %p, i32 %expected, i32 %new acquire monotonic
%old = extractvalue { i32, i1 } %pair, 0
%ok  = extractvalue { i32, i1 } %pair, 1
```

Success and failure orderings are separate operands. Failure ordering cannot be stronger than success in illegal combinations—verifier / LangRef enforce constraints.

## 4. atomicrmw ops

Common binops: `xchg`, `add`, `sub`, `and`, `nand`, `or`, `xor`, `max`, `min`, `umax`, `umin`, float variants on some targets. Ordering applies to the RMW as a whole (`acq_rel` common).

## 5. Alias analysis implications

AA assumes the program is free of data races and language UB. Therefore:

- A non-atomic load can be CSE’d across a call if AA says no write—even if another thread “might” write—because that race would be UB.
- Atomic accesses restrict movement across other atomics per ordering rules.

## 6. Singlethread syncscope

`syncscope("singlethread")` means only signal handlers / same thread agents sync—useful for some runtime patterns. Cross-thread sync requires the default (system) scope.

## 7. Volatile atomics

IR allows `load atomic volatile`—volatile and atomic are orthogonal modifiers. Volatile prevents certain deletions; atomic provides concurrency semantics. Still not a substitute for correct orderings.

## 8. Pointer atomics and provenance

Atomic ops on pointers exist; casting and provenance rules still matter for AA. Prefer documented IR patterns from Clang over inventing `ptrtoint` atomic sequences.

## 9. Interaction with poison

Atomic loads can return poison if stored poison; orderings do not “wash” poison into defined bits. Freeze still matters when feeding control.

## 10. Frontend mapping cheat sheet

| C/C++ | Typical IR |
|-------|------------|
| `memory_order_relaxed` | monotonic |
| `memory_order_acquire` | acquire |
| `memory_order_release` | release |
| `memory_order_acq_rel` | acq_rel |
| `memory_order_seq_cst` | seq_cst |

Verify with Clang on your version; attributes and metadata may accompany libcalls when IR atomics are not used.

## 11. Reading order

1. Atomics.rst intro + ordering table.
2. LangRef `load atomic` / `store atomic` / `fence`.
3. One Clang C11 example to IR.
4. Skim AtomicExpandPass file header for Day 112.
5. Examples.

## 12. Miscompile patterns to watch

- Hoisting a non-atomic load of payload above an acquire load of a flag.
- Sinking a release store below later payload stores (breaks publish).
- Treating two non-atomic accesses as synchronized by nearby atomics on **different** locations without a real dependency / fence pattern.

## 13. Check yourself (deep)

**Q1.** Can failure ordering on cmpxchg be seq_cst while success is monotonic?  
**A1.** No—LangRef constrains failure ≤ success (check current rules).

**Q2.** Does a fence alone make two non-atomic races defined?  
**A2.** Only if the fence participates in a real synchronizes-with story between the threads’ atomic ops; fences are not magic race erasers for plain conflicting accesses alone without the rest of the model.

**Q3.** Where is AtomicExpandPass?  
**A3.** `llvm/lib/CodeGen/AtomicExpandPass.cpp` (Day 112).

Continue with [Examples](Day-103-2-Extra-Atomics-Examples.md).

## 14. Expand vs mid-end (boundary)

Until AtomicExpand runs, mid-end should treat `atomicrmw` as an atomic unit: do not replace it with load/op/store. After expand, you may see loops and cmpxchg sequences—those are target-shaped and must preserve the original ordering.

## 15. Teaching example: mutex mental model

- Lock acquire ≈ atomic load/RMW with **acquire**
- Unlock ≈ store **release**
- Payload accesses sit between them in program order

If you invert acquire/release on the lock, you get the classic “mutex that does not protect” bug—even if every access is atomic.

## 16. Practice questions

1. Why is a fence alone not a data-race eraser for two plain `store`/`load` pairs on another thread?
2. When would you use `syncscope("singlethread")`?
3. What IR ordering matches C++ `memory_order_relaxed` in common Clang output?

## 17. Load/store atomic syntax

```llvm
%v = load atomic i32, ptr %p acquire, align 4
store atomic i32 %v, ptr %q release, align 4
```

Align is still required for correctness/performance discussions; undersized align may expand poorly.

## 18. RMW list to memorize

`xchg`, `add`, `sub`, `and`, `or`, `xor`, `nand`, min/max family. Float RMWs exist on some targets—verify LangRef for your version.

## 19. Summary paragraph

Atomics in LLVM are first-class IR, not merely a codegen detail. Mid-end correctness depends on treating races as UB and honoring orderings when moving memory operations. AtomicExpand (Day 112) is the bridge to targets, not a replacement for understanding IR.
