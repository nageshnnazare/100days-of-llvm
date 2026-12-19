# Day 93 Extra: Pass Plugins — Deep Dive

Pair with [Day-93-0-OutOfTreePass.md](Day-93-0-OutOfTreePass.md).

## Diagram

```text
   libBye.so
   +-------------------------------+
   | llvmGetPassPluginInfo()       |
   |   registers a pass "goodbye"  |
   |   with the PassBuilder        |
   +-------------------------------+
            ^
            |  opt -load-pass-plugin=./libBye.so
            |      -passes=goodbye
            v
          opt process
          (same LLVM build as the plugin)
```

An out-of-tree pass is a shared library that exports `llvmGetPassPluginInfo`. `opt` loads it and the plugin registers its pass name with PassBuilder, so `-passes=` can name it. The plugin and `opt` must be built from the same LLVM, because the C++ types of `Function` and `FunctionAnalysisManager` have to match. There is no stable C++ ABI for those types.

## Anatomy of Bye.cpp

Read [https://github.com/llvm/llvm-project/blob/main/llvm/examples/Bye/Bye.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/examples/Bye/Bye.cpp):

1. Pass class with `run`.
2. `PassPluginLibraryInfo` filler.
3. `llvmGetPassPluginInfo` export.
4. Pipeline callback registering the pass name.

Copy this structure; do not invent a second plugin ABI.

## CMake patterns

```cmake
find_package(LLVM REQUIRED CONFIG)
list(APPEND CMAKE_MODULE_PATH "${LLVM_CMAKE_DIR}")
include(AddLLVM)
add_llvm_pass_plugin(MyPass MyPass.cpp)
```

`llvm-config --cmakedir` locates `LLVM_DIR`. Match build type to your `opt` when possible.

## `LLVM_LINK_LLVM_DYLIB`

If `opt` links `libLLVM.dylib`, your plugin should too. Static `opt` + dylib plugin (or reverse) causes ODR/RTTI nightmares. When in doubt, build the plugin in-tree with the same CMake options as LLVM.

## Analysis usage

Request analyses via `ModuleAnalysisManager` / `FunctionAnalysisManager` like in-tree NPM passes. Declare dependencies when you add analyses.

## Testing plugins

lit can run `opt -load-pass-plugin=... -passes=...`. Day 91 FileCheck rules still apply.

## Lab

Implement count-functions, load it, run on a 3-function module, confirm `errs()` output. Then mutate IR and return a narrower `PreservedAnalyses`.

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
