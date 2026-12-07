# Bridge 2 extra: Value, User, Use, and RTTI internals

Companion to [Bridge 2](Day-00-0-Foundation-Bridge-02-0-In-Memory-IR-for-Passes.md). Examples: [In-memory IR examples](Day-00-0-Foundation-Bridge-02-2-Extra-In-Memory-IR-Examples.md).

## Diagram

```text
  Def-Use & Use-Def in memory:

    %a = add i32 %x, 1             %b = mul i32 %a, 2
    +-------------------+          +-------------------+
    | Instruction (add) | <------- | Use (operand 0)   |
    |  UseList: [%b]    |          | Instruction (mul) |
    +-------------------+          +-------------------+
       |             |
       v (op 0)      v (op 1)
    Argument %x   ConstantInt 1

  Walking forward (Def -> Uses):   for (User *U : A->users())
  Walking backward (Use -> Def):   for (Value *Op : B->operands())
```

Read the two directions. `operands()` walks backward from an instruction to the values it reads. `users()` walks forward from a value to every instruction (or `ConstantExpr` / global) that reads it. Both are O(1) per step because `llvm::Use` nodes form a doubly-linked list on `Value`.

## 1. Where the classes live

| Class | Header | Role |
| --- | --- | --- |
| `Value` | `llvm/include/llvm/IR/Value.h` | Base class of all SSA values; holds `Type *` and `Use *UseList` |
| `Use` | `llvm/include/llvm/IR/Use.h` | One edge from a `User` to a `Value` |
| `User` | `llvm/include/llvm/IR/User.h` | A `Value` that owns an array of `Use` operands |
| `Instruction` | `llvm/include/llvm/IR/Instruction.h` | A `User` inside a `BasicBlock` (`ilist_node`) |
| `Constant` | `llvm/include/llvm/IR/Constant.h` | A `User` whose value is compile-time constant (uniqued per `LLVMContext`) |
| `DataLayout` | `llvm/include/llvm/IR/DataLayout.h` | Target pointer sizes, ABI alignments, struct offsets |

## 2. Why `Constant`s are uniqued in `LLVMContext`

Unlike `Instruction`s (which belong to a `BasicBlock` and are deleted when dead), `Constant`s (`ConstantInt`, `ConstantFP`, `ConstantExpr`) are **owned by `LLVMContext` and deduplicated**:
- Calling `ConstantInt::get(Ty, 42)` twice returns the **exact same pointer**.
- That means pointer equality (`V == ConstantInt::get(Ty, 42)`) works, and you never call `eraseFromParent()` on a `Constant`.

## 3. How `replaceAllUsesWith` (RAUW) works

In `llvm/lib/IR/Value.cpp`, `Value::replaceAllUsesWith(Value *New)`:
1. Walks `this->use_begin()` to `this->use_end()`.
2. Updates each `Use` edge so it points to `New` instead of `this`, moving the `Use` node into `New`'s use list.
3. Leaves `this->use_empty() == true`, making it safe for the pass (or DCE) to erase `this`.

## 4. How LLVM RTTI (`isa`, `cast`, `dyn_cast`) works without C++ RTTI

Defined in `llvm/include/llvm/Support/Casting.h`:
- Every `Value` stores a `ValueID` enum (`Value::getValueID()`).
- Each subclass implements `static bool classof(const Value *V)` checking that enum (or range of enums).
- `dyn_cast<BinaryOperator>(V)` simply calls `BinaryOperator::classof(V)` and `static_cast`s if true—zero vtable/RTTI overhead.

## 5. `ilist` containers for `Function`, `BasicBlock`, and `Instruction`

`Module` holds an `ilist<Function>`, `Function` holds an `ilist<BasicBlock>`, and `BasicBlock` holds an `ilist<Instruction>`.
- Because they are intrusive doubly-linked lists, inserting or moving an instruction (`I->moveBefore(Other)`) is O(1) pointer relinking.
- **Iterator trap:** Calling `I->eraseFromParent()` unlinks and frees `I` immediately. Always use `for (Instruction &I : llvm::make_early_inc_range(BB))` when erasing during iteration.

## Check yourself

1. Which class represents the edge between a `User` and an operand `Value`?
2. Why don't passes ever call `eraseFromParent()` on a `ConstantInt`?
3. How does `dyn_cast<ConstantInt>(V)` check the type of `V` without C++ `dynamic_cast`?

**Answers.** (1) `llvm::Use`. (2) `Constant`s are uniqued and owned by `LLVMContext`, not by any `BasicBlock`. (3) It calls `ConstantInt::classof(V)`, which checks `V->getValueID()`.
