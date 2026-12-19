# Day 92 Extra: Clang CodeGen — Deep Dive

Pair with [Day-92-0-Clang-CodeGen.md](Day-92-0-Clang-CodeGen.md) and [Day-92-2-Extra-Clang-CodeGen-Examples.md](Day-92-2-Extra-Clang-CodeGen-Examples.md).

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

## `EmitGlobal` and friends

In `CodeGenModule`, globals fan out: functions, variables, aliases, vtables. Deferred emission exists so incomplete types / templates finish later. When a symbol is missing from IR, ask whether emission was deferred or discarded as unreferenced.

## `GenerateCode` / `EmitFunctionBody`

`CodeGenFunction` sets up the entry block, argument allocas, then emits the body. Debug locations attach here when `-g` (Day 98). Exceptions and cleanups use EH personalization—skip on day one unless you need it.

## `CGCall` and `CGFunctionInfo`

ABI lowering decides: registers vs memory, expand structs, signext attributes, `sret`. `TargetInfo.cpp` subclasses implement architecture rules. If IR looks “wrong” vs the ABI doc, debug here before blaming LLVM opts.

## Types

`CodeGenTypes` maps Clang `QualType` to `llvm::Type`. With opaque pointers, pointee types are not in `ptr` itself—TBAA/metadata/GEP indices carry meaning.

## Lambdas & `this`

Read IR for a tiny lambda capturing an `int` by value: expect a closure struct. Member function: expect `ptr %this` as arg 0 (Itanium-ish).

## Lab

Emit IR for an overloaded `operator+` vs a free function; compare call sites and mangled names. Mangling is Clang’s job before LLVM sees symbols.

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

### Study checkpoint 30

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 31

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 32

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 33

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 34

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.
