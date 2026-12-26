# Day 102 Extra: GEP and DataLayout — Deep Dive

Companion to [Day-102-0-GEP-and-DataLayout.md](Day-102-0-GEP-and-DataLayout.md). Examples: [Day-102-2-Extra-GEP-Examples.md](Day-102-2-Extra-GEP-Examples.md).

## Diagram

```text
  accumulateConstantOffset / constfold path

  GEPOperator
       |
       |  for each index
       v
  +------------------+     struct      +------------------------+
  | classify type    |--------------->| DL.getStructLayout     |
  | at this level    |                |   -> FieldOffset(i)    |
  +--------+---------+                +-----------+------------+
           | array/ptr                          |
           v                                    v
  +------------------+                +------------------------+
  | idx * AllocSize  |                | Offset += field offset |
  | of element       |                +------------------------+
  +--------+---------+
           |
           v
  +------------------+
  | APInt Offset     |----> constant folder replaces GEP with
  +------------------+      ptr + offset  (or i8 gep)
```

This is a **data-structure / call-flow** view of constant GEP folding. `GEPOperator` is the common facade over `GetElementPtrInst` and constant expr GEPs. Walking indices consults `DataLayout` / `StructLayout` for field offsets and alloc sizes. When every index is constant, analysis passes prefer `accumulateConstantOffset` over reinventing offset math—wrong hand math is how “almost correct” AA bugs are born.

## 1. DataLayout object lifetime

`Module` owns a `DataLayout` (from the `target datalayout` string or default). Passes take `const DataLayout &` from the module. Never assume host `sizeof` equals target alloc size.

Parsing lives in [DataLayout.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/IR/DataLayout.cpp). Spec components are documented in LangRef’s Data Layout section.

## 2. StructLayout

`DataLayout::getStructLayout(StructType *)` returns field offsets, padding, and overall size. Non-packed structs insert padding to satisfy each element’s ABI alignment. Alloc size rounds up for array stride.

Packed structs (`<{ i8, i32 }>`) lay out with minimal padding (still watch trailing size rules).

## 3. GEP index list semantics

For

```llvm
gep %T, ptr %p, i64 %i0, i32 %i1, ...
```

- `%i0` scales by `sizeof(%T)` in address units (alloc size of `%T`).
- Subsequent indices depend on the type after applying previous indices (struct field vs array element).

Zero first index is common when `%p` already points at one `%T` object.

## 4. `inbounds` and poison (detail)

LangRef’s inbounds rules are subtle (one-past-end for the whole object, no signed overflow of indexing math in certain senses). Mid-end uses inbounds to justify NSW-like address arithmetic and AA facts. Dropping `inbounds` is safe but weaker; adding it requires proof.

## 5. Byte GEPs

```llvm
%q = getelementptr i8, ptr %p, i64 %n
```

This is the canonical “add `%n` bytes” form under opaque pointers. Many modern folds canonicalize to `i8` GEPs when representing raw offsets.

## 6. Constant folding entry points

[ConstantFolding.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/ConstantFolding.cpp) folds GEPs when bases and indices allow. InstCombine calls into these helpers. After folding, a GEP of globals may become `getelementptr ... @g, i32 0, i32 1` still, or a bitcast/inttoptr path depending on context—read the actual output.

## 7. `accumulateConstantOffset`

From [Operator.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/Operator.h):

- Returns false if any index prevents a constant offset.
- Fills `APInt` with the byte offset (pointer index units—usually bytes).

Used by AA, SCEV, sanitizers, and InstCombine.

## 8. Address spaces

Pointers in different address spaces are different types (`ptr addrspace(N)`). DataLayout’s `pN:` records size/align per space. GEP stays in the same address space. Casts between spaces are explicit (`addrspacecast`).

## 9. Vectors and scalable types

GEP into fixed vectors uses element indices. Scalable vectors (`<vscale x n x Ty>`) interact carefully with DL—do not assume a compile-time byte size. Prefer APIs that understand scalable Size.

## 10. Frontend lowering notes

Clang lowers `&s.x` / `a[i]` to GEP. It chooses IR struct types that match the C ABI layout for the triple (sometimes inserting padding fields explicitly as `i8` arrays, sometimes relying on LLVM padding). When debugging ABI breaks, compare Clang’s `%struct.*` definition + DL against the platform ABI document.

## 11. Common analysis pattern

```text
Base = getUnderlyingObject(Ptr);
if (accumulateConstantOffset(GEP, DL, Offset))
  // Base + Offset view
```

This underpins many “does this store touch that load?” answers for constant array indices.

## 12. Pitfalls specific to tooling

- Matching GEP patterns with regex on typed-pointer IR from old blogs.
- Forgetting the first index when porting examples.
- Using `getTypeStoreSize` for array stride (often need alloc size).
- Assuming `ptrtoint`/`inttoptr` roundtrip equals GEP for provenance—LangRef provenance / AA may disagree.

## 13. Reading order

1. LangRef getelementptr + Data Layout.
2. `StructLayout` usage in DataLayout.cpp.
3. `accumulateConstantOffset` implementation.
4. A ConstantFolding GEP test in `llvm/test`.
5. Examples file.

## 14. Check yourself (deep)

**Q1.** Difference between store size and alloc size for `{i8}`?  
**A1.** Alloc size may round up for alignment/array stride; store size is the raw store width.

**Q2.** Does `gep i8` need inbounds for correctness of raw pointer add?  
**A2.** Not for computing an address value; inbounds adds poison constraints / optimization power.

**Q3.** Who owns DataLayout?  
**A3.** The `Module` (target datalayout).

Continue with [Examples](Day-102-2-Extra-GEP-Examples.md).

## 15. Worked offset table (teaching DL)

Assume little-endian, `i32` ABI align 4, `i16` ABI align 2:

| Type | Store size | Alloc size | Notes |
|------|------------|------------|-------|
| `i8` | 1 | 1 | |
| `i32` | 4 | 4 | |
| `{i8,i32}` | 8 | 8 | 3 pad bytes after i8 |
| `<{i8,i32}>` | 5 | 5 or padded to align | packed; check DL |
| `[2 x {i8,i32}]` | — | 16 | stride = alloc size 8 |

Recompute on your machine’s Clang DL string rather than trusting this table blindly—the exercise is the point.

## 16. Pattern matching advice

When writing a pass that looks for field accesses:

1. Match `GetElementPtrInst` or `GEPOperator`.
2. Use `accumulateConstantOffset` for the constant case.
3. Fall back to SCEV for loop indices.
4. Never parse the printed IR text for offsets.

## 17. Global variable GEPs

`gep inbounds %T, ptr @g, i32 0, i32 1` is a common constant address expression. AA and const folding treat it as a field of a known global object—stronger than an arbitrary opaque pointer.
