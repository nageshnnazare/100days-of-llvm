# Day 68: IRTranslator

IRTranslator is the GlobalISel front door: it maps LLVM IR values to virtual registers (`ValueToVReg`), emits generic opcodes (`G_ADD`, `G_CONSTANT`, …), and lowers calls/arguments through target `CallLowering` (e.g. [X86CallLowering.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86CallLowering.cpp)). Extras: [Day-68-1-Extra-IRTranslator-DeepDive.md](Day-68-1-Extra-IRTranslator-DeepDive.md), [Day-68-2-Extra-IRTranslator-Examples.md](Day-68-2-Extra-IRTranslator-Examples.md).

## Why this exists

GMIR needs a faithful IR import before legalize/select. Translation must handle phis, switches, aggregates, constants, memory ops, and ABI details for formals/calls. Returning false from `translate` triggers fallback to SelectionDAG on targets that allow it.

## Diagram

```text
   IR                         generic MIR

   %t = add i32 %a, %b        %t:gpr(s32) = G_ADD %a, %b
   store i32 %t, ptr %p       G_STORE %t, %p :: (store 4)

   a phi becomes a COPY between
   virtual registers at the
   block boundary, not a G_PHI
   that lives forever:

   %x = phi i32 [%a, %bb1], [%b, %bb2]

        bb1:  %x.bb1 = COPY %a
        bb2:  %x.bb2 = COPY %b
        join uses one vreg the
        translator defined for %x
```

IRTranslator is the front of GlobalISel. It walks IR and emits generic machine instructions. Constants become `G_CONSTANT`. Calls become the target's call sequence, lowered far enough to mention argument registers, but not yet register-allocated. The mapping from each IR value to its virtual register is the translator's main data structure.

## The idea

```
  %r = add i32 %a, %b
    →  %vr = G_ADD %va, %vb

  call void @f(i32 %x)
    →  CallLowering assigns args to regs/stack; G_COPY to physregs; BL/CALL
```

Formal arguments: `lowerFormalArguments` (not a `G_ARGUMENT` opcode in the final sense—values start as live-ins / copies from physical regs or frame indices).

## Where in the codegen pipeline

First GISel phase: **IRTranslator** → combiners → Legalizer → RegBankSelect → InstructionSelect → …

| Item | Value |
|------|--------|
| File | [IRTranslator.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/GlobalISel/IRTranslator.cpp) |
| Debug | `-debug-only=irtranslator` |
| Stop | `-stop-after=irtranslator` |

```bash
llc f.ll -global-isel -mtriple=aarch64-unknown-linux-gnu \
  -stop-after=irtranslator -simplify-mir -debug-only=irtranslator -o -
```

## Core concepts

### ValueToVReg

Each IR value that needs a register gets one (or several for aggregates split into pieces).

### G_CONSTANT / G_FCONSTANT

Constants become explicit GMIR instructions (later rematerialized or folded).

### CallLowering

Target ABI: which args in which physregs, stack slots, return value location. Shared ideas with SelectionDAG calling-conv lowering, different API.

### Aggregates

Structs/arrays split into field vregs or handled via `G_MERGE_VALUES` / `G_UNMERGE_VALUES` / memory—translator picks based on type and target.

### Control flow

Branches become GMIR branches; switches lower to jump tables or compare chains; phis become Machine PHI or corresponding GMIR phi form.

## Algorithm

1. Create MachineFunction scaffolding.
2. Lower formals via CallLowering.
3. For each BB/inst, `translate(Instruction)` switch.
4. On unsupported: return false → fallback.
5. Emit returns via CallLowering return lowering.

## Code map

1. IRTranslator.cpp — `translate*` methods
2. CallLowering.h / X86CallLowering.cpp / AArch64CallLowering.cpp
3. GenericOpcodes.td — opcodes produced

## Worked example

IR:

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o -
```

**Expected MIR shape:** live-in copies for `%a`/`%b`, a `G_ADD`, return via ABI copies/`RET`. No target `ADDWrr` yet.

## Reading order

1. `translateAdd` / `translateLoad` in IRTranslator.cpp.
2. `lowerFormalArguments` in a CallLowering.cpp.
3. Day 69 to read MIR generally.
4. Day 67 pipeline context.

## Hands-on

```bash
cat > t.ll <<'EOF'
define i32 @f(i32 %x) {
  %y = add i32 %x, 1
  ret i32 %y
}
EOF
llc t.ll -global-isel -mtriple=aarch64-unknown-linux-gnu \
  -stop-after=irtranslator -simplify-mir -o -
```

Find `G_CONSTANT` for 1 and `G_ADD`.

## Pitfalls

- **Expecting SelectionDAG nodes:** you will see `G_*` MachineInstrs.
- **ABI bugs look like translator bugs:** check CallLowering.
- **Aggregates:** multiple vregs per IR value—don’t assume 1:1.
- **translate false:** not always a hard error if fallback enabled.

## Neighbors

Day 67 GISel · Day 69 MIR · SelectionDAGBuilder (analogue) · CallLowering vs CC lowering in SDISel.

## Check yourself

1. **Q:** Map from IR to vreg? **A:** ValueToVReg (translator state).
2. **Q:** Constant opcode? **A:** `G_CONSTANT`.
3. **Q:** Who lowers ABI? **A:** CallLowering / lowerFormalArguments.
4. **Q:** Debug type? **A:** `irtranslator`.
5. **Q:** Stop flag? **A:** `-stop-after=irtranslator`.
6. **Q:** Failure return? **A:** `translate` returns false → fallback path.


<!-- expanded -->

## ValueToVReg and multi-piece values

`ValueToVReg` is not always a single vreg per IR value. Aggregates and some split ABI types become **multiple** vregs. When you debug “wrong argument,” count pieces before blaming CallLowering math.

```llvm
define i32 @pair({i32, i32} %s) {
  %a = extractvalue {i32, i32} %s, 0
  %b = extractvalue {i32, i32} %s, 1
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc pair.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o -
```

**Expected:** Formal lowering splits the struct into pieces (regs or stack) per AArch64 PCS; extracts become uses of those pieces—not a single opaque struct vreg forever.

## Opaque pointers in translation

Loads/stores/GEP use opaque `ptr`. Translator emits `G_LOAD`/`G_STORE`/`G_PTR_ADD` with LLT pointer `p0` (or other AS) and MMOs carrying size. There is no IR `bitcast i32* to i8*` step in modern IR—do not look for it in GMIR either.

```llvm
define void @gep_store(ptr %base, i64 %i, i32 %v) {
  %p = getelementptr inbounds i32, ptr %base, i64 %i
  store i32 %v, ptr %p, align 4
  ret void
}
```

```bash
llc gep_store.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o -
```

**Expected:** Pointer arithmetic generics feeding `G_STORE`; indices scaled per element size from DataLayout.

## translate dispatch map (study list)

Read these methods in [IRTranslator.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/GlobalISel/IRTranslator.cpp) (names are stable enough to search):

| IR | Translator focus |
| --- | --- |
| binops | `translateAdd` / similar → `G_ADD`, … |
| load/store | memory generics + MMO |
| call/invoke | CallLowering |
| br/switch | CFG + compares / jump tables |
| phi | machine phis / GMIR phi form |
| getelementptr | `G_PTR_ADD` / offsets |
| alloca | frame index / `G_FRAME_INDEX` |
| icmp/fcmp | `G_ICMP` / `G_FCMP` |
| select | `G_SELECT` |
| freeze/unreachable | dedicated handling |

Unsupported → `translate` returns false → fallback when enabled.

## CallLowering vs SelectionDAG CC

| Concern | GISel | SDISel analogue |
| --- | --- | --- |
| Formals | `lowerFormalArguments` | `FormalArgumentLowering` / CC |
| Calls | `lowerCall` | `LowerCall` |
| Returns | return lowering helpers | `LowerReturn` |
| Representation | GMIR copies + call MI | SDNodes + CopyToReg |

Same ABI documents (AAPCS64, SysV); different emitter APIs.

## Control flow translation

Branches become MBBs with GMIR terminators. Phis need all predecessors already conceptualized as MachineBasicBlocks—translator builds MF CFG as it goes. Switches may expand to compare chains or jump tables using target hooks. Large switches are good stress tests for translator CFG emission.

## Constants and locality

`G_CONSTANT` / `G_FCONSTANT` materialize immediates. A block-local constant cache may reuse a vreg for repeated `42`. Later passes rematerialize or fold immediates into target encodings—translator’s job is faithfulness, not final encoding density.

## Debug info path

At -O0, IRTranslator must emit `DBG_VALUE` / debug instrs so variables remain inspectable. When debugging “lost variable,” check translator debug hooks before blaming RA.

## Failure and fallback workshop

```bash
# Force GISel and watch translator
llc t.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -debug-only=irtranslator -o /dev/null
```

If translation fails on exotic IR, the debug log usually points at the instruction. Expand coverage there—Legalizer cannot fix a missing translate.

## Pipeline reminder

IRTranslator is **first** in the GISel chain, but the surrounding machine pass list remains **target-dependent** via TargetPassConfig (combiners may sit immediately after; some targets differ at -O0 vs -O2).

## Extended worked example: call + add

```llvm
declare i32 @ext(i32)
define i32 @wrap(i32 %x) {
  %y = add i32 %x, 1
  %z = call i32 @ext(i32 %y)
  ret i32 %z
}
```

```bash
llc wrap.ll -mtriple=aarch64-unknown-linux-gnu -global-isel \
  -stop-after=irtranslator -simplify-mir -o -
```

**Expected:** `G_CONSTANT`+`G_ADD`, then copies into arg physregs, call, copy from return physreg—ABI visible before legalize/select.

## More pitfalls

- **Assuming one vreg per Argument:** splits break that.
- **Looking for `G_ARGUMENT`:** formals are live-ins / copies / loads.
- **Forgetting regmasks on calls:** clobbers must be modeled for later RA.
- **Comparing dumps across triples:** CallLowering differs; same IR ≠ same GMIR shape.

## Extended check yourself

7. **Q:** Opaque GEP becomes? **A:** Pointer arithmetic generics (`G_PTR_ADD` family) + DL sizes.
8. **Q:** Struct arg likely becomes? **A:** Multiple vregs / stack pieces via CallLowering.
9. **Q:** Where to read formal ABI? **A:** Target `*CallLowering.cpp`.
10. **Q:** Switch lowering output? **A:** Compare chain or jump table CFG.
11. **Q:** Debug type? **A:** `irtranslator`.
12. **Q:** Is translator last GISel phase? **A:** No—first; select is later.
