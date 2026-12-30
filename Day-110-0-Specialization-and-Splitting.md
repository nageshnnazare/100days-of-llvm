# Day 110: Specialization, partial inline, hot-cold split

Three IPO transforms that clone or outline for **constants**, **hot prefixes**, or **cold tails**:

| Pass | Name | File |
|------|------|------|
| Function specialization | `func-specialization` | [FunctionSpecialization.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/FunctionSpecialization.cpp) |
| Partial inliner | `partial-inliner` | [PartialInlining.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/PartialInlining.cpp) |
| Hot-cold splitting | `hotcoldsplit` | [HotColdSplitting.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/HotColdSplitting.cpp) |

Deep dive: [Day-110-1-Extra-Specialization-DeepDive.md](Day-110-1-Extra-Specialization-DeepDive.md). Examples: [Day-110-2-Extra-Specialization-Examples.md](Day-110-2-Extra-Specialization-Examples.md).

## Why

A single general function is a compromise. If most calls pass a constant, specializing exposes IPSCCP-like folds. If only a cold error path is large, outlining it shrinks the hot I-cache footprint. If the entry is hot but a tail is cold, partial inlining can inline the hot prefix without swallowing the cold remainder.

## Diagram

```text
BEFORE hot-cold split:

  +--------------------------------------+
  |  @foo                                |
  |   hot path ...                       |
  |   if (rare_error) {                  |
  |        huge cold handler ...         |
  |   }                                  |
  |   hot path continues                 |
  +--------------------------------------+

AFTER hotcoldsplit:

  +---------------------------+     +---------------------------+
  | @foo (hot)                |     | @foo.cold.1 (cold)        |
  |  hot path ...             |     |  huge cold handler ...    |
  |  if (rare_error)          |---->|                           |
  |     call @foo.cold.1 /    |     +---------------------------+
  |     or outlined region    |
  |  hot path continues       |
  +---------------------------+
```

One function with a rare error path becomes a slim hot function plus a cold outlined callee (section/cold attribute as codegen allows). The hot path keeps a call or a short branch-to-outlined-region pattern; the bulky handler no longer sits in the hot text. Partial inlining uses a related “outline cold, inline hot” intuition for **callers**; function specialization clones entire callees for **constant args** instead of outlining cold blocks.

## The idea

### func-specialization

Clone a callee for a constant argument; substitute the constant in the clone so further IPSCCP/InstCombine can fold. Keep the original for general calls.

### Partial inliner

Outline cold regions of a callee, then inline the remaining hot skeleton into callers—gains hot-path inlining without code-size explosion from cold tails.

### hotcoldsplit

Outline cold basic blocks (from profile, `cold` attribute, or unreachable-like rare paths) into a separate function (`hotcoldsplit` pass).

## Pipeline position and opt pass name

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes=function-specialization -S file.ll -o file.spec.ll
# pass pipeline name may be func-specialization / function-specialization — check `opt --prints-pipeline-passes` / docs for your version
opt -passes=hotcoldsplit -S file.ll -o file.hcs.ll
opt -passes=partial-inliner -S file.ll -o file.pi.ll
```

Exact new-PM strings can vary slightly (`func-specialization` vs `function-specialization`); confirm with `opt -passes=help` on your build. Logic lives in the three IPO files above.

## Core concepts

### Specialization cost

Each clone costs code size; only “interesting” constants (and profitable call sites) specialize.

### Cold attributes / profile

`cold`, `noreturn`, branch weights, and PGO feed hot-cold decisions.

### Outlining vs cloning

Outlining moves blocks to a new function; specialization clones a whole function with a substituted arg.

### Partial vs full inline

Partial inliner is explicitly “don’t inline the cold junk.”

## Algorithm

**Specialization:** find calls with constant args → estimate benefit → clone → replace call to clone → run constant propagation opportunities.

**Partial inline:** cost cold regions → outline → inline hot remainder into callers when profitable.

**Hot-cold:** identify cold block sets → outline into cold function → leave call/branch in hot function → mark cold section.

## Code map

| Piece | Link |
|-------|------|
| FunctionSpecialization | [llvm/lib/Transforms/IPO/FunctionSpecialization.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/FunctionSpecialization.cpp) |
| PartialInlining | [llvm/lib/Transforms/IPO/PartialInlining.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/PartialInlining.cpp) |
| HotColdSplitting | [llvm/lib/Transforms/IPO/HotColdSplitting.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/HotColdSplitting.cpp) |

## Worked example

```c
__attribute__((noinline))
void handler(int code) { /* cold-ish logging sink */ }

int process(int x) {
  if (x < 0) {
    handler(x);
    return -1;
  }
  return x + 1;
}
```

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes p.c -o p.ll
# Add cold / profile metadata for stronger hotcoldsplit demos; or use lit tests
opt -passes=hotcoldsplit -S p.ll -o p.hcs.ll
```

For specialization, prefer a callee that branches on a parameter and a caller that always passes `1`.

## Hands-on

1. `opt -passes=help | grep -i special`
2. Run hotcoldsplit on a function with `cold` call.
3. Find PartialInlining tests in-tree.
4. Specialize a function on a constant pointer/integer arg.

## Pitfalls

- Pass pipeline name typos (`MemCpyOpt`-style traps).
- Expecting hotcoldsplit without cold/profile hints.
- Code-size blowups from over-specialization.
- Forgetting these are IPO—need multiple functions visible.
- Mixing the three passes’ goals in one mental model.

## Neighbors

- **IPSCCP / SCCP** — consume specialized constants.
- **Inline** — full inliner vs partial.
- **PGO / branch weights** — Day-style profile notes.
- **Machine function splitting** — later codegen analog.

## Check yourself

**Q1.** Pass that clones for a constant argument?  
**A1.** Function specialization (`func-specialization` / `function-specialization`).

**Q2.** File for hot-cold outlining?  
**A2.** `HotColdSplitting.cpp`.

**Q3.** What does partial inliner outline?  
**A3.** Cold tail/regions so the hot prefix can inline.

**Q4.** `hotcoldsplit` result shape?  
**A4.** Hot function + cold outlined function.

**Q5.** Why specialize?  
**A5.** Expose constant in the clone for further opts.

**Q6.** IPO directory?  
**A6.** `llvm/lib/Transforms/IPO/`.

**Q7.** Do you need PGO for all three?  
**A7.** No—but hot-cold/partial benefit strongly from cold/profile info.

**Q8.** Specialization keeps the original function?  
**A8.** Yes, for non-specialized call sites (typical).

Extras: [DeepDive](Day-110-1-Extra-Specialization-DeepDive.md) · [Examples](Day-110-2-Extra-Specialization-Examples.md).

## Extra study notes (length)

### One-line identities

- **Specialization:** clone-for-constant.
- **Partial inline:** outline-cold-then-inline-hot.
- **Hot-cold split:** outline-cold-for-locality.

### When IR “does nothing”

Thresholds, missing profiles, and EH constraints commonly prevent outlining. Use `llvm/test/Transforms/` cases when you need a guaranteed before/after for study.

### Practice drill

`opt -passes=help` and write the exact three pipeline names your binary accepts next to the three source files.

## Decision tree

```text
Need constant in callee body for many call sites?
  yes -> function specialization
Need to inline hot entry but callee has huge cold tail?
  yes -> partial inliner
Need smaller hot text / cold section without inlining?
  yes -> hotcoldsplit
```

### PGO brief

With profile data, cold edges become obvious and hotcoldsplit/partial inline fire more. Without PGO, `cold`/`noreturn`/static heuristics approximate.

### IPO visibility

LTO makes these passes stronger by exposing more call sites and larger modules. Studying with a tiny two-function `.ll` still teaches the shapes.
