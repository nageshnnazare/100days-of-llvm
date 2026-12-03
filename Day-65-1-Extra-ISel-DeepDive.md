# Day 65 Extra: ISel deep dive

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

## 1. Pattern fragments

TableGen `PatFrag` / multiclass patterns reduce duplication: an “add” fragment might match `add` or `or` of same operands when equivalent, or wrap extensions. Read fragments before the concrete `Pat` lines that use them.

## 2. ComplexPattern addressing

X86 `addr` ComplexPattern is implemented in C++ (X86ISelDAGToDAG.cpp): it matches base+index*scale+disp(+segment) trees and emits memory operands. This is why a load+add tree becomes `add reg, mem` without an explicit IR GEP left at ISel time—the DAG already folded address math.

## 3. Predicate methods

Patterns use `PredicateMethod` / pattern predicates (`AddedComplexity`, `Requires`) so SSE2 vs AVX variants don’t collide incorrectly. Subtarget features gate pattern availability.

## 4. Select overrides

`X86DAGToDAGISel::Select` can special-case nodes before calling the generated matcher—useful for nodes that are awkward in TableGen. Prefer .td when possible; C++ Select for true exceptions.

## 5. Emit and glue

Call sequences selected into CALL instructions must keep physreg copies adjacent; glue/chain from legalize become hardcoded instruction order in the MBB emitter.

## 6. Debugging CannotYetSelect

The crash dump shows the offending SDNode. Checklist:

1. Is the type legal?
2. Is the op legal / custom-lowered to a known X86ISD?
3. Is there a pattern for this subtarget feature set?
4. Did a combine create an unexpected shape?

## 7. GlobalISel InstructionSelect analogy

GISel’s InstructionSelect also uses TableGen (`*GenGlobalISel.inc`) but matches GMIR, not SDNodes. Skills transfer; artifacts differ (Day 67).

## 8. FinalizeISel responsibilities

Target hooks can fix up selected MIR (e.g. cleanup pseudos that must die before RA). Know it exists between “selected” and “normal machine passes.”

## 9. Reading generated matchers

`X86GenDAGISel.inc` is huge. Search for opcode names rather than reading top-down. Regenerating after a .td edit and diffing the inc file teaches what TableGen did.

## 10. Exercise

Find the pattern that matches `add` into `ADD32rm` (reg, mem). Trace what ComplexPattern supplies for the memory operand.

<!-- expanded -->

## 11. Pattern complexity and AddedComplexity

TableGen patterns carry an implicit/explicit complexity score so more specific matches win over generic ones. `AddedComplexity` bumps a pattern when predicates alone do not order correctly. If your memory-fold pattern loses to a reg/reg pattern, complexity is a suspect—read the TableGen Programmer’s Manual section on pattern matching priorities for the precise rules in your version.

## 12. Fragments and multiclasses

`PatFrag` lets you write “match an add-like thing” once. Multiclasses instantiate families of patterns across types (`i8/i16/i32/i64`). When a bug appears only for `i16`, search the multiclass instantiation, not only a lone `Pat`.

## 13. EmitNode vs MorphNodeTo

- **MorphNodeTo** — morph this SDNode into a machine SDNode in place.
- **EmitNode** — emit additional machine nodes (e.g. flag producers) around a selection.

Call sequences and flag-using instructions (x86 EFLAGS consumers) often need careful EmitNode chains. Mis-emitting flags → subtle miscompiles (conditional jumps wrong).

## 14. ISel and EFLAGS

x86 compares produce EFLAGS; subsequent branches consume them. Selection must keep the flag producer adjacent enough that nothing clobbers flags. This is a machine-level manifestation of glue-like constraints from earlier DAG stages.

## 15. Debugging with `-debug-only=isel` filters

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=isel \
  -filter-print-funcs=addrm -o /dev/null 2>&1 | tee isel.log
rg -i 'morphed|ISEL|selecting|ADD32' isel.log
```

Too much output is normal—filter early.

## 16. GlobalISel InstructionSelect contrast

| Topic | DAG ISel | GISel InstructionSelect |
|-------|----------|-------------------------|
| IR | SDNode | GMIR (`G_ADD`) |
| Patterns | GenDAGISel | GenGlobalISel |
| Legalize | LegalizeTypes/DAG | Legalizer |
| -O0 alternative | FastISel | Often default on AArch64 |

## 17. Pseudo-instructions after select

Some selected opcodes are still pseudos (`COPY`, target pseudos). ExpandPseudo / FinalizeISel / later passes lower them. Do not assume finalize-isel MIR is free of pseudos entirely—`COPY` remains until RA/copyelim.

## 18. Study exercises

1. Find `ADD32rm` pattern text in X86 `.td` via `rg ADD32rm`.
2. Force `-mattr=-sse4.2` vs `+sse4.2` on a CRC intrinsic test if available; observe pattern gating.
3. Break a pattern intentionally in a local build; witness `CannotYetSelect`.
4. Compare MIR of `add` vs `addrm` examples side by side.

## 19. Links

- [SelectionDAGISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp)
- [X86InstrInfo.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86InstrInfo.td)
- [X86ISelDAGToDAG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86ISelDAGToDAG.cpp)

## 20. CannotYetSelect postmortem template

```
Node: <paste>
VT: <paste>
Action from TLI: Legal/Custom/? 
Pattern search keywords: <opcode>
Features: <mcpu/mattr>
Post-combine unusual operands?: yes/no
```

Fill this before asking for help—it solves half the cases.

## 21. Checklist

- [ ] Read one real `Pat<>`
- [ ] Explain ComplexPattern addr
- [ ] Produced finalize-isel MIR
- [ ] Named GenDAGISel.inc as generated
- [ ] Contrasted FastISel vs DAG ISel goals

## 22. Extended Q&A

**Q:** Should you edit GenDAGISel.inc?  
**A:** Never—edit `.td` and regenerate.

**Q:** Does ISel run per function or per block?  
**A:** Driven per basic block within the function’s ISel pass.

**Q:** What day covers FastISel?  
**A:** Day 66.


## 23. End-to-end narrative for addrm

1. IR load + add.
2. DAG: `load` + `add` with chain.
3. Types/ops legal on `i32`.
4. Combine may keep shape stable.
5. ISel ComplexPattern matches addr; `ADD32rm` selected.
6. FinalizeISel MIR shows memory operand; asm `addl (…), %reg`.

## 24. Pattern search cheatsheet

```bash
rg 'ADD32rm|Pat.*add.*' llvm/lib/Target/X86/*.td | head
```

## 25. Mini checklist

- [ ] finalize-isel MIR captured
- [ ] ComplexPattern explained
- [ ] CannotYetSelect checklist written once
- [ ] Feature ±avx fadd experiment done
- [ ] Know GenDAGISel.inc is generated

## 26. One-liner

If ISel cannot select it, fix legalize/combine/patterns—not the register allocator.
