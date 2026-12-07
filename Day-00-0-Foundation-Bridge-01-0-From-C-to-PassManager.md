# Bridge 1: From C source to the Pass Manager

Foundations 1–8 showed you what `.ll` files look like. Day 0 jumps straight into `PassBuilder` and `FunctionPassManager`, and Day 1 jumps into `IRBuilder::CreateAdd` and `ConstantFolder`. This note fills in the missing middle: how C source code actually turns into `IRBuilder` calls, becomes an in-memory `Module`, and reaches the Pass Manager.

Deep dive: [Clang CodeGen to PassBuilder internals](Day-00-0-Foundation-Bridge-01-1-Extra-From-C-to-PassManager-DeepDive.md). Examples: [C-to-PassManager examples](Day-00-0-Foundation-Bridge-01-2-Extra-From-C-to-PassManager-Examples.md).

## Diagram

```text
  hello.c
     |
     v  Clang Frontend (Lex -> Parse -> Sema)
  Clang AST  (FunctionDecl, IfStmt, BinaryOperator '+')
     |
     v  Clang CodeGen (CodeGenModule / CodeGenFunction)
     |  walks AST, calls IRBuilder::CreateAdd(...)
     |     \--> IRBuilder's ConstantFolder may fold 2 + 3 -> 5 right here
     v
  In-memory llvm::Module  (Function -> BasicBlock -> Instruction)
     |
     +---> [clang -O2]  handed directly in memory to PassBuilder / PassManager
     |
     +---> [clang -emit-llvm]  printed to .ll text (or .bc bitcode)
                                    |
                                    v  opt parses .ll/.bc back into llvm::Module
                               PassBuilder / PassManager
```

Read top to bottom. `clang` does not write a `.ll` file and then shell out to `opt`. Both `clang` and `opt` run the Pass Manager on an **in-memory `llvm::Module`**. The `.ll` text format is just a human-readable serialization of that in-memory graph.

## 1. Stage by stage inside Clang

When you compile a C file, four distinct things happen before any LLVM optimization pass runs:

1. **Preprocessing, Lexing, and Parsing:** Clang turns `hello.c` into tokens and builds the **Clang AST** (Abstract Syntax Tree). At this point, the representation still knows C rules: `int` vs `unsigned`, `if` statements, `for` loops, `struct` member names.
2. **Semantic Analysis (`Sema`):** Clang type-checks expressions and evaluates C-level constant expressions (for example, `enum` values, `case` labels, array bounds like `int arr[2 + 3];`).
3. **Clang CodeGen (`clang/lib/CodeGen/`):** `CodeGenModule` and `CodeGenFunction` walk the AST and translate each declaration, statement, and expression into LLVM IR using `llvm::IRBuilder`.
   - A local variable (`DeclStmt`) becomes an `alloca` in the `entry` block.
   - A binary `+` (`BinaryOperator`) becomes `Builder.CreateAdd(LHS, RHS)`.
   - An `if` (`IfStmt`) creates `then`, `else`, and `merge` `BasicBlock`s and emits `CreateCondBr`.
4. **Handoff to LLVM:** Once CodeGen finishes building the `llvm::Module` in memory, Clang's `EmitAssemblyHelper` runs the LLVM `PassBuilder` pipeline on it (unless you passed `-disable-llvm-passes` or `-O0`).

## 2. Why Day 1 talks about `IRBuilder`

In Day 1, you see `IRBuilder::CreateAdd(%a, %b)` and `ConstantFolder`. That can feel sudden if you expected optimizations to only run later inside `opt`.

`IRBuilder` is the helper API that **both** Clang CodeGen and LLVM optimization passes use to construct IR instructions. Whenever Clang lowers `a + b`, it calls `Builder.CreateAdd(L, R)`. Inside `IRBuilder`, a default `ConstantFolder` checks:

- Are `L` and `R` both `llvm::Constant`s right now?
- **Yes** (e.g., `2 + 3` in `return 2 + 3;`): `CreateAdd` does not even allocate an `add` instruction. It returns `ConstantInt::get(..., 5)` directly.
- **No** (e.g., `a + b` where `a` and `b` were just loaded from `alloca`s): `CreateAdd` allocates a `BinaryOperator` (`add`) and inserts it into the current `BasicBlock`.

So "while the IR is being built" in Day 1 literally means **during Clang CodeGen** (or later, when an optimization pass builds replacement instructions with `IRBuilder`).

## 3. Text IR (`.ll`) vs Bitcode (`.bc`) vs In-Memory IR

| Form | Extension | Used by | Notes |
| --- | --- | --- | --- |
| **In-memory IR** | *(none — C++ objects)* | `clang`, `opt`, `llc` | `llvm::Module`, `Function`, `BasicBlock`, `Instruction` |
| **Text IR** | `.ll` | Humans, `FileCheck` tests | Printed with `-S -emit-llvm` or `opt -S` |
| **Bitcode** | `.bc` | LTO, caches, `opt` default | Compact binary encoding of the exact same `Module` |

The important mental model: **passes never parse `.ll` text**. When you run `opt -passes=instcombine test.ll -S`, `opt` first parses `test.ll` into an in-memory `llvm::Module`, runs `InstCombinePass` on those C++ objects, and then prints the modified `Module` back to `.ll` text.

## 4. How `clang` and `opt` enter the Pass Manager

- **Inside `clang -O2`:** Clang builds the `llvm::Module` in memory, creates a `PassBuilder`, builds the `"default<O2>"` pipeline into a `ModulePassManager`, and calls `MPM.run(M, MAM)`.
- **Inside `opt -passes=...`:** `opt` reads `.ll` or `.bc` into an `llvm::Module`, creates a `PassBuilder`, parses your `-passes=...` string, and calls `MPM.run(M, MAM)`.

This is why `clang -O1 -Xclang -disable-llvm-passes -S -emit-llvm` followed by `opt -passes='default<O2>' -S` runs the **same** optimizer machinery on the **same** IR shape.

## Hands-on

Take a small file `ex.c`:

```c
int f(int x) {
  int y = 2 + 3;
  return x + y;
}
```

1. **See the Clang AST** before IR exists:
   ```bash
   clang -Xclang -ast-dump -fsyntax-only ex.c
   ```
   Look for `FunctionDecl f`, `DeclStmt` (`y`), `BinaryOperator '+'` (`2 + 3`), and `ReturnStmt`.

2. **See the raw IR** right after Clang CodeGen, with all LLVM passes disabled:
   ```bash
   clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes ex.c -o ex.raw.ll
   ```
   Notice `2 + 3` is already `5` (folded during CodeGen), while `x + y` is still `load` + `load` + `add` because `x` and `y` live in `alloca`s.

3. **Watch the Pass Manager run** on that raw IR:
   ```bash
   opt -passes='default<O2>' -debug-pass-manager -S ex.raw.ll -o ex.opt.ll
   ```

## Pitfalls

- **Assuming `clang -O0` means "no folding at all".** Even at `-O0`, Clang's `IRBuilder` uses `ConstantFolder`, so `2 + 3` still folds to `5` while `x + y` stays unpromoted in `alloca`s.
- **Forgetting `-Xclang -disable-llvm-passes` when dumping raw IR.** Plain `clang -O0` adds `optnone`, which makes `opt` skip your function later.
- **Thinking `opt` optimizes C.** `opt` only speaks LLVM IR. Everything C-specific (syntax, AST, type promotions, `sizeof`) was already lowered by Clang.

## Check yourself

1. Does `clang -O2` serialize IR to `.ll` text before optimizing it?
2. Why can `IRBuilder::CreateAdd` return a `ConstantInt` instead of an `Instruction`?
3. What tool/stage translates a Clang `IfStmt` into `BasicBlock`s and `br` instructions?

**Answers.** (1) No; Clang builds an in-memory `llvm::Module` and passes it straight to `PassBuilder` / `ModulePassManager`. (2) Its default `ConstantFolder` folds constant operands on the fly during IR construction. (3) Clang CodeGen (`clang/lib/CodeGen/`).
