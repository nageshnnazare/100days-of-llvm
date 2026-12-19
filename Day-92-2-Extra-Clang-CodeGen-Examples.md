# Day 92 Extra: Clang CodeGen — Examples

Main: [Day-92-0-Clang-CodeGen.md](Day-92-0-Clang-CodeGen.md).

---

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

## Example 1: O0 alloca pattern

### Commands

```bash
cat > /tmp/t.c << 'EOF'
int f(int x) { int y = x + 1; return y; }
EOF
clang -S -emit-llvm -O0 -Xclang -disable-O0-optnone /tmp/t.c -o /tmp/t.ll
grep -E 'alloca|store|load|add' /tmp/t.ll | head
```

### Expected result

Entry alloca, stores/loads, add.

### Why it fires

Clang CodeGen at O0.

### Counterexample

Plain `-O0` without disabling optnone blocks later `opt` experiments.

---

## Example 2: O1 contrast

### Commands

```bash
clang -S -emit-llvm -O1 /tmp/t.c -o /tmp/t1.ll
cat /tmp/t1.ll
```

### Expected result

Likely no alloca; returns computed value directly.

### Why it fires

mem2reg + folds.

### Counterexample

Comparing O1 IR to O0 without noting optnone.

---

## Example 3: C++ this call

### Commands

```bash
cat > /tmp/m.cpp << 'EOF'
struct S { int x; int get() { return x; } };
int f(S* s) { return s->get(); }
EOF
clang++ -S -emit-llvm -O0 -Xclang -disable-O0-optnone /tmp/m.cpp -o /tmp/m.ll
grep -E 'call|ptr' /tmp/m.ll | head
```

### Expected result

Call to mangled `get` with `ptr` argument.

### Why it fires

Member call CodeGen.

### Counterexample

Expecting a C-style call without this.

---

## Example 4: disable-llvm-passes still runs CodeGen

### Commands

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes /tmp/t.c -o /tmp/tnop.ll
head -40 /tmp/tnop.ll
```

### Expected result

IR from CodeGen with O1 clang settings but no LLVM mid-end.

### Why it fires

Separates CodeGen from opt pipeline.

### Counterexample

Assuming disable-llvm-passes also disables CodeGen.

---

## Example 5: Lambda sketch

### Commands

```bash
cat > /tmp/l.cpp << 'EOF'
int f(int a) { auto g = [a](int b){ return a+b; }; return g(2); }
EOF
clang++ -S -emit-llvm -O0 -Xclang -disable-O0-optnone /tmp/l.cpp -o /tmp/l.ll
grep -E 'call|%' /tmp/l.ll | head
```

### Expected result

Closure call operator appears.

### Why it fires

Lambda CodeGen as functor.

### Counterexample

Expecting a naked C function pointer with captures magically in registers at O0.

### Study checkpoint 1

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 2

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 3

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.
