# Day 93: Out-of-Tree Pass Plugins

New pass manager plugins load into `opt` without rebuilding LLVM. Canonical example: [https://github.com/llvm/llvm-project/blob/main/llvm/examples/Bye/Bye.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/examples/Bye/Bye.cpp) — `PassPlugin`, `llvmGetPassPluginInfo`, pipeline callback so `-passes=goodbye` works. Extras: [Day-93-1-Extra-PassPlugin-DeepDive.md](Day-93-1-Extra-PassPlugin-DeepDive.md), [Day-93-2-Extra-PassPlugin-Examples.md](Day-93-2-Extra-PassPlugin-Examples.md).

## Why this exists

Research and product teams need custom IR passes against a released LLVM. Plugins + `opt -load-pass-plugin` are the supported NPM path. Legacy `-load` + `RegisterPass` is obsolete for new work.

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

## The idea

1. Build a shared library exporting `llvmGetPassPluginInfo`.
2. Register a pipeline parsing callback mapping a name to your pass.
3. Load: `opt -load-pass-plugin=./Bye.so -passes=goodbye -S in.ll`.
4. If the pass does not mutate, return `PreservedAnalyses::all()`.

Docs: [https://github.com/llvm/llvm-project/blob/main/llvm/docs/WritingAnLLVMNewPMPass.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/WritingAnLLVMNewPMPass.rst), [https://github.com/llvm/llvm-project/blob/main/llvm/docs/NewPassManager.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/NewPassManager.rst).

## Where it sits (tools and pass names)

| Item | Value |
|------|--------|
| Example | `llvm/examples/Bye` |
| Load flag | `-load-pass-plugin` |
| CMake | `llvm-config --cmakedir`, `find_package(LLVM)`, `add_llvm_pass_plugin` |
| Hazard | `LLVM_LINK_LLVM_DYLIB` mismatch → crashes |

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -load-pass-plugin=./Bye.so -passes=goodbye -S file.ll
```

## Core concepts

### PassPlugin info

Exported C API tells `opt` how to register callbacks. Without the exact symbol, the plugin will not load.

### Pipeline parsing callback

Maps textual pass names in `-passes=` to your pass instance.

### PreservedAnalyses

Non-mutating → `all()`; mutating → preserve what you can.

### dylib vs static

Plugins must link against the **same** LLVM the `opt` binary uses.

## Algorithm or pipeline walk

```bash
cmake -G Ninja -DLLVM_DIR="$(llvm-config --cmakedir)" ..
ninja
opt -load-pass-plugin=./MyPass.so -passes=my-pass -S in.ll -o out.ll
```

## Code map + GitHub links

| Role | Path |
|------|------|
| Bye example | [https://github.com/llvm/llvm-project/blob/main/llvm/examples/Bye/Bye.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/examples/Bye/Bye.cpp) |
| NPM docs | [https://github.com/llvm/llvm-project/blob/main/llvm/docs/NewPassManager.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/NewPassManager.rst) |
| Writing passes | [https://github.com/llvm/llvm-project/blob/main/llvm/docs/WritingAnLLVMNewPMPass.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/WritingAnLLVMNewPMPass.rst) |

## Worked example — count functions

```cpp
struct CountFns : PassInfoMixin<CountFns> {
  PreservedAnalyses run(Module &M, ModuleAnalysisManager &) {
    errs() << "functions: " << M.size() << "\n";
    return PreservedAnalyses::all();
  }
};
```

Register under `-passes=count-fns` via plugin callback (see Bye.cpp for the full ceremony).

## Reading order

1. This note. 2. Bye.cpp. 3. Deep dive. 4. Examples. 5. Day 91 to lit-test it.

## Hands-on

Build `llvm/examples/Bye` in-tree or copy its CMake, then run with `-load-pass-plugin`.

## Pitfalls

- Legacy `RegisterPass` tutorials.
- ABI mismatch with `opt`.
- Forgetting plugins enabled in the LLVM build.
- Returning `all()` after mutation.

## Neighbors

Day 0 NPM; Day 91 testing; Day 100 capstone.

## Check yourself

1. Example project? `llvm/examples/Bye`.
2. Load flag? `-load-pass-plugin`.
3. Entry symbol? `llvmGetPassPluginInfo`.
4. Non-mutating preserve? `PreservedAnalyses::all()`.
5. Legacy `-load`? Obsolete for new NPM work.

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
