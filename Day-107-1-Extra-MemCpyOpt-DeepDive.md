# Day 107 Extra: MemCpyOpt — Deep Dive

Companion to [Day-107-0-MemCpyOpt.md](Day-107-0-MemCpyOpt.md). Examples: [Day-107-2-Extra-MemCpyOpt-Examples.md](Day-107-2-Extra-MemCpyOpt-Examples.md). Source: [MemCpyOptimizer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp).

## Diagram

```text
  MemCpyOptimizer.cpp (logical flow)

  run(Function)
       |
       +--> processStore / load-store pairs
       |         |
       |         v
       |    +------------------+
       |    | try forming      |
       |    | memcpy / memset  |
       |    +------------------+
       |
       +--> processMemCpy / MemSet
       |         |
       |         v
       |    +------------------+     dest dead?
       |    | elide / merge    |------yes----> erase memcpy
       |    +------------------+
       |
       +--> MemorySSA updater after each IR change
```

This **call-flow** diagram matches how to read the file: separate concerns for *forming* intrinsics from scalar memory ops and *simplifying* existing mem intrinsic calls. Every successful transform must keep MemorySSA consistent—the updater edges in the diagram are as important as the memcpy itself when debugging verifier failures after a custom patch.

## 1. Why the filename surprises people

Historical pass name `memcpyopt` vs file `MemCpyOptimizer.cpp`. Grep for `MemCpyOpt.cpp` fails; use the Optimizer spelling.

## 2. Formation legality

Must prove:

- Contiguous bytes
- Same copy direction (no destructive overlap → memcpy vs memmove)
- No intervening clobbers (MemorySSA)
- Non-volatile

Profitability may consider size thresholds.

## 3. Elimination legality

Destination not read before dead; source side effects still matter (memcpy from volatile is special). Unescaped alloca dest is the teaching case.

## 4. Memset combining

Two memsets of the same byte value into adjacent/overlapping regions can become one. Different values or alias uncertainty block merging.

## 5. Interaction with call slot optimization

Some copies exist only to feed a call by-value lowering. MemCpyOpt historically includes “call slot” style optimizations—read the file for current helper names; the idea is avoiding a temporary when the argument memory can be used directly.

## 6. AA dependence

Must-alias / no-alias decisions decide whether stores belong to one region. Opaque pointers make type-based AA weaker—rely more on underlying object + offsets (Day 102).

## 7. Debugging

```bash
opt -passes=memcpyopt -debug-only=memcpyopt -S f.ll
```

Confirm `DEBUG_TYPE` string in the cpp file if the debug flag fails.

## 8. Reading order

1. File header of MemCpyOptimizer.cpp.
2. Search for `memcpy` formation helper names.
3. Dead memcpy elimination path.
4. Tests under `llvm/test/Transforms/MemCpyOpt/`.
5. Examples.

## 9. Pipeline neighbors

Often near DSE, EarlyCSE, InstCombine. Running memcpyopt alone is best for study; -O2 interleaves related passes.

## 10. Scalable / weird targets

Size must be constant or known for many formations. Scalable vectors / opaque sizes limit transforms.

## 11. Common misreads of IR dumps

- Clang already emitted memcpy → memcpyopt “did nothing” on aggregate assign.
- SROA destroyed the aggregate → nothing to merge.
- `memmove` chosen when overlap possible.

## 12. Check yourself (deep)

**Q1.** Correct source filename?  
**A1.** `llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp`.

**Q2.** What analysis proves no intervening read?  
**A2.** MemorySSA (with AA).

**Q3.** memcpy vs memmove?  
**A3.** Overlap concerns; memmove allows overlap.

Continue with [Examples](Day-107-2-Extra-MemCpyOpt-Examples.md).

## 13. memmove territory

If src and dst may overlap, forming `memcpy` is wrong; `memmove` may be legal. AA uncertainty often forces the pass to leave scalar copies alone—better than a miscompile.

## 14. Size thresholds

Tiny copies may stay as loads/stores because codegen expands them better than a libcall. Huge copies almost always want the intrinsic. Observe thresholds experimentally rather than memorizing one number.

## 15. Practice

Take Example 2 from the examples file, change the second store destination to a may-alias pointer, and show formation failing.

## 16. noalias on memcpy args

`llvm.memcpy` often carries `noalias` on dest/src parameters meaning the regions do not overlap. Forming memcpy claims that property—wrong formation is a miscompile under overlap.

## 17. Byval / call slot

When a call passes an aggregate temporary, avoiding the temporary copy is a big win. Read the current call-slot helpers in MemCpyOptimizer.cpp when you specialize in this pass.

## 18. Summary paragraph

MemCpyOpt both creates and destroys memory intrinsics using MemorySSA+AA. Remember the real filename, the two directions (form/elide), and that Clang may already have emitted memcpy before the pass runs.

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
