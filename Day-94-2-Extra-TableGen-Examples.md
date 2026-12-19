# Day 94 Extra: TableGen — Examples

Main: [Day-94-0-TableGen.md](Day-94-0-TableGen.md).

---

## Diagram

```text
   X86InstrInfo.td
     class, def, dag
            |
            |  llvm-tblgen
            v
   X86GenInstrInfo.inc
   X86GenDAGISel.inc
   X86GenRegisterInfo.inc
            |
            |  #include from C++
            v
   the matcher and the instruction
   tables the backend compiles against

   edit the .td, not the .inc
```

TableGen reads `.td` files of classes and records and emits C++ tables. Instruction definitions, register classes, and DAG selection patterns are records. The generated `.inc` files are build products. A change to an instruction's encoding or its selection pattern belongs in the `.td` file, and the next build regenerates the tables.

## Example 1: print-records on a tiny file

### Commands

```bash
cat > /tmp/p.td << 'EOF'
class Item<int v> { int V = v; }
def A : Item<1>;
def B : Item<2>;
EOF
llvm-tblgen -print-records /tmp/p.td
```

### Expected result

Records A/B with V fields.

### Why it fires

Basic class/def expansion.

### Counterexample

Expecting C++ without a `-gen-*` backend.

---

## Example 2: !add bang

### Commands

```bash
cat > /tmp/a.td << 'EOF'
def X { int N = !add(2, 3); }
EOF
llvm-tblgen -print-records /tmp/a.td
```

### Expected result

`N = 5`.

### Why it fires

Bang evaluation at tblgen time.

### Counterexample

Expecting runtime CPU add.

---

## Example 3: Help lists generators

### Commands

```bash
llvm-tblgen --help | head -60
```

### Expected result

Many `-gen-*` backends listed.

### Why it fires

Backends consume records.

### Counterexample

Assuming `-print-records` builds LLVM.

---

## Example 4: multiclass stamp

### Commands

```bash
cat > /tmp/m.td << 'EOF'
class Inst<string n> { string Name = n; }
multiclass Pair<string b> {
  def _r : Inst<!strconcat(b, "_r")>;
  def _i : Inst<!strconcat(b, "_i")>;
}
defm ADD : Pair<"ADD">;
EOF
llvm-tblgen -print-records /tmp/m.td
```

### Expected result

Defs from the multiclass expansion.

### Why it fires

multiclass/defm.

### Counterexample

A single def without forms.

---

## Example 5: Include awareness

### Commands

```bash
llvm-tblgen -print-records /dev/null 2>&1 | head -5 || true
```

### Expected result

Tool runs; real Target.td needs `-I` paths.

### Why it fires

Include graph matters.

### Counterexample

Editing Target.td without includes.

### Study checkpoint 1

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 2

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 3

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.
