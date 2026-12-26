# Day 102: GEP and DataLayout

`getelementptr` computes addresses; it does **not** load or store. With **opaque pointers** (`ptr`), the source element type is an explicit GEP argument. **DataLayout** tells LLVM sizes, ABI/preferred alignments, endianness, and address spaces so GEP offsets and allocas are meaningful. Deep dive: [Day-102-1-Extra-GEP-DeepDive.md](Day-102-1-Extra-GEP-DeepDive.md). Examples: [Day-102-2-Extra-GEP-Examples.md](Day-102-2-Extra-GEP-Examples.md).

## Why

Almost every aggregate access, array index, and field projection becomes GEP (+ load/store). Wrong offset math is silent memory corruption. `inbounds` ties GEP to object bounds via **poison**. Without DataLayout, “what is the offset of field 1?” is unknowable for `%struct = type { i8, i32 }`.

## Diagram

```text
  Memory layout of  { i8, i32 }  on a typical 32/64-bit DataLayout
  (i32 ABI align 4 ⇒ 3 bytes padding after i8)

  offset:  0      1      2      3      4      5      6      7
         +------+------+------+------+------+------+------+------+
         | i8   | pad  | pad  | pad  |      i32  field         |
         +------+------+------+------+------+------+------+------+
            ^                         ^
            |                         |
         GEP ..., 0                 GEP ..., 1
         (byte 0 / field 0)         (byte 4 / field 1)

  %p    = alloca { i8, i32 }
  %f0   = getelementptr { i8, i32 }, ptr %p, i32 0, i32 0   ; i8*
  %f1   = getelementptr { i8, i32 }, ptr %p, i32 0, i32 1   ; i32* at +4
```

The picture is the real ABI layout, not the C declaration order alone. Field index `1` in GEP is “second field,” not “byte 1.” Padding exists so `i32` sits on its ABI alignment. `getTypeAllocSize` of the struct includes trailing padding needed for array-of-struct stride. If you draw GEP as “add the C offsetof,” you must still ask DataLayout for that offsetof—do not hardcode 4 unless DL says so for your triple.

## The idea

1. GEP = typed offset arithmetic in IR form.
2. First index steps through the **pointer pointee as an array** of the source element type.
3. Further indices dive into struct fields / array elements of that type.
4. Opaque `ptr` still needs the type operand on GEP to know field layout.
5. `inbounds` GEP: leaving the allocated object (with inbounds rules) → **poison**.
6. DataLayout string on the module (`target datalayout = "..."`) configures the target.

## Pipeline position and opt pass name

Not one pass—**IR + analysis**:

| API / file | Role |
|------------|------|
| [DataLayout.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/IR/DataLayout.cpp) | sizes, alignments, DL parsing |
| [ConstantFolding.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/ConstantFolding.cpp) | constant GEP fold |
| [Operator.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/Operator.h) | `GEPOperator`, `accumulateConstantOffset` |

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
# read target datalayout / target triple at top of file.ll
opt -passes=instcombine -S file.ll -o file.out.ll
```

## Core concepts

### Opaque pointers

`ptr` carries no element type. GEP syntax:

```llvm
getelementptr inbounds %T, ptr %p, i64 %i, i32 %field
```

The `%T` is required for indexing into aggregates.

### Inbounds

Documents that the result stays in-bounds of an allocated object (LangRef details: one-past-end nuances). Violation → poison address; later load/store of poison address is disastrous.

### DataLayout highlights

- Endianness (`e` / `E`)
- Pointer size/abi align per address space (`p:`)
- Native integer widths, float alignments, stack align
- Struct layout via ABI alignment rules

### Struct padding

Padding bytes are not fields; GEP field indices skip them. Byte-level GEPs use `i8` as the source type (`gep i8, ptr %p, i64 %byte`).

### Alloc size vs store size

`getTypeStoreSize` vs `getTypeAllocSize`—arrays of structs use alloc size as stride.

## Algorithm

To compute a constant byte offset:

1. Parse indices against the GEP source type.
2. For each struct index, add DL offset of that field.
3. For array/vector indices, multiply index by element alloc/stride size.
4. `GEPOperator::accumulateConstantOffset(DL, APInt&)` encodes this when all indices are constant.

Runtime GEP: emit address arithmetic (or fold into addressing modes in ISel).

## Code map

| Piece | Link |
|-------|------|
| DataLayout | [llvm/lib/IR/DataLayout.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/IR/DataLayout.cpp) |
| Constant GEP fold | [llvm/lib/Analysis/ConstantFolding.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/ConstantFolding.cpp) |
| GEPOperator | [llvm/include/llvm/IR/Operator.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/Operator.h) |
| LangRef getelementptr | [llvm/docs/LangRef.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.rst) |

APIs to remember: `DataLayout::getTypeAllocSize`, `getIndexedOffsetInType` / indexed offset helpers, `accumulateConstantOffset`.

## Worked example

```c
struct S { char c; int x; };
int get(struct S *p) { return p->x; }
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes s.c -o s.ll
grep -E 'getelementptr|datalayout|struct' s.ll
```

Expect a GEP with field index `1` (or equivalent after SROA), then `load i32`. Offset is 4 on common ELF x86_64 DL, matching the diagram—not because GEP “knows C,” but because Clang’s struct IR + DL padding agree with the ABI.

## Hands-on

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes gep.c -o gep.ll
opt -passes=instcombine -S gep.ll -o gep.ic.ll
# Experiment: gep i8 for byte offset vs typed field gep
```

1. Print `target datalayout` for `x86_64` vs `aarch64`.
2. Compare `{i8,i32}` vs `<{i8,i32}>` (packed) layouts.
3. Fold `gep` with all-constant indices via instcombine/constfold.

## Pitfalls

- Thinking GEP loads memory.
- Using typed pointer syntax (`%T*`) in new notes—use `ptr`.
- Confusing field index with byte offset.
- Forgetting padding when hand-computing offsets.
- Ignoring address spaces (`ptr addrspace(1)`).
- Assuming `inbounds` is optional sugar with no poison meaning.
- Mixing two DataLayouts in one mental model (host vs target).

## Neighbors

- **Day 101 poison** — `inbounds` failure.
- **SROA / mem2reg** — GEPs into allocas.
- **Alias analysis** — underlying object from GEP.
- **BasicAA** — `getUnderlyingObject`.
- **Day 107 memcpyopt** — size from DL.

## Check yourself

**Q1.** Does GEP access memory?  
**A1.** No—only address computation.

**Q2.** Why does opaque `ptr` GEP still take a type?  
**A2.** To interpret index list / field layout.

**Q3.** What if `inbounds` GEP leaves the object?  
**A3.** Result is poison.

**Q4.** What encodes pointer size and endianness?  
**A4.** Module DataLayout string.

**Q5.** API to accumulate constant GEP offset?  
**A5.** `GEPOperator::accumulateConstantOffset` (with DataLayout).

**Q6.** Offset of `i32` in `{i8,i32}` typically?  
**A6.** 4 bytes when i32 align is 4 (padding after i8).

**Q7.** File that parses DataLayout?  
**A7.** `llvm/lib/IR/DataLayout.cpp`.

**Q8.** Packed vs non-packed struct?  
**A8.** Packed (`<{…}>`) suppresses ABI padding between fields.

Extras: [DeepDive](Day-102-1-Extra-GEP-DeepDive.md) · [Examples](Day-102-2-Extra-GEP-Examples.md).

## Extra study notes (length)

### Index walk exercise

For `%T = type { i8, [3 x i32], i16 }` and `gep %T, ptr %p, i64 2, i32 1, i64 1`:

1. First index `2` skips two whole `%T` objects.
2. Field `1` selects the `[3 x i32]` array.
3. Index `1` selects the second `i32` element.

Compute the byte offset with DataLayout on your triple; compare to what `accumulateConstantOffset` would return. This drill builds confidence that GEP indices are not “C member names”—they are typed steps.

### Address space reminder

GPU and heterogeneous targets use multiple address spaces. A GEP never changes address space; an `addrspacecast` does. DataLayout’s `pN` entries must match the target’s pointer widths or every offset is wrong.

### Canonicalization trends

Modern LLVM increasingly prefers `gep i8` for raw byte offsets after constant folding. Typed GEPs remain what frontends emit for field access. When matching patterns in a pass, accept both shapes or canonicalize first.

### Verifier vs LangRef

The verifier does not catch every `inbounds` semantic violation (those are dynamic/poison). It does catch malformed index lists for the given source type. Use both tools: verifier for structure, LangRef for meaning.

### Practice drill

Lower `struct { char; int; }` access on two triples (e.g. x86_64 and a packed variant) and write down offsets side by side.
