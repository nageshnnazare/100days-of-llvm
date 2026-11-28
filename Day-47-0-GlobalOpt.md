# Day 47: GlobalOpt

Extra notes: [DeepDive](Day-47-1-Extra-GlobalOpt-DeepDive.md) · [Examples](Day-47-2-Extra-GlobalOpt-Examples.md)

## Why

Globals are the enemy of SSA: every load/store is opaque memory. **GlobalOpt** applies a bag of *safe* module-level rewrites: localize a global into an alloca, prove a global constant, delete write-only stores, evaluate simple static constructors into initializers, split aggregates, and (in limited cases) turn `malloc` into a static global (“heap SROA”).

## Diagram

```text
   @g = internal global i32 0
   define void @set() { store i32 1, ptr @g }
   define i32 @get()  { %v = load i32, ptr @g
                        ret i32 %v }

   if @set is the only store and it stores
   the constant 1 before any load:

   the global becomes constant 1, the store
   disappears, and @get returns 1
```

GlobalOpt looks at internal globals whose stores it can fully see. A global that is stored once, with a constant, before any load, becomes a constant and the memory goes away. A global that is only used as a flag can collapse to a boolean SSA value. The pass will not touch a global that another module might write, which is why internal linkage matters.

## The idea

For each global variable, answer:

- Who reads/writes it?
- Is it only used in one function → **localize** to `alloca`.
- Are all stored values constant / only from evaluable ctors → **make `constant`** or fold initializer.
- Is it never read → **delete stores** / the global.
- Is it an aggregate with independent pieces → **SROA-like split**.

Be **conservative with threads**: if multiple functions store, do not casually mark constant. `externally_initialized` means “someone outside this IR may store before `main`”—blocks naive ctor folding assumptions.

## Pipeline position and `opt -passes=` name

```bash
opt -passes=globalopt input.ll -S -o out.ll
opt -passes=globalopt -debug-only=globalopt input.ll -S
```

Code: [`llvm/lib/Transforms/IPO/GlobalOpt.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/GlobalOpt.cpp).

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
```

## Core concepts

### Localization

Global `G` used only in function `F` → replace with `alloca` inside `F` (plus initializer stores). Enables mem2reg/SROA.

### Constant-ification

If never stored after init (or only stored constants proven), mark `constant` and refine loads.

### Write-only deletion

Stores to a global that is never loaded can be deleted; the global may then die via GlobalDCE.

### Ctor evaluation

`@llvm.global_ctors` functions that only store constants into globals can be evaluated: fold into initializers and remove the ctor entry. Side effects or unknown calls block this.

### Shrink / SROA globals

Split `{i32, i32}` global into two globals if uses allow; shrink oversized objects when only a prefix is used (carefully).

### `OptimizeGlobalAddressOfMalloc`

Limited pattern: `malloc` of a constant size stored into a global pointer used like a singleton heap object → replace with a real global alloca-like object when safe.

## Algorithm (per global, conceptual)

1. Collect uses (load/store/GEP/call capture).
2. Dispatch to transform handlers based on use shape.
3. Update ctors array if evaluation succeeds.
4. Repeat to fixpoint within the pass.

## Code map

| Item | Link |
| --- | --- |
| Pass | [`GlobalOpt.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/GlobalOpt.cpp) |
| Ctor list | LangRef `llvm.global_ctors` |
| Follow-on | GlobalDCE (Day 46), SROA, Mem2Reg |

## Worked example — localize

```c
static int counter;
void bump(void) { counter++; }
int get(void) { return counter; }
```

If somehow only one function touched it (stricter than this), GlobalOpt localizes. More realistic:

```c
static int x;
int f(void) {
  x = 1;
  return x;
}
```

Only `f` uses `x` → alloca inside `f`.

## Worked example — ctor fold

```c
static int g;
__attribute__((constructor)) static void init(void) { g = 42; }
int read(void) { return g; }
```

When `init` is side-effect free aside from storing `42` into `g`, GlobalOpt can set `g`’s initializer to `42` and drop the ctor.

## Reading order

1. File overview comment in `GlobalOpt.cpp`.
2. ProcessGlobal / localization.
3. Ctor evaluator.
4. Malloc optimization helper.
5. [DeepDive](Day-47-1-Extra-GlobalOpt-DeepDive.md).

## Hands-on

1. Single-function global → alloca.
2. Write-only global → stores vanish.
3. Simple constructor → folded initializer.
4. `externally_initialized` global → ctor fold blocked.
5. `-debug-only=globalopt`.

## Pitfalls

- Multi-function stores ≠ constant (threads / ordering).
- `externally_initialized`.
- Capturing the global’s address to an unknown callee.
- Assuming heap-SROA always fires—it is narrow.

## Neighbors

- **Day 46 GlobalDCE** — removes what GlobalOpt killed.
- **Day 49** — internalization increases single-TU globals.
- **Day 6 SROA** — cousin for allocas.

## Thread conservatism note

LLVM IR optimizations by default assume a **data-race-free** program under LLVM’s memory model, but GlobalOpt still refuses many “make this global constant” transforms when multiple functions write—because proving the absence of concurrent readers is hard, and because even single-threaded code can rely on ordering through opaque calls. When studying a “missed” constant fold on a global, check for multiple store sites and address escape before blaming TTI or pass bugs.

## Check yourself

**Q1.** Pass name?  
**A1.** `globalopt`.

**Q2.** What is localization?  
**A2.** Replace a single-function global with an alloca in that function.

**Q3.** What blocks ctor folding?  
**A3.** Side effects, unknown calls, `externally_initialized`, non-constant stores.

**Q4.** Debug flag?  
**A4.** `-debug-only=globalopt`.

**Q5.** Does GlobalOpt delete unused internal functions?  
**A5.** Not primarily—that is GlobalDCE; GlobalOpt focuses on global *variables* and ctor-related cleanup (and some function-level global interactions).

## Localization is not “always turn static into alloca”

A `static` global persists across calls. An `alloca` does not. GlobalOpt only replaces a global with an alloca when that change preserves behavior—typically when a single function uses the global and analysis shows the value does not need to survive in a way an alloca cannot model (for example it is stored before every read on each entry). Search `processInternalGlobal` in [`GlobalOpt.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/GlobalOpt.cpp) for the actual predicate. A counter that increments across calls and is read later must stay a global.

## Write-only stores

```llvm
@sink = internal global i32 0
define void @record(i32 %x) {
  store i32 %x, ptr @sink
  ret void
}
```

No load of `@sink` exists. GlobalOpt deletes the store. GlobalDCE can then delete `@sink`, and `@record` becomes an empty function. One extra `load` of `@sink` keeps the store.

## Ctor evaluation limits

A constructor that only stores a constant into an internal global can be folded into the initializer and removed from `@llvm.global_ctors`. A constructor that calls `printf`, loops with an unprovable bound, or stores a value loaded from an unknown pointer is left alone. `externally_initialized` tells the optimizer that the cold-start value may not be only the IR initializer, so ctor-folding assumptions are weaker.

## `OptimizeGlobalAddressOfMalloc`

The pattern is narrow: a constant-size `malloc` stored into an internal global pointer, with uses that do not escape in ways the analysis rejects. Success replaces the heap object with a real global. Variable sizes, `realloc`, and escapes make the transform a no-op. Treat a miss as expected unless `-debug-only=globalopt` says the helper ran.

## Splitting an aggregate global

```llvm
@S = internal global { i32, i32 } zeroinitializer
define i32 @geta() {
  %p = getelementptr inbounds { i32, i32 }, ptr @S, i32 0, i32 0
  %v = load i32, ptr %p
  ret i32 %v
}
```

If nothing touches the second field and the address of the whole aggregate does not escape, GlobalOpt can split `@S` into scalar globals and leave the unused field for GlobalDCE. Taking the address of the whole struct and passing it to an unknown function blocks the split, because the callee might write either field.

## Threads

Two functions that both `store` to `@g` are enough for GlobalOpt to refuse to mark `@g` constant, even if you can see that the stores are the same constant. The pass does not try to prove a happens-before relationship across opaque calls. `thread_local` does not automatically relax that rule.

## Putting the transforms in the order you will see them

On one internal global, GlobalOpt may try, roughly: evaluate ctors that store into it, delete stores if it is write-only, mark it constant if the remaining stores are initializers, split it if it is an aggregate, localize it if only one function uses it and an alloca is equivalent, or replace a malloc-backed singleton (`OptimizeGlobalAddressOfMalloc`). A failure in an earlier step does not prevent a later one. `-debug-only=globalopt` is the way to see which helper returned without changing IR.

## Pair it with GlobalDCE

GlobalOpt often leaves an internal global with no uses after it deletes stores or folds a ctor. The global is still in the module until `globaldce`. When you test “did GlobalOpt remove the variable?”, run both passes or you will mis-read the IR.
