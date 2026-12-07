# Bridge 2: The In-Memory IR That Passes Actually Receive

Foundations 2–8 taught you to read `.ll` text. Day 0 and Day 1 immediately write C++ like `run(Function &F, ...)` and `ConstantFoldBinaryInstruction(Opcode, V1, V2)`. Day 3 covers the CFG and IR object model in depth, but you need the core mental model right now to read Day 0, Day 1, and Day 2 without guessing.

Deep dive: [Value, User, Use, and RTTI internals](Day-00-0-Foundation-Bridge-02-1-Extra-In-Memory-IR-DeepDive.md). Examples: [In-memory IR examples](Day-00-0-Foundation-Bridge-02-2-Extra-In-Memory-IR-Examples.md).

## Diagram

```text
  .ll text file                         In-memory C++ object graph
  -------------                         --------------------------
  target datalayout = "..."             Module
    |                                     |-- DataLayout
    v                                     |-- GlobalVariable list
  define i32 @f(i32 %a) {                 +-- Function @f
  entry:                                        |-- Argument %a
    %x = add i32 %a, 1                          +-- BasicBlock %entry
    ret i32 %x                                        |-- Instruction (add)
  }                                                   +-- Instruction (ret)

  Class hierarchy (every box is an llvm::Value*):
                       Value
                      /     \
                  User       Argument, BasicBlock
                 /    \
       Instruction    Constant
       (add, load,    (ConstantInt, ConstantFP,
        br, phi...)    GlobalValue, ConstantExpr...)
```

Read both halves together. Every named thing in a `.ll` file (`@f`, `%a`, `%entry`, `%x`, `1`) is a C++ object whose base class is `llvm::Value`. A pass does not scan text; it walks these C++ pointers.

## 1. The container hierarchy: `Module` -> `Function` -> `BasicBlock` -> `Instruction`

When the Pass Manager calls your pass:

- A **`ModulePass`** receives `Module &M`. It can inspect globals, function declarations, and every function body.
- A **`FunctionPass`** (like `InstCombine` or `SROA`) receives `Function &F`. It iterates over `BasicBlock`s inside `F`, and `Instruction`s inside each `BasicBlock`.
- A **`LoopPass`** receives `Loop &L` (a subset of `BasicBlock`s inside a `Function`).

Inside a `Function`, `BasicBlock`s form a doubly-linked list, and inside each `BasicBlock`, `Instruction`s form a doubly-linked list ending in a **terminator** (`ret`, `br`, `switch`, `unreachable`).

## 2. Everything is a `Value` (and why `Constant` is a `Value`)

In Day 1, `ConstantFolder` checks whether both operands of `CreateAdd(LHS, RHS)` are `Constant`s. How can an operand be *either* an `Instruction` (like `%a + 1`) *or* a literal number (like `5`)?

Because both inherit from **`llvm::Value`**:

- **`Value`**: Anything that has a `Type *` and can be used as an operand by other instructions.
- **`User`** (subclass of `Value`): A `Value` that *uses* other `Value`s as operands.
  - **`Instruction`**: A `User` representing a runtime operation (`add`, `load`, `icmp`, `phi`).
  - **`Constant`**: A `User` whose value is known at compile time (`ConstantInt`, `ConstantFP`, `ConstantPointerNull`, `ConstantExpr`, `GlobalValue`).

This is why `Instruction::getOperand(0)` returns a `Value *`. That `Value *` might point to:
- an `Argument` (`%a`),
- an earlier `Instruction` (`%x`), or
- a `ConstantInt` (`i32 1`).

## 3. LLVM RTTI: `isa<>`, `cast<>`, `dyn_cast<>`

LLVM compiles without C++ standard RTTI (`dynamic_cast`). Instead, every optimization pass uses LLVM's lightweight casting helpers:

```cpp
// Check type without casting:
if (llvm::isa<llvm::ConstantInt>(V)) { ... }

// Cast when you already know the type (asserts if wrong):
auto *CI = llvm::cast<llvm::ConstantInt>(V);

// Check and cast in one step (returns nullptr if not a ConstantInt):
if (auto *CI = llvm::dyn_cast<llvm::ConstantInt>(V)) {
  // Safe to use CI->getSExtValue() or CI->getValue()
}
```

When you read `ConstantFold.cpp` or `InstCombine` in Days 1–2, you will see `dyn_cast<ConstantInt>(Op)` and `dyn_cast<BinaryOperator>(I)` on almost every other line. That is just the pass asking: *"Which subclass of `Value` is this operand?"*

## 4. Def-Use chains: how folding replaces an instruction

Because `Value` tracks every `User` that points to it (its **use list**), replacing a folded instruction does not require searching the whole function:

```cpp
// Suppose I is "%s = add i32 2, 3" and ConstantFoldInstruction returns C ("i32 5").
I->replaceAllUsesWith(C); // Every instruction using %s now points directly to i32 5
I->eraseFromParent();     // Remove the dead add instruction from its BasicBlock
```

`replaceAllUsesWith` (often written **RAUW**) is the single most common mutation in LLVM passes. It is only safe and O(uses) because SSA guarantees one definition per value and `Value` maintains the use list.

## 5. `DataLayout`: why Target Info is attached to the `Module`

Day 1 splits constant folding into two places: `IR/ConstantFold.cpp` (target-independent) and `Analysis/ConstantFolding.cpp` (needs `DataLayout`).

Every `llvm::Module` carries a `DataLayout` string (printed at the top of `.ll` files as `target datalayout = "..."`). It tells passes:
- How wide a pointer is (e.g., 64-bit vs 32-bit).
- Endianness (little vs big endian).
- Alignment and struct padding rules.

Passes retrieve it with `F.getParent()->getDataLayout()` (or `M.getDataLayout()`). Without it, a pass cannot fold `getelementptr` byte offsets or `ptrtoint` casts.

## Hands-on

Generate an IR file and inspect the parts that map to `Module`, `DataLayout`, `Function`, `BasicBlock`, and `Value`:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes -xc - -o - << 'EOF'
struct Pair { int a; int b; };
int sum(struct Pair *p, int k) {
  return p->b + k;
}
EOF
```

In the output, point at:
1. `target datalayout = "..."` -> `Module::getDataLayout()`
2. `define i32 @sum(ptr %p, i32 %k)` -> `Function` + two `Argument`s
3. `entry:` -> `BasicBlock`
4. `getelementptr`, `load`, `add`, `ret` -> `Instruction`s inside that `BasicBlock`

## Pitfalls

- **Confusing `.ll` variable names (`%0`, `%x`) with runtime requirements.** Names in `.ll` are optional debug/readability labels on `Value` objects. Inside passes, instructions point to `Value *` directly, not by string name.
- **Using `cast<T>(V)` when `V` might not be a `T`.** `cast` aborts in debug builds if the type doesn't match; use `dyn_cast<T>(V)` unless you checked `isa<T>(V)` first.
- **Forgetting `eraseFromParent()` after `replaceAllUsesWith()`.** Replacing uses leaves the old instruction in the `BasicBlock` with zero uses until it is explicitly erased or cleaned up by DCE.

## Check yourself

1. What is the common base class of `Instruction`, `Argument`, and `ConstantInt`?
2. Why does `Analysis/ConstantFolding.cpp` need `DataLayout` while `IR/ConstantFold.cpp` does not?
3. What does `I->replaceAllUsesWith(C)` do in terms of the def-use graph?

**Answers.** (1) `llvm::Value`. (2) Target-dependent folds like struct `getelementptr` offsets and `ptrtoint` widths depend on pointer size, alignment, and endianness. (3) It rewires every `User` that referenced `I` to point to `C` instead.
