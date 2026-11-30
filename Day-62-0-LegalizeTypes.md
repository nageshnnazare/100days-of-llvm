# Day 62: Legalize types

Type legalization rewrites the SelectionDAG so every value’s MVT is legal for the target: expand `i64` on 32-bit CPUs, promote `i8` ops to `i32`, soften `f32` to integer libcalls, widen/split/scalarize vectors. Implementation spans LegalizeTypes.cpp plus integer/float/vector specializations. Extras: [Day-62-1-Extra-LegalizeTypes-DeepDive.md](Day-62-1-Extra-LegalizeTypes-DeepDive.md), [Day-62-2-Extra-LegalizeTypes-Examples.md](Day-62-2-Extra-LegalizeTypes-Examples.md).

## Why this exists

ISD nodes can use any IR-derived type. Hardware cannot. Instruction selection patterns are written against legal MVTs only. Type legalization is the bridge: it must preserve semantics (including calling-convention-sensitive widths) while producing a DAG whose types the target claims to support via `TargetLowering`.

## Diagram

```text
   IR type i24  on a target with i32 registers

        i24
         |
    legalize type
         |
        i32          promote: the value lives in an
                     i32 register, and operations are
                     widened (and the extra bits are
                     masked when the high bits matter)

   i64 on a 32-bit target:

        i64
       /   \
     i32   i32       expand: two legal halves
```

Type legalization makes every type in the DAG one the target can put in a register. Promoting widens a small type. Expanding splits a large type into several legal ones. Integer and floating-point promotions are different: an `i1` compare result often becomes an `i32`, while an `f16` may become an `f32` soft-float or a legal half operation. The bits that promotion added must not change the result the IR defined.

## The idea

```
  i64 add on i386  →  two i32 adds + carry glue/adde
  i8 add on RISC   →  promote to i32, truncate result if needed
  f32 add soft-float →  call __addsf3 (compiler-rt)
  v3i32            →  widen/split/scalarize (Day 59)
```

Query: `TargetLoweringBase::getTypeAction(Context, VT)`.

## Where in the codegen pipeline

SelectionDAGBuilder → **LegalizeTypes** → DAGCombine → LegalizeDAG → DAGCombine → ISel → …

(Exact pass injection is via SelectionDAGISel’s internal phases, configured in spirit by TargetPassConfig for the surrounding machine pipeline.)

| Item | Value |
|------|--------|
| Driver | [LegalizeTypes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeTypes.cpp) |
| Integer | [LegalizeIntegerTypes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeIntegerTypes.cpp) |
| Float | [LegalizeFloatTypes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeFloatTypes.cpp) |
| Vector | [LegalizeVectorTypes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorTypes.cpp) |
| Debug | `-debug-only=legalize-types` |

```bash
llc f.ll -mtriple=i386-unknown-linux-gnu -debug-only=legalize-types -o /dev/null
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=legalize-types -o /dev/null
```

## Core concepts

### Integer expand

On `i386`, `i64` is illegal as a single legal ALU type for many ops. The legalizer splits values into lo/hi `i32` pairs and rewrites ops (`add` → `addc`/`adde` style nodes, shifts become multi-instruction sequences, etc.).

### Integer promote

Targets that only expose 32-bit GPRs promote `i8`/`i16` operations to `i32`, inserting any needed asserts/truncates. x86 is more flexible (has 8-bit ops) than many RISCs—compare triples.

### Soften float

Without hardware FP, `f32`/`f64` ops become libcalls (`__addsf3`, `__mulsf3`, … from compiler-rt / libgcc). Types become integer containers holding bit patterns.

### Promote float

Some targets promote `f32` computation to `f64` when only wider FP is legal/cheap.

### Vector actions

Legal / Promote / Widen / Split / Scalarize—see Day 59.

### End state

After type legalization (+ cleanup combine), every SDValue type should be legal (`TLI.isTypeLegal`). Operation legality is a separate phase (Day 63).

## Algorithm

1. Worklist of nodes with illegal types.
2. For each, classify result vs operand illegalities.
3. Dispatch to Expand/Promote/Soften/Widen/Split/Scalarize helpers.
4. Replace uses; iterate until fixed point.
5. DAGCombine runs after to tidy splits/promotions.

## Code map

1. LegalizeTypes.cpp — orchestration.
2. LegalizeIntegerTypes.cpp — expand/promote integers.
3. LegalizeFloatTypes.cpp — soften/promote floats.
4. LegalizeVectorTypes.cpp — vectors.
5. TargetLowering type legality setup per target.

## Worked example: i64 on i386 vs x86_64

```llvm
define i64 @addi64(i64 %a, i64 %b) {
  %r = add i64 %a, %b
  ret i64 %r
}
```

```bash
llc addi64.ll -mtriple=i386-unknown-linux-gnu -o - | less
llc addi64.ll -mtriple=x86_64-unknown-linux-gnu -o - | less
llc addi64.ll -mtriple=i386-unknown-linux-gnu -debug-only=legalize-types -o /dev/null
```

**Expected:** i386 shows two 32-bit adds with carry (`addl`/`adcl`). x86_64 shows a single `addq`. Debug on i386 narrates integer expansion.

## Reading order

1. Type-action table in this note + Day 59 vectors.
2. ExpandIntegerResult-style helpers in LegalizeIntegerTypes.cpp.
3. SoftenFloatRes_* in LegalizeFloatTypes.cpp.
4. Day 63 for ops that remain illegal on legal types.

## Hands-on

```bash
cat > t.ll <<'EOF'
define i64 @a(i64 %x, i64 %y) { %r = add i64 %x, %y ret i64 %r }
define float @b(float %x, float %y) { %r = fadd float %x, %y ret float %r }
EOF
llc t.ll -mtriple=i386-unknown-linux-gnu -debug-only=legalize-types -o /dev/null
llc t.ll -mtriple=i386-unknown-linux-gnu -mattr=+soft-float -o -   # if supported
```

## Pitfalls

- **Stopping after types:** legal types can still have illegal ops (SDIV → libcall).
- **Assuming i8 always expands:** often *promoted*, not split.
- **Soft-float vs SSE:** feature flags change whether floats soften.
- **ABI:** expanded i64 still follows the platform ABI for returns (edx:eax on i386).

## Neighbors

- Day 59 vector types · Day 61 DAG · Day 63 LegalizeDAG · Day 64 combine · soft-float compiler-rt.

## Check yourself

1. **Q:** Debug flag? **A:** `legalize-types`.
2. **Q:** i64 on i386? **A:** Expand to lo/hi i32.
3. **Q:** Soften float means? **A:** FP ops → integer libcalls.
4. **Q:** Promote i8 means? **A:** Compute in wider legal int (often i32).
5. **Q:** Files for int/float/vector? **A:** LegalizeIntegerTypes / Float / VectorTypes.cpp.
6. **Q:** Are ops all legal after this? **A:** No—only types.

<!-- expanded -->

## Type action taxonomy (integer & FP)

| Action | Meaning | Classic example |
|--------|---------|-----------------|
| Legal | Use as-is | `i64` on x86_64 |
| Promote | Compute in wider VT | `i8`→`i32` on many RISCs |
| Expand | Split into multiple values | `i64`→2×`i32` on i386 |
| Soften | FP as int + libcalls | soft-float `f32` |
| SoftPromoteHalf | special half-float path | some `f16` configs |
| WidenVector / SplitVector / ScalarizeVector | vector shapes | Day 59 |

Query APIs live on `TargetLowering` / `TargetLoweringBase`. When dumps disagree with your expectation, print the action for that VT in a debugger or temporary `LLVM_DEBUG`.

## Expand integer: more than add

Expansion hits every op:

- **Add/Sub** — lo/hi with carry (`addc`/`adde` style).
- **Mul** — multi-limb; often liberates several multiplies and adds.
- **Shift** — nasty for variable counts; may libcall.
- **Div/Rem** — usually libcall (`__divdi3`) even when add expands in-core.
- **SetCC** — compare hi then lo with careful ordering.

```bash
llc -mtriple=i386-unknown-linux-gnu -debug-only=legalize-types shift64.ll -o /dev/null
```

Use a variable `shl i64` to see how much larger expansion becomes versus `add`.

## Promote integer and the high bits problem

Promoting `i8 add` to `i32` is not “zero-extend forever and forget.” The legalizer inserts extensions that match the IR semantics (anyext vs sext vs zext depending on context). Later DAGCombine deletes redundant asserts/truncs when known bits prove safety. If you custom-lower and invent a promote without matching high-bit rules, you can miscompile sign-sensitive compares.

## Soften float vs Soften + ABI

Soft-float libcalls must match the platform ABI for passing `float`/`double` in GPRs. The DAG call sequence built during soften is a real call: chains, argument copies, maybe glue. Looking only at the eventual `call __addsf3` in asm hides that complexity—debug with `-debug-only=legalize-types` first, then inspect asm.

## Vectors: tying Day 59 to this day

LegalizeVectorTypes is *part of* type legalization. Odd-width vectors (`v3i32`) usually widen; oversized vectors split; element types may still promote inside lanes. Order of decisions is worklist-driven—do not assume “all widen then all split” as a global phase separation.

## Worked example: i128 (where supported)

```llvm
define i128 @add128(i128 %a, i128 %b) {
  %r = add i128 %a, %b
  ret i128 %r
}
```

```bash
llc add128.ll -mtriple=x86_64-unknown-linux-gnu -o -
llc add128.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=legalize-types -o /dev/null
```

**Expected:** Even on x86_64, `i128` typically expands to two `i64` ops (add + adc style), because `i128` is not a native GPR width. Contrast with `i64`, which is Legal on x86_64.

## Debugging recipe

```bash
llc t.ll -mtriple=i386-unknown-linux-gnu \
  -debug-only=legalize-types \
  -filter-print-funcs=addi64 \
  -o /dev/null 2>&1 | tee types.log
rg -i 'promote|expand|soften|widen|split|scalarize' types.log
```

Then:

```bash
llc t.ll -mtriple=i386-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o -
```

Connect each expand message to MIR/asm operands (lo/hi VRegs, edx:eax returns).

## Code map (deep links)

1. [LegalizeTypes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeTypes.cpp)
2. [LegalizeIntegerTypes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeIntegerTypes.cpp)
3. [LegalizeFloatTypes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeFloatTypes.cpp)
4. [LegalizeVectorTypes.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/LegalizeVectorTypes.cpp)

## Extended pitfalls

- **Half float (`f16`):** many paths soft-promote or promote to `f32`; do not assume native `f16` ALU.
- **Pointer-sized ints:** `iPTR` legalization follows DataLayout; mixing `i32` addresses on 64-bit incorrectly is an IR bug upstream.
- **After types, SDIV still illegal:** proceed to Day 63—do not invent patterns for illegal ops on legal types without legalize.
- **Big-endian expand order:** lo/hi meaning follows target endianness in memory expands—test both if you write a backend.

## Extended check yourself

7. **Q:** Is `i128` add a single register op on x86_64?  
   **A:** No—typically expanded to two `i64` parts.

8. **Q:** Which debug type?  
   **A:** `legalize-types`.

9. **Q:** Soften replaces types with what?  
   **A:** Integer containers + libcalls for FP ops.

10. **Q:** Does Expand always mean libcall?  
    **A:** No—add expands in-core; div often libcalls.

11. **Q:** Vector widen pads with what conceptually?  
    **A:** Undef lanes (must not be trusted by reductions).
