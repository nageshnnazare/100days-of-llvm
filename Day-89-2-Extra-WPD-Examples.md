# Day 89 Extra: WPD — Examples

Main: [Day-89-0-WPD.md](Day-89-0-WPD.md).

---

## Diagram

```text
   struct A { virtual int f(); };
   struct B : A { int f() override; };
   struct C : A { int f() override; };

   without LTO, a call through A* can
   be B::f or C::f or something else
   in another DSO:

     %fn = load ptr, ptr %vtable
     call %fn(...)

   with whole-program visibility, if
   the only possible target is B::f:

     call i32 @B_f(...)
```

Whole-program devirtualization turns an indirect call through a vtable into a direct call when the linker can see every possible override. A direct call can be inlined. If any translation unit outside the LTO scope might define another override, the indirect call stays. The visibility is a property of the link, not of the C++ source alone.

## Example 1: Type metadata emission

### Commands

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fwhole-program-vtables v.cpp -o v.ll
grep -E 'type.test|!type' v.ll | head
```

### Expected result

type metadata / type.test style checks present.

### Why it fires

`-fwhole-program-vtables` CodeGen.

### Counterexample

Omitting the flag → ordinary virtual calls without WPD metadata.

---

## Example 2: LTO required for proofs

### Commands

```bash
clang++ -fwhole-program-vtables -O2 -c a.cpp b.cpp  # no -flto
clang++ -O2 a.o b.o -o prog
```

### Expected result

Likely no cross-TU WPD uniqueness optimization.

### Why it fires

Without LTO, no whole-program vtable set.

### Counterexample

Add `-flto` on compile and link.

---

## Example 3: Single-impl mental model

### Commands

```bash
true  # hierarchy with exactly one override of foo(); inspect LTO IR for direct call
```

### Expected result

Virtual call becomes direct to that override when safe.

### Why it fires

WPD uniqueness.

### Counterexample

Second override in a non-LTO TU → unsafe if still optimized.

---

## Example 4: Debug-only

### Commands

```bash
clang++ -flto -fwhole-program-vtables -O2 -mllvm -debug-only=wholeprogramdevirt -c a.cpp 2>&1 | head
```

### Expected result

Debug lines from the pass (when it runs in that context).

### Why it fires

`-debug-only=wholeprogramdevirt`.

### Counterexample

Wrong debug name → silence.

---

## Example 5: CFI neighbor

### Commands

```bash
clang++ -flto -fwhole-program-vtables -fsanitize=cfi -O2 ...
```

### Expected result

Type checks may remain for security even when optimized.

### Why it fires

CFI and WPD share metadata themes.

### Counterexample

Assuming WPD alone provides CFI guarantees—it does not.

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
