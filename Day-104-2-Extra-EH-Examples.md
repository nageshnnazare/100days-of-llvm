# Day 104 Extra: Exception handling — Examples

See [Day-104-0-ExceptionHandling.md](Day-104-0-ExceptionHandling.md). Deep dive: [Day-104-1-Extra-EH-DeepDive.md](Day-104-1-Extra-EH-DeepDive.md).

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fexceptions file.cpp -o file.ll
```

## Diagram

```text
BEFORE (no EH edge — cannot run cleanup on throw):

  call void @maythrow()
  call void @_ZN1DD1Ev()   ; destructor only on normal path
  ret void

AFTER (invoke + landingpad cleanup):

  invoke void @maythrow()
          to label %cont unwind label %lpad
cont:
  call void @_ZN1DD1Ev()
  ret void
lpad:
  landingpad { ptr, i32 } cleanup
  call void @_ZN1DD1Ev()
  resume ...
```

Before/after shows why destructors need unwind edges: a plain `call` to `maythrow` never transfers to cleanup IR if an exception escapes. The after shape is the Itanium pattern Clang emits for a local with a non-trivial destructor. Matching this picture in your dump confirms `-fexceptions` and EH lowering are active.

---

## Example 1: Cleanup on throw

### Input

```cpp
struct D { ~D(); };
void maythrow();
void f() { D d; maythrow(); }
```

### Commands

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fexceptions f.cpp -o f.ll
grep -E 'invoke|landingpad|resume' f.ll
```

### Expected result

`invoke` to `maythrow`, `landingpad` with `cleanup`, destructor on both normal and unwind paths, `resume` on unwind.

### Why

C++ needs to destroy `d` if `maythrow` throws.

### Counterexample

`-fno-exceptions`: typically plain `call`, no landingpad.

---

## Example 2: catch by type

### Input

```cpp
void maythrow();
void g() {
  try { maythrow(); }
  catch (int) { }
}
```

### Commands

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fexceptions g.cpp -o g.ll
grep -E 'landingpad|catch|invoke' g.ll
```

### Expected result

`landingpad` with a `catch` clause referencing type info for `int` (mangled RTTI symbols).

### Why

Personality matches exception type against catch clause.

### Counterexample

`catch (...)` — catch-all clause encoding differs (still a catch clause, often null type info).

---

## Example 3: personality attribute

### Input

Any Example 1 IR file.

### Commands

```bash
grep personality f.ll
```

### Expected result

`personality ptr @__gxx_personality_v0` (Itanium/libstdc++ or libc++ on many targets).

### Why

Runtime personality interprets landingpad clauses.

### Counterexample

Windows/MSVC target IR—different personality and pad instructions (funclets).

---

## Example 4: nounwind call

### Input

```cpp
void nowthrow() noexcept;
void h() { nowthrow(); }
```

### Commands

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fexceptions h.cpp -o h.ll
grep -E 'call|invoke' h.ll
```

### Expected result

Ordinary `call` with `nounwind` (and friends), not `invoke`, when nothing to clean up.

### Why

No unwind edge required for a known nonthrowing call without local cleanups.

### Counterexample

Same call inside a scope with a nontrivial local object—may still need invoke for the local cleanup if the callee is not proven nounwind; `noexcept` helps prove nounwind.

---

## Example 5: resume vs catch complete

### Input

```cpp
void maythrow();
void k() {
  try { maythrow(); }
  catch (int) { throw; }
}
```

### Commands

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fexceptions k.cpp -o k.ll
grep -E 'resume|invoke' k.ll
```

### Expected result

Catch path that rethrows ends in `resume` (or equivalent rethrow runtime call pattern depending on version).

### Why

Unhandled / rethrown exceptions continue unwinding.

### Counterexample

Catch that handles fully—control joins normal return without resume.

---

## Example 6: Hand-written invoke skeleton

### Input

```llvm
declare void @foo()
define void @t() personality ptr @__gxx_personality_v0 {
  invoke void @foo() to label %n unwind label %l
n:
  ret void
l:
  %lp = landingpad { ptr, i32 } cleanup
  resume { ptr, i32 } %lp
}
declare i32 @__gxx_personality_v0(...)
```

### Commands

```bash
opt -passes=verify -disable-output t.ll
```

### Expected result

Verifies if types/personality match platform expectations for a minimal cleanup pad.

### Why

Minimal Itanium CFG shape.

### Counterexample

`landingpad` in a block that is not an unwind destination of an invoke—invalid EH structure.

---

## Pitfalls

- Opaque `ptr` only in hand IR.
- Do not invent Clang source line numbers.
- MSVC dumps will not match the Itanium before/after diagram—treat as a separate track.
