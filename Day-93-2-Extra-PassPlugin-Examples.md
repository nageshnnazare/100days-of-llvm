# Day 93 Extra: Pass Plugins — Examples

Main: [Day-93-0-OutOfTreePass.md](Day-93-0-OutOfTreePass.md).

---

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

## Example 1: Run Bye if built

### Commands

```bash
opt -load-pass-plugin=./Bye.so -passes=goodbye -S input.ll -o -
```

### Expected result

Pass runs (side effect per Bye.cpp version).

### Why it fires

Plugin registration callback.

### Counterexample

Using legacy `-load Bye.so` with an NPM-only plugin.

---

## Example 2: llvm-config for CMake

### Commands

```bash
llvm-config --cmakedir --cxxflags | head
```

### Expected result

Path to LLVM CMake package + flags.

### Why it fires

Out-of-tree configure inputs.

### Counterexample

Mixing headers from one LLVM with a different `opt`.

---

## Example 3: PreservedAnalyses::all on read-only pass

### Commands

```bash
true  # in code: return PreservedAnalyses::all();
```

### Expected result

NPM keeps analyses valid.

### Why it fires

No mutation.

### Counterexample

Returning all() after deleting instructions.

---

## Example 4: Pipeline name must match registration

### Commands

```bash
opt -load-pass-plugin=./MyPass.so -passes=wrong-name -S x.ll
```

### Expected result

Error: unknown pass name.

### Why it fires

Callback only registered the real name.

### Counterexample

Assuming any filename becomes a pass name.

---

## Example 5: Compose with stock passes

### Commands

```bash
opt -load-pass-plugin=./MyPass.so -passes='my-pass,instcombine' -S x.ll
```

### Expected result

Custom pass then instcombine.

### Why it fires

NPM pipeline strings compose.

### Counterexample

Legacy `opt -my-pass -instcombine` syntax.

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
