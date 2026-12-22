# Day 99 Extra: MLIR — Deep Dive

Pair with [Day-99-0-MLIR.md](Day-99-0-MLIR.md) and [Day-99-2-Extra-MLIR-Examples.md](Day-99-2-Extra-MLIR-Examples.md).

## Diagram

```text
   func.func @add(%a: i32, %b: i32) -> i32 {
     %c = arith.addi %a, %b : i32
     func.return %c : i32
   }
            |
            |  --convert-arith-to-llvm
            |  --convert-func-to-llvm
            |  --reconcile-unrealized-casts
            v
   llvm.func @add(%a: i32, %b: i32) -> i32 {
     %c = llvm.add %a, %b : i32
     llvm.return %c : i32
   }
            |
            |  mlir-translate -mlir-to-llvmir
            v
   define i32 @add(i32 %a, i32 %b) {
     %c = add i32 %a, %b
     ret i32 %c
   }
```

MLIR programs live in dialects. `arith` and `func` are dialects with their own operations and types. Passes convert them toward the `llvm` dialect, which is a near spelling of LLVM IR inside MLIR. `mlir-translate` emits actual LLVM IR. `mlir-opt` never produces a `.ll` file by itself; it stays in MLIR.

## Core IR classes

- `MLIRContext` owns dialects and type/attribute uniquing.
- `Operation` is the universal node (name, operands, results, attributes, regions).
- `Value` is an SSA use-def edge endpoint.
- `Block` / `Region` structure nested control flow unlike flat LLVM IR instructions.

## Pass infrastructure

`OperationPass<>` is typically anchored on op kinds (`func.func`, `ModuleOp`). Pipelines are built via the `mlir-opt` CLI or a C++ `PassManager`. Prefer named convert passes from `--help` over memorized blog posts.

## Conversion framework

Partial conversion to the LLVM dialect inserts `unrealized_conversion_cast` ops at type boundaries. After you have run the relevant `--convert-*-to-llvm` passes, run `--reconcile-unrealized-casts`. If reconcile fails, some op/type never lowered—add the missing conversion earlier.

## ODS

Op definitions in `.td` under dialect `IR/` folders generate C++ op classes. TableGen skills from Day 94 transfer directly. Do not confuse ODS (MLIR ops) with LLVM InstrInfo `.td` (Day 95)—same language family, different backends.

## LLVM dialect vs LLVM IR

The LLVM **dialect** is still MLIR text/ops. Only `mlir-translate --mlir-to-llvmir` (or equivalent APIs) produces LLVM IR/bitcode for `llc` / `opt` / `lli`.

## Dialects to open first

| Dialect | Why |
|---------|-----|
| arith | Scalar math you will lower first |
| func | Function boundaries |
| scf | Structured loops/ifs with regions |
| llvm | Close to LLVM IR |

## Lab

Lower the tiny `arith.addi` module from Day-99-0; `mlir-translate` to `.ll`; run `lli` or `llc`. Confirm round-trip sanity.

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
