# Day 96 Extra: Sanitizer — Examples

Main: [Day-96-0-Sanitizers.md](Day-96-0-Sanitizers.md).

---

## Diagram

```text
   byte of application memory
            |
            v
   shadow byte (ASan), 8-to-1 mapping

     address:  ... a0 a1 a2 a3 a4 a5 a6 a7
     shadow:        one byte, one bit of
                    poison per app byte
                    (or a short poison)

   a load or store checks the shadow
   first. A redzone around each alloca
   and each heap object is poisoned,
   so an overflow reads poisoned shadow
   and traps.
```

AddressSanitizer reserves a shadow region. Every load and store is preceded by a check that the corresponding shadow is not poisoned. Stack objects and heap allocations are surrounded by poisoned redzones, so an overflow hits them. The check is ordinary IR inserted by the instrumentation pass. ThreadSanitizer is a different instrumentation: it records happens-before edges rather than poisoning bytes.

## Example 1: Heap overflow under ASan

### Commands

```bash
cat > /tmp/ov.c << 'EOF'
#include <stdlib.h>
int main(void) { int *p = malloc(4*sizeof(int)); p[4]=1; free(p); }
EOF
clang -fsanitize=address -g -O1 /tmp/ov.c -o /tmp/ov && /tmp/ov; echo exit:$?
```

### Expected result

ASan heap-buffer-overflow report; nonzero exit.

### Why it fires

Redzone check on store.

### Counterexample

Same program without ASan may silently corrupt.

---

## Example 2: See asan in IR

### Commands

```bash
clang -fsanitize=address -O1 -S -emit-llvm /tmp/ov.c -o /tmp/ov.ll
grep -i asan /tmp/ov.ll | head
```

### Expected result

Asan checks/annotations.

### Why it fires

Instrumentation pass ran.

### Counterexample

Expecting IR identical to non-asan.

---

## Example 3: TSan smoke

### Commands

```bash
clang -fsanitize=thread -O1 -g -x c - -o /tmp/ts <<<'int main(){return 0;}'
```

### Expected result

Links with TSan runtime.

### Why it fires

TSan driver path.

### Counterexample

Combining address+thread casually.

---

## Example 4: UBSan neighbor

### Commands

```bash
cat > /tmp/ub.c << 'EOF'
int main(void) { int x = 0x7fffffff; return x+1; }
EOF
clang -fsanitize=undefined -O0 /tmp/ub.c -o /tmp/ub && /tmp/ub
```

### Expected result

Possible runtime error for overflow depending on checks enabled.

### Why it fires

UBSan inserted checks.

### Counterexample

Assuming UBSan uses ASan shadow.

---

## Example 5: HWASan awareness

### Commands

```bash
clang --help 2>&1 | grep hwaddress || true
```

### Expected result

Flag visible when supported.

### Why it fires

HWASan sibling.

### Counterexample

Running HWASan on unsupported arch blindly.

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
