# Day 89 Extra: WPD — Deep Dive

Pair with [Day-89-0-WPD.md](Day-89-0-WPD.md).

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

## Modes inside `WholeProgramDevirt.cpp`

While reading, catalog modes:

1. Single-implementation virtual call → direct.
2. Unique return value optimization.
3. Virtual constant propagation.
4. Branch funnels for limited multi-target sets.

Each mode has legality checks against the visible vtable set.

## Type ids and `llvm.type.test`

Calls often look like: load vptr → type test → indirect call. WPD rewrites the call when safe; CFI (Day 90) may keep/lower checks differently. Same metadata family, different consumers.

## ThinLTO index path

Summaries carry type-test / vtable refs (Day 82). Index WPD decides targets during thin link; backends apply IR updates. Full LTO does the same on the merged module more directly.

## Visibility and safe use

Patterns that make WPD sound:

- `-fvisibility=hidden` on the program
- All relevant TUs in LTO
- No unknown plugins defining new subclasses of optimized bases

If you ship a public C++ API meant for subclassing across .so boundaries, do not pretend WPD is free.

## Debug

```bash
clang++ -flto -fwhole-program-vtables -O2 -mllvm -debug-only=wholeprogramdevirt ...
```

Look for which type ids got targets resolved.

## Interaction with inliner

Devirtualization’s biggest win is often **enabling inlining**, not the indirect→direct call alone. Measure with `-Rpass=inline` after WPD.

## Lab

Write a 2-class hierarchy, compile with and without `-fwhole-program-vtables` under `-flto`, and compare IR around the virtual call (save-temps / llvm-lto2).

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
