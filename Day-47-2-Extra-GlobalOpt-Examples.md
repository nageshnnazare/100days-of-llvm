# Day 47 Extra: GlobalOpt Examples

Companion to [Day-47-0-GlobalOpt.md](Day-47-0-GlobalOpt.md). Deep dive: [Day-47-1-Extra-GlobalOpt-DeepDive.md](Day-47-1-Extra-GlobalOpt-DeepDive.md).

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes f.c -o f.ll
opt -passes=globalopt f.ll -S -o f.out.ll
opt -passes=globalopt -debug-only=globalopt f.ll -S
```

---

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

## Example 1: Single-function global optimization

**Input:**

```c
static int tmp;
int once(int v) {
  tmp = v;
  return tmp + 1;
}
```

**Commands:** `opt -passes=globalopt`

**Expected result:** GlobalOpt improves this into a form without a persistent module global when safe (often an alloca or fully SSA’d after follow-on passes)—inspect IR; if the global remains, check debug output for the failed safety condition.

**Why:** Only one function touches `tmp`; the pass tries localization-class transforms when semantics match.

**Counterexample:** Add `void set(int v){ tmp=v; }` in another function—multi-function uses block localization.

---

## Example 2: Write-only global

**Input:**

```c
static int sink;
void record(int x) { sink = x; }
```

**Commands:** `opt -passes='globalopt,globaldce'`

**Expected result:** Store deleted; `sink` removed; `record` may become empty `ret void`.

**Why:** Never loaded ⇒ stores useless.

**Counterexample:** `int read(void){ return sink; }` — store must stay.

---

## Example 3: Constructor folding

**Input:**

```c
static int g;
__attribute__((constructor)) static void init(void) { g = 7; }
int get(void) { return g; }
```

**Commands:**

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes c.c -o c.ll
opt -passes=globalopt c.ll -S -o c.out.ll
```

**Expected result:** `@g` initializer becomes `7`; ctor removed from `@llvm.global_ctors` when evaluation succeeds.

**Why:** Side-effect-free constant store.

**Counterexample:** `init` calls `printf` or writes `g = nondet()` — not folded.

---

## Example 4: `externally_initialized` blocks assumptions

**Input (IR):**

```llvm
@g = internal globally_initialized externally_initialized i32 0
define void @ctor() {
  store i32 1, ptr @g
  ret void
}
```

**Commands:** `opt -passes=globalopt`

**Expected result:** More conservative treatment than a plain internal global—do not assume initializer `0` is the full story of cold-start memory.

**Why:** Attribute documents out-of-band initialization.

**Counterexample:** Remove `externally_initialized` and use evaluable ctor-only stores—folding may proceed.

---

## Example 5: Aggregate split / shrink (conceptual)

**Input:**

```c
static struct { int a; int b; } S;
int geta(void) { return S.a; }
void seta(int v) { S.a = v; }
```

**Commands:** `opt -passes=globalopt`

**Expected result:** May split into separate globals for `a` and `b` when analysis allows, so `b` can be DCE’d if unused.

**Why:** Global SROA-like splitting.

**Counterexample:** `int *p = &S.b` escapes—blocks clean split.

---

## Example 6: Malloc-to-global narrow case

**Input (IR sketch):**

```llvm
@p = internal global ptr null
define void @init() {
  %m = call ptr @malloc(i64 8)
  store ptr %m, ptr @p
  ret void
}
define i64 @get() {
  %q = load ptr, ptr @p
  %v = load i64, ptr %q
  ret i64 %v
}
```

**Commands:** `opt -passes=globalopt -debug-only=globalopt`

**Expected result:** Sometimes rewritten into a fixed global object of size 8; often **not**—treat success as version/heuristic dependent. Use debug output to see if `OptimizeGlobalAddressOfMalloc` fired.

**Why:** Curriculum awareness of the feature’s existence and narrowness.

**Counterexample:** Non-constant malloc size or `free`/`realloc` patterns—will not fire.
