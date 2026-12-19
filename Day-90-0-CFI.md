# Day 90: Control-Flow Integrity (CFI)

Clang `-fsanitize=cfi` enables **forward-edge** CFI: indirect calls/jumps must target a function of the expected type. Frontend emits type checks; LLVM lowers them—primarily [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/LowerTypeTests.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/LowerTypeTests.cpp). Cross-DSO support lives in [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/CrossDSOCFI.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/CrossDSOCFI.cpp). Extras: [Day-90-1-Extra-CFI-DeepDive.md](Day-90-1-Extra-CFI-DeepDive.md), [Day-90-2-Extra-CFI-Examples.md](Day-90-2-Extra-CFI-Examples.md).

## Why this exists

Memory corruption exploits often hijack function pointers / vtables. Forward-edge CFI makes arbitrary target addresses fail a type check (trap or diagnostic abort). This is **not** a substitute for shadow stacks / CET (backward-edge). Related: **KCFI** (`-fsanitize=kcfi`) used by the Linux kernel—type hash checked before the call, different lowering.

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

## The idea

1. Clang emits `llvm.type.test` / `llvm.public.type.test` (and related) with type ids.
2. LTO/ThinLTO aggregates targets per type id.
3. `LowerTypeTests` builds jump tables or bit-set checks; non-matching calls trap.
4. Cross-DSO CFI handles calls across shared objects via [`CrossDSOCFI.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/CrossDSOCFI.cpp).

Schemes:

- **Jump tables**: each address-taken function of a type gets a canonical aligned entry; calls go through the table.
- **Trapping checks**: fail closed on mismatch.
- Diagnostic mode uses compiler-rt ubsan-style reporting when not trapping (`-fno-sanitize-trap=cfi` vs trap mode).

## Where it sits

| Item | Value |
|------|--------|
| Flag | `-fsanitize=cfi` (often with `-flto` / visibility) |
| Lowering | `LowerTypeTests.cpp` |
| Cross-DSO | `CrossDSOCFI.cpp` |
| Escape hatch | `no_sanitize("cfi")` |
| Neighbor | `-fsanitize=kcfi` |
| Runtime | compiler-rt ubsan for non-trap diagnostics |

## Core concepts

### Forward vs backward edge

CFI here protects **calls** (forward). Return address integrity needs other mechanisms.

### Jump table canonical addresses

Taking the address of a CFI-protected function may yield a jump-table entry address—ABI-visible effect. Code comparing function pointers must understand this.

### Relation to WPD

Shared type-metadata machinery; WPD optimizes, CFI hardens. Can coexist.

## Algorithm / pipeline walk

```bash
clang++ -flto -fvisibility=hidden -fsanitize=cfi -O2 a.cpp b.cpp -o prog
```

LTO is effectively required for complete sets of targets. Hidden visibility reduces escaping surprises.

## Code map

| Role | Path |
|------|------|
| Lower type tests | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/LowerTypeTests.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/LowerTypeTests.cpp) |
| Cross-DSO | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/CrossDSOCFI.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/CrossDSOCFI.cpp) |
| WPD neighbor | `WholeProgramDevirt.cpp` |

## Worked example

An indirect call with a mismatched function pointer traps under CFI instead of executing the wrong function. Correctly typed targets through the jump table succeed.

## Reading order

1. This note. 2. Deep dive. 3. Examples. 4. WPD day. 5. Clang CFI docs.

## Hands-on

```bash
clang -fsanitize=cfi -flto -fvisibility=hidden -O2 -c f.c
# Study IR type tests before lowering with emit-llvm + bitcode LTO dumps
```

## Pitfalls

- Forgetting LTO / visibility.
- Function pointer identity changes with jump tables.
- Expecting CFI to stop return-oriented programming alone.
- Mis-attributing Cross-DSO file to the inliner (it is CFI).

## Neighbors

Day 89 WPD; Day 96 sanitizers; LTO days.

## Check yourself

1. Main lowering file? `LowerTypeTests.cpp`.
2. Cross-DSO file? `CrossDSOCFI.cpp`.
3. Forward or backward? Forward-edge.
4. KCFI flag? `-fsanitize=kcfi`.
5. Disable on a function? `no_sanitize("cfi")`.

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

### Study checkpoint 32

Open one linked path on llvm-project main, skim a symbol, run one command from this day, and note a keyword from the output.
