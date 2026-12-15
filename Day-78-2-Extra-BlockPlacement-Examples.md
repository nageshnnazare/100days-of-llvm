# Day 78 Extra: Block placement examples

## Diagram

```text
   CFG edges with frequencies          laid-out order

        entry                              entry
        /   \  (hot)                       hot body
     cold   hot                           fall through
      |      |                            into the hot
      v      v                            successor
     join   join
                                          cold is placed
   block placement puts the               out of line
   hotter successor as the
   fall-through. The cold
   edge becomes a taken branch.
```

Machine block placement orders basic blocks in the function so the common path falls through and the rare path is a forward or backward branch. It reads branch probabilities from `!prof` metadata or from heuristics. A loop's latch is placed so the backedge is the taken or the fall-through edge the target prefers. This is a layout pass: it does not delete code.

## Example 1: Debug placement

```llvm
define i32 @cls(i32 %x) {
entry:
  %c = icmp eq i32 %x, 0
  br i1 %c, label %rare, label %hot
hot:
  %r = shl i32 %x, 1
  ret i32 %r
rare:
  ret i32 0
}
```

```bash
llc cls.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=block-placement -o /dev/null
llc cls.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Hot path laid out for fall-through from entry when heuristics mark eq-zero as less likely (or with profile). Rare block may sit after a jump.

## Example 2: Explicit profile weights

```llvm
define i32 @cls2(i32 %x) {
entry:
  %c = icmp eq i32 %x, 0
  br i1 %c, label %rare, label %hot, !prof !0
hot:
  %r = shl i32 %x, 1
  ret i32 %r
rare:
  ret i32 0
}
!0 = !{!"branch_weights", i32 1, i32 1000}
```

```bash
llc cls2.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Strong preference to fall through into `hot`; `rare` out-of-line. (Weight operand order must match LangRef for your revision—verify which edge is first.)

## Example 3: Loop layout peek

```c
int sum(int *a, int n) {
  int s = 0;
  for (int i = 0; i < n; ++i) s += a[i];
  return s;
}
```

```bash
clang -O2 -S sum.c -o - | less
llc sum.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=block-placement -o /dev/null
```

**Expected:** Tight loop body contiguous; debug mentions loop chains/rotation.

## Example 4: Compare to BranchFolder debug

```bash
llc cls2.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=branch-folder -o /dev/null
llc cls2.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=block-placement -o /dev/null
```

**Expected:** Different passes; both may touch CFG/layout-related structures.

## Example 5 (counterexample): Placement is not hotcoldsplit

```bash
opt -passes=hotcoldsplit -S big.ll -o -   # IR outlining when applicable
llc big.ll -debug-only=block-placement -mtriple=x86_64-unknown-linux-gnu -o /dev/null
```

**Expected:** Different mechanisms. **Counterexample** to renaming Day 78 as hot/cold splitting.

## Example 6: Structure dump

```bash
llc cls.ll -mtriple=x86_64-unknown-linux-gnu -debug-pass=Structure -o /dev/null 2>&1 \
  | rg -i 'placement|BranchFold'
```

**Expected:** MachineBlockPlacement and BranchFolder both listed—note relative order.

## Example 7: Flip weights

```llvm
define i32 @flip(i32 %x) {
entry:
  %c = icmp eq i32 %x, 0
  br i1 %c, label %a, label %b, !prof !0
a:
  ret i32 1
b:
  ret i32 2
}
!0 = !{!"branch_weights", i32 1000, i32 1}
```

```bash
llc flip.ll -mtriple=x86_64-unknown-linux-gnu -o -
# then swap weights to 1,1000 and compare
```

**Expected:** Fall-through preference flips with weights (verify weight→successor mapping).

## Example 8: Alignment directives on hot loops

```bash
clang -O2 -S sum.c -o - | rg -n 'p2align|sum' | head
```

**Expected:** Possible `.p2align` near hot loop headers—layout/fetch related, visible after emission.

## Example 9: Count jumps on hot path

```bash
llc cls2.ll -mtriple=x86_64-unknown-linux-gnu -o - | rg -n 'j[a-z]+|ret' | head
```

**Expected:** Hot path shows fall-through structure; cold path marked by a jump away (pattern depends on weights).

## Example 10: Debug both folder and placement

```bash
llc cls2.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=branch-folder -o /dev/null
llc cls2.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=block-placement -o /dev/null
```

**Expected:** Separate narratives—merge/branch-opt vs chain/dup decisions—on the same function.

## Example 11: Entry label order sanity

```bash
llc cls2.ll -mtriple=x86_64-unknown-linux-gnu -o - | rg -n '^[a-zA-Z0-9_.]+:' | head
```

**Expected:** Function label, then hot path labels earlier than cold when placement worked—interpret cautiously with mangling/local labels.

<!-- expanded -->
