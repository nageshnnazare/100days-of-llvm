# Day 64 Extra: DAGCombiner examples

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

## Example 1: add zero / mul two

```llvm
define i32 @f(i32 %x) {
  %a = add i32 %x, 0
  %b = mul i32 %a, 2
  ret i32 %b
}
```

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=dagcombiner -o /dev/null
llc f.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Combiner removes `+0`; `*2` becomes `shl` or selects as LEA. Asm without a literal `imull $2`.

## Example 2: zext+trunc roundtrip

```llvm
define i8 @g(i8 %x, i8 %y) {
  %xz = zext i8 %x to i32
  %yz = zext i8 %y to i32
  %s = add i32 %xz, %yz
  %t = trunc i32 %s to i8
  ret i8 %t
}
```

```bash
llc g.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=dagcombiner -o /dev/null
llc g.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Often collapses toward an 8-bit add (`addb`) via combines + legal/ISel—not a full 32-bit add with pointless extends in the final asm.

## Example 3: Watch stages in debug

```bash
llc f.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=dagcombiner -o /dev/null 2>&1 | head -n 80
```

**Expected:** Multiple combine banners/phases around legalization. Same fold may appear only in an early or late stage.

## Example 4: Target-dependent constant mul

```llvm
define i32 @mul3(i32 %x) {
  %r = mul i32 %x, 3
  ret i32 %r
}
```

```bash
llc mul3.ll -mtriple=x86_64-unknown-linux-gnu -o -
llc mul3.ll -mtriple=aarch64-unknown-linux-gnu -o -
```

**Expected:** x86 often `leal (%rdi,%rdi,2), %eax`; AArch64 may use `madd`/`add`+`lsl`. Combiner + target patterns differ—same IR, different DAG rewrites.

## Example 5 (counterexample): Volatile load not combined away

```llvm
define i32 @vol(ptr %p) {
  %a = load volatile i32, ptr %p
  %b = load volatile i32, ptr %p
  %s = add i32 %a, %b
  ret i32 %s
}
```

```bash
llc vol.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Two loads remain in asm. **Counterexample** to “combiner CSEs everything”—volatility blocks combining loads.

<!-- expanded -->

## Example 6: shl 0 / identity clears

```llvm
define i32 @id(i32 %x) {
  %a = shl i32 %x, 0
  %b = or i32 %a, 0
  ret i32 %b
}
```

```bash
llc id.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=dagcombiner -o /dev/null
llc id.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Identities disappear; asm is essentially a move/return of `%x`.

---

## Example 7: Boolean zext fold theme

```llvm
define i32 @boolsel(i32 %x, i32 %y) {
  %c = icmp eq i32 %x, %y
  %z = zext i1 %c to i32
  ret i32 %z
}
```

```bash
llc boolsel.ll -mtriple=x86_64-unknown-linux-gnu -o -
llc boolsel.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=dagcombiner -o /dev/null
```

**Expected:** SetCC + materialize 0/1 via `setcc`/`movzbl` style—combiner/ISel cooperate on boolean widths.

---

## Example 8: Address canonicalization toward LEA

```llvm
define ptr @gep(ptr %p, i64 %i) {
  %o = mul i64 %i, 4
  %g = getelementptr i8, ptr %p, i64 %o
  ret ptr %g
}
```

```bash
llc gep.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Often a single `lea` with scaled index, not explicit `imul`+$add. Combiner + ISel ComplexPattern share credit—dump DAG to see `add`/`shl` forms before select.

---

## Example 9: FP contract FMF matters

```llvm
define float @mac(float %a, float %b, float %c) {
  %m = fmul contract float %a, %b
  %r = fadd contract float %m, %c
  ret float %r
}
```

```bash
llc mac.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -o -
```

**Expected:** May become `vfmadd` family. Redo without `contract` and compare—combiner/ISel must respect FMF.

---

## Example 10 (counterexample): Atomic load not CSE’d like free loads

```llvm
define i32 @atom(ptr %p) {
  %a = load atomic i32, ptr %p unordered, align 4
  %b = load atomic i32, ptr %p unordered, align 4
  %s = add i32 %a, %b
  ret i32 %s
}
```

```bash
llc atom.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Two loads remain (atomics are not ordinary CSE targets). **Counterexample** alongside the volatile example—side-effecting loads survive.

---

## Mini table

| Pattern | Combined? |
|---------|-----------|
| `add x, 0` | Yes |
| `mul x, 2` | Yes → shl/LEA |
| Dual volatile load | No |
| Dual atomic load | No |
| `and x,255` then trunc i8 | Often yes |
