# Day 61: SelectionDAG intro

SelectionDAG is LLVM’s classic per-basic-block intermediate for instruction selection: a DAG of `SDNode`s with data edges, a **chain** for side effects, and occasional **glue** for adjacency. Builder code walks IR; later legalize/combine/select morph the DAG into `MachineSDNode`s. Extras: [Day-61-1-Extra-SelectionDAG-DeepDive.md](Day-61-1-Extra-SelectionDAG-DeepDive.md), [Day-61-2-Extra-SelectionDAG-Examples.md](Day-61-2-Extra-SelectionDAG-Examples.md).

## Why this exists

Machine instructions are target-specific, constrained, and two-address on many ISAs. Lowering each IR instruction in isolation (FastISel) is fast but weak. A DAG lets codegen:

- CSE identical expressions (`SelectionDAG::getNode`).
- Reorder side-effect-free ops.
- Run legalization and combines before committing to opcodes.
- Pattern-match multi-node trees into one MachineInstr (addressing modes, madd, etc.).

GlobalISel (Days 67+) is the newer whole-function GMIR path; SelectionDAG remains dominant for optimized x86 and many targets.

## Diagram

```
  IR basic block
       │ SelectionDAGBuilder
       ▼
  SelectionDAG  (ISD::ADD, ISD::LOAD, …)
       │ LegalizeTypes → DAGCombine → LegalizeDAG → DAGCombine
       ▼
  legal DAG
       │ SelectionDAGISel::Select / TableGen matcher
       ▼
  MachineSDNodes → Emit to MachineInstrs → FinalizeISel
```

One SelectionDAG is built **per basic block** (roughly); `SelectionDAGISel` processes blocks via `SelectAllBasicBlocks`.

## Where in the codegen pipeline

After IR opts, inside `llc` (order from [TargetPassConfig.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetPassConfig.cpp)—target-dependent):

SelectionDAGBuilder → LegalizeTypes → DAGCombine → LegalizeDAG → DAGCombine → Instruction Selection → Finalize ISel → (TwoAddress / …)

| Item | Value |
|------|--------|
| Builder | [SelectionDAGBuilder.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp) |
| ISel driver | [SelectionDAGISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp) — `SelectAllBasicBlocks` |
| Debug | `-debug-only=isel` (textual); Graphviz views like `-view-dag-combine1-dags` need a viewer—prefer textual dumps |
| Stop | `llc -stop-after=finalize-isel -simplify-mir` |

```bash
llc input.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -stop-after=finalize-isel -debug-only=isel -o /dev/null
```

## Core concepts

### SDNode and SDValue

- **SDNode**: opcode + operands + result VT list.
- **SDValue**: `(SDNode *, result number)`—nodes can have multiple results (e.g. load returns value + chain).

### Chain (`MVT::Other`)

Loads, stores, calls, and other side-effecting nodes take/return a chain token so the scheduler/legalizer preserve memory order without true data dependence on the loaded value alone.

### Glue

Glue edges force two nodes to be scheduled adjacent (classic use: copy arguments into physregs then CALL). Prefer chain when possible; glue is the stronger “must stick together” constraint.

### Target-independent ISD opcodes

Initial DAG uses `ISD::ADD`, `ISD::LOAD`, `ISD::CopyFromReg`, etc. Targets introduce `X86ISD::*` during custom lowering.

### CSE via `getNode`

`DAG.getNode(ISD::ADD, DL, VT, A, B)` returns an existing node if an identical one exists—SelectionDAG is a real DAG, not only a tree.

## Algorithm

1. `SelectionDAGISel::SelectAllBasicBlocks` iterates blocks.
2. For each block, SelectionDAGBuilder visits IR instructions (`visitAdd`, `visitLoad`, …), producing SDValues in a map.
3. Emit a DAG root (chain) for the block’s terminator / copies out live values.
4. Run combines + legalization (separate days).
5. `Select` replaces ISD nodes with MachineSDNodes; emit MachineInstrs; `FinalizeISel`.

## Code map

1. [SelectionDAGBuilder.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/SelectionDAGBuilder.cpp)
2. [SelectionDAG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/SelectionDAG.cpp) / [SelectionDAG.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/SelectionDAG.h) — `getNode`, `dump`
3. [SelectionDAGISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp) — `SelectAllBasicBlocks`
4. [ISDOpcodes.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/CodeGen/ISDOpcodes.h)

## Worked example

```llvm
define i32 @add(i32 %x, i32 %y) {
  %r = add i32 %x, %y
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=isel -o /dev/null
llc add.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -stop-after=finalize-isel -simplify-mir -o -
```

**Expected debug:** CopyFromReg for args, `add` ISD node, CopyToReg / RET sequence. **MIR:** something like `ADD32rr` or LEA after selection/combine—not the VR ISD dump.

## Reading order

1. This note’s chain vs glue.
2. `visitAdd` / `visitLoad` in SelectionDAGBuilder.cpp.
3. `SelectionDAG::dump` output via `-debug-only=isel`.
4. Days 62–65 in order (legalize types, ops, combine, ISel).

## Hands-on

```bash
cat > sd.ll <<'EOF'
define i32 @f(ptr %p, i32 %x) {
  %v = load i32, ptr %p, align 4
  %r = add i32 %v, %x
  store i32 %r, ptr %p, align 4
  ret i32 %r
}
EOF
llc sd.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=isel -o /dev/null
```

Find LOAD/STORE chains and the ADD hanging off the load value.

## Pitfalls

- **Thinking the DAG is whole-function:** it is block-oriented (phis lowered via copies from predecessor values).
- **Ignoring chain:** reordering loads/stores without chain is wrong.
- **Graphviz-only debugging:** `-view-*-dags` needs Graphviz; use `-debug-only=isel`.
- **Confusing with GMIR:** `G_ADD` is GlobalISel, not SelectionDAG.

## Neighbors

- **Day 59/62/63** — legalization on this DAG.
- **Day 64 DAGCombiner** — folds on SDNodes.
- **Day 65 ISel** — patterns → MachineInstrs.
- **Day 66 FastISel** — skips the DAG for speed.
- **Day 67 GlobalISel** — alternative.

## Check yourself

1. **Q:** What is an SDValue?  
   **A:** An SDNode pointer plus a result index.

2. **Q:** What type is the chain?  
   **A:** `MVT::Other`.

3. **Q:** Why glue?  
   **A:** Force adjacency (e.g. call sequence).

4. **Q:** Entry that selects all blocks?  
   **A:** `SelectionDAGISel::SelectAllBasicBlocks`.

5. **Q:** Does `getNode` CSE?  
   **A:** Yes—identical nodes are merged.

6. **Q:** Preferred debug flag?  
   **A:** `-debug-only=isel`.

<!-- expanded -->

## Chain discipline with a concrete mental model

Think of the chain as a **timeline of side effects**, separate from the dataflow graph:

```
  EntryToken (ch)
      │
      ▼
  load  → (val0, ch1)
      │           │
      │           ▼
      │         store(val0+1) → ch2
      ▼
     add uses val0 only (no chain)
```

The `add` may be scheduled anywhere that respects data deps on `val0`, but the `store` must stay after the `load` on the chain. `TokenFactor` merges independent chains (e.g. two non-aliasing loads after a call) so a later store can depend on “both loads done.”

When writing target lowering, every new memory node must take an incoming chain and produce an outgoing chain; forgetting to thread the chain is a heisenbug (wrong store order under stress).

## Glue vs chain: when to use which

| Mechanism | Strength | Typical use |
|-----------|----------|-------------|
| Chain | Memory / side-effect order | loads, stores, calls, inline asm |
| Glue | Must be adjacent in schedule | copy-to-physreg then CALL |

Glue is intentionally infectious and hostile to scheduling freedom. Prefer chain. If you see long glue strings in dumps, you are looking at a call sequence or similarly sticky lowering.

## Debug banners worth recognizing

With `-debug-only=isel`, SelectionDAGISel prints DAGs at named stages. Exact strings vary by revision, but you will commonly see variants of:

- Initial selection DAG
- Optimized / combined DAG
- Type-legalized DAG
- Legalized DAG

Pair with Graphviz only when needed:

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -view-dag-combine1-dags -o /dev/null
```

That requires a viewer (`dot`); for study notes, textual dumps scale better.

## Phi lowering intuition

SelectionDAG is per-block. SSA phis become:

1. In predecessor blocks: `CopyToReg` of the incoming value into a VReg assigned to the phi.
2. In the successor: `CopyFromReg` of that VReg.

So “phi” does not appear as `ISD::PHI` in the classic builder path the way you might expect from IR—copies implement SSA across block boundaries. Knowing this prevents searching dumps for a phi node that was never built.

## IR values → SDValue map

`SelectionDAGBuilder`’s map is the backbone. Constants become `ConstantSDNode`s; arguments become `CopyFromReg`; instructions become ISD nodes. Undef becomes `UNDEF`. Poison handling has evolved—when debugging, check how your revision maps poison vs undef in the builder.

## Opaque pointers in the DAG

Loads/stores carry the memory VT on the node (`ISD::LOAD` with result VT), not on a typed pointer IR operand. Address is an integer/pointer SDValue (`i64`/`i32`/`p0` depending on DataLayout). This matches opaque `ptr` in IR: element type lives on the load/store, not the pointer type.

## Extended worked example: call + glue

```llvm
declare i32 @callee(i32)
define i32 @caller(i32 %x) {
  %r = call i32 @callee(i32 %x)
  ret i32 %r
}
```

```bash
llc caller.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=isel -o /dev/null
```

**Expected:** Argument copy into the ABI register, a call node (often target `X86ISD::CALL` after lowering), return value `CopyFromReg`, chained/glued appropriately. Compare the dump to a pure add to see how much heavier calls are.

## More pitfalls

- **RAUW after free:** holding raw `SDNode*` across legalize without updating is undefined in practice—use `SDValue` from APIs.
- **Assuming topological print order is schedule order:** dump order is not final MI order.
- **Mixing DebugLoc:** missing locations hurt `-O0` debugging; builder usually propagates IR DebugLocs—preserve them in custom lowers.
- **Target hooks fire mid-pipeline:** Custom lowering during legalize inserts `X86ISD` nodes; do not expect a pure ISD DAG at ISel.

## Extended check yourself

7. **Q:** What merges independent chains?  
   **A:** `ISD::TokenFactor`.

8. **Q:** How do phis appear across blocks?  
   **A:** `CopyToReg` / `CopyFromReg` pairs, not a single DAG-wide phi.

9. **Q:** Where is `getNode` implemented?  
   **A:** [SelectionDAG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/SelectionDAG.cpp).

10. **Q:** Name the builder file.  
    **A:** SelectionDAGBuilder.cpp.

11. **Q:** What fatal error means ISel missed a node?  
    **A:** `CannotYetSelect`.
