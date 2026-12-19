# Day 91 Extra: Testing Examples

You can run the `opt | FileCheck` examples without a full LLVM build if both tools are installed.

---

## Diagram

```text
   llvm/test/Transforms/InstCombine/add.ll

   ; RUN: opt -passes=instcombine -S < %s | FileCheck %s

   define i32 @f(i32 %x) {
     %a = add i32 %x, 0
     ret i32 %a
   }
   ; CHECK-LABEL: @f(
   ; CHECK-NEXT:    ret i32 %x

   llvm-lit runs the RUN line.
   FileCheck matches the CHECK lines
   against opt's stdout.
   A mismatch fails the test.
```

A regression test is a small IR file with a `RUN` line and `CHECK` lines. `llvm-lit` executes the command. FileCheck requires the output to contain the CHECK lines in order. The test fails when a later edit silently stops folding `add x, 0`. `update_test_checks.py` regenerates the CHECK lines from a run you have already inspected.

## Example 1: A passing InstCombine test

Save as `addzero.ll`:

```llvm
; RUN: opt -passes=instcombine -S < %s | FileCheck %s

define i32 @add_zero(i32 %x) {
; CHECK-LABEL: define i32 @add_zero(
; CHECK-NEXT:    ret i32 %x
  %a = add i32 %x, 0
  ret i32 %a
}
```

```bash
opt -passes=instcombine -S < addzero.ll | FileCheck addzero.ll
echo $?
```

**Expected:** exit 0, no output. FileCheck is silent on success.

**Why:** `add x, 0` folds to `x`, and `CHECK-NEXT` requires the `ret` to be the next line, so a leftover `add` fails the test.

**Counterexample:** delete `-passes=instcombine` from a manual run (`opt -S`) and FileCheck fails because the `add` is still there. The test is pinned to the pass, which is what you want.

---

## Example 2: Capture the name

```llvm
; RUN: opt -passes=instcombine -S < %s | FileCheck %s

define i32 @dbl(i32 %x) {
; CHECK-LABEL: define i32 @dbl(
; CHECK-NEXT:    [[R:%.*]] = shl i32 [[X:%.*]], 1
; CHECK-NEXT:    ret i32 [[R]]
  %a = mul i32 %x, 2
  ret i32 %a
}
```

**Expected:** pass. The shift's destination name is whatever InstCombine emitted; `[[R:%.*]]` captures it.

**Counterexample:** write `CHECK-NEXT: %a = shl` instead. InstCombine often renames or replaces the instruction, and the test fails even though the fold is correct. Matching hard-coded SSA names is the most common way to write a bad test.

---

## Example 3: Two prefixes

```llvm
; RUN: opt -passes=dce -S < %s | FileCheck %s --check-prefix=DCE
; RUN: opt -passes=adce,simplifycfg -S < %s | FileCheck %s --check-prefix=ADCE

define i32 @f(i1 %c, i32 %x) {
; DCE-LABEL: define i32 @f(
; DCE:         br i1
; ADCE-LABEL: define i32 @f(
; ADCE-NOT:    br i1
; ADCE:        ret i32 %x
entry:
  br i1 %c, label %t, label %f
t:
  %dead = mul i32 %x, 3
  br label %j
f:
  br label %j
j:
  ret i32 %x
}
```

**Expected:** DCE keeps a branch (the dead multiply goes away but the diamond can remain). ADCE plus SimplifyCFG removes the branch.

**Why:** one IR body, two oracles. This is the Day 7 distinction encoded as a test.

**Counterexample:** if you drop `--check-prefix`, FileCheck looks for `CHECK:` and finds none, and the default is to fail when no checks match (`FileCheck` error: "no check strings found" or it succeeds vacuously depending on version — current FileCheck errors if a prefix has no checks). Always pass the prefix you wrote.

---

## Example 4: Verifier failure

```llvm
; RUN: not opt -passes=verify -disable-output %s

define i32 @bad(i1 %c, i32 %x) {
entry:
  br i1 %c, label %L, label %J
L:
  %a = add i32 %x, 1
  br label %J
J:
  ret i32 %a
}
```

**Expected:** `not` succeeds because `opt` exits non-zero. `%a` does not dominate the return.

**Counterexample:** remove `not`. The test fails because the verifier is *supposed* to reject this. A test that expects failure and forgets `not` is red. A test that expects success and has a stray `not` is also red. Read the first line before you debug the IR.

---

## Example 5: `CHECK-NOT` horizon

```llvm
; RUN: opt -passes=instcombine -S < %s | FileCheck %s

define i32 @keepdiv(i32 %x, i32 %y) {
; CHECK-LABEL: define i32 @keepdiv(
; CHECK-NOT: shl
; CHECK: udiv
; CHECK: ret
  %d = udiv i32 %x, %y
  ret i32 %d
}
```

**Expected:** pass. There is no shift, and `udiv` remains because InstCombine cannot turn a general unsigned div into a shift.

**Counterexample:** `CHECK-NOT: udiv` would fail, correctly. Now move `CHECK-NOT: udiv` *after* `CHECK: ret`. Depending on placement, `CHECK-NOT` only scans up to the next check or through the rest of the region. Put negative checks in a deliberate window, between the label and the `ret` check, so they cannot be satisfied by a different function later in the file.

---

## Example 6: A tiny interestingness test for `llvm-reduce`

`crash.sh`:

```bash
#!/bin/sh
# Exit 0 if opt still crashes (interesting).
not --crash opt -passes=instcombine -disable-output "$1"
```

```bash
chmod +x crash.sh
llvm-reduce --test=./crash.sh input.ll -o reduced.ll
```

**Expected:** if `input.ll` does not crash, the script never returns 0, and `llvm-reduce` reports that the input is not interesting. That is the script working.

**Counterexample:** `exit 0` at the top of the script makes every reduction interesting, and the reducer deletes everything it can. Always run `./crash.sh input.ll; echo $?` and `./crash.sh /dev/null; echo $?` first. You want 0 then non-zero.

---

## Make it a habit

For any day in this repo, the experiment you already ran is one `CHECK-LABEL` away from a regression test. When you write the Day 93 pass, this file is the template for its test.
