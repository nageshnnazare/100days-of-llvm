# Day 96: Sanitizers (ASan / TSan, UBSan neighbor)

Dynamic bug finders via LLVM instrumentation + compiler-rt. Center on **AddressSanitizer** and **ThreadSanitizer**; UBSan is a short neighbor. Extras: [Day-96-1-Extra-ASan-DeepDive.md](Day-96-1-Extra-ASan-DeepDive.md), [Day-96-2-Extra-Sanitizer-Examples.md](Day-96-2-Extra-Sanitizer-Examples.md).

## Why this exists

Memory and concurrency bugs escape unit tests. Sanitizers trade overhead for detection in development/CI.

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

## The idea

### ASan

[https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/AddressSanitizer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/AddressSanitizer.cpp): shadow memory (typically ~8-to-1), redzones around stack/global/heap, instrument loads/stores. Runtime [https://github.com/llvm/llvm-project/blob/main/compiler-rt/lib/asan](https://github.com/llvm/llvm-project/blob/main/compiler-rt/lib/asan). Flag: `clang -fsanitize=address`.

### HWASan

[https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/HWAddressSanitizer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/HWAddressSanitizer.cpp) — pointer tagging (AArch64 top byte).

### TSan

[https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/ThreadSanitizer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/ThreadSanitizer.cpp): happens-before via runtime; instruments memory ops + atomics; `clang -fsanitize=thread`.

### UBSan (neighbor)

Mostly Clang CodeGen checks (`CGExpr.cpp`) plus helpers. `clang -fsanitize=undefined`.

## Where it sits

| Sanitizer | Flag | Pass file |
|-----------|------|-----------|
| ASan | `-fsanitize=address` | `AddressSanitizer.cpp` |
| HWASan | `-fsanitize=hwaddress` | `HWAddressSanitizer.cpp` |
| TSan | `-fsanitize=thread` | `ThreadSanitizer.cpp` |
| UBSan | `-fsanitize=undefined` | Mostly clang CodeGen |

## Core concepts

Shadow/redzones (ASan); stack poisoning; report sections (error kind, faulting stack, alloc/free stacks). TSan races = conflicting concurrent accesses without happens-before.

## Algorithm or pipeline walk

```bash
clang -fsanitize=address -g -O1 boom.c -o boom
./boom
```

## Code map + GitHub links

| Role | Path |
|------|------|
| ASan | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/AddressSanitizer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/AddressSanitizer.cpp) |
| TSan | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/ThreadSanitizer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/ThreadSanitizer.cpp) |
| HWASan | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/HWAddressSanitizer.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Instrumentation/HWAddressSanitizer.cpp) |
| Runtime | [https://github.com/llvm/llvm-project/blob/main/compiler-rt/lib/asan](https://github.com/llvm/llvm-project/blob/main/compiler-rt/lib/asan) |

## Worked example

```c
#include <stdlib.h>
int main(void) {
  int *p = malloc(4 * sizeof(int));
  p[4] = 1; /* heap overflow */
  free(p);
}
```

Expect `ERROR: AddressSanitizer: heap-buffer-overflow` style report (exact text varies).

## Reading order

1. This note. 2. ASan deep dive. 3. Examples. 4. Day 90 CFI. 5. Keep PGO mental models separate.

## Hands-on

```bash
clang -fsanitize=address -O1 -S -emit-llvm boom.c -o boom.asan.ll
grep -i asan boom.asan.ll | head
```

## Pitfalls

- Combining incompatible sanitizers.
- Expecting TSan to catch every theoretical race.
- Shipping ASan as a performance build.
- Stripping debug info then wondering why reports lack lines.

## Neighbors

CFI; CodeGen; compiler-rt.

## Check yourself

1. ASan idea? Shadow + redzones.
2. Flag? `-fsanitize=address`.
3. TSan detects? Data races.
4. HWASan? Pointer tags.
5. UBSan mainly where? Clang CodeGen.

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
