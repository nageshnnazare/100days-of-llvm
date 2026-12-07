# Day 67 Extra: GlobalISel deep dive

## Diagram

```text
   LLVM IR
      |
      v
   IRTranslator          IR inst -> generic MachineInstr
      |                  (G_ADD, G_LOAD, G_STORE, ...)
      v
   Legalizer             widen / narrow / libcall until
      |                  every generic opcode is legal
      v
   RegBankSelect         pick GPR or FPR (or a vector bank)
      |                  for each virtual register
      v
   InstructionSelect     G_ADD -> ADDWrr / ADDXrr / ...
      |
      v
   machine code, same MIR other backends consume
```

GlobalISel is four passes, not one class. The translator emits generic opcodes that are still target-independent. The legalizer is where types and operations become legal. Register bank selection chooses a bank before the final opcode exists, because the opcode often depends on the bank. Instruction selection is the last step. AArch64 uses this path at `-O0`; if a generic instruction cannot be selected, `-global-isel-abort=0` falls back to SelectionDAG.

## 1. Pass wiring

In TargetPassConfig, methods roughly like `addIRTranslator`, `addPreLegalizeCombiner`, `addLegalizeMachineIR`, `addRegBankSelect`, `addGlobalInstructionSelect` install the pipeline. Targets override to insert extras or skip.

## 2. LegalizerInfo DSL

Targets build a rule table: for `(G_ADD, s64)` → legal; for `(G_ADD, s8)` → widenTo s32; for exotic ops → lower to expansion. The Legalizer applies these morphisms iteratively.

## 3. Register banks vs classes

Banks are coarse (GPR). Classes are fine (gpr32). InstructionSelect constrains classes once opcodes are known; RegBankSelect only picks the bank so cross-bank copies (`G_FPTOSI` producing GPR from FPR) are planned.

## 4. CombinerHelper

Shared combine recipes (commutativity, constant fold, freeze handling, etc.) keep target combiners small. TableGen can also generate combiner matchers for some targets.

## 5. Observation / CSE

GISel can use GISel observers and CSE info across the function—stronger than per-block SelectionDAG CSE, though not every combine is enabled at every opt level.

## 6. Fallback policy

`-global-isel-abort=0` → fallback; `=1` → abort on failure; `=2` may diagnose differently—verify with `llc --help-hidden`. Production -O0 AArch64 aims for zero fallback.

## 7. Debugging

```bash
llc t.ll -global-isel -debug-only=gisel -mtriple=aarch64-unknown-linux-gnu -o /dev/null
llc t.ll -global-isel -stop-after=regbankselect -simplify-mir -o -
```

Print after each phase to see G_* disappear into real opcodes.

## 8. X86 status mindset

X86 GlobalISel coverage has historically lagged AArch64. Use `-global-isel-abort=0` when experimenting on x86, or prefer AArch64 triples for clean tutorials.

## 9. SDISel coexistence

Targets can use GISel at -O0 and SDISel at -O2, or GISel everywhere once mature. Don’t assume one path for all opt levels.

## 10. Next day

IRTranslator is the best place to see IR→`G_ADD` concretely (Day 68).


<!-- expanded -->

## 11. Directory map under `llvm/lib/CodeGen/GlobalISel/`

Skim these files on github (no need to memorize every class):

| File | Role |
| --- | --- |
| [IRTranslator.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/GlobalISel/IRTranslator.cpp) | IR → GMIR |
| [Legalizer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/GlobalISel/Legalizer.cpp) | Apply LegalizerInfo rules |
| [RegBankSelect.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/GlobalISel/RegBankSelect.cpp) | Assign banks |
| [InstructionSelect.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/GlobalISel/InstructionSelect.cpp) | Pattern → target MI |
| [CombinerHelper.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/GlobalISel/CombinerHelper.cpp) | Shared folds |
| [Utils.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/GlobalISel/Utils.cpp) | Helpers / queries |

Opcodes: [GenericOpcodes.td](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Target/GenericOpcodes.td).

## 12. TargetPassConfig hooks (names evolve)

Targets override methods in the GISel family on `TargetPassConfig` to:

- Insert pre/post combiners.
- Skip GISel at some opt levels.
- Install target `InstructionSelector` / `RegisterBankInfo` / `LegalizerInfo` objects.

Always treat the **order as target-dependent**. Read your target’s `*PassConfig.cpp` (e.g. AArch64) next to the generic helpers in [TargetPassConfig.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetPassConfig.cpp).

## 13. LLT vs LLVM Type

GMIR uses `LLT` (Low Level Type): scalars `sN`, pointers `pAS`, vectors. IRTranslator maps IR types through DataLayout into LLT. Legalizer rewrites LLTs. When dumps show `s32` vs IR `i32`, that is intentional—GMIR is not carrying full IR type system (no named structs as first-class LLTs; aggregates were split earlier).

## 14. Observation API and CSE

GISel passes can register **observers** that see insertions/erasures. A CSE info object can replace duplicate `G_CONSTANT` / redundant ops when enabled. This is whole-function aware in a way SelectionDAG’s per-block CSE is not—but it is not “GVN for all of GMIR.” Expect opt-level gates.

## 15. InstructionSelect matching model

Selectors are often TableGen-generated matchers plus C++ predicates (`*InstructionSelector.cpp`). Matching runs on already-banked GMIR. Failure → abort or fallback depending on policy. When a pattern “should match” but does not:

1. Confirm banks are correct (`-stop-after=regbankselect`).
2. Confirm types were legalized to what the pattern expects.
3. Only then debug the matcher predicate.

## 16. Call / ABI still special

Even in GISel, calls are not “just `G_CALL` forever.” Translator + CallLowering emit ABI copies and often a target call opcode early. Regmasks model clobbers (Day 69). Do not expect call lowering to wait for InstructionSelect the same way `G_ADD` does.

## 17. Debugging recipe (copy/paste)

```bash
# 1) Confirm GISel is on
llc t.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -o /dev/null

# 2) Walk stops
llc t.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -stop-after=irtranslator -simplify-mir -o - | head
llc t.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -stop-after=legalizer -simplify-mir -o - | head
llc t.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -stop-after=regbankselect -simplify-mir -o - | head
llc t.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -stop-after=instruction-select -simplify-mir -o - | head

# 3) Verbose
llc t.ll -mtriple=aarch64-unknown-linux-gnu -global-isel -debug-only=gisel -o /dev/null
```

**Expected:** Progressive disappearance of `G_*` toward target opcodes; debug spam naming the failing op if select aborts.

## 18. AArch64 vs X86 learning strategy

| Goal | Prefer |
| --- | --- |
| Clean tutorial dumps | `aarch64` + `-global-isel` |
| See fallback behavior | `x86_64` + abort disabled |
| Compare to DAG | Same `.ll`, with/without `-global-isel` |

## 19. Relation to Days 59/62/63 legalization

IR/DAG type legalization and GISel Legalizer solve the same **machine capability** problem at different layers. Skills transfer: widen, split, lower. The **API** does not: LegalizerInfo rules vs DAG `setOperationAction`.

## 20. What “success” looks like at -O0

For AArch64 -O0 GISel:

- Translator never returns false on ordinary C.
- Legalizer terminates.
- Banks assigned.
- Select produces target MIR.
- Fallback count → ideally zero in production configurations.

If you are writing a new target, measure fallback rate before chasing micro-optimizations in combiners.

## 21. Mini glossary

| Term | Meaning |
| --- | --- |
| GMIR | Generic Machine IR (`G_*` opcodes) |
| LLT | GISel type system |
| Bank | Coarse register file (GPR/FPR/…) |
| Class | Fine TableGen register class |
| Fallback | Re-run ISel via SelectionDAG path |

## 22. Source reading checklist

1. `addGlobalInstructionSelect` family in TargetPassConfig.
2. Skim GenericOpcodes.td for `G_ADD` / `G_LOAD`.
3. One target LegalizerInfo rule table.
4. One InstructionSelector match for ADD.
5. Day 68 translator `translateAdd`.

## 23. Takeaway

GlobalISel is a **phased machine pipeline**, not a single pass file. Learn it by dumping after each phase on a tiny opaque-pointer function, then read the target’s PassConfig to see how that target inserts combiners and policies.


## 24. Combiner opt-level gates

Pre-legalize combiners at `-O0` stay conservative: correctness and compile time beat clever folds. At higher opts, more CombinerHelper recipes and TableGen-generated combines fire. When a fold “exists in the source” but not in your dump, check whether the combiner pass was even added for that opt level in the target PassConfig.
