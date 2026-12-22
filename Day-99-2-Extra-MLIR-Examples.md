# Day 99 Extra: MLIR — Examples

Main: [Day-99-0-MLIR.md](Day-99-0-MLIR.md).

---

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

## Example 1: arith.addi lower

### Commands

```bash
cat > /tmp/add.mlir << 'EOF'
func.func @add(%a: i32, %b: i32) -> i32 {
  %c = arith.addi %a, %b : i32
  return %c : i32
}
EOF
mlir-opt --convert-arith-to-llvm --convert-func-to-llvm --reconcile-unrealized-casts /tmp/add.mlir
```

### Expected result

LLVM dialect ops (`llvm.add`, lowered func).

### Why it fires

Modern convert passes.

### Counterexample

Using ancient `-lower-*` names without checking `mlir-opt --help`.

---

## Example 2: Translate to LLVM IR

### Commands

```bash
mlir-opt --convert-arith-to-llvm --convert-func-to-llvm --reconcile-unrealized-casts /tmp/add.mlir | mlir-translate --mlir-to-llvmir
```

### Expected result

Textual LLVM IR containing an `add i32`.

### Why it fires

`mlir-translate` bridge after dialect conversion.

### Counterexample

Feeding unconverted `arith` dialect straight to translate and expecting success.

---

## Example 3: Help for convert passes

### Commands

```bash
mlir-opt --help | rg 'convert-arith-to-llvm|reconcile-unrealized'
```

### Expected result

Pass names listed for your installed `mlir-opt`.

### Why it fires

Local tool is authoritative for spellings.

### Counterexample

Blindly copying decade-old blog flags.

---

## Example 4: Toy tutorial presence

### Commands

```bash
ls mlir/examples/toy | head
```

### Expected result

Toy chapter sources listed in an llvm-project checkout.

### Why it fires

In-tree tutorial companion to LangRef.

### Counterexample

Skipping LangRef/Ch-1 entirely and only reading tweets.

---

## Example 5: Region intuition via scf

### Commands

```bash
mlir-opt --help | rg scf | head
# Then open any scf.for test under mlir/test if available
```

### Expected result

scf-related passes listed; tests show ops with nested regions.

### Why it fires

Structured CF uses regions unlike `arith.addi`.

### Counterexample

Thinking `arith.addi` has a region—it does not.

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
