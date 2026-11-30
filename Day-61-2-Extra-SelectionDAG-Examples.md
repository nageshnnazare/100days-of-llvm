# Day 61 Extra: SelectionDAG examples

## Diagram

```text
   LLVM IR                     SelectionDAG

   %t = add i32 %a, %b         t0: i32 = add %a, %b
   store i32 %t, ptr %p              |
                               t1: ch = store t0, %p, chain0
                                              |
                                         chain edges
                                         order memory;
                                         data edges
                                         order values

        chain0 --> store --> chain1 --> load --> ...
                     \        /
                      data %t
```

A SelectionDAG is a graph for one basic block. Data edges carry values. Chain edges order memory and side effects: a store after another store is a chain, even when their values are independent. There is no loop in the DAG for one block; control flow between blocks is handled by the scheduler and by phi lowering, not by a cycle in this graph. `llc -view-dag-combine1-dags` draws it.

## Example 1: Pure arithmetic DAG

```llvm
define i32 @add(i32 %x, i32 %y) {
  %r = add i32 %x, %y
  ret i32 %r
}
```

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=isel -o /dev/null
```

**Expected:** `CopyFromReg` nodes for `%x`/`%y`, an `add` (or `or`/`lea`-bound form after combines), `CopyToReg` + return sequence. No load chain complexity.

## Example 2: Chain on load/store

```llvm
define void @inc(ptr %p) {
  %v = load i32, ptr %p
  %n = add i32 %v, 1
  store i32 %n, ptr %p
  ret void
}
```

```bash
llc inc.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=isel -o /dev/null
```

**Expected:** LOAD producing `(value, chain)`; STORE consuming the new value and the load’s chain (or a chain derived from it). Reordering store before load would violate the chain—debug dump shows the dependence.

## Example 3: CSE of identical ADDs

```llvm
define i32 @cse(i32 %a, i32 %b) {
  %x = add i32 %a, %b
  %y = add i32 %a, %b
  %z = add i32 %x, %y
  ret i32 %z
}
```

```bash
llc cse.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake -debug-only=isel -o /dev/null
```

**Expected:** A single SDNode for `%a+%b` reused twice (CSE), then an add of that node with itself (or a shift/combine). Demonstrates DAG sharing, not a tree of duplicate adds.

## Example 4: Stop after finalize-isel MIR

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -mcpu=skylake \
  -stop-after=finalize-isel -simplify-mir -o -
```

**Expected:** MIR with `ADD32rr` / `ADD32ri` / `LEA`—MachineInstrs, not ISD dumps. Confirms the DAG was selected.

## Example 5 (counterexample): FastISel can skip the DAG at -O0

```bash
clang -O0 -S -emit-llvm add.c -o add.ll
llc add.ll -mtriple=x86_64-unknown-linux-gnu -O0 -debug-only=isel -o /dev/null
llc add.ll -mtriple=x86_64-unknown-linux-gnu -O0 -fast-isel=0 -debug-only=isel -o /dev/null
```

**Expected:** With FastISel enabled (typical -O0), you may see little SelectionDAG building for simple blocks. With `-fast-isel=0`, full DAG ISel debug appears. **Counterexample** to “llc always builds a SelectionDAG for every instruction.”

<!-- expanded -->

## Example 6: TokenFactor from two loads

```llvm
define i32 @tf(ptr %p, ptr %q) {
  %a = load i32, ptr %p
  %b = load i32, ptr %q
  %s = add i32 %a, %b
  ret i32 %s
}
```

```bash
llc tf.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=isel -o /dev/null
```

**Expected:** Two LOAD nodes; their chains often meet in a `TokenFactor` before the return’s chain dependency (details vary). Values `%a` and `%b` feed `add` without needing chain edges between the loads’ *data* results.

### Counterexample twin

If the second load’s address depended on the first load’s value, you would see a data edge—not just TokenFactor—ordering them.

---

## Example 7: Undef and constants in the DAG

```llvm
define i32 @cu(i32 %x) {
  %a = add i32 %x, 0
  %b = xor i32 %a, undef
  ret i32 %b
}
```

```bash
llc cu.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=isel -o /dev/null
```

**Expected:** Constant `0` may fold the add; `undef` appears as `undef`/`UNDEF` SDNode. Final asm may simplify further—compare dump vs `-o -`.

---

## Example 8: Branch DAG (control)

```llvm
define i32 @br(i32 %x, i32 %y) {
  %c = icmp slt i32 %x, %y
  br i1 %c, label %t, label %f
t:
  ret i32 %x
f:
  ret i32 %y
}
```

```bash
llc br.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=isel -o /dev/null
```

**Expected:** Per-block DAGs: entry builds compare + conditional branch nodes; each return block is a separate DAG with its CopyToReg/RET. Reinforces block-scoped building.

---

## Example 9: Stop-after MIR vs debug dump

```bash
llc add.ll -mtriple=x86_64-unknown-linux-gnu -debug-only=isel -o /dev/null 2> dag.txt
llc add.ll -mtriple=x86_64-unknown-linux-gnu -stop-after=finalize-isel -simplify-mir -o mir.mir
head dag.txt
head mir.mir
```

**Expected:** `dag.txt` speaks ISD; `mir.mir` speaks `ADD32rr`. Use both views—neither alone is enough when debugging a bad select.

---

## Example 10 (counterexample): GlobalISel path has no SelectionDAG

```bash
llc add.ll -mtriple=aarch64-unknown-linux-gnu -O0 -global-isel -debug-only=isel -o /dev/null
llc add.ll -mtriple=aarch64-unknown-linux-gnu -O0 -global-isel -debug-only=gisel-select -o /dev/null
```

**Expected:** Little classic SelectionDAG building when GlobalISel owns -O0; GISel debug shows GMIR selection instead. **Counterexample** to “all targets always dump SelectionDAG at -O0.”

---

## Command card

| Goal | Flag |
|------|------|
| Textual DAG | `-debug-only=isel` |
| MIR after select | `-stop-after=finalize-isel -simplify-mir` |
| Disable FastISel | `-fast-isel=0` |
| Filter function | `-filter-print-funcs=foo` |
