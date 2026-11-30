# Day 61 Extra: SelectionDAG deep dive

## Diagram

```text
   LLVM IR                     SelectionDAG

   %t = add i32 %a, %b         t0: i32 = add %a, %b
   store i32 %t, ptr %p              |
                               t1: ch = store t0, %p, chain0
                                              |
                                         chain edges
                                         order memory;
                                         data edges
                                         order values

        chain0 --> store --> chain1 --> load --> ...
                     \        /
                      data %t
```

A SelectionDAG is a graph for one basic block. Data edges carry values. Chain edges order memory and side effects: a store after another store is a chain, even when their values are independent. There is no loop in the DAG for one block; control flow between blocks is handled by the scheduler and by phi lowering, not by a cycle in this graph. `llc -view-dag-combine1-dags` draws it.

## 1. Building from IR

[SelectionDAGBuilder.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp) maintains a map from LLVM `Value*` to `SDValue`. Visiting `add` roughly:

1. Get SDValues for LHS/RHS (or CopyFromReg for live-ins).
2. `DAG.getNode(ISD::ADD, dl, VT, N0, N1)`.
3. Record the result for the IR instruction.

Calls, invokes, atomics, and VAArg are much heavier: they build call sequences with chains and often glue.

## 2. Multi-result nodes

`ISD::LOAD` yields:

- Result 0: loaded value.
- Result 1: outgoing chain.

`SDValue(LoadNode, 0)` vs `SDValue(LoadNode, 1)`—mixing them up is a classic bug when writing custom lowering.

## 3. TokenFactor

When multiple independent chains must merge (several loads after a call), `ISD::TokenFactor` combines chains into one. Legalization and scheduling understand TokenFactor as unordered parallel chains joining.

## 4. CopyFromReg / CopyToReg

Function arguments and phi-like block live-ins appear as `CopyFromReg` from virtual regs created for IR values. Returns and live-outs use `CopyToReg` into the return register VReg, chained to `RET`.

## 5. Dump format

`SelectionDAG::dump` prints something like:

```
t5: i32 = add t3, t4
t3: i32,ch = load ...(t0, t1)
```

Reading dumps fluently is the fastest way to debug ISel. `-debug-only=isel` prints DAGs at various stages (initial, after combine, after legalize—exact banners depend on revision).

## 6. Node lifecycle and RAUW

Legalization replaces nodes with `ReplaceAllUsesOfValueWith` / morph APIs. Stale SDValue handles after replacement are a footgun when writing target hooks—always use returned SDValues from helpers.

## 7. Target DAG nodes

After custom lowering, you will see `X86ISD::FTOL`, `X86ISD::CALL`, etc. These exist so TableGen patterns can match x86-specific trees that ISD alone cannot express cleanly.

## 8. SelectionDAGISel control flow

In [SelectionDAGISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp):

- `SelectAllBasicBlocks` — outer loop.
- Per block: build → combine/legalize sequence → `Select` → emit MI.
- `CannotYetSelect` — fatal error if an ISD node survives without a pattern.

FastISel may handle the block first and skip DAG building on success (Day 66).

## 9. vs ScheduleDAGSDNodes

Do not confuse SelectionDAG **construction** with the older **SDNode scheduler** (`ScheduleDAGSDNodes`) that orders nodes before MI emission on some paths. Modern targets often emit in approx source/topological order then rely on **MachineScheduler** pre-RA (Day 74). The SDNode scheduler still exists in-tree; know which your target’s pass config selects.

## 10. Practical study path

1. Dump DAG for a load+add+store block.
2. Trace chain edges only (ignore arithmetic).
3. Trace value edges only.
4. Find where CopyToReg feeds the return.
5. Proceed to type legalization dumps (Day 62).

<!-- expanded -->

## 11. Entry tokens and root

Each DAG has an entry node (`EntryToken` / similar) anchoring the initial chain. The DAG root is updated as stores/calls complete so nothing is DCE’d incorrectly. When lowering finishes a block, live-outs and the terminator are chained from the latest side-effecting root. If your custom pass builds a DAG fragment, failing to update the root loses stores.

## 12. Constant folding in getNode

`getNode` is not only CSE—it also folds trivial constants (add with 0, etc.) depending on opcode handlers. That means the builder may never materialize some IR instructions as distinct nodes if constant folding fires early. When correlating IR line-by-line to DAG dumps, allow for folded absences.

## 13. MemOperands and machine memory operands

Load/store SDNodes carry `MachineMemOperand` info (pointer info, size, alignment, AA info). This survives into MI and enables later AA-based scheduling. When creating loads in Custom lowering, attach proper MMOs; missing MMO info forces conservativeness later.

## 14. DBG_VALUE and debug uses

Debug uses must not keep values alive for codegen correctness, but they need SDValues to refer to. The builder emits debug materialization carefully so optimizing the DAG does not drop user-visible variables silently at -O0. Aggressive combines still can sink/kill locations—known tension.

## 15. Illegal types appear early on purpose

Right after building, the DAG may contain `i64` on a 32-bit target, `v3i32`, etc. That is OK until LegalizeTypes. Do not call `isOperationLegal` expectations too early. Teaching tip: dump *before* and *after* type legalization for the same function.

## 16. SelectionDAG vs MIR timeline

```
  IR
   → SelectionDAG (ISD)
   → legal / combined DAG
   → MachineSDNodes
   → MachineInstr in MBBs   ← stop-after=finalize-isel
   → SSA MIR passes
   → RA
   → asm
```

FastISel skips the middle for many instructions (Day 66). GlobalISel skips SelectionDAG entirely (Day 67).

## 17. Reading `ISDOpcodes.h` productively

Skim categories: arithmetic, FP, vector, memory, conversion, control (brcond), registration (Copy*), target hooks. You do not memorize every opcode—you learn where to look. Target opcodes live in `*ISelLowering.h` (`X86ISD` namespace).

Links:

- [ISDOpcodes.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/ISDOpcodes.h)
- [SelectionDAGISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp)

## 18. CSE hash key intuition

Nodes CSE if opcode, VT list, operands, and relevant flags match. Commutative ops may canonicalize operand order before hashing. Fast-math flags and load extension kinds participate—two loads differing only in extension type do not CSE.

## 19. Study drills

1. Dump chains-only for load/store/add block; redraw on paper.
2. Force `-fast-isel=0` at -O0 and compare dump size to FastISel.
3. Find one `X86ISD` node in a call-heavy function dump.
4. Break a program with a wrong chain in a toy Backend—observe miscompile (local experiment).
5. Proceed to Day 62 with the same IR sample; watch types change while opcodes remain.

## 20. Extended Q&A

**Q:** Can one SDNode have both chain and data users?  
**A:** Yes—loads do exactly that.

**Q:** Is SelectionDAG thread-safe across functions?  
**A:** One DAG per active ISel of a block; do not share across threads.

**Q:** Where does `SelectAllBasicBlocks` live?  
**A:** SelectionDAGISel.cpp.


## 21. Scheduling edges vs data edges (recap diagram)

```
   t0: ch = EntryToken
   t1: i32,ch = load t0, tAddr
   t2: i32 = add t1, tImm        ; data only
   t3: ch = store t2, tAddr, t1:1 ; uses data t2 + chain t1:1
```

Here `t2` can float relative to unrelated chains, but `t3` cannot precede `t1`. When reading dumps, annotate `:0` vs `:1` result numbers on multi-result nodes until it becomes muscle memory.

## 22. Target DAG combines before you get there

Even “initial” dumps may already show some target nodes if builder called target hooks (e.g. certain architectures lower some IR immediately). Interpret dumps in light of the target—not only generic ISD.

## 23. Checklist before Day 62

- [ ] Can explain SDValue
- [ ] Can spot chain vs glue in a dump
- [ ] Know SelectAllBasicBlocks exists
- [ ] Have run `-debug-only=isel` once successfully
- [ ] Know FastISel may skip DAG
