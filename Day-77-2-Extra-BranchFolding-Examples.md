# Day 77 Extra: Branch folding examples

## Diagram

```text
   before                         after branch folding

   bb.1:                          bb.1:
     cmp ...                        cmp ...
     jne bb.3                       jne bb.3
   bb.2:                          bb.3:
     jmp bb.3                       ...
   bb.3:
     ...

   bb.2 was only a jump.
   Folding it makes the taken
   and fall-through edges point
   directly at the real target.

   a conditional branch whose
   condition is known becomes
   a plain jump, then folds away.
```

Branch folding deletes blocks that only jump, merges a block into its only predecessor, and removes a branch that can never be taken. It runs late, on machine code, so it sees the layout the assembler will emit. Tail merging is the related transform: identical tails of two blocks become one block with two predecessors.

## Example 1: Diamond with identical tails

```c
int diamond(int x, int *p) {
  if (x > 0) {
    *p = 1;
    return x;
  } else {
    *p = 1;
    return -x;
  }
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes d.c -o d.ll
llc d.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge -o -
llc d.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge=false -o -
```

**Expected:** With merge enabled, store-to-`*p` may appear once in a shared region; with merge disabled, duplicated stores. (IR opts may already share—disable passes / craft MIR-focused cases if needed.)

## Example 2: Debug branch-folder

```bash
llc d.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=branch-folder -o /dev/null
```

**Expected:** Tail merge / branch opt logs when something triggers.

## Example 3: Fall-through cleanup

```llvm
define void @ft(i1 %c) {
entry:
  br i1 %c, label %a, label %b
a:
  br label %b
b:
  ret void
}
```

```bash
llc ft.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Minimal jumps—possibly fall through from `a` into `b` without an explicit jmp.

## Example 4: Toggle flag diff

```bash
llc d.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge -o yes.s
llc d.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge=false -o no.s
diff -u no.s yes.s | head
```

**Expected:** Possible size/layout differences.

## Example 5 (counterexample): Placement may re-duplicate

```bash
llc d.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=block-placement -o /dev/null
```

**Expected:** Tail duplication messages possible. **Counterexample** to “tail merge is the last word on duplication”—Day 78 can intentionally duplicate for fall-through chains.

## Example 6: Structure dump

```bash
llc d.ll -mtriple=x86_64-unknown-linux-gnu -debug-pass=Structure -o /dev/null 2>&1 \
  | rg -i 'BranchFold|tail'
```

**Expected:** BranchFolder (or similarly named) pass in late pipeline near placement.

## Example 7: minsize attribute bias

```llvm
define i32 @diamond(i32 %x, ptr %p) minsize {
  %c = icmp sgt i32 %x, 0
  br i1 %c, label %pos, label %neg
pos:
  store i32 1, ptr %p
  ret i32 %x
neg:
  store i32 1, ptr %p
  %nx = sub i32 0, %x
  ret i32 %nx
}
```

```bash
llc diamond.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge -o -
```

**Expected:** Stronger bias to share the store tail under minsize—compare without `minsize`.

## Example 8: Multi-return epilog merge peek

```c
int m(int x, int *p) {
  if (x < 0) { *p = -1; return -1; }
  if (x == 0) { *p = 0; return 0; }
  *p = 1; return 1;
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes m.c -o m.ll
llc m.ll -mtriple=x86_64-unknown-linux-gnu -enable-tail-merge -debug-only=branch-folder -o /dev/null
llc m.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Possible shared store/ret patterns depending on MI identity after ISel/PEI; debug confirms whether merge fired.

## Example 9: Verify machine instrs

```bash
llc d.ll -mtriple=x86_64-unknown-linux-gnu -verify-machineinstrs -enable-tail-merge -o /dev/null
```

**Expected:** No verifier errors when merge runs.

## Example 10: Fall-through only (no merge needed)

```llvm
define void @chain(i1 %c) {
entry:
  br i1 %c, label %a, label %b
a:
  br label %b
b:
  ret void
}
```

```bash
llc chain.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=branch-folder -o /dev/null
llc chain.ll -mtriple=x86_64-unknown-linux-gnu -o -
```

**Expected:** Branch opts / empty cleanup dominate; may be little or no “tail merging” message—still a valid BranchFolder lesson.

<!-- expanded -->
