# Day 98 Extra: Debug Info — Examples

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
```

Main: [Day-98-0-DebugInfo.md](Day-98-0-DebugInfo.md).

---

## Diagram

```text
   source line              after optimizations

   int x = a + b;           %x = add %a, %b
                            call void @llvm.dbg.value(
                              metadata i32 %x,
                              metadata !var_x,
                              metadata !DIExpression())

   if %x is later DCE'd or
   lives only in a spilled
   slot with no location:

   the debugger prints
     <optimized out>
```

Debug info attaches a variable to the value that currently holds it. `dbg.value` says "at this program point, variable `x` is this SSA value." When later passes delete or move that value, they are supposed to update or salvage the debug instruction. If they cannot, the location becomes empty and the debugger reports the variable as optimized out. The program's behavior does not depend on these instructions; they are markers.

## Example 1: dbg at O0

### Commands

```bash
cat > /tmp/d.c << 'EOF'
int f(int x) { int y = x + 1; return y; }
EOF
clang -g -O0 -Xclang -disable-O0-optnone -S -emit-llvm /tmp/d.c -o /tmp/d0.ll
grep -E 'dbg|DILocation|alloca' /tmp/d0.ll | head
```

### Expected result

dbg declare/value records + locations; alloca for `y`.

### Why it fires

Full debug CodeGen at O0.

### Counterexample

`-gline-tables-only` still having rich `DILocalVariable` for every local.

---

## Example 2: Optimized out possibility

### Commands

```bash
clang -g -O2 /tmp/d.c -o /tmp/d2.o
llvm-dwarfdump --debug-info /tmp/d2.o | head -40
```

### Expected result

Variable may have complex or absent locations at some PCs.

### Why it fires

Opts remove storage; locations become ranges or disappear.

### Counterexample

Guaranteeing `y` is always visible at `-O2`.

---

## Example 3: Line tables only

### Commands

```bash
clang -gline-tables-only -O2 -S -emit-llvm /tmp/d.c -o /tmp/dl.ll
grep DILocalVariable /tmp/dl.ll || echo 'no local vars (expected)'
```

### Expected result

Line info without full variable debug.

### Why it fires

`-gline-tables-only`.

### Counterexample

Expecting full locals with line-tables-only.

---

## Example 4: llvm-dwarfdump line program

### Commands

```bash
clang -g -O0 -c /tmp/d.c -o /tmp/d.o
llvm-dwarfdump --debug-line /tmp/d.o | head -40
```

### Expected result

Line table rows mapping PC → file:line.

### Why it fires

DWARF line program emission.

### Counterexample

Dumping a stripped binary and expecting full info.

---

## Example 5: Assignment tracking doc

### Commands

```bash
# Open in your llvm-project checkout:
# llvm/docs/AssignmentTracking.md
true
```

### Expected result

Design + flag spelling documented (`-fexperimental-assignment-tracking=...`).

### Why it fires

In-tree doc is the source of truth for `dbg.assign`.

### Counterexample

Memorizing an outdated flag without the `=<disabled|enabled|forced>` form.

### Study checkpoint 1

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 2

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 3

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.

### Study checkpoint 4

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.
