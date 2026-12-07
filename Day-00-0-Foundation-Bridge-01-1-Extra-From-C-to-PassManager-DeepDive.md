# Bridge 1 extra: Clang CodeGen to PassBuilder internals

Companion to [Bridge 1](Day-00-0-Foundation-Bridge-01-0-From-C-to-PassManager.md). Examples: [C-to-PassManager examples](Day-00-0-Foundation-Bridge-01-2-Extra-From-C-to-PassManager-Examples.md).

## Diagram

```text
  clang driver (cc1)
     |
     v  CodeGenAction::ExecuteAction()         [clang/lib/CodeGen/CodeGenAction.cpp]
  ASTConsumer -> BackendConsumer::HandleTranslationUnit()
     |
     +---> CodeGenModule::EmitTopLevelDecl()   [clang/lib/CodeGen/CodeGenModule.cpp]
     |        \--> CodeGenFunction::GenerateCode() -> ScalarExprEmitter / StmtEmitter
     |                \--> llvm::IRBuilderBase::CreateAdd(...)  [IRBuilder.h]
     |
     +---> clang::EmitBackendOutput()          [clang/lib/CodeGen/BackendUtil.cpp]
              \--> EmitAssemblyHelper::RunOptimizationPipeline()
                      |-- PassBuilder PB(...)
                      |-- PB.buildPerModuleDefaultPipeline(OptLevel)
                      \--> MPM.run(*TheModule, MAM)
```

Read top to bottom. Clang's `CodeGen` library sits in the middle: its input is a Clang `ASTContext` and its output is an in-memory `llvm::Module`. Immediately after `HandleTranslationUnit` finishes emitting IR, `EmitBackendOutput` hands that exact `Module` pointer to LLVM's `PassBuilder`.

## 1. Where Clang creates the `llvm::Module`

In `clang/lib/CodeGen/ModuleBuilder.cpp` and `CodeGenModule.cpp`:
- `CodeGeneratorImpl` owns an `llvm::LLVMContext` and creates an `llvm::Module` initialized with the target's `DataLayout` and `TargetTriple`.
- As Clang parses top-level declarations, `CodeGenModule::EmitTopLevelDecl` emits globals (`GlobalVariable`) and function definitions (`Function`).
- Inside a function, `CodeGenFunction::GenerateCode` (`clang/lib/CodeGen/CodeGenFunction.cpp`) creates the `entry` `BasicBlock`, allocates `alloca`s for parameters and locals (`EmitParmDecl`, `EmitAutoVarAlloca`), and walks the `Stmt` / `Expr` tree.

## 2. How `IRBuilder` works inside CodeGen and Passes

`CodeGenFunction` holds a `CGBuilderTy` (a thin wrapper around `llvm::IRBuilder<ConstantFolder, IRBuilderDefaultInserter>` defined in `llvm/include/llvm/IR/IRBuilder.h`).

Key mechanics of `IRBuilder`:
- **Insertion point:** `SetInsertPoint(BasicBlock *BB)` (or an `Instruction *`) tells the builder where newly created instructions go.
- **On-the-fly folding:** `Builder.CreateAdd(LHS, RHS)` checks `Folder.FoldBinOp(Instruction::Add, LHS, RHS)` first. If both operands are `llvm::Constant*`, it returns a `Constant*` without inserting an instruction.
- **Shared by passes:** Passes like `InstCombine`, `SROA`, and `LoopVectorize` construct their own `IRBuilder<>` on the heap/stack to insert replacement instructions using the exact same API.

## 3. The handoff in `BackendUtil.cpp`

Once the AST has been lowered, `BackendConsumer::HandleTranslationUnit` calls `clang::EmitBackendOutput` (`clang/lib/CodeGen/BackendUtil.cpp`):
1. If `-disable-llvm-passes` was passed, Clang skips `RunOptimizationPipeline` and goes straight to printing `.ll` / `.bc` (or running the backend).
2. Otherwise, `EmitAssemblyHelper::RunOptimizationPipeline`:
   - Registers `ModuleAnalysisManager`, `CGSCCAnalysisManager`, `FunctionAnalysisManager`, `LoopAnalysisManager`, and cross-registers their proxies (`PB.registerModuleAnalyses(MAM)`, etc.).
   - Calls `PB.buildPerModuleDefaultPipeline(Level)` (for `-O1`/`-O2`/`-O3`/`-Os`/`-Oz`) or `PB.buildO0DefaultPipeline(Level)` (for `-O0`, which mainly runs `AlwaysInliner` and sanitizer/coro passes).
   - Executes `MPM.run(*TheModule, MAM)`.

## 4. How `opt` differs from `clang`

In `llvm/tools/opt/NewPMDriver.cpp` (`llvm::runPassPipeline`):
- `opt` calls `parseIRFile` (or `parseAssembly`) to turn `.ll` text or `.bc` bitcode back into an `llvm::Module`.
- It builds the exact same `PassBuilder` and analysis managers, parses `-passes=...` via `PB.parsePassPipeline(MPM, Passes)`, and calls `MPM.run(*M, MAM)`.
- That is why `clang -O2` and `clang -O1 -Xclang -disable-llvm-passes` + `opt -passes='default<O2>'` invoke the **same** optimization pipeline (modulo minor target/clang-specific pipeline callbacks).

## Check yourself

1. Which Clang file hands the freshly built `llvm::Module` to `PassBuilder`?
2. Why does `IRBuilder` use a `ConstantFolder` by default even in `-O0`?
3. What does `opt` do before calling `PassBuilder::parsePassPipeline`?

**Answers.** (1) `clang/lib/CodeGen/BackendUtil.cpp` (`EmitBackendOutput` / `RunOptimizationPipeline`). (2) `IRBuilder<ConstantFolder, ...>` folds trivial constant operands on the fly during IR construction so useless constant arithmetic instructions are never allocated. (3) It parses the `.ll` text or `.bc` bitcode file into an in-memory `llvm::Module`.
