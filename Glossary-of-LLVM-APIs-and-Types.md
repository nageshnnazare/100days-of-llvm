# Glossary of LLVM Built-in Functions, Types, and Classes

A deep C++ API reference spanning LLVM's **Support/ADT**, **Core IR**, **IRBuilder & PatternMatch**, **Pass Manager**, **Analyses & Transform Utils**, **Clang Frontend (AST/Sema/CodeGen)**, **Backend (SelectionDAG/GlobalISel/MachineIR/MC)**, and **ORC JIT / LTO**.

Each entry gives the header, exact C++ signature (arguments and return type), and what it does. For the optimization passes themselves, see [Glossary of Core LLVM Optimization Passes](Glossary-of-LLVM-Passes.md).

---

## 1. Support, RTTI, and ADT (`llvm/ADT/`, `llvm/Support/`)

LLVM compiles without C++ standard RTTI (`-fno-rtti`) and avoids heavy `std::` heap allocations in hot paths.

### 1.1 LLVM RTTI (`llvm/Support/Casting.h`)

Every IR, AST, and MachineIR hierarchy uses `classof()`-based casting instead of `dynamic_cast`.

| Function | Signature | Returns | Description |
| --- | --- | --- | --- |
| `isa<T>` | `template <class T, class U> bool isa(const U &Val)` | `bool` | Checks if `Val` is an instance of `T` (or a subclass of `T`). Asserts `Val != nullptr` for pointers. |
| `isa_and_nonnull<T>` | `template <class T, class U> bool isa_and_nonnull(const U &Val)` | `bool` | Returns `false` if `Val == nullptr`, otherwise `isa<T>(Val)`. |
| `cast<T>` | `template <class T, class U> T *cast(U *Val)` | `T *` (or `T &`) | Unchecked cast in release builds; asserts `isa<T>(Val)` in debug builds. Use only when the type is guaranteed. |
| `dyn_cast<T>` | `template <class T, class U> T *dyn_cast(U *Val)` | `T *` or `nullptr` | Checked cast: returns `cast<T>(Val)` if `isa<T>(Val)`, else `nullptr`. Asserts `Val != nullptr`. |
| `dyn_cast_or_null<T>` | `template <class T, class U> T *dyn_cast_or_null(U *Val)` | `T *` or `nullptr` | Same as `dyn_cast<T>`, but safely returns `nullptr` if `Val == nullptr`. |

### 1.2 Arbitrary-Precision Numbers (`llvm/ADT/APInt.h`, `llvm/ADT/APFloat.h`)

| Class / Method | Signature | Returns | Description |
| --- | --- | --- | --- |
| `APInt::APInt` | `APInt(unsigned numBits, uint64_t val, bool isSigned = false)` | `APInt` | Arbitrary-bit-width integer (e.g., `i1`, `i32`, `i128`). Signedness is per-operation, not stored on the type. |
| `APInt::getBitWidth` | `unsigned getBitWidth() const` | `unsigned` | Returns the bit width of the integer. |
| `APInt::getZExtValue` | `uint64_t getZExtValue() const` | `uint64_t` | Zero-extends to 64 bits (asserts `getActiveBits() <= 64`). |
| `APInt::getSExtValue` | `int64_t getSExtValue() const` | `int64_t` | Sign-extends to 64 bits (asserts `getSignificantBits() <= 64`). |
| `APInt::isZero` / `isOne` / `isAllOnes` | `bool isZero() const` | `bool` | Checks if all bits are 0, value is 1, or all bits are 1 (`-1` signed). |
| `APInt::sadd_ov` / `uadd_ov` | `APInt sadd_ov(const APInt &RHS, bool &Overflow) const` | `APInt` | Signed/unsigned addition that reports whether arithmetic overflow occurred. |
| `APFloat::add` | `opStatus add(const APFloat &RHS, roundingMode RM)` | `opStatus` | IEEE-754 compliant compile-time float addition; returns status flags (`opOK`, `opInexact`, `opOverflow`, etc.). |

### 1.3 Containers and Strings (`llvm/ADT/`)

| Class | Key Methods / Signature | Returns | Description |
| --- | --- | --- | --- |
| `StringRef` | `StringRef(const char *Str)`, `bool equals(StringRef RHS)`, `size_t size()` | non-owning view | Lightweight `(const char*, size_t)` view; never allocates. Pass by value. |
| `Twine` | `Twine(const char *) + Twine(StringRef)` | lazy rope | Zero-allocation string concatenation used for IR value names (`IRBuilder` name arguments). |
| `ArrayRef<T>` | `ArrayRef(const T *data, size_t length)`, `size_t size()` | non-owning slice | Read-only view over contiguous `T`s (C array, `std::vector`, `SmallVector`). Pass by value. |
| `SmallVector<T, N>` | `push_back(const T&)`, `pop_back_val()`, `empty()` | inline-buffered vector | Stores up to `N` elements on the stack before heap-allocating. Standard worklist container. |
| `SmallPtrSet<Ptr, N>` | `insert(Ptr).second`, `count(Ptr)`, `erase(Ptr)` | inline-buffered set | Fast pointer set storing up to `N` pointers inline. |
| `DenseMap<K, V>` | `insert({K, V})`, `find(K)`, `lookup(K)` | open-addressed map | Cache-friendly hash map (keys/values stored inline). Prefer over `std::unordered_map`. |
| `Error` / `Expected<T>` | `explicit operator bool()`, `T &get()`, `takeError()` | error/value wrapper | Mandatory-checked error type (`llvm/Support/Error.h`). Unchecked `Error` aborts at destruction. |
| `raw_ostream` | `outs()`, `errs()`, `dbgs()` | stream reference | Fast unbuffered/buffered output streams (`llvm/Support/raw_ostream.h`). `dbgs()` is active under `-debug`. |

---

## 2. Core IR Object Model (`llvm/IR/`)

### 2.1 `LLVMContext`, `Module`, and `DataLayout`

| Class / Method | Signature | Returns | Header / Description |
| --- | --- | --- | --- |
| `LLVMContext` | `LLVMContext()` | `LLVMContext` | `IR/LLVMContext.h`. Owns types, uniqued constants, and metadata. Not thread-safe across modules sharing one context. |
| `Module::Module` | `Module(StringRef ModuleID, LLVMContext &C)` | `Module` | `IR/Module.h`. Top-level IR container (one translation unit). Holds functions, globals, `DataLayout`, and `TargetTriple`. |
| `Module::getFunction` | `Function *getFunction(StringRef Name) const` | `Function *` or `nullptr` | Looks up a `Function` by exact name in the module's symbol table. |
| `Module::getOrInsertFunction` | `FunctionCallee getOrInsertFunction(StringRef Name, FunctionType *T)` | `FunctionCallee` | Returns existing function or inserts a new `declare` with type `T`. |
| `Module::getGlobalVariable` | `GlobalVariable *getGlobalVariable(StringRef Name, bool AllowInternal = false) const` | `GlobalVariable *` | Finds a global variable by name. |
| `Module::getDataLayout` | `const DataLayout &getDataLayout() const` | `const DataLayout &` | Returns target memory layout (pointer widths, endianness, alignments). |
| `Module::getTargetTriple` | `const std::string &getTargetTriple() const` | `const std::string &` | Returns the target triple string (e.g., `"x86_64-unknown-linux-gnu"`). |
| `Module::print` | `void print(raw_ostream &OS, AssemblyAnnotationWriter *AAW) const` | `void` | Serializes the in-memory `Module` to `.ll` text. |
| `DataLayout::getTypeAllocSize` | `TypeSize getTypeAllocSize(Type *Ty) const` | `TypeSize` | `IR/DataLayout.h`. Bytes occupied in memory including ABI alignment padding (used for array/struct stride). |
| `DataLayout::getTypeStoreSize` | `TypeSize getTypeStoreSize(Type *Ty) const` | `TypeSize` | Maximum bytes overwritten by a `store` of `Ty` (excludes trailing padding). |
| `DataLayout::getPointerSizeInBits` | `unsigned getPointerSizeInBits(unsigned AS = 0) const` | `unsigned` | Pointer bit width in address space `AS` (e.g., `64`). |
| `DataLayout::getStructLayout` | `const StructLayout *getStructLayout(StructType *Ty) const` | `const StructLayout *` | Returns field byte offsets (`SL->getElementOffset(Idx)`). |

### 2.2 `Value`, `Use`, and `User`

| Class / Method | Signature | Returns | Header / Description |
| --- | --- | --- | --- |
| `Value::getType` | `Type *getType() const` | `Type *` | `IR/Value.h`. Every `Value` has an immutable `Type *` (except rare type-remapping utilities). |
| `Value::getName` / `setName` | `StringRef getName() const` / `void setName(const Twine &Name)` | `StringRef` / `void` | Optional human-readable name. Unnamed values print as `%0`, `%1`, etc. |
| `Value::use_empty` / `hasOneUse` | `bool use_empty() const` / `bool hasOneUse() const` | `bool` | O(1) checks on the def-use list. `hasOneUse()` is heavily used by `InstCombine` to avoid duplicating work. |
| `Value::users` | `iterator_range<user_iterator> users()` | range of `User *` | Iterates over every instruction/constant/global that uses this `Value`. |
| `Value::uses` | `iterator_range<use_iterator> uses()` | range of `Use &` | Iterates over each `Use` edge (allows inspecting which operand slot uses this `Value`). |
| `Value::replaceAllUsesWith` | `void replaceAllUsesWith(Value *V)` | `void` | Rewires every `Use` of `this` to point to `V` (RAUW). `V->getType()` must equal `this->getType()`. |
| `Value::replaceUsesWithIf` | `void replaceUsesWithIf(Value *New, llvm::function_ref<bool(Use &)> ShouldReplace)` | `void` | Selectively rewires only uses matching `ShouldReplace` (e.g., only uses inside a loop). |
| `Use::get` / `getUser` / `getOperandNo` | `Value *get() const`, `User *getUser() const`, `unsigned getOperandNo() const` | `Value *`, `User *`, `unsigned` | `IR/Use.h`. Represents one edge from a `User`'s operand slot to a `Value`. |
| `User::getOperand` / `setOperand` | `Value *getOperand(unsigned i) const` / `void setOperand(unsigned i, Value *Val)` | `Value *` / `void` | `IR/User.h`. Reads or replaces the `i`-th operand. |
| `User::operands` | `op_range operands()` | range of `Use &` | Iterates over all operands of an instruction or constant. |

### 2.3 `Function`, `Argument`, and `BasicBlock`

| Class / Method | Signature | Returns | Header / Description |
| --- | --- | --- | --- |
| `Function::Create` | `static Function *Create(FunctionType *Ty, LinkageTypes Linkage, const Twine &N, Module *M)` | `Function *` | `IR/Function.h`. Creates a new function and optionally inserts it into `Module *M`. |
| `Function::getEntryBlock` | `BasicBlock &getEntryBlock()` | `BasicBlock &` | Returns the first `BasicBlock` (where `alloca`s live; has no predecessors). |
| `Function::isDeclaration` | `bool isDeclaration() const` | `bool` | `true` for `declare` (no body); `false` for `define`. |
| `Function::args` / `getArg` | `iterator_range<arg_iterator> args()` / `Argument *getArg(unsigned i) const` | range / `Argument *` | Iterates over or indexes incoming function parameters. |
| `Function::hasFnAttribute` | `bool hasFnAttribute(Attribute::AttrKind Kind) const` | `bool` | Checks function attributes (e.g., `Attribute::OptimizeNone`, `Attribute::NoInline`). |
| `Argument::hasNonNullAttr` | `bool hasNonNullAttr(bool AllowUndefOrPoison = true) const` | `bool` | `IR/Argument.h`. Checks if pointer argument is guaranteed non-null. |
| `BasicBlock::Create` | `static BasicBlock *Create(LLVMContext &C, const Twine &Name = "", Function *Parent = nullptr, BasicBlock *InsertBefore = nullptr)` | `BasicBlock *` | `IR/BasicBlock.h`. Creates a basic block inside `Parent`. |
| `BasicBlock::getTerminator` | `const Instruction *getTerminator() const` | `Instruction *` | Returns the last instruction (`br`, `ret`, `switch`, `unreachable`, `invoke`), or `nullptr` if malformed. |
| `BasicBlock::getFirstNonPHI` | `Instruction *getFirstNonPHI()` | `Instruction *` | Returns the first non-`PHINode` instruction (safe insertion point after phis). |
| `BasicBlock::getFirstInsertionPt` | `iterator getFirstInsertionPt()` | `BasicBlock::iterator` | Skips `PHINode`s and landing pads; the canonical place to insert new instructions at block entry. |
| `BasicBlock::splitBasicBlock` | `BasicBlock *splitBasicBlock(iterator I, const Twine &BBName = "")` | `BasicBlock *` | Splits `this` at `I` into two blocks connected by an unconditional `br`, returning the new tail block. |
| `BasicBlock::phis` | `iterator_range<phi_iterator> phis()` | range of `PHINode &` | Iterates only over the `PHINode`s at the top of the block. |
| `predecessors` / `successors` | `pred_range predecessors(BasicBlock *BB)` / `succ_range successors(BasicBlock *BB)` | range of `BasicBlock *` | `IR/CFG.h`. Walks incoming/outgoing CFG edges of `BB`. |

### 2.4 `Instruction` and Its Core Subclasses (`llvm/IR/Instruction.h`, `Instructions.h`)

| Class / Method | Signature | Returns | Description |
| --- | --- | --- | --- |
| `Instruction::getOpcode` | `unsigned getOpcode() const` | `unsigned` | Returns `Instruction::Add`, `Instruction::Load`, etc. |
| `Instruction::getParent` | `BasicBlock *getParent()` | `BasicBlock *` | Returns the owning `BasicBlock`. |
| `Instruction::getFunction` / `getModule` | `Function *getFunction()` / `Module *getModule()` | `Function *` / `Module *` | Walks up to enclosing `Function` or `Module`. |
| `Instruction::isTerminator` | `bool isTerminator() const` | `bool` | `true` for `ret`, `br`, `switch`, `indirectbr`, `invoke`, `resume`, `unreachable`. |
| `Instruction::mayReadOrWriteMemory` | `bool mayReadOrWriteMemory() const` | `bool` | `true` for loads, stores, atomics, and calls not marked `memory(none)`. |
| `Instruction::mayHaveSideEffects` | `bool mayHaveSideEffects() const` | `bool` | `true` if instruction may write memory, throw, diverge, or do volatile/atomic I/O. |
| `Instruction::isSafeToSpeculativelyExecute` | `bool isSafeToSpeculativelyExecute(...) const` | `bool` | `Analysis/ValueTracking.h`. `true` if hoisting the instruction out of an `if` cannot trap/UB (e.g., `sdiv` is `false`, `add` is `true`). |
| `Instruction::hasNoSignedWrap` / `hasNoUnsignedWrap` | `bool hasNoSignedWrap() const` | `bool` | Checks `nsw` / `nuw` poison flags on `add`, `sub`, `mul`, `shl`. |
| `Instruction::clone` | `Instruction *clone() const` | `Instruction *` | Duplicates the instruction (detached from any block, operands preserved). |
| `Instruction::insertBefore` / `moveBefore` | `void insertBefore(Instruction *InsertPos)` / `void moveBefore(Instruction *MovePos)` | `void` | Inserts a detached instruction or relocates an existing one in O(1). |
| `Instruction::eraseFromParent` | `SymbolTableList<Instruction>::iterator eraseFromParent()` | next `iterator` | Unlinks from `BasicBlock` and deletes the instruction. |
| `BinaryOperator::Create` | `static BinaryOperator *Create(BinaryOps Op, Value *S1, Value *S2, const Twine &Name = "", BasicBlock *InsertAtEnd = nullptr)` | `BinaryOperator *` | Creates `add`, `sub`, `mul`, `sdiv`, `and`, `or`, `xor`, `shl`, `lshr`, `ashr`, etc. |
| `ICmpInst::getPredicate` | `Predicate getPredicate() const` | `CmpInst::Predicate` | Returns `ICMP_EQ`, `ICMP_NE`, `ICMP_SLT`, `ICMP_ULT`, etc. |
| `ICmpInst::getSwappedPredicate` | `static Predicate getSwappedPredicate(Predicate pred)` | `Predicate` | Flips operand order (`a < b` -> `b > a`). |
| `CastInst::Create` | `static CastInst *Create(Instruction::CastOps Op, Value *S, Type *Ty, ...)` | `CastInst *` | Creates `Trunc`, `ZExt`, `SExt`, `FPToUI`, `SIToFP`, `PtrToInt`, `IntToPtr`, `BitCast`. |
| `AllocaInst::getAllocatedType` | `Type *getAllocatedType() const` | `Type *` | Returns the type of the stack slot (e.g., `i32` or `%struct.S`). |
| `LoadInst::getPointerOperand` | `Value *getPointerOperand() const` | `Value *` | Returns the `ptr` being loaded from. |
| `StoreInst::getValueOperand` / `getPointerOperand` | `Value *getValueOperand()` / `Value *getPointerOperand()` | `Value *` | Returns the stored value and destination `ptr`. |
| `GetElementPtrInst::Create` | `static GetElementPtrInst *Create(Type *PointeeType, Value *Ptr, ArrayRef<Value *> IdxList, ...)` | `GetElementPtrInst *` | Computes address offset from `Ptr` using `PointeeType` (required with opaque pointers). |
| `GetElementPtrInst::accumulateConstantOffset` | `bool accumulateConstantOffset(const DataLayout &DL, APInt &Offset) const` | `bool` | Computes total byte offset into `Offset` if all indices are constant. |
| `PHINode::Create` | `static PHINode *Create(Type *Ty, unsigned NumReservedValues, const Twine &Name = "", BasicBlock *InsertBefore = nullptr)` | `PHINode *` | Creates a `phi` node; add edges with `addIncoming(Value *V, BasicBlock *BB)`. |
| `PHINode::getIncomingValueForBlock` | `Value *getIncomingValueForBlock(const BasicBlock *BB) const` | `Value *` | Finds the incoming value corresponding to predecessor `BB`. |
| `BranchInst::Create` | `static BranchInst *Create(BasicBlock *IfTrue, BasicBlock *IfFalse, Value *Cond, ...)` | `BranchInst *` | Creates conditional or unconditional `br`. |
| `CallBase::getCalledFunction` | `Function *getCalledFunction() const` | `Function *` or `nullptr` | Returns direct callee `Function *`, or `nullptr` if indirect call through a function pointer. |
| `CallBase::getArgOperand` | `Value *getArgOperand(unsigned i) const` | `Value *` | Returns the `i`-th argument passed at the call site. |
| `SelectInst::Create` | `static SelectInst *Create(Value *C, Value *S1, Value *S2, ...)` | `SelectInst *` | Creates `select i1 %C, T %S1, T %S2`. |

---

## 3. IR Types, Constants, Globals, and Attributes

### 3.1 Types (`llvm/IR/Type.h`, `llvm/IR/DerivedTypes.h`)

Types are uniqued and owned by `LLVMContext`. Compare types with pointer equality (`T1 == T2`).

| Function / Method | Signature | Returns | Description |
| --- | --- | --- | --- |
| `Type::getInt1Ty` / `getInt8Ty` / `getInt32Ty` / `getInt64Ty` | `static IntegerType *getInt32Ty(LLVMContext &C)` | `IntegerType *` | Returns built-in integer types (`i1`, `i8`, `i32`, `i64`). |
| `Type::getIntNTy` | `static IntegerType *getIntNTy(LLVMContext &C, unsigned N)` | `IntegerType *` | Returns arbitrary-width integer `iN`. |
| `Type::getFloatTy` / `getDoubleTy` / `getVoidTy` | `static Type *getFloatTy(LLVMContext &C)` | `Type *` | Returns `float`, `double`, or `void`. |
| `PointerType::get` | `static PointerType *get(LLVMContext &C, unsigned AddressSpace)` | `PointerType *` | Returns opaque pointer `ptr` (or `ptr addrspace(N)`). |
| `FunctionType::get` | `static FunctionType *get(Type *Result, ArrayRef<Type *> Params, bool isVarArg)` | `FunctionType *` | Returns function signature type (e.g., `i32 (i32, ptr)`). |
| `StructType::get` / `create` | `static StructType *get(LLVMContext &C, ArrayRef<Type *> Elements, bool isPacked = false)` | `StructType *` | Literal struct `{ i32, i8 }` (`get`) or named struct `%struct.Foo` (`create`). |
| `ArrayType::get` | `static ArrayType *get(Type *ElementType, uint64_t NumElements)` | `ArrayType *` | Fixed-size array `[N x T]`. |
| `FixedVectorType::get` | `static FixedVectorType *get(Type *ElementType, unsigned NumElements)` | `FixedVectorType *` | Fixed-width SIMD vector `<N x T>` (e.g., `<4 x i32>`). |

### 3.2 Constants, Globals, and Attributes (`llvm/IR/Constants.h`, `GlobalVariable.h`, `Attributes.h`)

| Class / Method | Signature | Returns | Description |
| --- | --- | --- | --- |
| `Constant::getNullValue` | `static Constant *getNullValue(Type *Ty)` | `Constant *` | Returns `0`, `0.0`, `null`, or `zeroinitializer` for any type `Ty`. |
| `Constant::getAllOnesValue` | `static Constant *getAllOnesValue(Type *Ty)` | `Constant *` | Returns `-1` (all 1-bits) for integer or vector types. |
| `ConstantInt::get` | `static ConstantInt *get(IntegerType *Ty, uint64_t V, bool isSigned = false)` | `ConstantInt *` | Returns uniqued integer constant (`ConstantInt::get(Ty, APInt)` also exists). |
| `ConstantInt::getValue` | `const APInt &getValue() const` | `const APInt &` | Returns the underlying `APInt`. |
| `ConstantFP::get` | `static Constant *get(Type *Ty, double V)` | `Constant *` | Returns uniqued floating-point constant. |
| `ConstantPointerNull::get` | `static ConstantPointerNull *get(PointerType *Ty)` | `ConstantPointerNull *` | Represents `ptr null`. |
| `ConstantExpr::getGetElementPtr` | `static Constant *getGetElementPtr(Type *Ty, Constant *C, ArrayRef<Constant *> IdxList, bool InBounds = false)` | `Constant *` | Constant GEP expression (e.g., offset into a global array). |
| `ConstantExpr::getAsInstruction` | `Instruction *getAsInstruction() const` | `Instruction *` | Materializes a `ConstantExpr` as a detached `Instruction` for passes to analyze/rewrite. |
| `UndefValue::get` / `PoisonValue::get` | `static PoisonValue *get(Type *T)` | `PoisonValue *` | Represents `undef` or `poison` placeholder of type `T`. |
| `GlobalVariable::getInitializer` | `Constant *getInitializer()` | `Constant *` | Returns the static initial value of a global (valid if `hasInitializer()`). |
| `GlobalVariable::isConstant` | `bool isConstant() const` | `bool` | `true` if declared `constant` (immutable at runtime; enables `ConstantFoldLoadFromConstPtr`). |
| `Attribute::get` | `static Attribute get(LLVMContext &Context, AttrKind Kind, uint64_t Val = 0)` | `Attribute` | Constructs an IR attribute (`NonNull`, `Dereferenceable`, `NoCapture`, `ReadOnly`, `NoUndef`, etc.). |

---

## 4. IRBuilder, PatternMatch, and Pass Manager (`llvm/IR/`, `llvm/Passes/`)

### 4.1 `IRBuilder<>` (`llvm/IR/IRBuilder.h`)

`IRBuilder<FolderTy, InserterTy>` is parameterized by a folder (default `ConstantFolder`) and an inserter. If operands are constants, `Create*` methods fold on the fly and return a `Constant *` instead of allocating an `Instruction`.

| Method | Signature | Returns | Description |
| --- | --- | --- | --- |
| `SetInsertPoint` | `void SetInsertPoint(BasicBlock *TheBB)` / `void SetInsertPoint(Instruction *I)` | `void` | Appends at end of `TheBB`, or inserts immediately *before* `I` (inheriting `I`'s `DebugLoc`). |
| `CreateAdd` / `CreateNSWAdd` | `Value *CreateAdd(Value *LHS, Value *RHS, const Twine &Name = "", bool HasNUW = false, bool HasNSW = false)` | `Value *` | Creates `add` (or `Constant*` if folded). Same pattern for `CreateSub`, `CreateMul`, `CreateSDiv`, `CreateAnd`, `CreateOr`, `CreateXor`, `CreateShl`, `CreateLShr`, `CreateAShr`. |
| `CreateICmpEQ` / `CreateICmpSLT` | `Value *CreateICmp(CmpInst::Predicate P, Value *LHS, Value *RHS, const Twine &Name = "")` | `Value *` | Creates integer compare (`i1` or `<N x i1>`). Convenience wrappers exist for all predicates (`CreateICmpNE`, `CreateICmpULE`, etc.). |
| `CreateAlloca` | `AllocaInst *CreateAlloca(Type *Ty, Value *ArraySize = nullptr, const Twine &Name = "")` | `AllocaInst *` | Creates stack allocation (typically in `entry` block). |
| `CreateLoad` | `LoadInst *CreateLoad(Type *Ty, Value *Ptr, const Twine &Name = "")` | `LoadInst *` | Creates typed `load Ty, ptr Ptr`. |
| `CreateStore` | `StoreInst *CreateStore(Value *Val, Value *Ptr, bool isVolatile = false)` | `StoreInst *` | Creates `store`. |
| `CreateGEP` / `CreateInBoundsGEP` | `Value *CreateGEP(Type *Ty, Value *Ptr, ArrayRef<Value *> IdxList, const Twine &Name = "")` | `Value *` | Creates `getelementptr` (or `ConstantExpr` if `Ptr` and indices are constants). |
| `CreatePHI` | `PHINode *CreatePHI(Type *Ty, unsigned NumReservedValues, const Twine &Name = "")` | `PHINode *` | Creates `phi` node. |
| `CreateBr` / `CreateCondBr` | `BranchInst *CreateBr(BasicBlock *Dest)` / `CreateCondBr(Value *Cond, BasicBlock *True, BasicBlock *False)` | `BranchInst *` | Creates unconditional or conditional branch. |
| `CreateCall` | `CallInst *CreateCall(FunctionType *FTy, Value *Callee, ArrayRef<Value *> Args = {}, const Twine &Name = "")` | `CallInst *` | Creates function call (`CreateCall(FunctionCallee, Args)` is the common overload). |
| `CreateRet` / `CreateRetVoid` | `ReturnInst *CreateRet(Value *V)` / `ReturnInst *CreateRetVoid()` | `ReturnInst *` | Creates `ret`. |
| `CreateSelect` | `Value *CreateSelect(Value *C, Value *True, Value *False, const Twine &Name = "")` | `Value *` | Creates `select`. |
| `CreateZExt` / `CreateSExt` / `CreateTrunc` | `Value *CreateZExt(Value *V, Type *DestTy, const Twine &Name = "")` | `Value *` | Creates integer/pointer cast (`CreateBitCast`, `CreatePtrToInt`, `CreateIntToPtr`, etc.). |

### 4.2 `PatternMatch` (`llvm/IR/PatternMatch.h`)

Declarative tree-matching DSL used throughout `InstCombine`, `InstSimplify`, and `VectorCombine`.

| Combinator | Signature / Usage | Matches | Description |
| --- | --- | --- | --- |
| `match` | `template <typename Val, typename Pattern> bool match(Val *V, const Pattern &P)` | `bool` | Returns `true` if `V` matches pattern `P`, binding any captured `Value *` / `APInt *` variables. |
| `m_Value` | `m_Value(Value *&V)` | any `Value *` | Binds the matched value to `V` (use `m_Value()` to match without binding). |
| `m_Specific` | `m_Specific(const Value *V)` | exact pointer `V` | Matches only if the operand is literally `V` (e.g., `m_Sub(m_Value(X), m_Specific(X))` matches `x - x`). |
| `m_ConstantInt` / `m_APInt` | `m_ConstantInt(ConstantInt *&C)` / `m_APInt(const APInt *&V)` | `ConstantInt` | Captures constant integer (`m_Zero()`, `m_One()`, `m_AllOnes()` match specific constants). |
| `m_Add` / `m_Sub` / `m_Mul` | `m_Add(Op0, Op1)` | `BinaryOperator` | Recursively matches binary ops (`m_c_Add(Op0, Op1)` matches either operand order). |
| `m_ICmp` | `m_ICmp(Pred, Op0, Op1)` | `ICmpInst` | Captures `CmpInst::Predicate &Pred` and both operands. |
| `m_Select` | `m_Select(Cond, T, F)` | `SelectInst` | Matches `select` condition and arms. |
| `m_OneUse` | `m_OneUse(SubPattern)` | single-use `Value` | Succeeds only if the matched `Value` has `hasOneUse()`. |

### 4.3 New Pass Manager (`llvm/IR/PassManager.h`, `llvm/Passes/PassBuilder.h`)

| Class / Method | Signature | Returns | Description |
| --- | --- | --- | --- |
| `PassInfoMixin<DerivedT>` | `struct MyPass : PassInfoMixin<MyPass>` | mixin base | Provides `name()` for debugging/printing in the New Pass Manager. |
| `PassManager<IRUnitT>` | `void addPass(PassT Pass)` / `PreservedAnalyses run(IRUnitT &IR, AnalysisManager<IRUnitT> &AM)` | `void` / `PreservedAnalyses` | Runs a sequence of passes on `Module`, `LazyCallGraph::SCC`, `Function`, or `Loop`. |
| `AnalysisManager<IRUnitT>` | `template <typename PassT> typename PassT::Result &getResult(IRUnitT &IR)` | `Result &` | Computes (if uncached) and returns cached analysis result for `IR`. |
| `AnalysisManager::getCachedResult` | `template <typename PassT> typename PassT::Result *getCachedResult(IRUnitT &IR) const` | `Result *` or `nullptr` | Queries cache without triggering computation. |
| `PreservedAnalyses::all` / `none` | `static PreservedAnalyses all()` / `static PreservedAnalyses none()` | `PreservedAnalyses` | Reports whether all cached analyses remain valid or all must be invalidated. |
| `PreservedAnalyses::preserve` | `template <typename AnalysisT> PreservedAnalyses &preserve()` | `PreservedAnalyses &` | Marks a specific analysis (or `preserveSet<CFGAnalyses>()`) as still valid. |
| `PassBuilder::parsePassPipeline` | `Error parsePassPipeline(ModulePassManager &MPM, StringRef PipelineText)` | `Error` | Parses `-passes=...` strings (`"default<O2>"`, `"function(sroa,instcombine)"`) into `MPM`. |
| `PassBuilder::buildPerModuleDefaultPipeline` | `ModulePassManager buildPerModuleDefaultPipeline(OptimizationLevel Level)` | `ModulePassManager` | Builds the standard `-O1`/`-O2`/`-O3`/`-Os`/`-Oz` pipeline. |

---

## 5. Analyses and Transform Utilities (`llvm/Analysis/`, `llvm/Transforms/Utils/`)

| Class / Function | Signature | Returns | Header / Description |
| --- | --- | --- | --- |
| `DominatorTree::dominates` | `bool dominates(const Instruction *Def, const Instruction *User) const` | `bool` | `IR/Dominators.h`. `true` if every path from entry to `User` passes through `Def`. (Also `dominates(BasicBlock *, BasicBlock *)`.) |
| `LoopInfo::getLoopFor` | `Loop *getLoopFor(const BasicBlock *BB) const` | `Loop *` or `nullptr` | `Analysis/LoopInfo.h`. Returns innermost `Loop` containing `BB`. |
| `Loop::getLoopPreheader` | `BasicBlock *getLoopPreheader() const` | `BasicBlock *` or `nullptr` | Returns single predecessor outside the loop that jumps only to the header (`nullptr` if not in `LoopSimplify` form). |
| `Loop::isLoopInvariant` | `bool isLoopInvariant(const Value *V) const` | `bool` | `true` if `V` is defined outside the loop (or is a constant). |
| `ScalarEvolution::getSCEV` | `const SCEV *getSCEV(Value *V)` | `const SCEV *` | `Analysis/ScalarEvolution.h`. Models integer values across loop iterations as closed-form recurrences (`{0,+,1}<%loop>`). |
| `ScalarEvolution::getBackedgeTakenCount` | `const SCEV *getBackedgeTakenCount(const Loop *L)` | `const SCEV *` | Computes symbolic or constant loop trip count (minus 1), or `SCEVCouldNotCompute`. |
| `AAResults::alias` | `AliasResult alias(const MemoryLocation &LocA, const MemoryLocation &LocB)` | `AliasResult` | `Analysis/AliasAnalysis.h`. Returns `NoAlias`, `MayAlias`, `PartialAlias`, or `MustAlias`. |
| `AAResults::getModRefInfo` | `ModRefInfo getModRefInfo(const CallBase *Call, const MemoryLocation &Loc)` | `ModRefInfo` | Answers whether `Call` reads (`Ref`), writes (`Mod`), both, or neither (`NoModRef`) at `Loc`. |
| `MemorySSA::getMemoryAccess` | `MemoryAccess *getMemoryAccess(const Instruction *I) const` | `MemoryAccess *` | `Analysis/MemorySSA.h`. Maps memory instructions to `MemoryDef`, `MemoryUse`, or `MemoryPhi` SSA nodes. |
| `ConstantFoldInstruction` | `Constant *ConstantFoldInstruction(Instruction *I, const DataLayout &DL, const TargetLibraryInfo *TLI = nullptr)` | `Constant *` or `nullptr` | `Analysis/ConstantFolding.h`. Folds `I` using `DL` (handles `GEP`, `ptrtoint`, and `IR/ConstantFold.h` math). |
| `ConstantFoldInstOperands` | `Constant *ConstantFoldInstOperands(Instruction *I, ArrayRef<Constant *> Ops, const DataLayout &DL, const TargetLibraryInfo *TLI = nullptr)` | `Constant *` or `nullptr` | `Analysis/ConstantFolding.h`. Folds `I` as if its operands were `Ops` (used by `SCCP`, `InstCombine`). |
| `ConstantFoldLoadFromConstPtr` | `Constant *ConstantFoldLoadFromConstPtr(Constant *C, Type *Ty, const DataLayout &DL)` | `Constant *` or `nullptr` | `Analysis/ConstantFolding.h`. Evaluates a `load` from a `constant` global initializer. |
| `TargetLibraryInfo::getLibFunc` | `bool getLibFunc(const Function &FDecl, LibFunc &F) const` | `bool` | `Analysis/TargetLibraryInfo.h`. Recognizes standard C library functions (`malloc`, `memcpy`, `strlen`). |
| `TargetTransformInfo::getInstructionCost` | `InstructionCost getInstructionCost(const User *U, TTI::TargetCostKind CostKind) const` | `InstructionCost` | `Analysis/TargetTransformInfo.h`. Target-specific cost model used by `Inliner`, `LoopVectorize`, `LoopUnroll`. |
| `PromoteMemToReg` | `void PromoteMemToReg(ArrayRef<AllocaInst *> Allocas, DominatorTree &DT, AssumptionCache *AC = nullptr)` | `void` | `Transforms/Utils/PromoteMemToRegister.h`. The core `mem2reg` algorithm (inserts `phi`s and removes promotable `alloca`s). |
| `RecursivelyDeleteTriviallyDeadInstructions` | `bool RecursivelyDeleteTriviallyDeadInstructions(Value *V, const TargetLibraryInfo *TLI = nullptr, ...)` | `bool` | `Transforms/Utils/Local.h`. Deletes `V` if dead, then cascades up to its now-dead operands. |
| `InlineFunction` | `InlineResult InlineFunction(CallBase &CB, InlineFunctionInfo &IFI, ...)` | `InlineResult` | `Transforms/Utils/Cloning.h`. Splices callee body into caller at call site `CB` and remaps values/blocks. |

---

## 6. Clang Frontend (`clang/AST/`, `clang/Sema/`, `clang/CodeGen/`)

Clang parses C/C++/ObjC into an immutable-by-convention **AST**, checks types in **Sema**, and lowers to LLVM IR in **CodeGen**.

| Class / Function | Signature / Role | Returns | Header / Description |
| --- | --- | --- | --- |
| `clang::ASTContext` | Owns all AST nodes, types, and `Decl`s for a translation unit. | context object | `clang/AST/ASTContext.h`. Analogy: Clang's `LLVMContext` + `Module`. |
| `clang::QualType` | `const Type *getTypePtr() const`, `bool isConstQualified() const` | `const Type *`, `bool` | `clang/AST/Type.h`. C/C++ type + CVR qualifiers (`const`, `volatile`, `restrict`). |
| `clang::Decl` subclasses | `FunctionDecl`, `VarDecl`, `ParmVarDecl`, `RecordDecl`, `FieldDecl` | AST decl nodes | `clang/AST/Decl.h`. Represent declarations (`VarDecl::getType()`, `FunctionDecl::getBody()`). |
| `clang::Stmt` / `Expr` subclasses | `CompoundStmt`, `IfStmt`, `ForStmt`, `ReturnStmt`, `BinaryOperator`, `CallExpr`, `DeclRefExpr`, `IntegerLiteral` | AST stmt/expr nodes | `clang/AST/Stmt.h`, `Expr.h`. Represent executable code and expressions. |
| `Expr::EvaluateAsInt` | `bool EvaluateAsInt(EvalResult &Result, const ASTContext &Ctx, ...) const` | `bool` | `clang/AST/Expr.h`. Runs Clang's AST constant evaluator (`ExprConstant.cpp`) for `constexpr`, `case` labels, array bounds. |
| `clang::Sema` | `ActOnBinOp(...)`, `CheckFunctionDeclaration(...)` | `ExprResult` / `bool` | `clang/Sema/Sema.h`. Semantic analysis, overload resolution, implicit casts, diagnostics. |
| `CodeGenModule` | `void EmitTopLevelDecl(Decl *D)`, `llvm::Constant *GetAddrOfFunction(GlobalDecl GD)` | `void` / `llvm::Constant *` | `clang/lib/CodeGen/CodeGenModule.h`. Emits globals and functions into `llvm::Module`. |
| `CodeGenFunction` | `void GenerateCode(GlobalDecl GD, llvm::Function *Fn, const CGFunctionInfo &FnInfo)` | `void` | `clang/lib/CodeGen/CodeGenFunction.h`. Lowers one function AST into `BasicBlock`s and `IRBuilder` calls (`EmitStmt`, `EmitScalarExpr`, `EmitAutoVarAlloca`). |
| `clang::EmitBackendOutput` | `void EmitBackendOutput(DiagnosticsEngine &, const HeaderSearchOptions &, ..., llvm::Module *M, BackendAction Action, ...)` | `void` | `clang/CodeGen/BackendUtil.h`. Hands the `llvm::Module` to LLVM's `PassBuilder` pipeline and then to the target backend (`llc` equivalent). |

---

## 7. Backend: SelectionDAG, GlobalISel, MachineIR, and MC (`llvm/CodeGen/`, `llvm/MC/`)

`llc` (and Clang's backend) lowers LLVM IR into target-specific machine instructions in three stages: **Instruction Selection** (`SelectionDAG` or `GlobalISel`) → **MachineIR passes** (Register Allocation, Scheduling, Prologue/Epilogue) → **MC** (Assembly/Object emission).

### 7.1 `TargetMachine` and `SelectionDAG` (`llvm/Target/`, `llvm/CodeGen/SelectionDAG.h`)

| Class / Method | Signature | Returns | Description |
| --- | --- | --- | --- |
| `TargetMachine::createDataLayout` | `const DataLayout createDataLayout() const` | `DataLayout` | `Target/TargetMachine.h`. Produces the target's `DataLayout`. |
| `TargetMachine::getSubtargetImpl` | `virtual const TargetSubtargetInfo *getSubtargetImpl(const Function &) const` | `const TargetSubtargetInfo *` | Returns CPU-specific features (e.g., AVX2, NEON) for a function. |
| `SelectionDAG` | `SDValue getNode(unsigned Opcode, const SDLoc &DL, EVT VT, SDValue N1, SDValue N2)` | `SDValue` | `CodeGen/SelectionDAG.h`. Builds target-independent/target-specific DAG nodes (`ISD::ADD`, `X86ISD::...`) within one `BasicBlock`. |
| `SelectionDAG::getLoad` / `getStore` | `SDValue getLoad(EVT VT, const SDLoc &DL, SDValue Chain, SDValue Ptr, MachinePointerInfo PtrInfo, ...)` | `SDValue` | Creates memory DAG nodes threaded by a `Chain` edge to preserve memory ordering. |
| `SelectionDAGISel::Select` | `virtual void Select(SDNode *N) = 0` | `void` | `CodeGen/SelectionDAGISel.h`. Target hook (mostly TableGen-generated) that replaces `ISD::*` nodes with target machine opcodes. |

### 7.2 GlobalISel (`llvm/CodeGen/GlobalISel/`)

Alternative to SelectionDAG that operates directly on `MachineInstr` (generic `G_*` opcodes) across the whole function:

| Pass Class | Role | Description |
| --- | --- | --- |
| `IRTranslator` | IR → `G_*` MachineInstr | Translates LLVM IR into generic `G_ADD`, `G_LOAD`, `G_BR` instructions using `MachineIRBuilder`. |
| `Legalizer` | Legalize types/ops | Splits or widens `G_*` ops (e.g., `i128` add on 64-bit CPU) until supported by the target. |
| `RegBankSelect` | Assign register banks | Maps virtual registers to target register banks (e.g., GPR vs FPR/Vector). |
| `InstructionSelect` | `G_*` → target opcodes | Replaces generic `G_*` instructions with concrete target `MachineInstr`s. |

### 7.3 `MachineFunction`, `MachineBasicBlock`, `MachineInstr`, and `MC` (`llvm/CodeGen/`, `llvm/MC/`)

| Class / Method | Signature | Returns | Description |
| --- | --- | --- | --- |
| `MachineFunction` | `MachineRegisterInfo &getRegInfo()`, `MachineFrameInfo &getFrameInfo()`, `Function &getFunction()` | refs | `CodeGen/MachineFunction.h`. Backend equivalent of `llvm::Function`; holds `MachineBasicBlock`s and stack frame layout. |
| `MachineBasicBlock` | `void addSuccessor(MachineBasicBlock *Succ)`, `bool isReturnBlock() const` | `void` / `bool` | `CodeGen/MachineBasicBlock.h`. Holds `MachineInstr`s and CFG successor/predecessor lists. |
| `MachineInstr` | `unsigned getOpcode() const`, `const MachineOperand &getOperand(unsigned i) const`, `void eraseFromParent()` | `unsigned` / ref / `void` | `CodeGen/MachineInstr.h`. Target machine instruction (e.g., `X86::ADD32rr`). |
| `MachineOperand` | `bool isReg() const`, `bool isImm() const`, `Register getReg() const`, `int64_t getImm() const`, `bool isDef() const` | `bool` / `Register` / `int64_t` | `CodeGen/MachineOperand.h`. Operand of a `MachineInstr`: physical/virtual register, immediate, frame index, or global symbol. |
| `MachineRegisterInfo` | `Register createVirtualRegister(const TargetRegisterClass *RC)` | `Register` | `CodeGen/MachineRegisterInfo.h`. Allocates virtual registers before Register Allocation (`RegAllocGreedy`) assigns physical ones. |
| `TargetInstrInfo` | `virtual void copyPhysReg(...) const`, `virtual void storeRegToStackSlot(...) const` | `void` | `CodeGen/TargetInstrInfo.h`. Target-specific instruction queries, spill/reload insertion, and branch analysis. |
| `AsmPrinter` / `MCStreamer` | `virtual void emitInstruction(const MachineInstr *MI)` | `void` | `CodeGen/AsmPrinter.h`, `MC/MCStreamer.h`. Lowers `MachineInstr` to `MCInst` and emits `.s` assembly or `.o` ELF/Mach-O/COFF object bytes. |

---

## 8. JIT and Linker (`llvm/ExecutionEngine/Orc/`, `llvm/LTO/`)

| Class / Method | Signature | Returns | Header / Description |
| --- | --- | --- | --- |
| `orc::LLJITBuilder::create` | `Expected<std::unique_ptr<LLJIT>> create()` | `Expected<unique_ptr<LLJIT>>` | `ExecutionEngine/Orc/LLJIT.h`. Builds a ready-to-run ORC JIT instance. |
| `orc::LLJIT::addIRModule` | `Error addIRModule(ThreadSafeModule TSM)` | `Error` | Compiles and links an LLVM IR module into the JIT's main `JITDylib`. |
| `orc::LLJIT::lookup` | `Expected<ExecutorAddr> lookup(StringRef Name)` | `Expected<ExecutorAddr>` | Triggers lazy JIT compilation of `Name` and returns its callable address (`Addr.toPtr<FnTy *>()`). |
| `lto::LTO` | `Error add(std::unique_ptr<InputFile> Obj, ...)` / `Error run(AddStreamFn AddStream, ...)` | `Error` | `LTO/LTO.h`. Runs cross-module whole-program or ThinLTO optimization on `.bc` bitcode inputs at link time. |

---

## 9. Iterators, Ranges, and Graph Traversals

LLVM passes spend most of their time walking IR containers, def-use chains, CFGs, and MachineIR. Rather than manual `begin()`/`end()` loops, modern LLVM code uses `iterator_range` helpers and graph-traversal iterators.

### 9.1 IR Container & Def-Use Iterators

| Helper / Method | Signature | Returns | Header / Description |
| --- | --- | --- | --- |
| `instructions(F)` | `inst_range instructions(Function *F)` (or `Function &F`) | `iterator_range<inst_iterator>` | `IR/InstIterator.h`. Flattens all `BasicBlock`s and yields every `Instruction &` in `F`. |
| `BB.phis()` | `iterator_range<phi_iterator> phis()` | range of `PHINode &` | `IR/BasicBlock.h`. Iterates only over the `PHINode`s at the start of `BB`. |
| `F.args()` | `iterator_range<arg_iterator> args()` | range of `Argument &` | `IR/Function.h`. Iterates over incoming function parameters. |
| `I.operands()` | `op_range operands()` | range of `Use &` | `IR/User.h`. Iterates over every operand edge of `I` (or `Constant`). |
| `V.users()` / `V.uses()` | `user_range users()` / `use_range uses()` | range of `User *` / `Use &` | `IR/Value.h`. Walks forward from a definition to every instruction/constant that uses it. |

```cpp
// 1. Walk every instruction in a Function (across all BasicBlocks)
#include "llvm/IR/InstIterator.h"
for (llvm::Instruction &I : llvm::instructions(F)) {
  if (auto *AI = llvm::dyn_cast<llvm::AllocaInst>(&I)) { ... }
}

// 2. Walk Module -> Function -> BasicBlock -> Instruction
for (llvm::Function &F : M) {
  if (F.isDeclaration()) continue;
  for (llvm::BasicBlock &BB : F) {
    for (llvm::PHINode &PN : BB.phis()) { ... }
    for (llvm::Instruction &I : BB) { ... }
  }
}

// 3. Walk Def-Use and Use-Def chains
for (llvm::User *U : Val->users()) { /* every user of Val */ }
for (llvm::Value *Op : Inst->operands()) { /* every operand of Inst */ }
```

### 9.2 Safe Mutation Iterator (`make_early_inc_range`)

| Helper | Signature | Returns | Header / Description |
| --- | --- | --- | --- |
| `make_early_inc_range` | `template <class RangeT> auto make_early_inc_range(RangeT &&Range)` | `iterator_range<early_inc_iterator_impl>` | `ADT/STLExtras.h`. Advances the underlying iterator *before* the loop body runs, making `eraseFromParent()` safe inside range-for. |

```cpp
#include "llvm/ADT/STLExtras.h"

// Safe deletion of instructions or basic blocks while iterating:
for (llvm::Instruction &I : llvm::make_early_inc_range(BB)) {
  if (I.use_empty() && !I.mayHaveSideEffects())
    I.eraseFromParent();
}
```

### 9.3 CFG & Graph Traversal Iterators

| Helper / Class | Signature | Returns | Header / Description |
| --- | --- | --- | --- |
| `predecessors` / `successors` | `pred_range predecessors(BasicBlock *BB)` / `succ_range successors(BasicBlock *BB)` | range of `BasicBlock *` | `IR/CFG.h`. Direct CFG neighbors of `BB`. |
| `depth_first` / `df_begin` | `iterator_range<df_iterator<T>> depth_first(const T &G)` | DFS range | `ADT/DepthFirstIterator.h`. Depth-first traversal (`inverse_depth_first` walks predecessors). |
| `post_order` | `iterator_range<po_iterator<T>> post_order(const T &G)` | post-order range | `ADT/PostOrderIterator.h`. Visits children before parent (used for bottom-up call graphs). |
| `ReversePostOrderTraversal` | `ReversePostOrderTraversal<Function *> RPOT(&F)` | RPO range | `ADT/PostOrderIterator.h`. Topological-like order (dominators before dominated); standard order for dataflow passes (`GVN`, `SCCP`, `Mem2Reg`). |
| `breadth_first` | `iterator_range<bf_iterator<T>> breadth_first(const T &G)` | BFS range | `ADT/BreadthFirstIterator.h`. Level-order graph traversal. |
| `scc_begin` / `scc_end` | `scc_iterator<T> scc_begin(const T &G)` | `scc_iterator` | `ADT/SCCIterator.h`. Tarjan's strongly connected components (used by `CGSCCPassManager` on `CallGraph` and loop detection). |

```cpp
#include "llvm/IR/CFG.h"
#include "llvm/ADT/PostOrderIterator.h"
#include "llvm/ADT/DepthFirstIterator.h"
#include "llvm/ADT/SCCIterator.h"

// 1. Direct CFG predecessors / successors
for (llvm::BasicBlock *Pred : llvm::predecessors(&BB)) { ... }
for (llvm::BasicBlock *Succ : llvm::successors(&BB)) { ... }

// 2. Reverse Post-Order (RPO) — visits defs before uses in acyclic CFGs
llvm::ReversePostOrderTraversal<llvm::Function *> RPOT(&F);
for (llvm::BasicBlock *BB : RPOT) { ... }

// 3. Depth-First over reachable blocks only (skips dead blocks)
for (llvm::BasicBlock *BB : llvm::depth_first(&F)) { ... }

// 4. Strongly Connected Components (SCCs) of a CFG or CallGraph
for (auto I = llvm::scc_begin(&F); !I.isAtEnd(); ++I) {
  const std::vector<llvm::BasicBlock *> &SCC = *I;
  bool HasLoop = I.hasLoop();
}
```

### 9.4 General ADT Range Utilities (`llvm/ADT/STLExtras.h`)

| Helper | Signature / Usage | Returns | Description |
| --- | --- | --- | --- |
| `enumerate` | `llvm::enumerate(Range)` | `(index, value)` tuples | Yields `0, 1, 2, ...` alongside each element (`for (auto [Idx, Op] : llvm::enumerate(I.operands()))`). |
| `zip` / `zip_equal` | `llvm::zip(R1, R2)` | tuple of refs | Iterates two ranges in lockstep (`zip_equal` asserts equal lengths). |
| `reverse` | `llvm::reverse(Range)` | reversed range | Iterates backwards (e.g., bottom-up within a `BasicBlock` for `DSE`/`ADCE`). |
| `drop_begin` | `llvm::drop_begin(Range, size_t N = 1)` | sub-range | Skips the first `N` elements (e.g., skipping the pointer operand in GEP `idx_begin()`). |
| `make_filter_range` / `map_range` | `llvm::make_filter_range(Range, Pred)` | filtered/mapped range | Lazy view over matching or transformed elements without allocating a vector. |
| `any_of` / `all_of` / `none_of` | `bool llvm::any_of(Range, Pred)` | `bool` | Range-based wrappers around `std::any_of` / `all_of` / `none_of`. |

```cpp
// Bottom-up walk over a BasicBlock with index tracking:
for (auto [Idx, Inst] : llvm::enumerate(llvm::reverse(BB))) { ... }

// Zip function formal parameters with call-site arguments:
for (auto [Formal, Actual] : llvm::zip_equal(Callee->args(), Call->args())) { ... }
```

### 9.5 Backend / MachineIR Iterators (`llvm/CodeGen/`)

| Helper / Method | Signature | Returns | Description |
| --- | --- | --- | --- |
| `MachineFunction` range | `for (MachineBasicBlock &MBB : MF)` | `MachineBasicBlock &` | Iterates over machine basic blocks in layout order. |
| `MachineBasicBlock` range | `for (MachineInstr &MI : MBB)` | `MachineInstr &` | Iterates over machine instructions (`MBB.terminators()`, `MBB.phis()` also exist). |
| `MI.operands()` | `mop_range operands()` | `MachineOperand &` | Iterates over all explicit + implicit register/immediate operands (`MI.defs()`, `MI.uses()` filter to defs/uses). |
| `MRI.def_instructions` / `use_instructions` | `def_instr_iterator_range def_instructions(Register Reg)` | `MachineInstr &` | `MachineRegisterInfo`: walks all `MachineInstr`s that define or use virtual/physical `Reg`. |
| `MBB.predecessors()` / `successors()` | `pred_range predecessors()` / `succ_range successors()` | `MachineBasicBlock *` | Direct MachineCFG edges. |

```cpp
// Walk MachineIR and inspect virtual register uses:
for (llvm::MachineBasicBlock &MBB : MF) {
  for (llvm::MachineInstr &MI : llvm::make_early_inc_range(MBB)) {
    for (llvm::MachineOperand &MO : MI.uses()) {
      if (MO.isReg() && MO.getReg().isVirtual()) { ... }
    }
  }
}
```

