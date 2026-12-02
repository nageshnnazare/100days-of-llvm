# Day 64: DAG combine (`DAGCombiner`)

DAGCombiner is the SelectionDAG analogue of InstCombine: a worklist pass that folds `SDNode`s (`visitADD`, `visitSHL`, …) and calls target hooks (`TargetLowering::PerformDAGCombine`). It runs in **stages**—before legalization, after legalize-types, after legalize-ops—with increasing restrictions. Extras: [Day-64-1-Extra-DAGCombiner-DeepDive.md](Day-64-1-Extra-DAGCombiner-DeepDive.md), [Day-64-2-Extra-DAGCombiner-Examples.md](Day-64-2-Extra-DAGCombiner-Examples.md).

## Why this exists

Legalization and IR→DAG lowering create redundant nodes: trunc(zext), add-of-zero after widens, awkward shuffles, address arithmetic that should be LEA, etc. Combining before ISel shrinks the matcher search space and unlocks target patterns (x86 LEA, memory folds deferred to ISel but prepared by canonical DAG shapes).

## Diagram

```text
   DAGCombiner worklist

   (add x, 0)        ->  x
   (shl x, 1)        ->  (add x, x)     if that is cheaper
   (store (load p))  ->  (memcpy-like)  only when the
                                         chain says nothing
                                         aliases in between

        load
         |
        add 0          visit the add,
         |             replace it with the load,
        store          put the store back
                       on the worklist
```

DAGCombiner is InstCombine's counterpart on the SelectionDAG. It runs between legalization stages, so a pattern that appears only after a type is split can still fold. Combiners must respect the chain: a load and a store do not fold together if a chain edge says another memory operation sits between them.

## The idea

```
  worklist ← roots / changed nodes
  while worklist:
    n ← pop
    n' ← visitOPCODE(n) or TLI.PerformDAGCombine(n)
    if n' != n: RAUW; push users
```

Early stages may create **illegal types**; after type legalization, combines must keep types legal. After op legalization, `LegalOperations` prevents reintroducing illegal ops.

## Where in the codegen pipeline

Runs **multiple times** inside SelectionDAGISel:

1. After initial DAG build (pre-legalize).
2. After LegalizeTypes.
3. After LegalizeDAG.

Then ISel. (Exact combine invocations—combine1/combine2 naming—appear in debug banners.)

| Item | Value |
|------|--------|
| File | [DAGCombiner.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp) |
| Target hook | `PerformDAGCombine` — e.g. `X86TargetLowering::PerformDAGCombine` |
| Debug | `-debug-only=dagcombiner` |

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=dagcombiner -o /dev/null
```

## Core concepts

### Generic visits

Hundreds of `visit*` methods mirror InstCombine knowledge but operate on SDValues, chains, and MVTs. They must handle multi-result nodes carefully.

### LegalOperations / legalization level

Combiner state tracks whether types/ops are already legal. Folds that emit `i8` ops on a promote-only RISC are fine early and forbidden late.

### Target combines

X86 folds patterns into `X86ISD` nodes, canonicalizes addresses, turns mul-by-constant into shifts/LEA precursors, etc.

### CSE interaction

`getNode` CSE means a fold that creates an existing node automatically merges—combiner + CSE amplify each other.

## Algorithm

1. Seed worklist from DAG.
2. Apply generic visit; if unchanged, try `PerformDAGCombine`.
3. Update DAG; repeat until quiescent or iteration cap.
4. Repeat at each pipeline stage with stricter flags.

## Code map

1. DAGCombiner.cpp — `combine`, `visitADD`, …
2. [X86ISelLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86ISelLowering.cpp) — `PerformDAGCombine`
3. SelectionDAGISel.cpp — where combine rounds are invoked

## Worked example

```llvm
define i32 @fold(i32 %x) {
  %a = add i32 %x, 0
  %b = mul i32 %a, 2
  ret i32 %b
}
```

```bash
llc fold.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=dagcombiner -o /dev/null
llc fold.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** add-with-zero disappears; mul-by-2 becomes shift or LEA (`leal (%rdi,%rdi), %eax` style). Combiner + ISel share credit—dump shows the DAG shape before select.

## Reading order

1. `visitADD` early folds in DAGCombiner.cpp.
2. One X86 `PerformDAGCombine` case.
3. Note LegalOperations guards.
4. Day 65 ISel patterns expecting canonical DAGs.

## Hands-on

```bash
cat > c.ll <<'EOF'
define i32 @z(i8 %x) {
  %z = zext i8 %x to i32
  %s = shl i32 %z, 0
  %a = add i32 %s, 1
  ret i32 %a
}
EOF
llc c.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=dagcombiner -o /dev/null
```

## Pitfalls

- **InstCombine ≠ DAGCombiner:** different IR, different legality rules.
- **Creating illegal ops post-legalize:** guarded; folds fail closed.
- **Infinite combine loops:** iteration limits / visited marks exist—pathological targets can still thrash.
- **Expecting all folds in generic code:** many profitable x86 folds are target-only.

## Neighbors

Day 61 DAG · 62–63 legalize · 65 ISel · InstCombine (IR analogue).

## Check yourself

1. **Q:** Debug flag? **A:** `dagcombiner`.
2. **Q:** Target hook? **A:** `PerformDAGCombine`.
3. **Q:** When can illegal types appear from combines? **A:** Before type legalization stage completes.
4. **Q:** What does LegalOperations block? **A:** Reintroducing illegal opcodes after op legalize.
5. **Q:** File? **A:** DAGCombiner.cpp.
6. **Q:** How many times does it run? **A:** Multiple stages around legalization.

<!-- expanded -->

## Stages and legality gates

Inside SelectionDAGISel, combine runs in rounds colloquially related to debug names like combine1 / combine2. Conceptually:

1. **Pre-legalize** — aggressive; may create types/ops that legalize will fix.
2. **After LegalizeTypes** — must preserve legal types (`Level` / flags forbid bad VTs).
3. **After LegalizeDAG** — `LegalOperations` true: cannot reintroduce illegal opcodes.

A fold that always worked in InstCombine can be **rejected** late in DAGCombiner solely due to these gates. When a fold “should fire” but does not, check the stage first.

## visit* anatomy

Each `visitOPCODE` roughly:

1. Match structural patterns on operands.
2. Query known bits / demanded bits / poison-safe conditions.
3. Build replacement via `DAG.getNode` / `CombineTo`.
4. Return new SDValue or `SDValue()` if unchanged.

Chains: if you replace a store, you must keep chain users correct—use combiner helpers that understand multi-result replacement.

## Target PerformDAGCombine

Signature idea: `SDValue PerformDAGCombine(SDNode *N, DAGCombinerInfo &DCI)`. Targets switch on opcode and return replacement or SDValue(). `DCI` tells the combine level and provides helpers to re-queue nodes. X86 uses this heavily for addressing-mode canonicalization and shuffle simplification.

Link: [DAGCombiner.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/DAGCombiner.cpp)

## Worked example: demanded bits style fold

```llvm
define i8 @low(i32 %x) {
  %a = and i32 %x, 255
  %t = trunc i32 %a to i8
  ret i8 %t
}
```

```bash
llc low.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=dagcombiner -o /dev/null
llc low.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Combiner sees that trunc only demands low 8 bits; `and 255` becomes redundant → shorter asm (`movzbl` / byte ops) without a separate mask.

## Memory combines and AA

The combiner consults `AliasAnalysis` / TBAA metadata via MMOs when trying to reorder or CSE loads. Conservative answer is “do not combine.” Volatility, ordering (atomic), and `invariant.load` metadata further constrain folds. Teaching tests should use plain non-volatile loads first, then show volatile as a negative case (Day-64-2).

## Interaction with ISel patterns

DAGCombine’s job includes shaping the DAG so TableGen patterns match:

- Prefer `add` of scaled index forms x86 `addr` ComplexPattern likes.
- Canonicalize commutative ops operand order.
- Flatten nested shuffles when profitable.

If you add a new `.td` pattern that never matches, dump post-combine DAG—your pattern may expect a shape Combine rewrote away (or failed to rewrite into).

## Compile-time behavior

Huge bipartite combine graphs (post-unroll) are a known compile-time sink. Mitigation historically includes iteration caps and “seen” sets. For -O0, FastISel/GlobalISel avoid this cost class entirely (Days 66–67).

## Debugging missed folds

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=dagcombiner \
  -filter-print-funcs=f -o /dev/null 2>&1 | tee comb.log
```

Search for your opcode’s visit. If visit runs but returns unchanged, either predicates failed or LegalOperations blocked the rewrite. Try the same IR at a mental “pre-legalize only” by reading earlier banners in the log.

## Extended pitfalls

- **Porting InstCombine blindly:** DAG has chains, glue, legalize levels.
- **Dropping chain results:** use-after-free style DAG corruption.
- **Folds across `TokenFactor` incorrectly:** can reorder side effects.
- **Assuming one combine pass:** there are multiple stages.

## Extended check yourself

7. **Q:** Where do target-specific combines live for x86?  
   **A:** `X86TargetLowering::PerformDAGCombine`.

8. **Q:** What blocks illegal ops after op legalize?  
   **A:** LegalOperations (combine level flags).

9. **Q:** Debug type string?  
   **A:** `dagcombiner`.

10. **Q:** Why might volatile loads defeat CSE?  
    **A:** Volatility requires each load to occur.

11. **Q:** Relation to CSE in getNode?  
    **A:** Combiner creates nodes; getNode merges duplicates.
