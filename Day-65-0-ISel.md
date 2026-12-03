# Day 65: Instruction selection (SelectionDAG ISel)

Instruction selection matches legal SDNodes against TableGen patterns, morphing them into `MachineSDNode`s / MachineInstrs. On x86, patterns in `X86InstrInfo.td` generate `X86GenDAGISel.inc`; `SelectionDAGISel::SelectCode` drives matching. Extras: [Day-65-1-Extra-ISel-DeepDive.md](Day-65-1-Extra-ISel-DeepDive.md), [Day-65-2-Extra-ISel-Examples.md](Day-65-2-Extra-ISel-Examples.md).

## Why this exists

The DAG still speaks ISD / X86ISD. The machine speaks `ADD32rr`, `MOV32rm`, with register classes and operand constraints. ISel is the translation: pattern match trees (including `ComplexPattern` addressing modes) and emit opcodes.

## Diagram

```text
   SelectionDAG node          TableGen pattern

   (set GR32:$dst,            def ADD32rr :
     (add GR32:$src1,           [(set GR32:$dst,
           GR32:$src2))              (add GR32:$src1, GR32:$src2))]

   matcher walks the DAG,
   binds $src1 and $src2,
   emits one MachineInstr:

       ADD32rr %dst, %src1, %src2
```

Instruction selection matches DAG fragments against patterns written in TableGen. A match binds operands and emits one or more machine instructions. The matcher runs after legalization, so it only sees types and opcodes the target claimed were legal. A node with no pattern is a compile-time failure, not a silent scalarization.

## The idea

```
  (add GR32:$src1, GR32:$src2) → (ADD32rr GR32:$src1, GR32:$src2)
```

`MorphNodeTo` replaces the ISD node with a machine node. Unmatched nodes → `CannotYetSelect` (fatal).

## Where in the codegen pipeline

… LegalizeDAG → DAGCombine → **Instruction Selection** → **FinalizeISel** → TwoAddress / …

| Item | Value |
|------|--------|
| Driver | [SelectionDAGISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp) |
| Patterns | [X86InstrInfo.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86InstrInfo.td) (+ included .td files) |
| Generated | `X86GenDAGISel.inc` (build dir) |
| Debug | `-debug-only=isel` |
| Stop | `-stop-after=finalize-isel` |

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=isel -stop-after=finalize-isel -simplify-mir -o -
```

## Core concepts

### TableGen `Pat` / patterns

Patterns bind DAG structure to instruction defs. Fragments factor repeated subtrees. `ComplexPattern` (e.g. x86 `addr`) matches memory addressing modes as custom C++ predicates/emitters.

### SelectCode / matcher table

The generated matcher is a state machine over opcodes/operands—not something you edit by hand. Rebuild after .td changes.

### MorphNodeTo

Swaps the SDNode in place into a machine opcode while updating uses. Constraints (register classes) attach here.

### FinalizeISel

Post-selection cleanup hooks / target finalize before the pure machine pipeline.

## Algorithm

1. Walk DAG nodes in suitable order (often leaving loads/stores carefully ordered).
2. For each ISD node, run matcher; emit MachineSDNode.
3. Emit MachineInstrs into the MBB.
4. FinalizeISel; free the DAG.

## Code map

1. SelectionDAGISel.cpp — `Select`, `SelectCode`, `CannotYetSelect`
2. X86InstrInfo.td — patterns
3. X86ISelDAGToDAG.cpp — target Select overrides / complex patterns
4. Generated X86GenDAGISel.inc

## Worked example

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -stop-after=finalize-isel -simplify-mir -o -
```

**Expected MIR:** `ADD32rr` (or LEA) defining a vreg from two GR32 inputs—not an `ISD::ADD` printout.

Conceptual .td (illustrative, not a paste from a specific line):

```tablegen
def : Pat<(add GR32:$src1, GR32:$src2),
          (ADD32rr GR32:$src1, GR32:$src2)>;
```

## Reading order

1. A small `Pat` in X86Instr*.td.
2. `Select` in SelectionDAGISel.cpp.
3. One `ComplexPattern` for `addr`.
4. Day 66 FastISel contrast; Day 69 MIR reading.

## Hands-on

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=isel -o /dev/null 2>&1 | rg -i 'morphed|selecting|ADD32'
```

## Pitfalls

- **Editing GenDAGISel.inc:** always edit .td.
- **Illegal nodes at ISel:** fix legalize/combine, don’t paper over in patterns only.
- **Pattern priority surprises:** more specific patterns must win—TableGen ordering/complexity rules matter.
- **CannotYetSelect:** missing pattern or incomplete custom lower.

## Neighbors

Day 61–64 DAG pipeline · Day 66 FastISel · Day 67 GlobalISel · Day 69 MIR · Day 70 TwoAddress.

## Check yourself

1. **Q:** Generated matcher file? **A:** `X86GenDAGISel.inc` (for x86).
2. **Q:** What replaces an SDNode with a machine opcode? **A:** `MorphNodeTo` (and related select emit paths).
3. **Q:** What if nothing matches? **A:** `CannotYetSelect`.
4. **Q:** What is `ComplexPattern` used for on x86? **A:** Addressing modes (`addr`), among others.
5. **Q:** Debug flag? **A:** `isel`.
6. **Q:** Stop after selection? **A:** `-stop-after=finalize-isel`.

<!-- expanded -->

## Matcher mechanics (conceptual)

TableGen builds a decision procedure: given the root opcode of an SDNode, probe operands, recurse into children, test predicates (`HasAVX`, immediate ranges, addressing-mode ComplexPatterns), then emit a MorphNodeTo/EmitNode action. You do not hand-maintain the state machine—you maintain `.td` patterns and regenerate `*GenDAGISel.inc`.

When two patterns overlap, complexity / order rules decide the winner. Symptoms of bad priority: always getting a generic `ADD32rr` when `ADD32rm` should match, or the reverse.

## ComplexPattern: addressing modes

On x86, memory operands are not “GEP nodes at ISel time”—they are matched as address trees:

```
  base + index*scale + disp
```

Implemented in C++ as a ComplexPattern (see [X86ISelDAGToDAG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86ISelDAGToDAG.cpp)). That is why load+add becomes `addl mem, %reg` in one MI: the matcher consumes both the load address tree and the add.

## Select vs SelectCode

- Target `Select(SDNode *)` may special-case awkward nodes.
- Otherwise `SelectCode` runs the generated matcher.
- Failure → `CannotYetSelect` with node dump.

Custom Select cases should be rare; prefer `.td` for maintainability.

## FinalizeISel

After all nodes in a block become machine nodes and MIs are emitted, FinalizeISel hooks run. Pseudos that must die before RA get expanded here or in nearby expand-pseudo passes. `-stop-after=finalize-isel` is the first MIR you should trust as “selected.”

## Worked example: ADD32rm pattern shape

```llvm
define i32 @addrm(ptr %p, i32 %b) {
  %a = load i32, ptr %p, align 4
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc addrm.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -stop-after=finalize-isel -simplify-mir -o -
llc addrm.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected MIR:** something like `ADD32rm` with a memory operand; asm `addl (...), %…`. If you see separate `MOV32rm` + `ADD32rr`, a fold failed (aliasing, volatile, or combine/ISel shape)—still correct.

## Feature predicates and pattern variants

SSE vs AVX vs AVX-512 often duplicate patterns with different predicates and opcodes (`addps` vs `vaddps`). The DAG ISD node is the same (`fadd`); selected MI changes. Always pin `-mattr`/`-mcpu` in experiments.

## Debugging CannotYetSelect

1. Read the dumped SDNode opcode + VT.
2. Confirm legalize ran (`-debug-only=legalize-dag`).
3. Search `.td` for a `Pat` involving that opcode.
4. Check subtarget features required by the pattern.
5. Inspect post-combine DAG for unexpected casts/shuffles.

## Opaque pointers reminder

ISel patterns care about memory VT and address SDValues, not IR pointer element types. Migrating tests to opaque `ptr` should not change matchers if load/store VTs stayed the same.

## Code map

1. [SelectionDAGISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp)
2. [X86InstrInfo.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86InstrInfo.td)
3. [X86ISelDAGToDAG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86ISelDAGToDAG.cpp)
4. Build-dir `X86GenDAGISel.inc` (generated)

## Extended pitfalls

- **Matching mid-legalize shapes:** patterns assume legal DAG.
- **Forgetting glue on CALL selects:** call sequences break.
- **Editing only MIR tests:** still need .td if matching wrong.
- **Confusing FastISel opcodes with DAG ISel:** different paths (Day 66).

## Extended check yourself

7. **Q:** What tool generates X86GenDAGISel.inc?  
   **A:** TableGen from X86 `.td` patterns.

8. **Q:** Where is x86 addr ComplexPattern implemented?  
   **A:** X86ISelDAGToDAG.cpp (C++), declared in TableGen.

9. **Q:** First good MIR stop point?  
   **A:** `-stop-after=finalize-isel`.

10. **Q:** Same `fadd <4 x float>` with AVX vs SSE selects?  
    **A:** Different opcodes (`vaddps` vs `addps`).

11. **Q:** Who fatal-errors on unmatched nodes?  
    **A:** `CannotYetSelect`.


## Quick MIR reading tips after finalize-isel

- VRegs appear as `%0`, `%1`, … until RA.
- `COPY` is normal; do not panic.
- Memory operands print as `(%reg, …)` style depending on target MIR syntax.
- Compare the same function at `-stop-after=finalize-isel` and full asm to connect MI names to AT&T mnemonics.

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
llc add.ll -mtriple=x86_64-unknown-linux-gnu -o -
```
