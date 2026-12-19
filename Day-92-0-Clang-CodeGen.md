# Day 92: Clang CodeGen

Clang CodeGen lowers the AST to LLVM IR. Start at [https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CodeGenModule.cpp](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CodeGenModule.cpp) (`CodeGenModule::EmitGlobal`) and [https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CodeGenFunction.cpp](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CodeGenFunction.cpp) (`EmitFunctionBody`, `GenerateCode`). Extras: [Day-92-1-Extra-Clang-CodeGen-DeepDive.md](Day-92-1-Extra-Clang-CodeGen-DeepDive.md), [Day-92-2-Extra-Clang-CodeGen-Examples.md](Day-92-2-Extra-Clang-CodeGen-Examples.md).

## Why this exists

Everything later in this course assumes IR exists. CodeGen is where C/C++ meaning becomes `alloca` / `load` / `store` / `call` on opaque `ptr`, plus ABI details, vtables, and personality functions. Bugs that “look like LLVM opts” are sometimes CodeGen ABI mistakes.

## Diagram

```text
   C                          Clang AST                 LLVM IR

   int f(int c) {             FunctionDecl f            define i32 @f(i32 %c)
     int x;                   CompoundStmt                %x = alloca i32
     if (c) x = 1;              IfStmt                    br i1 %c, %then, %else
     else   x = 2;                ...                   then:
     return x;              CodeGenFunction             store i32 1, ptr %x
   }                        walks the AST               ...
                            and emits IR               ; mem2reg later
                                                        ; turns %x into a phi
```

Clang CodeGen walks the AST and emits LLVM IR. A local variable becomes an alloca in the entry block, not a phi. An if statement becomes blocks and a branch. The ABI lowering decides which arguments are in registers and which are passed by pointer. Optimizers, not Clang, place phis and delete the allocas.

## The idea

- **CodeGenModule**: globals, functions, vtables, RTTI, module-level metadata.
- **CodeGenFunction**: per-function statement/expression emission.
- **CGExpr / CGStmt / CGCall**: expressions, statements, calls + ABI.
- **CodeGenTypes**: AST types → LLVM types (`ptr` for pointers).
- **TargetInfo / ABI**: [https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/TargetInfo.cpp](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/TargetInfo.cpp) — e.g. X86_64ABIInfo, SwiftABI-related pieces; `CGFunctionInfo` describes lowering.

Entry from the driver action: [https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CodeGenAction.cpp](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CodeGenAction.cpp).

Do not try to learn all of C++ here—learn the navigation map.

## Where it sits (tools and pass names)

| Item | Value |
|------|--------|
| Module | `CodeGenModule.cpp` |
| Function | `CodeGenFunction.cpp` |
| Expr/Stmt/Call | `CGExpr.cpp`, `CGStmt.cpp`, `CGCall.cpp` |
| Types | `CodeGenTypes.cpp` |
| ABI | `TargetInfo.cpp` / `CGFunctionInfo` |
| Readable IR | `clang -S -emit-llvm -O0 -Xclang -disable-O0-optnone` |

```bash
clang -S -emit-llvm -O0 -Xclang -disable-O0-optnone file.c -o file.ll
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.O1nopasses.ll
```

## Core concepts

### Decl vs stmt emission

Globals/functions are module decls; bodies walk statements. A local `VarDecl` becomes an entry-block `alloca` with stores from initializers.

### Entry-block allocas

Clang places static allocas in the entry block so `mem2reg` can promote them later.

### C++ member calls

Become calls with an explicit `this` (`ptr`) argument plus ABI adjusters.

### Lambdas

Closure type + call operator; captures become fields / alloca state—IR looks like a small struct + method.

## Algorithm or pipeline walk

Parse/Sema → AST → `CodeGenAction` creates CGM → emit translation unit → per-function `GenerateCode` → IR module → optional LLVM passes → object.

## Code map + GitHub links

| Role | Path |
|------|------|
| CGM | [https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CodeGenModule.cpp](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CodeGenModule.cpp) |
| CGF | [https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CodeGenFunction.cpp](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CodeGenFunction.cpp) |
| Calls | [https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CGCall.cpp](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CGCall.cpp) |
| Action | [https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CodeGenAction.cpp](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CodeGenAction.cpp) |

## Worked example

```cpp
struct S { int x; int get() { return x; } };
int f(S* s) { return s->get(); }
```

At `-O0` (with optnone disabled) expect alloca/store/load noise and a call with `ptr` this. At `-O1` without disabling passes, expect heavy cleanup.

## Reading order

1. This map. 2. Deep dive. 3. Examples. 4. Day 98 debug attachments. 5. Day 100 pipeline.

## Hands-on

```bash
clang -S -emit-llvm -O0 -Xclang -disable-O0-optnone tiny.cpp -o tiny.ll
clang -S -emit-llvm -O1 tiny.cpp -o tiny.O1.ll
```

## Pitfalls

- Reading `-O0` IR with `optnone` still present.
- Mistaking ABI coercions for optimizer bugs.
- Trying to memorize all of Itanium ABI from CGCall in one day.

## Neighbors

Day 0; Day 93 plugins; Day 98; Day 100.

## Check yourself

1. Module vs function class? `CodeGenModule` / `CodeGenFunction`.
2. Flag to kill O0 optnone? `-Xclang -disable-O0-optnone`.
3. Where ABI? `CGCall` + `TargetInfo`.
4. Opaque pointers? Yes—`ptr`.
5. Action entry? `CodeGenAction.cpp`.

### Study checkpoint 1

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 2

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 3

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 4

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 5

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 6

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 7

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 8

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 9

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 10

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 11

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 12

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 13

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 14

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 15

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 16

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 17

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 18

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 19

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 20

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 21

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 22

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 23

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 24

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 25

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 26

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 27

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 28

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 29

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.
