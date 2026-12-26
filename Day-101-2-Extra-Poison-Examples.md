# Day 101 Extra: Poison — Examples

See [Day-101-0-Poison-and-Freeze.md](Day-101-0-Poison-and-Freeze.md). Deep dive: [Day-101-1-Extra-Poison-DeepDive.md](Day-101-1-Extra-Poison-DeepDive.md).

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes=instcombine -S file.ll -o file.out.ll
```

## Diagram

```text
BEFORE (poison can reach br):

  %s = add nsw i32 %x, %y
  %c = icmp ne i32 %s, 0
  br i1 %c, label %t, label %f
        |                |
        v                v
      poison? ----UB---> control

AFTER (freeze cuts the wire):

  %s = add nsw i32 %x, %y
  %f = freeze i32 %s
  %c = icmp ne i32 %f, 0
  br i1 %c, label %t, label %f
        |
        v
   concrete i1 (not poison)
```

The before shape shows a classic poison highway: overflow flags create poison, `icmp` propagates it, `br` is the illegal use. The after shape is the IR pattern many speculative transforms emit—`freeze` sits between the math and the control edge. Use this picture when reading diffs that “only added freeze”: that single instruction is the entire correctness fix.

---

## Example 1: `nsw` add feeding a compare

### Input

```c
int pos(int a, int b) {
  return (a + b) > 0;
}
```

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes pos.c -o pos.ll
grep -E 'add|icmp' pos.ll
opt -passes=instcombine -S pos.ll -o pos.ic.ll
```

### Expected result

IR typically shows `add nsw` (C signed overflow UB) and an `icmp` on the sum. InstCombine may reshape the compare but should not invent *extra* poison sources without proof.

### Why

Language UB ↔ `nsw` ↔ poison on overflow is the intended encoding.

### Counterexample

Hand-written IR: same `add` **without** `nsw`, then a pass that adds `nsw` “because C would”—illegal if this IR is not from that C proof context.

---

## Example 2: Explicit `freeze` before branch

### Input

```llvm
define i32 @f(i32 %x, i32 %y) {
  %s = add nsw i32 %x, %y
  %fr = freeze i32 %s
  %c = icmp eq i32 %fr, 0
  br i1 %c, label %z, label %nz
z:
  ret i32 0
nz:
  ret i32 1
}
```

### Commands

```bash
opt -passes=instcombine -S freeze_br.ll -o freeze_br.out.ll
opt -passes=verify -disable-output freeze_br.ll
```

### Expected result

Verifier accepts. InstCombine may keep `freeze` if it cannot prove `%s` non-poison, or fold freeze away if it can.

### Why

`freeze` makes the branch condition defined even if `%s` were poison.

### Counterexample

Delete `freeze` and claim “same function” under a caller that may pass values causing `nsw` overflow without source-level UB—semantics diverge.

---

## Example 3: `noundef` parameter contract

### Input

```llvm
define i32 @callee(i32 noundef %x) {
  ret i32 %x
}
define i32 @caller(i32 %a, i32 %b) {
  %s = add nsw i32 %a, %b
  %r = call i32 @callee(i32 %s)
  ret i32 %r
}
```

### Commands

```bash
opt -passes=instcombine -S noundef.ll -o noundef.out.ll
```

### Expected result

Call remains; if `%s` can be poison, the call is UB by `noundef`. Optimizers may assume `%x` in callee is non-poison.

### Why

`noundef` is a hard contract at the ABI edge.

### Counterexample

Callee without `noundef`: poison may propagate into `%x` legally as a value; passes cannot assume definedness.

---

## Example 4: Flag dropping on reassociation

### Input

```llvm
define i32 @reassoc(i32 %x, i32 %y) {
  %a = add nsw i32 %x, 1
  %b = add nsw i32 %a, %y
  ret i32 %b
}
```

### Commands

```bash
opt -passes=instcombine -S reassoc.ll -o reassoc.out.ll
cat reassoc.out.ll
```

### Expected result

Often a single `add` or reassociated adds where **`nsw` may be absent** on the rewritten ops even though both original adds had `nsw`.

### Why

Preserving `nsw` on a new association can introduce poison for inputs that did not poison the original.

### Counterexample

A wrong mental model: “both had nsw ⇒ result add must have nsw.” Alive2-style reasoning rejects that refinement in general.

---

## Example 5: `poison` constant in IR

### Input

```llvm
define i32 @p() {
  ret i32 poison
}
```

### Commands

```bash
opt -passes=verify -disable-output poison_ret.ll
opt -passes=instcombine -S poison_ret.ll
```

### Expected result

Valid IR; callers that use the return in a branch without freeze invoke UB. InstCombine may propagate `poison`.

### Why

`poison` is a first-class constant in textual LLVM IR.

### Counterexample

`ret i32 undef` — related but legacy multi-choice story; do not treat as identical in every fold.

---

## Example 6: Freeze of freeze

### Input

```llvm
define i32 @ff(i32 %x) {
  %f1 = freeze i32 %x
  %f2 = freeze i32 %f1
  ret i32 %f2
}
```

### Commands

```bash
opt -passes=instcombine -S ff.ll -o ff.out.ll
```

### Expected result

Second freeze typically redundant; InstCombine should collapse to one freeze (or none if `%x` already guaranteed defined).

### Why

Freeze output is never poison; freezing again does nothing semantically.

### Counterexample

Freezing two **different** poison-producing SSA values separately—each freeze picks independently; cannot CSE freezes of different sources as if they shared bits.

---

## Hands-on checklist

1. Build Example 1 from C; note `nsw`.
2. Insert/remove freeze as in the diagram; explain UB.
3. Grep InstCombine tests for `freeze` and `DroppedFlags` / `nsw`.
4. Read LangRef paragraphs; match each example to a sentence.

## Pitfalls while experimenting

- Opaque pointers only: use `ptr`, not typed pointers, in any hand-written memory examples.
- Do not invent Clang source line numbers in notes when pasting IR.
- `-O1 -Xclang -disable-llvm-passes` keeps frontend flags visible before instcombine reshapes them.
