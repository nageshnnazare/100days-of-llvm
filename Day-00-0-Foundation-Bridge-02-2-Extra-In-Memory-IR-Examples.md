# Bridge 2 extra: In-memory IR examples

Companion to [Bridge 2](Day-00-0-Foundation-Bridge-02-0-In-Memory-IR-for-Passes.md). Deep dive: [Value, User, Use, and RTTI internals](Day-00-0-Foundation-Bridge-02-1-Extra-In-Memory-IR-DeepDive.md).

## Diagram

```text
  .ll text:                        What the pass sees in C++:
  %sum = add i32 %x, 1             BinaryOperator *I
                                     |-- I->getOpcode() == Instruction::Add
                                     |-- I->getOperand(0) -> Argument* (%x)
                                     |-- I->getOperand(1) -> ConstantInt* (1)
                                     \-- I->users()       -> [ReturnInst*]
```

## Example 1: Matching an instruction in C++ (`dyn_cast`)

Suppose a pass wants to recognize `x + 0` inside `Function &F`:

```cpp
for (BasicBlock &BB : F) {
  for (Instruction &I : BB) {
    if (auto *BO = llvm::dyn_cast<llvm::BinaryOperator>(&I)) {
      if (BO->getOpcode() == llvm::Instruction::Add) {
        if (auto *CI = llvm::dyn_cast<llvm::ConstantInt>(BO->getOperand(1))) {
          if (CI->isZero()) {
            // Matched "add %x, 0"!
          }
        }
      }
    }
  }
}
```

Notice how `.ll` variable names (`%sum`, `%x`) are never touched; everything is pointer and `ValueID` checks.

## Example 2: Rewiring uses with `replaceAllUsesWith`

Given:

```llvm
define i32 @f(i32 %x) {
  %a = add i32 %x, 0
  %b = mul i32 %a, 3
  ret i32 %b
}
```

When the pass calls:

```cpp
BO->replaceAllUsesWith(BO->getOperand(0)); // replace %a with %x
BO->eraseFromParent();
```

`%b`'s operand 0 (`Use`) is relinked from `%a` to `%x`, and `%a` is deleted:

```llvm
define i32 @f(i32 %x) {
  %b = mul i32 %x, 3
  ret i32 %b
}
```

## Example 3: Why `DataLayout` lives on `Module`

```c
struct S { char c; int x; };
int get_x(struct S *s) { return s->x; }
```

Generate the IR:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes -xc - -o - << 'EOF'
struct S { char c; int x; };
int get_x(struct S *s) { return s->x; }
EOF
```

Look at `target datalayout = "..."` at line 1 and `getelementptr inbounds nuw %struct.S, ptr %0, i32 0, i32 1`. Only `M.getDataLayout()` tells a pass whether field `1` (`x`) sits at byte offset `4` (3 bytes of padding after `char c`).

## Example 4: Counterexample — erasing during a plain range-for loop

```cpp
// BUG: Undefined behavior! Erasing I invalidates BB's iterator.
for (Instruction &I : BB) {
  if (I.use_empty() && !I.mayHaveSideEffects())
    I.eraseFromParent();
}

// FIX: Advance iterator before body runs.
for (Instruction &I : llvm::make_early_inc_range(BB)) {
  if (I.use_empty() && !I.mayHaveSideEffects())
    I.eraseFromParent();
}
```
