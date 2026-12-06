# Day 66 Extra: FastISel examples

## Diagram

```text
   IR instruction
        |
        +-- FastISel can it select this alone?
        |         |
        |        yes: emit one or two MachineInstrs
        |             and skip building a DAG for it
        |
        no: fall back to SelectionDAG for this
            instruction (or the whole block)

   -O0 prefers FastISel because building and
   combining a DAG costs more than the code
   quality FastISel gives up
```

FastISel selects one IR instruction at a time into machine code, with no DAG and no combiner. It handles the common operations. Anything awkward (a strange type, a complicated GEP, an exception edge) falls back to the full SelectionDAG builder for that instruction. The result is correct and fast to compile, and it leaves performance on the table, which is the right trade at `-O0`.

## Example 1: See FastISel debug at -O0

```llvm
define i32 @add(i32 %a, i32 %b) {
  %r = add i32 %a, %b
  ret i32 %r
}
```

```bash
llc add.ll -O0 -mtriple=x86_64-unknown-linux-gnu -debug-only=fastisel -o /dev/null
```

**Expected:** Messages showing FastISel lowering the add/ret (wording varies).

## Example 2: Disable FastISel

```bash
llc add.ll -O0 -mtriple=x86_64-unknown-linux-gnu -fast-isel=0 -debug-only=isel -o /dev/null
```

**Expected:** SelectionDAG ISel debug instead of FastISel.

## Example 3: Compare asm verbosity

```bash
llc add.ll -O0 -mtriple=x86_64-unknown-linux-gnu -o - | tee fast.s
llc add.ll -O2 -mtriple=x86_64-unknown-linux-gnu -o - | tee opt.s
```

**Expected:** -O0 longer, more moves; -O2 tighter. Illustrates intentional quality gap (FastISel + FastRA + no opts).

## Example 4: Fallback pressure with vectors

```llvm
define <4 x i32> @vadd(<4 x i32> %a, <4 x i32> %b) {
  %r = add <4 x i32> %a, %b
  ret <4 x i32> %r
}
```

```bash
llc vadd.ll -O0 -mtriple=x86_64-unknown-linux-gnu -debug-only=fastisel -o /dev/null
```

**Expected:** Either a FastISel vector path or an explicit fallback to DAG—both OK. Note which your tree does.

## Example 5 (counterexample): -O2 does not use FastISel as the main story

```bash
llc add.ll -O2 -mtriple=x86_64-unknown-linux-gnu -debug-only=fastisel -o /dev/null
```

**Expected:** Little/no FastISel activity; optimized codegen uses SelectionDAG (or GlobalISel if enabled at that level). **Counterexample** to “FastISel always runs.”

<!-- expanded -->

## Example 6: Loads without folding

```llvm
define i32 @loadadd(ptr %p, i32 %x) {
  %v = load i32, ptr %p
  %r = add i32 %v, %x
  ret i32 %r
}
```

```bash
llc loadadd.ll -O0 -mtriple=x86_64-unknown-linux-gnu -o -
llc loadadd.ll -O2 -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** -O0 often load into a reg then `add` reg,reg; -O2 often `add mem, reg`. Classic FastISel/quality gap (also RA/peephole contribute).

---

## Example 7: Many constants rematerialized

```llvm
define i32 @consts(i32 %x) {
  %a = add i32 %x, 1
  %b = add i32 %a, 2
  %c = add i32 %b, 3
  ret i32 %c
}
```

```bash
llc consts.ll -O0 -mtriple=x86_64-unknown-linux-gnu -o -
llc consts.ll -O2 -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** -O0 series of adds with immediates / moves; -O2 may fold to a single `add` of 6. Shows missing algebraic combine at FastISel time.

---

## Example 8: Abort / fallback observation with intrinsic

```llvm
define float @fsqrt(float %x) {
  %r = call float @llvm.sqrt.f32(float %x)
  ret float %r
}
declare float @llvm.sqrt.f32(float)
```

```bash
llc fsqrt.ll -O0 -mtriple=x86_64-unknown-linux-gnu -debug-only=fastisel -o /dev/null
llc fsqrt.ll -O0 -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Either a fast path for sqrt or a fallback message then still correct `sqrtss`/`jmp sqrt` style asm. Use debug to see which.

---

## Example 9: Side-by-side MI counts

```bash
llc add.ll -O0 -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o fast.mir
llc add.ll -O0 -mtriple=x86_64-unknown-linux-gnu -fast-isel=0 -stop-after=finalize-isel -simplify-mir -o dag.mir
grep -c '^[[:space:]]*[A-Z]' fast.mir dag.mir || true
```

**Expected:** Counts differ (or not, for tiny funcs)—the point is a reproducible comparison method for FastISel vs DAG at -O0.

---

## Example 10 (counterexample): Optimized builds ignore FastISel

```bash
llc add.ll -O3 -mtriple=x86_64-unknown-linux-gnu -debug-only=fastisel -o /dev/null
llc add.ll -O3 -mtriple=x86_64-unknown-linux-gnu -debug-only=isel -o /dev/null
```

**Expected:** FastISel silent; isel/DAG (or GISel if configured) active. **Counterexample** to “FastISel is the main ISel implementation.”

---

## Command card

| Intent | Flags |
|--------|-------|
| Force FastISel debug | `-O0 -debug-only=fastisel` |
| Force DAG at -O0 | `-O0 -fast-isel=0 -debug-only=isel` |
| Compare quality | `-O0` vs `-O2` asm |
| Develop coverage | check `-fast-isel-abort` in help-hidden |
