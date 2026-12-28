# Day 104: Exception handling IR

LLVM models EH with **`invoke`** (vs `call`), **unwind edges** into **`landingpad`** (Itanium-style), **personality** functions, **`resume`**, and separately **funclet** pads (`catchswitch` / `catchpad`) for MSVC. Do not pretend Itanium and Windows EH are the same IR dialect. Deep dive: [Day-104-1-Extra-EH-DeepDive.md](Day-104-1-Extra-EH-DeepDive.md). Examples: [Day-104-2-Extra-EH-Examples.md](Day-104-2-Extra-EH-Examples.md).

## Why

Exceptions are control flow that exits a call without a normal return. SSA and CFG need an explicit unwind edge so dominating defs, cleanups, and codegen (DWARF LSDA / Windows tables) stay consistent. Mid-end must treat invoke unwind successors carefully (no casual DCE of cleanups).

## Diagram

```text
          +------------------+
          |  ... invoke @foo |
          +--------+---------+
                   |
         normal    |    unwind
         edge      |    edge
           |       |       |
           v       |       v
    +------------+ |  +---------------------+
    | cont:      | |  | lpad:               |
    |  use retty | |  |  %lp = landingpad   |
    +------------+ |  |    { ptr, i32 }     |
                   |  |    catch ...        |
                   |  |    cleanup          |
                   |  +---------+-----------+
                   |            |
                   |            +--> catch handler / cleanup
                   |            |
                   |            v
                   |     +-------------+
                   |     | resume %lp  |  (or branch after catch)
                   |     +-------------+
                   v
                 (normal path continues)
```

`invoke` splits success and failure: the normal edge receives the return value; the unwind edge enters a block whose first non-PHI is a `landingpad`. The personality (e.g. `__gxx_personality_v0`) interprets catch/filter/cleanup clauses. After a cleanup you often `resume` to keep unwinding; after a catch you branch into handler code. MSVC funclets use a different pad hierarchy—same diagram must not be forced onto `catchpad`.

## The idea

- **`call`**: no unwind edge in IR (or `nounwind`).
- **`invoke`**: normal + unwind successors.
- **`landingpad`**: clauses `catch`, `filter`, `cleanup`.
- **personality**: function attribute naming the EH personality.
- **`resume`**: continue unwinding with landingpad value.
- **Funclets (Windows)**: `catchswitch`, `catchpad`, `cleanuppad`, `cleanupret`, … — mention only; different lowering ([ExceptionHandling.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/ExceptionHandling.rst)).

## Pipeline position and opt pass name

Frontend: Clang [CGException.cpp](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CGException.cpp). Codegen prep: [DwarfEHPrepare.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/DwarfEHPrepare.cpp). Not a single mid-end “eh” opt pass for learning—semantics are IR-wide.

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fexceptions file.cpp -o file.ll
# look for invoke, landingpad, personality
```

## Core concepts

### invoke vs call

Any potentially throwing call in EH-enabled C++ becomes `invoke` when there is something to run on unwind (catch/cleanup) reachable.

### landingpad clauses

- **catch**: type info pointer for catch matching.
- **filter**: exception specifications (legacy).
- **cleanup**: always entered for cleanups (destructors).

### Personality

`personality ptr @__gxx_personality_v0` common for Itanium C++ ABI.

### resume vs ret

Handlers that rethrow use `resume`; completing a catch returns normally with `ret` / branches.

### Windows vs Itanium

Funclet tokens constrain which blocks belong to which pad; Itanium uses landingpad + resume. Transforms that ignore funclet rules break Windows EH.

## Algorithm

Lowering a `try/catch` (Itanium mental model):

1. Emit `invoke` for calls inside try.
2. Unwind to landingpad with catch clauses + cleanups.
3. Compare selector / type info to choose catch body.
4. Run cleanups; `resume` if unhandled.
5. Codegen builds call-site tables from this CFG.

## Code map

| Piece | Link |
|-------|------|
| ExceptionHandling.rst | [llvm/docs/ExceptionHandling.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/ExceptionHandling.rst) |
| DwarfEHPrepare | [llvm/lib/CodeGen/DwarfEHPrepare.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/DwarfEHPrepare.cpp) |
| Clang CGException | [clang/lib/CodeGen/CGException.cpp](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CGException.cpp) |
| LangRef EH instructions | [llvm/docs/LangRef.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.rst) |

## Worked example

```cpp
struct D { ~D(); };
void maythrow();
void f() {
  D d;
  maythrow();
}
```

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fexceptions eh.cpp -o eh.ll
grep -E 'invoke|landingpad|resume|personality' eh.ll
```

Expect `invoke @maythrow` with unwind to a cleanup landingpad that calls `D::~D` then `resume`.

## Hands-on

```bash
clang++ -S -emit-llvm -O1 -Xclang -disable-llvm-passes -fexceptions t.cpp -o t.ll
```

1. Add a `catch (...)` and find catch clauses.
2. Compile with `-fno-exceptions` and see invokes disappear.
3. Skim ExceptionHandling.rst Itanium vs Windows sections.

## Pitfalls

- Treating `call` + nearby landingpad as connected without invoke edge.
- Sharing one mental model for MSVC and Itanium.
- DCE of cleanup blocks as “empty.”
- Forgetting personality on the function.
- Mixing `resume` value with wrong landingpad token.

## Neighbors

- **SimplifyCFG / EH-aware opts** — careful with invoke.
- **Inlining** — must update EH pads.
- **Day 105 coroutines** — separate suspend control flow.
- **Codegen EH prepare** — DwarfEHPrepare.

## Check yourself

**Q1.** Why `invoke` instead of `call`?  
**A1.** Provides an unwind CFG edge to EH pads.

**Q2.** Typical Itanium personality?  
**A2.** `__gxx_personality_v0`.

**Q3.** Instruction that continues unwind?  
**A3.** `resume`.

**Q4.** Name three landingpad clause kinds.  
**A4.** catch, filter, cleanup.

**Q5.** Clang file for EH codegen?  
**A5.** `clang/lib/CodeGen/CGException.cpp`.

**Q6.** Windows EH pads?  
**A6.** catchswitch/catchpad/cleanuppad family (funclets).

**Q7.** Docs overview?  
**A7.** `llvm/docs/ExceptionHandling.rst`.

**Q8.** DwarfEHPrepare purpose?  
**A8.** Prepare DWARF EH for codegen (Itanium-style path).

Extras: [DeepDive](Day-104-1-Extra-EH-DeepDive.md) · [Examples](Day-104-2-Extra-EH-Examples.md).

## Extra study notes (length)

### Edge checklist for Itanium IR

1. Every throwing call that must run cleanups is an `invoke`.
2. Unwind destination’s first non-PHI is `landingpad`.
3. Personality is set on the function.
4. Cleanups end in `resume` or continue to another cleanup.
5. Catch bodies eventually rejoin normal CFG or resume.

### Why optimizers fear EH

An edge you do not see (unwind) still executes stores and calls. A pass that only walks normal successors will delete live cleanups. EH-aware utilities exist—use them when writing transforms.

### Practice drill

Compile a tiny C++ file with a local `std::string` and a call that may throw; draw the invoke/landingpad diagram from the actual IR without looking at these notes first.

## Itanium vs Windows (study table)

| Concern | Itanium-style | MSVC-style |
|---------|---------------|------------|
| Call with unwind | `invoke` | `invoke` |
| Pad | `landingpad` | `catchswitch` / `catchpad` / `cleanuppad` |
| Continue unwind | `resume` | `cleanupret` / catchret patterns |
| Personality | `__gxx_personality_v0` (typical) | MSVC personalities |
| Token bundles | uncommon | `funclet` bundles common |

### Inlining warning tale

Inlining a function that contains `invoke` into a caller without EH personality setup is a classic footgun. The inliner has EH-specific logic—if you write a toy inliner for learning, skip EH functions first.

### Resume vs rethrow library calls

Some frontend versions emit calls to runtime rethrow helpers instead of a bare `resume`. Both are legal strategies; judge by Clang output on your version, not by a single blog.
