# Day 90 Extra: CFI — Examples

Main: [Day-90-0-CFI.md](Day-90-0-CFI.md).

---

## Diagram

```text
   indirect call through a function pointer

     %fp = ...
     call %fp()

   CFI inserts a type check before the call:

     %ok = icmp eq ... %fp's type id, expected id
     br i1 %ok, label %call, label %trap
   call:
     call %fp()

   a call whose target was not compiled
   with a matching type id traps,
   instead of jumping to it

   Cross-DSO CFI uses a table shared
   across DSOs so the check still works
   when the target is in another library
```

Control-flow integrity checks that an indirect call only reaches a function of the expected type. Clang emits type-test intrinsics; LLVM lowers them to compares against tables in the binary. A mismatch traps. Cross-DSO CFI is this machinery extended across shared libraries. It is not an inliner and it does not change linkage.

## Example 1: Build with CFI + LTO

### Commands

```bash
clang++ -flto -fvisibility=hidden -fsanitize=cfi -O2 hello.cpp -o hello_cfi
```

### Expected result

Binary links with CFI checks (toolchain permitting).

### Why it fires

Sanitize + LTO + visibility pattern.

### Counterexample

`-fsanitize=cfi` without LTO → incomplete/unsupported configurations.

---

## Example 2: See type tests in IR

### Commands

```bash
clang++ -flto -fvisibility=hidden -fsanitize=cfi -S -emit-llvm -O1 -Xclang -disable-llvm-passes t.cpp -o t.ll
grep type.test t.ll | head
```

### Expected result

type.test-style checks present before lowering.

### Why it fires

Frontend CFI emission.

### Counterexample

No sanitize flag → no checks.

---

## Example 3: Trap vs diagnostic awareness

### Commands

```bash
clang++ -flto -fvisibility=hidden -fsanitize=cfi -fno-sanitize-trap=cfi -O2 t.cpp -o t_diag
```

### Expected result

Diagnostic runtime path enabled for CFI.

### Why it fires

Non-trap sanitize configuration.

### Counterexample

Assuming diagnostics exist in pure trap builds.

---

## Example 4: no_sanitize escape

### Commands

```bash
cat <<'EOF' > esc.cpp
__attribute__((no_sanitize("cfi"))) void risky(void (*fp)()) { fp(); }
EOF
clang++ -flto -fvisibility=hidden -fsanitize=cfi -O2 -c esc.cpp
```

### Expected result

Function compiles; that call site is excluded from CFI.

### Why it fires

Attribute escape hatch.

### Counterexample

Overusing `no_sanitize` until CFI is meaningless.

---

## Example 5: KCFI neighbor

### Commands

```bash
clang --help | grep kcfi || true
```

### Expected result

kcfi flag mentioned on modern clang.

### Why it fires

Sibling scheme for kernels.

### Counterexample

Treating KCFI as identical lowering to userspace CFI.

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
