# Day 105 Extra: Coroutines — Deep Dive

Companion to [Day-105-0-Coroutines.md](Day-105-0-Coroutines.md). Examples: [Day-105-2-Extra-Coro-Examples.md](Day-105-2-Extra-Coro-Examples.md).

## Diagram

```text
  CoroSplit.cpp (logical call flow)

  runOnFunction / splitCoroutine
           |
           v
  +---------------------+
  | build frame type    |  spills: values live across suspend
  +----------+----------+
             |
             v
  +---------------------+
  | create resume fn    |---- switch(suspendIndex)
  | create destroy fn   |        case 0: chunk0
  +----------+----------+        case 1: chunk1
             |
             v
  +---------------------+
  | rewrite ramp         |  coro.begin -> frame ptr
  | insert spills/reloads|
  +----------+----------+
             |
             v
        CoroElide.cpp
             |
             v
  +---------------------+
  | scan callers        |
  | if no escape:       |
  |   alloca frame      |
  |   remove heap alloc |
  +---------------------+
```

This deep-dive picture is **pass call flow**, not the CFG of a user coroutine. CoroSplit owns the structural transformation; CoroElide is a separate IPO-ish / caller-side cleanup that only fires when allocation sites are obvious and the handle does not escape. Reading only Coroutines.rst without this order makes “where did `@foo.resume` come from?” mysterious.

## 1. Presplit requirements

Presplit IR must follow the structural rules in [Coroutines.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/Coroutines.rst): coro.id, begin, suspend/end patterns, and attributes. Frontends that invent “almost coro” IR will fail CoroSplit asserts or produce verifier errors.

## 2. Suspend return codes

`llvm.coro.suspend` yields a code distinguishing suspend vs resume vs destroy paths (see docs for `i8` codes). Resume functions branch on this to continue or clean up.

## 3. Frame building details

Anything live across a suspend must be in the frame or recomputed. Phi nodes spanning suspends become frame slots. Allocas that must persist become part of the frame or pointed-to memory.

## 4. Promise and C++

C++ coroutine promise objects are frontend concepts lowered into the frame / ramp. LLVM’s coro passes are language-agnostic; Clang emits the promise interactions as ordinary IR around intrinsics.

## 5. CoroEarly

`coro-early` prepares and normalizes before split (elision markers, shape). Always run the pipeline in the documented order rather than ad-hoc single passes unless you know the dependency.

## 6. CoroElide safety

Elision looks for allocation + coro.begin patterns and client uses of the handle. Escaping the handle to an opaque call, storing to global memory, or uncertain lifetime ⇒ keep heap allocation. Inlining can enable elision by exposing the callee.

## 7. CoroCleanup

Removes dead coro intrinsics and leftovers after split/elide so later passes see ordinary functions.

## 8. EH and coro

Exceptions crossing suspends interact with frontend and runtime; do not assume Day 104 invoke patterns alone explain co_await EH. Read both docs when debugging.

## 9. Debugging tips

```bash
opt -passes='coro-early,coro-split' -debug-only=coro-split -S in.ll -o out.ll
```

(Confirm `DEBUG_TYPE` in CoroSplit.cpp for the exact string.)

Compare function list before/after: new `.resume` / `.destroy` suffixes are the smoking gun.

## 10. Reading order

1. Coroutines.rst overview + intrinsics.
2. CoroSplit.cpp file header / split entry.
3. CoroElide.cpp escape checks.
4. One Clang C++20 dump pre and post opt pipeline.
5. Examples.

## 11. Interaction with optimizers

After split, resume functions look like normal SSA with a state switch—InstCombine, inlining, and SROA apply. Before split, many passes must be coro-aware or run carefully; that is why the coro pass series is staged.

## 12. Common failure modes

- Missing `coroutine.presplit` / attribute variants (names evolve—check docs).
- Manual IR missing `coro.save` before suspend.
- Expecting elision at `-O0` without the elide pass.

## 13. Check yourself (deep)

**Q1.** What drives frame field selection?  
**A1.** Liveness across suspend points.

**Q2.** Does CoroElide run before CoroSplit?  
**A2.** No—elide consumes split allocation patterns; pipeline is early → split → elide → cleanup.

**Q3.** Are resume functions language-specific?  
**A3.** No—generic LLVM IR after split.

Continue with [Examples](Day-105-2-Extra-Coro-Examples.md).

## 14. Allocators and `coro.alloc`

Frontends may emit dynamic allocation hooks around coro frame creation. Elision replaces those with stack allocation when safe. When elision fails, look for escaping handles first, not “allocator bugs.”

## 15. Switch in resume

Resume functions typically `switch` on a suspend index stored in the frame. Each case continues a chunk of the original SSA. Understanding one switch is enough to demystify most split dumps.

## 16. Practice

Count suspend sites before split; after split, count `switch` cases in resume—they should correspond (plus done/destroy paths).

## 17. Destroy path

Destroy must run cleanups for a suspended coroutine that is cancelled. Resume switch and destroy function both consult frame state. Frontend/runtime define when destroy is called (e.g. handle destroy).

## 18. Attribute soup

Look for coroutine-related function attributes in Coroutines.rst (presplit attribute names evolve). Opt pipelines sometimes gate coro passes on those attributes.

## 19. Summary paragraph

LLVM coroutines are a staged lowering: intrinsics, then frame+resume split, then optional heap elision, then cleanup. C++20 is a client of that pipeline, not a separate LLVM language mode.

## Appendix: Coro reading lab

### Lab steps

1. Emit presplit IR for a tiny C++20 coroutine.
2. List every `llvm.coro` intrinsic in order.
3. Run `coro-early,coro-split` only; list new functions.
4. Attempt to find allocation + look for elision after full pipeline.
5. Break elision by storing a handle to a global; recompare.

### Mental model reinforcement

Presplit = one function with suspend markers. Postsplit = frame type + ramp + resume + destroy. Elide = maybe delete heap. Cleanup = remove leftovers.
