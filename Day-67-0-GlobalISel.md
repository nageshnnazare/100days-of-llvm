# Day 67: GlobalISel intro

GlobalISel is LLVM’s alternative instruction selector: IR → generic Machine IR (GMIR) → legalize → register bank select → target InstructionSelect, with optional combiners. There is no single `GlobalISel.cpp` “main”; the pipeline is wired in `TargetPassConfig::addGlobalInstructionSelect` and friends. Extras: [Day-67-1-Extra-GlobalISel-DeepDive.md](Day-67-1-Extra-GlobalISel-DeepDive.md), [Day-67-2-Extra-GlobalISel-Examples.md](Day-67-2-Extra-GlobalISel-Examples.md).

## Why this exists

SelectionDAG is per-block, TableGen-heavy, and hard to extend. GlobalISel aims for:

- Whole-function GMIR with standard MachineInstr infrastructure.
- Clear phases (translate, legalize, bank select, select).
- Better -O0 story (AArch64 defaults to GlobalISel at -O0).
- Shared combiner infrastructure (`CombinerHelper`).

## Diagram

```
  IR ──IRTranslator──► GMIR (G_ADD, G_LOAD, …)
        ──PreLegalizerCombiner──►
        ──Legalizer──►
        ──RegBankSelect──►   (GPR vs FPR banks)
        ──InstructionSelect──► target opcodes
```

Fallback: on failure, many targets fall back to SelectionDAG (`-global-isel-abort=0` to allow fallback instead of abort—confirm behavior for your target).

## Where in the codegen pipeline

Enabled via `-global-isel` / target defaults. Still followed by the usual machine passes (RA, PEI, …) after true target MIR exists. Exact insertion is target-dependent in [TargetPassConfig.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetPassConfig.cpp).

| Item | Value |
|------|--------|
| Opcodes | [GenericOpcodes.td](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Target/GenericOpcodes.td) |
| Combiner | [CombinerHelper.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/GlobalISel/CombinerHelper.cpp) |
| Debug | `-debug-only=gisel` (plus phase-specific types like `irtranslator`, `legalizer`) |
| Useful stop | `llc -global-isel -stop-after=legalizer` |

```bash
llc f.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=legalizer -simplify-mir -o -
```

## Core concepts

### GMIR generic opcodes

`G_ADD`, `G_LOAD`, `G_STORE`, `G_ICMP`, `G_CONSTANT`, `G_FRAME_INDEX`, … — target-independent MachineInstrs.

### Register banks

Unlike SelectionDAG (types often imply int vs FP register classes early), RegBankSelect assigns **banks** (GPR/FPR/…) before picking concrete classes/opcodes.

### Legalizer

Same problem as Days 59/62/63: widen/narrow/scalarize/lower ops per `LegalizerInfo`.

### Combiners

Pre- and post-legalize combiners use CombinerHelper—GMIR InstCombine-ish.

## Algorithm

1. IRTranslator maps IR to GMIR (Day 68).
2. Optional combine.
3. Legalizer rewrites illegal GMIR.
4. RegBankSelect picks banks.
5. InstructionSelect patterns → target instrs.
6. On abort/fail, optional SelectionDAG fallback.

## Code map

1. TargetPassConfig — `addGlobalInstructionSelect`
2. IRTranslator.cpp, Legalizer.cpp, RegBankSelect.cpp, InstructionSelect.cpp under `llvm/lib/CodeGen/GlobalISel/`
3. GenericOpcodes.td
4. Target `*LegalizerInfo.cpp`, `*RegisterBankInfo.cpp`, `*InstructionSelector.cpp`

## Worked example

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o -
llc add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=instruction-select -simplify-mir -o -
```

**Expected:** After translator: `G_ADD`. After select: `ADDWrr` / `ADDXrr` style AArch64 opcode.

## Reading order

1. This pipeline diagram.
2. GenericOpcodes.td (skim).
3. Day 68 IRTranslator in depth.
4. Compare a function’s DAG dump vs GISel MIR.

## Hands-on

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -global-isel -global-isel-abort=0 \
  -stop-after=legalizer -simplify-mir -o -
```

## Pitfalls

- **Looking for GlobalISel.cpp:** pipeline is PassConfig-driven.
- **Forgetting banks:** legality ≠ selectable until banks chosen.
- **Abort vs fallback:** default abort can crash llc on incomplete coverage.
- **Assuming feature parity with DAG:** gaps still exist per target.

## Neighbors

Day 65 DAG ISel · Day 66 FastISel · Day 68 IRTranslator · Day 69 MIR · Days 59/62 legalization analogues.

## Check yourself

1. **Q:** Four main phases? **A:** Translate, Legalize, RegBankSelect, InstructionSelect (+ combiners).
2. **Q:** Opcode example? **A:** `G_ADD`.
3. **Q:** Who picks GPR vs FPR? **A:** RegBankSelect.
4. **Q:** AArch64 -O0? **A:** Often GlobalISel by default.
5. **Q:** Fallback flag family? **A:** `-global-isel-abort=…`
6. **Q:** Debug umbrella? **A:** `gisel` / phase-specific types.


<!-- expanded -->

## Phase-by-phase mental model

GlobalISel is easiest to learn as five different “IRs” that share the same `MachineInstr` container:

| Phase stop | What you should see | What you should not see yet |
| --- | --- | --- |
| `irtranslator` | `G_ADD`, `G_LOAD`, ABI `G_COPY` | Target `ADDWrr` |
| `legalizer` | Legal type widths / lowered ops | Bank annotations as the focus |
| `regbankselect` | Operand banks (GPR/FPR/…) | Final physreg classes always |
| `instruction-select` | Target opcodes | Generic `G_*` (mostly gone) |
| later machine passes | Same MIR world as SDISel | A second ISel |

Exact `-stop-after=` names can vary slightly by LLVM revision; if a name fails, use `llc -help-hidden` / print-after banners for your build. Pass **insertion order** in [TargetPassConfig.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetPassConfig.cpp) is **target-dependent**—AArch64 and X86 do not wire identical GISel extras.

## Opaque pointers and GISel

Modern IR uses opaque `ptr`. Translator and legalizer consult `DataLayout` / type operands on `G_LOAD`/`G_STORE` (MemoryOperand / MMO type info) rather than bitcasts through typed pointers. When you dump GMIR, load/store size and AS come from MMOs and LLT (`s32`, `p0`, …), not from `i32*` syntax.

```llvm
define void @st(ptr %p, i32 %v) {
  store i32 %v, ptr %p, align 4
  ret void
}
```

```bash
llc st.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o -
```

**Expected:** `G_STORE` of an `s32` into a pointer vreg (`p0`), with MMO size/align—no typed-pointer bitcast chain.

## Legalizer as morphisms, not “fixing”

Think of each illegal `(opcode, type)` as a rewrite rule:

- **Widen** `s8` add → `s32` add + extends/truncs.
- **Narrow / split** oversized ops into pieces.
- **Lower** exotic ops into sequences of legal generics.
- **FewerElements / MoreElements** for vectors.

Rules live in target `*LegalizerInfo` (e.g. AArch64). The shared engine is under [llvm/lib/CodeGen/GlobalISel/](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/GlobalISel/). Iterate: after one morphism, the new ops may themselves be illegal until a fixpoint.

## RegBankSelect: why banks exist

SelectionDAG tends to bake “integer vs FP register file” into types/SDNodes early. GISel keeps generic opcodes longer and assigns **register banks** first:

- Cross-bank edges become explicit copies / converts you can cost and legalize.
- InstructionSelect then constrains **classes** (`gpr32` vs `fpr32`) once the opcode is known.

```llvm
define i32 @fptosi(float %f) {
  %i = fptosi float %f to i32
  ret i32 %i
}
```

```bash
llc fptosi.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=regbankselect -simplify-mir -o -
```

**Expected:** A convert-ish generic / banked form with FPR input bank and GPR result bank visible in the dump (exact opcode names vary by phase).

## Combiners vs InstCombine

PreLegalizer / PostLegalizer combiners reuse [CombinerHelper.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/GlobalISel/CombinerHelper.cpp). Mentally:

| Mid-end InstCombine | GISel CombinerHelper |
| --- | --- |
| Works on LLVM IR | Works on GMIR `MachineInstr` |
| Type legalization separate | Often before/after Legalizer |
| Target-independent + TTI | Target hooks + shared recipes |

Do not expect every InstCombine fold to exist in GMIR; coverage is selective and opt-level gated.

## Abort, fallback, and diagnostics

| Flag mindset | Behavior |
| --- | --- |
| Abort on failure | Great for finding coverage holes while developing |
| Fallback to SDISel | Production safety when GISel cannot select |
| Diagnose | Print why fallback happened |

Confirm exact `-global-isel-abort=` values with `llc --help-hidden` on your build—do not memorize magic numbers from blogs. AArch64 `-O0` aims for GISel with minimal fallback; X86 experiments often need fallback enabled.

## Comparing the three ISel worlds (neighbor table)

| | SelectionDAG | FastISel | GlobalISel |
| --- | --- | --- | --- |
| Unit | Mostly per-BB DAG | Fast local patterns | Whole-function GMIR |
| Legalize | DAG legalize | Limited | Legalizer on GMIR |
| Banks | Mostly types | Heuristic | RegBankSelect |
| Debug | `isel`, DAG dumps | `fastisel` | `gisel`, phase stops |
| Typical use | Optimizing default many targets | -O0 speed | AArch64 -O0 / growing opt |

## More hands-on: phase ladder

```bash
TRIPLE=aarch64-unknown-linux-gnu
for STOP in irtranslator legalizer regbankselect instruction-select; do
  echo "===== $STOP ====="
  llc add.ll -mtriple=$TRIPLE -global-isel -stop-after=$STOP -simplify-mir -o - \
    | head -n 40
done
```

**Expected:** `G_ADD` survives early stops; disappears after `instruction-select` into an AArch64 `ADD*` form.

## More pitfalls (expanded)

- **Stopping after InstructionSelect and expecting RA debug to look “GISel-only”:** after select, you are in the shared machine pipeline; TargetPassConfig order still varies by target.
- **Reading X86 GISel dumps without abort=fallback:** incomplete coverage → abort noise, not a tutorial failure.
- **Confusing LLT `s64` with IR `i64` always:** pointers use `pN`; vectors have element counts in LLT.
- **Assuming combiners run at -O0 identically to -O2:** many combines are opt-level gated.

## Extended check yourself

7. **Q:** Where is the pipeline wired? **A:** `TargetPassConfig` GISel helpers (target-dependent extras).
8. **Q:** Opaque ptr store becomes? **A:** `G_STORE` + MMO/LLT size, not typed-pointer IR.
9. **Q:** Who assigns GPR vs FPR before opcodes? **A:** RegBankSelect.
10. **Q:** Shared combine recipes file? **A:** CombinerHelper.cpp.
11. **Q:** Generic opcode table? **A:** GenericOpcodes.td.
12. **Q:** Is pass order identical on all targets? **A:** No—TargetPassConfig is target-dependent.
