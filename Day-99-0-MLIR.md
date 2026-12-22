# Day 99: MLIR

MLIR (`mlir/` in llvm-project) is a multi-level IR framework: dialects, regions, ODS. Core types: `MLIRContext`, `Operation`, `Value`, `Block`, `Region`, `Attribute`, `Type`, `Dialect`. Unlike LLVM IR instructions, an **Operation can nest Regions**. Extras: [Day-99-1-Extra-MLIR-DeepDive.md](Day-99-1-Extra-MLIR-DeepDive.md), [Day-99-2-Extra-MLIR-Examples.md](Day-99-2-Extra-MLIR-Examples.md).

## Why this exists

Heterogeneous compilers need IRs above LLVM—loops, tensors, linalg—then progressive lowering to the LLVM dialect and finally LLVM IR.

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

## The idea

- Dialects define ops/types (`arith`, `func`, `memref`, `linalg`, `scf`, `affine`, `llvm`, …).
- Passes are usually `OperationPass`es.
- Tool: `mlir-opt`.
- Common lowering: high dialect → `scf`/`cf` → LLVM dialect → `mlir-translate --mlir-to-llvmir`.

Docs: [https://github.com/llvm/llvm-project/blob/main/mlir/docs/LangRef.md](https://github.com/llvm/llvm-project/blob/main/mlir/docs/LangRef.md), [https://github.com/llvm/llvm-project/blob/main/mlir/docs/Tutorials/Toy/Ch-1.md](https://github.com/llvm/llvm-project/blob/main/mlir/docs/Tutorials/Toy/Ch-1.md), [https://github.com/llvm/llvm-project/blob/main/mlir/examples/toy](https://github.com/llvm/llvm-project/blob/main/mlir/examples/toy).

## Where it sits

| Dialect | Path sketch |
|---------|-------------|
| arith | [https://github.com/llvm/llvm-project/blob/main/mlir/include/mlir/Dialect/Arith](https://github.com/llvm/llvm-project/blob/main/mlir/include/mlir/Dialect/Arith) |
| func | `mlir/include/mlir/Dialect/Func` |
| memref | `mlir/include/mlir/Dialect/MemRef` |
| linalg | `mlir/include/mlir/Dialect/Linalg` |
| scf | `mlir/include/mlir/Dialect/SCF` |
| affine | `mlir/include/mlir/Dialect/Affine` |
| llvm | [https://github.com/llvm/llvm-project/blob/main/mlir/include/mlir/Dialect/LLVMIR](https://github.com/llvm/llvm-project/blob/main/mlir/include/mlir/Dialect/LLVMIR) |

Modern conversion names:

```bash
mlir-opt --convert-arith-to-llvm --convert-func-to-llvm --reconcile-unrealized-casts
```

## Core concepts

### Operation + Region

`scf.for` holds regions—structured CF until lowered to flat CFG.

### ODS

TableGen for MLIR ops (Day 94 skills transfer).

### Progressive lowering

Convert one dialect at a time; `unrealized_conversion_cast` bridges partial conversion; reconcile cleans up.

## Algorithm or pipeline walk

```mlir
func.func @add(%a: i32, %b: i32) -> i32 {
  %c = arith.addi %a, %b : i32
  return %c : i32
}
```

```bash
mlir-opt --convert-arith-to-llvm --convert-func-to-llvm --reconcile-unrealized-casts file.mlir
mlir-translate --mlir-to-llvmir file.llvm.mlir -o file.ll
```

## Code map + GitHub links

| Role | Path |
|------|------|
| LangRef | [https://github.com/llvm/llvm-project/blob/main/mlir/docs/LangRef.md](https://github.com/llvm/llvm-project/blob/main/mlir/docs/LangRef.md) |
| Toy Ch1 | [https://github.com/llvm/llvm-project/blob/main/mlir/docs/Tutorials/Toy/Ch-1.md](https://github.com/llvm/llvm-project/blob/main/mlir/docs/Tutorials/Toy/Ch-1.md) |
| arith | [https://github.com/llvm/llvm-project/blob/main/mlir/include/mlir/Dialect/Arith](https://github.com/llvm/llvm-project/blob/main/mlir/include/mlir/Dialect/Arith) |

## Worked example

`arith.addi` → `llvm.add` after convert-arith-to-llvm; func lowers with convert-func-to-llvm.

## Reading order

1. LangRef skim. 2. This note. 3. Deep dive. 4. Examples. 5. Toy Ch-1.

## Hands-on

```bash
mlir-opt --help | rg 'convert-.*-to-llvm|reconcile-unrealized' | head
```

## Pitfalls

- Ancient `-lower-*` names without checking `--help`.
- Forgetting `reconcile-unrealized-casts`.
- Treating LLVM dialect as bitcode already.

## Neighbors

Day 94 TableGen/ODS; Day 100; LLVM dialect bridge.

## Check yourself

1. Ops nest regions? Yes.
2. Tool? `mlir-opt`.
3. Add op dialect? `arith`.
4. Pass trio? `convert-arith-to-llvm`, `convert-func-to-llvm`, `reconcile-unrealized-casts`.
5. To LLVM IR? `mlir-translate --mlir-to-llvmir`.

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
