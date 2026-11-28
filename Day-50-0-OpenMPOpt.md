# Day 50: OpenMPOpt

Extra notes: [DeepDive](Day-50-1-Extra-OpenMPOpt-DeepDive.md) · [Examples](Day-50-2-Extra-OpenMPOpt-Examples.md)

## Why

OpenMP is lowered early: Clang outlines parallel regions into functions and emits calls into the **OpenMP runtime** (`__kmpc_*`). The resulting IR is correct but full of redundant runtime traffic. **OpenMPOpt** cleans that IR—deduplicating runtime calls, removing useless barriers, propagating attributes into outlined functions, and (especially on GPU/device pipelines) doing more aggressive SPMD / state-machine rewrites under `-fopenmp-opt` style enablement.

## Diagram

```text
   #pragma omp parallel for
   for (i = 0; i < n; ++i)
     a[i] = b[i];

   Clang emits a runtime call:

   call void @__kmpc_fork_call(..., @outlined, ...)

   OpenMPOpt sees the outlined body and the
   runtime calls around it:

     fork_call
        |
        v
     outlined(i) { a[i] = b[i]; }   no cross-iteration
                                    dependence
        |
        v
   the pass can delete a redundant barrier,
   or fold a runtime query that is constant
   in this region
```

OpenMPOpt works on the IR after Clang has outlined parallel regions and inserted calls to the OpenMP runtime. It knows the semantics of those calls: a barrier, a fork, a thread-id query. A barrier that no dependence requires can go away. The pass does not rediscover the pragma in the source; the runtime calls are the contract.

## The idea

Frontend ([`clang/lib/CodeGen/CGOpenMPRuntime.cpp`](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CGOpenMPRuntime.cpp)):

- A `#pragma omp parallel` region becomes an outlined function (often named like `.omp_outlined.`…).
- The parent calls `__kmpc_fork_call` (CPU host runtime pattern) to spawn workers that run the outlined body.

OpenMPOpt ([`llvm/lib/Transforms/IPO/OpenMPOpt.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/OpenMPOpt.cpp)):

- Analyzes OpenMP runtime call patterns.
- Folds redundant queries such as repeated `__kmpc_global_thread_num` where legal.
- Removes redundant barriers.
- Deduplicates runtime calls.
- Propagates attributes into outlined functions.
- At higher / device opt levels: SPMD-ization and custom state machines for GPU runtimes (read the file’s GPU sections only as far as you can verify—CPU folding of thread-num and removing unused outlined functions is the portable core).

Runtime lives under [`openmp/`](https://github.com/llvm/llvm-project/tree/main/openmp) in llvm-project.

## Pipeline position and `opt -passes=` name

```bash
opt -passes=openmp-opt input.ll -S -o out.ll
```

Clang:

```bash
clang -fopenmp -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
# Then run openmp-opt, or compile with OpenMP optimizations enabled in a normal -O2 -fopenmp build
```

PassBuilder also places `openmp-opt` early in module pipelines when OpenMP is relevant (see pipeline printouts).

## Core concepts

### Outlining

Workers don’t run the outer function; they run the outlined callee. Shared variables become pointer arguments into the outlined function.

### Runtime API (host, commonly seen)

Do **not** invent call sequences. Two durable facts:

- `__kmpc_fork_call` launches a parallel region into an outlined function.
- Outlined functions are real IR symbols (`.omp_outlined.` naming is Clang’s usual pattern).

Thread id queries often use `__kmpc_global_thread_num`—OpenMPOpt tries to CSE/fold these when the value cannot change.

### Device / GPU path

OpenMPOpt is especially important for OpenMP **target** offload IR and the device runtime’s state machine. SPMD mode runs threads in lockstep-friendly fashion; custom state machines reduce runtime overhead. Treat GPU-specific transforms as “read OpenMPOpt.cpp with `-fopenmp-opt` docs,” and keep CPU examples for your first labs.

## Algorithm (CPU-oriented sketch)

1. Identify OpenMP runtime calls / outlined functions via renames and known declarations.
2. Build kernel / parallel region info.
3. Apply local rewrites: CSE of runtime getters, barrier removal, dead outlined function elimination when unused.
4. Manifest attribute propagation (`nounwind`, memory effects, …) into outlined callees.
5. Optionally run heavier device transforms when configured.

## Code map

| Piece | Link |
| --- | --- |
| OpenMPOpt | [`OpenMPOpt.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/OpenMPOpt.cpp) |
| Clang codegen | [`CGOpenMPRuntime.cpp`](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CGOpenMPRuntime.cpp) |
| Runtime | [`openmp/`](https://github.com/llvm/llvm-project/tree/main/openmp) |

## Worked example

```c
#include <omp.h>
void work(int *);
void demo(int *p) {
#pragma omp parallel
  {
    work(p);
  }
}
```

```bash
clang -fopenmp -S -emit-llvm -O1 -Xclang -disable-llvm-passes demo.c -o demo.ll
grep -E 'kmpc_fork_call|omp_outlined' demo.ll
opt -passes=openmp-opt demo.ll -S -o demo.opt.ll
```

You should see a fork_call and an outlined function before opts; after OpenMPOpt, redundant runtime noise shrinks (exact diff depends on region complexity).

## Reading order

1. Skim Clang outlining in `CGOpenMPRuntime.cpp` (search `fork_call` / outlined).
2. Top-of-file comment in `OpenMPOpt.cpp`.
3. CPU rewrites for thread-num / barriers.
4. Optional: GPU state machine section if you work on offload.
5. [DeepDive](Day-50-1-Extra-OpenMPOpt-DeepDive.md).

## Hands-on

1. Emit parallel IR with passes disabled; identify outline + fork.
2. Run `openmp-opt`; diff.
3. Nested parallel / barriers—see what remains.
4. Unused outlined function after IPO—removed?
5. Compare `-fopenmp` host vs `-fopenmp` + offload if you have a target toolchain.

## Pitfalls

- Inventing fake `__kmpc_*` sequences in notes.
- Forgetting `-fopenmp` when emitting IR.
- Expecting CPU OpenMPOpt to perform full GPU SPMD transforms.
- Running without OpenMP runtime declarations present—pass may no-op.

## Neighbors

- **Day 41–42** — outlined functions participate in call graphs / inlining carefully.
- **Day 48** — attribute propagation into outlined funcs.
- **Day 49** — linkage of outlined internals.

## Minimal IR shapes to recognize

Fork (illustrative shape—operand counts vary by Clang version):

```llvm
call void @__kmpc_fork_call(ptr @.omp.ident, i32 /*num_args*/, ptr @.omp_outlined., ...)
```

Outlined:

```llvm
define internal void @.omp_outlined.(ptr %global_tid, ptr %bound_tid, ptr %shared) {
  ; region body
  ret void
}
```

Always re-check your `demo.ll` rather than copying operand lists from memory.

## Check yourself

**Q1.** Pass name?  
**A1.** `openmp-opt`.

**Q2.** Where does outlining happen?  
**A2.** Clang `CGOpenMPRuntime.cpp` (frontend), not OpenMPOpt.

**Q3.** Name one runtime call used to start a parallel region.  
**A3.** `__kmpc_fork_call`.

**Q4.** Name one CPU opt OpenMPOpt does.  
**A4.** Fold/CSE `__kmpc_global_thread_num`, remove redundant barriers, dedupe runtime calls, attr propagation, remove unused outlined functions.

**Q5.** Where is the runtime library?  
**A5.** `openmp/` in llvm-project.

## What to look for in real Clang IR

Compile with OpenMP but with LLVM passes off so you see the frontend shape, not an already-optimized one:

```bash
clang -fopenmp -S -emit-llvm -O1 -Xclang -disable-llvm-passes demo.c -o demo.ll
grep -n 'kmpc_fork_call\|omp_outlined' demo.ll
```

You should find a call whose callee is `__kmpc_fork_call` and a function whose name contains `.omp_outlined.`. The outlined function’s first parameters are the runtime thread-id slots; captured variables follow. Do not copy operand counts from memory—read `demo.ll`.

## CPU rewrites that are safe to claim

OpenMPOpt can:

- CSE or reuse `__kmpc_global_thread_num` when the thread identity cannot change between the calls.
- Delete a barrier that does not separate conflicting cross-thread accesses.
- Drop an outlined function once nothing references it.
- Attach `nounwind` / memory attributes to outlined functions when the region body allows it.

It must not delete a barrier that orders a producer store and a consumer load across threads. If a lab “barrier disappeared,” confirm the region had no such dependence before calling it a win.

## GPU state machines, bounded claim

Device OpenMP often uses a runtime state machine so many GPU threads can execute sequential regions. OpenMPOpt contains SPMD-ization and state-machine simplification aimed at that runtime, especially under OpenMP offload / `-fopenmp-opt`. The CPU host path does not need those transforms to be useful. Read the GPU sections of [`OpenMPOpt.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/OpenMPOpt.cpp) when you work on offload; do not invent a specific state-machine IR sequence for notes.

## Outlined ABI, as far as you should memorize it

Clang’s host lowering gives the outlined function a pointer for the global thread id and a pointer for the bound thread id, then one pointer (or value) per captured variable. `__kmpc_fork_call` receives an ident, the number of captured arguments, the outlined function pointer, and those captures. If your hand-reduced IR drops the tid parameters, OpenMPOpt’s matchers may ignore the region. Prefer editing IR that Clang emitted.

## Where the runtime lives

The implementations of `__kmpc_fork_call` and friends are under [`openmp/`](https://github.com/llvm/llvm-project/tree/main/openmp), not under `llvm/lib/Transforms`. OpenMPOpt only rewrites IR that calls those functions. Linking a binary still needs `libomp` (`-fopenmp` at link time).

## Dedup and attributes, separately

Deduplicating runtime calls means two identical queries in one region become one call and a reused value. That is local. Attribute propagation is different: the outlined function gains `nounwind` or a memory effect because its body was analyzed, which then helps the inliner and AA on the host. You can see the first by counting `__kmpc_global_thread_num` calls and the second by diffing the `define` line of the outlined function. GPU SPMD-ization is a third, heavier rewrite and is not required for either of those CPU effects.

## Pass name

```bash
opt -passes=openmp-opt demo.ll -S -o demo.opt.ll
```

The pass is a no-op on IR that contains no OpenMP runtime calls. That is the right result, not a broken build.
