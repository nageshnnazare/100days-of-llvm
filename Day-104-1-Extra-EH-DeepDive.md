# Day 104 Extra: Exception handling — Deep Dive

Companion to [Day-104-0-ExceptionHandling.md](Day-104-0-ExceptionHandling.md). Examples: [Day-104-2-Extra-EH-Examples.md](Day-104-2-Extra-EH-Examples.md).

## Diagram

```text
  Clang CodeGen                         LLVM mid-end / CodeGen
  ------------                          ----------------------
  CGException.cpp
       |
       |  Emit invoke + landingpad IR
       v
  +--------------------+
  | Function with      |
  | personality attr   |
  | invoke / lpad CFG  |
  +---------+----------+
            |
            |  (opts must preserve EH structure)
            v
  +--------------------+     Itanium      +---------------------+
  | DwarfEHPrepare     |---------------->| LSDA / DWARF emit   |
  +--------------------+                 +---------------------+

  Windows path (separate IR):

  catchswitch
      |
      +--> catchpad --> catch body --> catchret
      |
      +--> cleanuppad --> cleanupret
```

This **call-flow** diagram separates frontend emission, IR dialect choice (Itanium landingpad vs Windows funclets), and codegen prepare. `DwarfEHPrepare` is not the Clang front door—it rewrites/prepares Itanium-oriented IR before DWARF emission. If you debug Windows EH with landingpad intuition, the funclet token edges will look “wrong” when they are merely a different design.

## 1. ExceptionHandling.rst map

[ExceptionHandling.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/ExceptionHandling.rst) covers:

- Zero-cost Itanium overview
- Landing pad tables
- Windows runtime funclets
- SJLJ (older) mentions

Read the section matching your target; skip assuming one IR shape.

## 2. Landingpad value

Typically `{ ptr, i32 }`—exception structure pointer + selector. Personality + runtime communicate which catch matched via the selector. Cleanups still run with this value available for `resume`.

## 3. Cleanup ordering

C++ destructors in try scopes become cleanup clauses / cleanup blocks. Multiple objects ⇒ nested cleanups. Incorrect merge of cleanup blocks can run destructors twice or never—verifier and EH-specific checks catch some, not all, logic bugs.

## 4. `nounwind` and `unreachable` unwind

Calls marked `nounwind` should not use invoke for EH. If unwind edge is proven dead, SimplifyCFG may convert invoke to call. Wrong `nounwind` is a miscompile when exceptions fire.

## 5. Clang CGException responsibilities

[CGException.cpp](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CGException.cpp) orchestrates:

- Entering/exiting catch scopes
- Emitting typeid / catch info globals
- Choosing invoke vs call
- Coordinating with cleanups stack in CodeGenFunction

## 6. DwarfEHPrepare

[DwarfEHPrepare.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/DwarfEHPrepare.cpp) runs late to prepare IR for DWARF EH codegen (e.g. rewriting resumes / ensuring failed paths are representable). Treat it as codegen-adjacent, not a general mid-end optimizer.

## 7. Inlining through invoke

Inlining an invoke requires splicing the callee’s EH pads into the caller or converting internal calls appropriately. Failures here are classic “exception bypasses catch” bugs. EH-aware inliner logic exists for a reason.

## 8. Funclet constraints (Windows)

Instructions inside a funclet pad have token constraints (`[ "funclet"(token %pad) ]` operand bundles on calls). Dominator-style reasoning must respect pad coloring. Do not move arbitrary calls between pads.

## 9. `filter` clauses

Used for dynamic exception specifications (C++98 style). Modern C++ relies less on them; still appear in IR from some code. Matching rules are personality-defined.

## 10. Debugging IR reading tips

1. Find `personality` on the function.
2. List every `invoke` and its unwind block.
3. Ensure unwind block starts with `landingpad` (Itanium).
4. Trace `resume` vs handler `br`.
5. On Windows IR, find `catchswitch` instead.

## 11. Interaction with other passes

- **Mem2reg / SROA**: careful around escaped allocas used across EH edges.
- **LICM**: cannot hoist across invoke without EH safety.
- **SimplifyCFG**: folds trivial EH paths; can break tests if personality semantics ignored.

## 12. Reading order

1. ExceptionHandling.rst Itanium section.
2. A small Clang `try/catch` IR dump.
3. CGException entry points (file header / Emit).
4. DwarfEHPrepare file comment.
5. Skim Windows section once for contrast.
6. Examples.

## 13. Check yourself (deep)

**Q1.** Must every throwing call be `invoke`?  
**A1.** Only when an unwind edge is needed; `nounwind` or no EH cleanup/catch may use `call`.

**Q2.** What does `cleanup` on landingpad mean?  
**A2.** Pad is entered during unwind for cleanups even without a matching catch.

**Q3.** Why mention MSVC separately?  
**A3.** Funclet IR is a different representation; Itanium diagrams do not apply unchanged.

Continue with [Examples](Day-104-2-Extra-EH-Examples.md).

## 14. Resume value discipline

The value resumed must come from the landingpad (or a legal transformation of it). Inventing a new `{ptr,i32}` constant to resume is nonsense. Cleanups that call `__cxa_end_catch` / rethrow helpers have frontend-defined patterns—copy Clang, do not improvise.

## 15. SimplifyCFG interactions

SimplifyCFG can convert invoke→call when the unwind edge is dead, or merge landingpads carefully. When reading a diff that removes a landingpad, prove the unwind edge truly died (usually `nounwind` proof).

## 16. Practice

Dump IR for `try { throws(); } catch (int) {}` and annotate each clause of the landingpad with “catch-int” vs “cleanup” in comments for yourself.

## 17. Cleanup pad nesting

Multiple live objects mean nested cleanups: outer landingpad may chain to inner cleanups. When reading IR, draw a stack of objects and match each destructor call on the unwind path.

## 18. `filter` rarity

Modern C++ removed dynamic exception specifications; `filter` clauses appear less often. Still recognize them when an old codebase or specific runtime needs them.

## 19. Summary paragraph

Exception IR makes unwind edges explicit so SSA and codegen can see cleanup work. Itanium `landingpad`/`resume` and Windows funclets are different dialects sharing `invoke`. Clang’s CGException and LLVM’s DwarfEHPrepare bookend the Itanium story for most Linux/macOS study setups.

## Appendix: EH reading lab

### Lab steps

1. Compile a cleanup-only example (`D d; maythrow();`).
2. Highlight invoke normal vs unwind edges in a printout.
3. Compile a typed catch; label the catch clause operand.
4. Compile with `-fno-exceptions`; note invoke disappearance.
5. Skim ExceptionHandling.rst Windows section for 10 minutes without trying to memorize funclet opcodes—just note that the dialect differs.

### Common IR names

Personality symbols, `__cxa_*` helpers, and typeinfo globals will appear. Treat mangled names as opaque labels unless you are studying the C++ ABI that day.
