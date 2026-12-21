# Day 97 Extra: ORC — Examples

Main: [Day-97-0-ORC-JIT.md](Day-97-0-ORC-JIT.md).

---

## Diagram

```text
   LLJIT
     |
     +-- JITDylib "main"
           symbol @foo  ->  not compiled yet
                |
                |  lookup("foo")
                v
           compile the IR layer
           for the module that defines @foo
                |
                v
           memory manager allocates
           executable pages
                |
                v
           lookup returns the address
```

ORC compiles a function when something looks it up, not before. A JIT dylib is the symbol table. Layers stack: an IR layer compiles LLVM IR, an object layer handles a relocatable object, a compile-on-demand layer stubs calls so only the called function is compiled. The memory manager owns the executable pages and applies relocations.

## Example 1: lli runs main

### Commands

```bash
cat > /tmp/m.ll << 'EOF'
define i32 @main() { ret i32 42 }
EOF
lli /tmp/m.ll; echo exit:$?
```

### Expected result

Exit status 42.

### Why it fires

`lli` executes `@main`.

### Counterexample

Expecting `lli` to write a `.o` on disk.

---

## Example 2: lli call between functions

### Commands

```bash
cat > /tmp/a.ll << 'EOF'
define i32 @add(i32 %x, i32 %y) { %r = add i32 %x, %y; ret i32 %r }
define i32 @main() { %r = call i32 @add(i32 2, i32 40); ret i32 %r }
EOF
lli /tmp/a.ll; echo $?
```

### Expected result

Exit 42.

### Why it fires

JIT resolves `@add`.

### Counterexample

Unresolved external without a generator.

---

## Example 3: Lookup mangling awareness

### Commands

```bash
true  # use LLJIT::lookup which mangles for the host
```

### Expected result

Host-correct symbol names.

### Why it fires

MangleAndInterner.

### Counterexample

Hardcoding `_add` only.

---

## Example 4: Error handling style

### Commands

```bash
true  # if (Error E = J->addIRModule(...)) ...
```

### Expected result

Propagate `Error`.

### Why it fires

LLVM JIT APIs.

### Counterexample

`try/catch` expecting LLVM exceptions.

---

## Example 5: Kaleidoscope tree

### Commands

```bash
ls llvm/examples/Kaleidoscope | head
```

### Expected result

Chapter sources listed.

### Why it fires

Tutorial code tree.

### Counterexample

Assuming every chapter still uses only ancient EE JIT—verify.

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
