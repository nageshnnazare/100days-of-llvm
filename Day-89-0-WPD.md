# Day 89: Whole Program Devirtualization (WPD)

Pass `wholeprogramdevirt` turns virtual calls into direct calls (or better) when the whole program’s vtables prove a unique target. It needs type metadata, LTO/ThinLTO, and usually `-fwhole-program-vtables`. Extras: [Day-89-1-Extra-WPD-DeepDive.md](Day-89-1-Extra-WPD-DeepDive.md), [Day-89-2-Extra-WPD-Examples.md](Day-89-2-Extra-WPD-Examples.md).

## Why this exists

C++ virtual calls are indirect. Indirect calls block inlining and hurt branch prediction. If LTO sees every vtable and exactly one function implements a slot for the reachable types, the call can become direct—then the inliner can finish the job.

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

## The idea

Clang with `-fwhole-program-vtables` emits:

- `!type` metadata on vtables
- `llvm.type.test` / `llvm.type.checked.load` at virtual call sites

Under LTO/ThinLTO, [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/WholeProgramDevirt.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/WholeProgramDevirt.cpp) reads IR and/or summaries:

- **Single implementation** → direct call
- **Unique return value** → replace call with constant
- **Virtual const prop** and other modes
- **Branch-funnel** reserved for constrained multi-target cases (later / specialized)

Unsafe if a TU outside LTO can introduce another derived class—closed world via hidden visibility / full LTO scope matters.

## Where it sits

| Item | Value |
|------|--------|
| Pass | `wholeprogramdevirt` |
| Source | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/WholeProgramDevirt.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/WholeProgramDevirt.cpp) |
| Clang | `-fwhole-program-vtables` + `-flto` / `-flto=thin` |
| Debug | `-mllvm -debug-only=wholeprogramdevirt` |
| Related | ThinLTO summaries type-test edges (Day 82) |

## Core concepts

### Type metadata

Vtables carry type ids; calls check them. WPD uses the global set of vtables matching a type id.

### Closed world

If any DSO can load a new derived type, uniqueness proofs are false unless visibility/LTO scope excludes that. `-fvisibility=hidden` plus linking all code with LTO is a common pattern for safe WPD.

### Summary-based ThinLTO WPD

Thin link can resolve targets using summaries without merging all IR—exporting decisions to backends.

## Algorithm / pipeline walk

```bash
clang++ -flto -fwhole-program-vtables -O2 -c a.cpp b.cpp
clang++ -flto -fwhole-program-vtables -O2 a.o b.o -o prog
# Inspect with save-temps / remarks when available
```

## Code map

| Role | Path |
|------|------|
| WPD pass | [https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/WholeProgramDevirt.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/WholeProgramDevirt.cpp) |
| Type tests later | Day 90 `LowerTypeTests` |

## Worked example

A sealed hierarchy with one override of `Base::foo` becomes a direct call to that override after WPD—then often inlined.

## Reading order

1. This note. 2. Deep dive. 3. Examples. 4. Day 90 CFI (shares type tests). 5. ThinLTO summary type refs.

## Hands-on

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fwhole-program-vtables v.cpp -o v.ll
grep -E 'type.test|type.checked.load|!type' v.ll | head
```

## Pitfalls

- Enabling WPD without whole-program visibility.
- Forgetting LTO.
- Public visibility hierarchies across DSOs.
- Confusing CFI checks with WPD optimization (related metadata, different goals).

## Neighbors

Days 81–83 LTO; Day 90 CFI; Day 85 PGO (hot virtuals).

## Check yourself

1. Pass name? `wholeprogramdevirt`.
2. Clang companion flag? `-fwhole-program-vtables`.
3. Needs LTO? Effectively yes for whole-program proofs.
4. Single-impl effect? Direct call.
5. Debug? `-debug-only=wholeprogramdevirt`.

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
