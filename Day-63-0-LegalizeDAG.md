# Day 63: Legalize operations (`LegalizeDAG`)

After types are legal, some **operations** remain illegal: `ISD::SDIV` may become a libcall, `CTPOP` may expand to a parallel bit trick or a target node, dynamic stack allocation custom-lowers, and x86 may replace ISD nodes with `X86ISD::*` via Custom lowering. Driver: [LegalizeDAG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeDAG.cpp). Extras: [Day-63-1-Extra-LegalizeDAG-DeepDive.md](Day-63-1-Extra-LegalizeDAG-DeepDive.md), [Day-63-2-Extra-LegalizeDAG-Examples.md](Day-63-2-Extra-LegalizeDAG-Examples.md).

## Why this exists

Hardware support is opcode-specific. A legal `i64` type does not imply a legal `sdiv` or `ctpop`. Targets declare per-opcode actions; the legalizer expands or custom-lowers until every node is Legal (matchable) or already a target node ISel understands.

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

## The idea

```
  getOperationAction(ISD::SDIV, MVT::i64)
      Legal | Custom | Expand | LibCall | Promote | ...
```

- **Expand** — generic rewrite in LegalizeDAG (sequence of legal ops or a libcall helper path).
- **Custom** — `TargetLowering::LowerOperation` (X86: [X86ISelLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86ISelLowering.cpp)).
- **LibCall** — explicit runtime library call.
- **Legal** — leave for TableGen ISel.

## Where in the codegen pipeline

… LegalizeTypes → DAGCombine → **LegalizeDAG** → DAGCombine → Instruction Selection …

| Item | Value |
|------|--------|
| File | LegalizeDAG.cpp (+ LegalizeVectorOps.cpp for vectors) |
| Policy API | `TargetLowering::getOperationAction` |
| Debug | `-debug-only=legalize-dag` |

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=legalize-dag -o /dev/null
```

## Core concepts

### Expand examples

- Integer divide/rem → algorithm or `__divdi3` / `__moddi3`.
- `CTTZ`/`CTLZ`/`CTPOP` → expand sequences or target custom.
- Some atomics → load-linked/store-conditional loops or cmpxchg loops (often Custom on x86).

### Custom lowering on x86

Shifts with complex operands, certain conversions, call sequences, TLS, etc., become `X86ISD` nodes that patterns match. Custom is where architecture personality enters the DAG.

### Libcall

Operation action LibCall goes through runtime libcall infrastructure (names in RuntimeLibcalls). Soft-float overlaps conceptually with type softening but op-level libcalls also exist for legal types.

### Vector ops

LegalizeVectorOps handles vector-specific expands when types are legal but ops are not (Day 59).

## Algorithm

1. Traverse DAG nodes; query action for `(opcode, VT)`.
2. If Expand/Custom/LibCall/Promote, rewrite and RAUW.
3. Repeat until all ops legal.
4. DAGCombine afterward cleans expanded sequences.

## Code map

1. [LegalizeDAG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeDAG.cpp)
2. [LegalizeVectorOps.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorOps.cpp)
3. [X86ISelLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86ISelLowering.cpp) — `LowerOperation`, `setOperationAction` in constructor
4. TargetLowering headers for action enums

## Worked example: SDIV

```llvm
define i64 @div(i64 %a, i64 %b) {
  %r = sdiv i64 %a, %b
  ret i64 %r
}
```

```bash
llc div.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
llc div.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=legalize-dag -o /dev/null
```

**Expected on x86_64:** typically `cqto` + `idivq` style sequence after selection (legal expand/custom toward DIV nodes), not a C-level `/` left in IR. On targets without hardware divide, expect `__divdi3`.

## Reading order

1. `getOperationAction` enum meanings.
2. ExpandNode / LowerOperation call sites in LegalizeDAG.cpp.
3. One Custom path in X86ISelLowering.cpp.
4. Day 64 combines that run after.

## Hands-on

```bash
cat > ops.ll <<'EOF'
define i32 @pop(i32 %x) { %r = call i32 @llvm.ctpop.i32(i32 %x) ret i32 %r }
declare i32 @llvm.ctpop.i32(i32)
define i32 @dv(i32 %a, i32 %b) { %r = sdiv i32 %a, %b ret i32 %r }
EOF
llc ops.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=legalize-dag -o /dev/null
llc ops.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -mattr=-popcnt -o -
llc ops.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -mattr=+popcnt -o -
```

Compare CTPOP with and without `+popcnt`.

## Pitfalls

- **Types vs ops:** Day 62 finished types only.
- **Custom ≠ Legal:** Custom still must produce selectable nodes.
- **Libcall ABI:** wrong libcall name/CC is a runtime bug.
- **Assuming expand is portable:** sequences are target-tuned via TLI hooks.

## Neighbors

Day 62 types · Day 64 combine · Day 65 ISel · Day 59 vector ops · RuntimeLibcalls.

## Check yourself

1. **Q:** Debug flag? **A:** `legalize-dag`.
2. **Q:** Custom goes where on x86? **A:** `X86TargetLowering::LowerOperation` (and friends).
3. **Q:** Expand SDIV might become? **A:** Instruction sequence or `__divdi3`-style libcall.
4. **Q:** When does this run relative to LegalizeTypes? **A:** After (with combines around).
5. **Q:** Policy API name? **A:** `getOperationAction`.
6. **Q:** Can legal types have illegal ops? **A:** Yes—that is this pass’s job.

<!-- expanded -->

## Operation actions in depth

`TargetLowering::getOperationAction(Opcode, VT)` returns values such as:

| Action | Legalizer response |
|--------|--------------------|
| Legal | Keep node for ISel |
| Promote | Redo op at wider VT |
| Expand | Generic rewrite / sequence |
| LibCall | Emit runtime call |
| Custom | `LowerOperation` |
| CustomLegalize / others | See header enums for your revision |

Vector opcodes may consult different tables than scalars. Always pass the **exact** VT you care about—`SDIV` on `i32` vs `i64` vs `v4i32` are independent policy rows.

## Expand vs LibCall vs Custom (decision guide)

- Prefer **Legal** when hardware has a direct op and patterns exist.
- **Expand** when a portable sequence of legal ops exists (bit tricks for CTPOP without POPCNT).
- **LibCall** when even expanded sequences are impractical (wide soft division).
- **Custom** when the target needs sugar nodes (`X86ISD::*`) or ABI-sensitive sequences TableGen should match later.

Incorrectly marking Legal without a pattern → `CannotYetSelect`. Incorrectly Expanding something that should be Custom → poor code but usually correct.

## Worked example: CTPOP policy matrix

```llvm
define i32 @pop(i32 %x) {
  %r = call i32 @llvm.ctpop.i32(i32 %x)
  ret i32 %r
}
declare i32 @llvm.ctpop.i32(i32)
```

```bash
llc pop.ll -mtriple=x86_64-unknown-linux-gnu -mattr=+popcnt -debug-only=legalize-dag -o /dev/null
llc pop.ll -mtriple=x86_64-unknown-linux-gnu -mattr=-popcnt -debug-only=legalize-dag -o /dev/null
llc pop.ll -mtriple=x86_64-unknown-linux-gnu -mattr=+popcnt -o -
llc pop.ll -mtriple=x86_64-unknown-linux-gnu -mattr=-popcnt -o -
```

**Expected:** Feature bit flips `CTPOP` from Legal (`popcntl`) to Expand (parallel bit swar or similar). Same IR, different op actions.

## Custom lowering walkthrough (call)

Calls are the best Custom teaching example:

1. Builder creates a generic call DAG (or target already Custom).
2. Lowering assigns args to physregs / stack slots per ABI.
3. Glue ties copies to the CALL node.
4. Return value extracted from ABI registers via CopyFromReg.

Read `LowerCall` / `LowerFormalArguments` in [X86ISelLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86ISelLowering.cpp)—related to but not identical to `LowerOperation` switches.

## LibCall emission mechanics

Rough flow:

1. Look up `RTLIB::*` for the op/VT.
2. Build argument list SDValues (bitcasts if needed).
3. `makeLibCall` → CALL sequence returning SDValue result.
4. Replace original node uses.

Symbols ultimately come from compiler-rt/libgcc. Linking a freestanding binary without those symbols fails at link time—not at ISel.

## Vector ops handoff

[LegalizeVectorOps.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorOps.cpp) handles cases where the vector **type** is legal but the **op** is not—e.g. legal `v4i32` with illegal `SDIV`. It may scalarize the op or expand per lane. When `-debug-only=legalize-dag` seems quiet, try also searching vector legalize debug types used in that file’s `DEBUG_TYPE`.

## Algorithm details worth remembering

LegalizeDAG may need multiple iterations because Custom lowering can introduce nodes that themselves need Expand. The process continues until a fixed point of legality. DAGCombine between type and op legalization reduces junk so Expand sees canonical shapes.

## Debugging recipe

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -debug-only=legalize-dag -filter-print-funcs=pop -o /dev/null 2>&1 | tee dagleg.log
rg -i 'expand|custom|libcall|legalize' dagleg.log
```

Then confirm asm. If `CannotYetSelect` fires later, the illegal op survived—grep the crash node opcode and check `setOperationAction` for that VT.

## Extended pitfalls

- **Marking Expand but relying on a libcall name:** use LibCall action or Expand that explicitly calls `makeLibCall`.
- **Custom returning Op unchanged forever:** infinite legalize attempts / assert.
- **Ignoring chain on Custom memory lowers:** misordered atomics/stores.
- **Testing only -mcpu=generic:** feature-dependent actions hide bugs.

## Neighbors (reprise)

Day 62 finished types. Day 64 will clean Expand debris. Day 65 needs Legal nodes (or known target nodes). Day 59 for vector-specific expands.

## Extended check yourself

7. **Q:** Where does x86 set per-op actions?  
   **A:** X86TargetLowering constructor (`setOperationAction` calls).

8. **Q:** What file expands generic ops?  
   **A:** LegalizeDAG.cpp.

9. **Q:** CTPOP without POPCNT becomes?  
   **A:** Expanded sequence (or Custom), not `popcntl`.

10. **Q:** Can Custom introduce nodes needing another legalize round?  
    **A:** Yes.

11. **Q:** Soft-float soften vs op LibCall—same infrastructure?  
    **A:** Shared RuntimeLibcalls concepts; different phase entry points.
