# Day 63 Extra: LegalizeDAG deep dive

## Diagram

```text
   a legal type can still have an illegal op

   i32 = sdiv a, b          target has no divide

   LegalizeDAG expands it:

   call __divsi3(a, b)      a compiler-rt helper
        or a short inline sequence

   i32 = ctpop x            target has POPCNT?
        yes -> one machine op later
        no  -> expand to shifts and masks
```

Operation legalization runs after types are legal. `TargetLowering` marks each opcode as Legal, Promote, Expand, or Custom. Expand replaces the node with a sequence of simpler nodes or a library call. Custom hands the node to target code. Legal means instruction selection is allowed to see it as-is.

## 1. Action table construction

Targets call `setOperationAction(ISD::FOO, MVT::i32, Expand)` extensively in their TargetLowering constructor. Subtarget features gate many entries (`if (Subtarget.hasPOPCNT()) setOperationAction(CTPOP, …, Legal)`).

When reading X86ISelLowering.cpp, search `setOperationAction` for the opcode of interest rather than reading linearly.

## 2. ExpandNode

LegalizeDAG’s expand path is a large switch: expand divide, expand mulhu, expand funnel shifts, expand abs, etc. Many expands call into TargetLowering virtuals when the generic sequence needs target preferences (e.g. how to materialize constants).

## 3. Custom lowering contract

`LowerOperation(SDValue Op, SelectionDAG &DAG)` returns the replacement SDValue (or the original if it declines). Must:

- Preserve chains for memory/side effects.
- Produce legal types (types already legalized).
- Not leave illegal ops behind without further legalization (may create nodes that need another round).

## 4. Libcalls

`makeLibCall` / related helpers build call DAGs. RuntimeLibcalls.def (or successor tables) maps `RTLIB::SDIV_I64` → `__divdi3`. Soften-float type legalization and op-level libcalls share this naming infrastructure.

## 5. Atomic and specialized ops

Atomics are frequently Custom: x86 lowers to locked RMWs or cmpxchg loops; ARM to LDREX/STREX patterns. Debugging atomics with `-debug-only=legalize-dag` shows the expansion explosion—expect large DAGs.

## 6. Vector path handoff

If a node is a vector op, LegalizeVectorOps may handle it before/alongside general LegalizeDAG logic. When an expand looks “missing” in LegalizeDAG.cpp, check LegalizeVectorOps.cpp.

## 7. Failure modes

If an op remains illegal and unexpandable, ISel hits `CannotYetSelect`. That usually means a missing `setOperationAction` or incomplete Custom lowering for a new intrinsic.

## 8. Strict FP

Constrained FP intrinsics lower to strict SDNodes with chain edges; legality differs from non-strict `fadd`. Do not assume classic expands apply unchanged.

## 9. Study exercise

Pick `ISD::SHL` with vector VT and scalar amount on X86—trace whether it is Legal, Custom, or Expand for `v4i32`, then find the lowering or pattern.

## 10. Next

DAGCombiner will try to simplify whatever Expand emitted (Day 64), then TableGen matches the leftovers (Day 65).

<!-- expanded -->

## 11. Reading setOperationAction at scale

X86ISelLowering.cpp’s constructor is enormous. Strategy:

1. `rg setOperationAction.*CTPOP` (or your opcode) in the target directory.
2. Note surrounding `if (Subtarget.hasXYZ())` guards.
3. Jump to `LowerOperation` / `ReplaceNodeResults` cases for Custom.
4. Only then read ExpandNode in LegalizeDAG.cpp if action is Expand.

This beats linear reading.

## 12. ReplaceNodeResults vs LowerOperation

Some Custom paths use `ReplaceNodeResults` when multi-result nodes need coordinated replacement. Others use `LowerOperation` for single SDValue results. Knowing which hook your opcode uses avoids “why isn’t my LowerOperation called?” confusion.

## 13. Atomic expansion patterns

Atomics often expand to loops:

- x86: `lock` RMWs, `cmpxchg` loops for wide/weak cases.
- ARM/AArch64: LL/SC style sequences or exclusive monitors.

Debugging atomics: start from IR `load atomic` / `cmpxchg`, dump legalize-dag, then inspect MIR. Expect large DAGs—normal.

## 14. Promoting operations

Op Promote means “do this at a wider legal VT,” similar in spirit to type promote but keyed off opcode legality. Example sketch: an op illegal at `i16` but legal at `i32` extends inputs, operates, truncates. Distinct from type legalization’s promote of *all* values of that VT.

## 15. Target hooks inside Expand

Generic Expand sometimes asks TLI: preferred sequence for absolute value, how to materialize `-1`, whether to use shifts vs mul, etc. So Expand is not 100% target-agnostic—hooks customize portable skeletons.

## 16. Failure: CannotYetSelect archaeology

```
Cannot select: tN: i32 = ..., ...
```

Checklist:

1. `getOperationAction` for that opcode/VT → should not be Expand unfinished.
2. Custom lower missing case.
3. Combine created weird node (bitcast chains).
4. Subtarget feature turned off the only Legal pattern.

Fix at legalize/lower time; do not only add a MIR peephole.

## 17. Strict FP ops

Strict SDNodes (`STRICT_FADD`, etc.) include chain operands. Their legality tables differ; some expands illegal for strict because they speculate. Study strict separately from classic ISD FP.

## 18. Libcall ABI mismatches

Symptoms: correct ISel, wrong runtime results. Causes: wrong RTLIB mapping, wrong CC, wrong soft-float attribute set. Validate with a single `fdiv` soft-float lit test pattern from `llvm/test/CodeGen`.

## 19. Study exercises

1. Trace `ISD::ABS` action on x86_64 for `i32` and `v4i32`.
2. Diff LegalizeDAG Expand for `CTTZ` vs X86 Custom when BMI available.
3. Write IR for `llvm.ctlz` with `is_zero_undef` true/false; observe lowering differences.
4. Find one `makeLibCall` use site and name the RTLIB enum.

## 20. Code map links

- [LegalizeDAG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeDAG.cpp)
- [LegalizeVectorOps.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorOps.cpp)
- [X86ISelLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86ISelLowering.cpp)

## 21. Extended Q&A

**Q:** Does LegalizeDAG run under pure GlobalISel?  
**A:** No—GISel has its own Legalizer.

**Q:** What debug type?  
**A:** `legalize-dag`.

**Q:** Relation to Day 64?  
**A:** Combiner cleans Expand output; may need LegalOperations discipline.


## 22. End-to-end narrative for CTPOP

1. IR `llvm.ctpop.i32`.
2. Builder → `ISD::CTPOP`.
3. Types legal (`i32`).
4. LegalizeDAG: Legal if POPCNT else Expand SWAR.
5. Combine may simplify expand debris.
6. ISel: `POPCNT32r` or integer ALU sequence.

## 23. More study prompts

- Where is `ExpandNode` switch?
- Which RTLIB enum for `sdiv i64` soft?
- How does vector sdiv reach LegalizeVectorOps?

## 24. Mini checklist

- [ ] rg setOperationAction for CTPOP on X86
- [ ] Ran ±popcnt experiment
- [ ] Explained Custom contract
- [ ] Named legalize-dag debug type


## 25. Glue reminder after Custom calls

Custom call lowering reintroduces glue; combiner and ISel must preserve adjacency. If you Custom-lower a new node that produces flags/glue, document the glue protocol next to the lowering—future you will thank present you.

## 26. One-liner

Op legality is per `(opcode, VT)` row—never assume `i32` policy equals `i64` or `v4i32`.
