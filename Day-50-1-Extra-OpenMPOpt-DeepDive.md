# Day 50 Extra: OpenMPOpt Deep Dive

Companion to [Day-50-0-OpenMPOpt.md](Day-50-0-OpenMPOpt.md). Examples: [Day-50-2-Extra-OpenMPOpt-Examples.md](Day-50-2-Extra-OpenMPOpt-Examples.md).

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

## 1. Split of responsibilities

| Layer | Role |
| --- | --- |
| Clang OpenMP codegen | Semantics → runtime calls + outlined functions |
| OpenMPOpt | Optimize the generated OpenMP IR |
| `openmp/` runtime | Actual threading / device scheduling |

OpenMPOpt must recognize runtime functions by name/declaration. If declarations are missing or renamed, it cannot match patterns.

## 2. Reading Clang outlining

In [`CGOpenMPRuntime.cpp`](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CGOpenMPRuntime.cpp), search for code paths that:

- Create outlined function definitions for parallel regions.
- Emit `__kmpc_fork_call` with a pointer to that outlined function.
- Pass captured shared variables as extra arguments.

The outlined function ABI (global tid, bound tid, then captures) is part of the runtime contract. OpenMPOpt understands that contract.

## 3. OpenMPOpt analysis objects

Inside [`OpenMPOpt.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/OpenMPOpt.cpp) you will find structures tracking:

- Known OpenMP runtime functions present in the module.
- Parallel regions / kernels.
- Call sites of barriers, thread-num, syncs.

The pass is Attributor-aware in modern LLVM (OpenMPOpt and Attributor have collaborated historically)—attributes on runtime wrappers matter.

## 4. CPU optimizations worth knowing

### Fold `__kmpc_global_thread_num`

Getting the thread id is pure w.r.t. many regions if no nesting changes the identity. Repeated calls can be CSE’d or replaced by an existing value.

### Barrier removal

A barrier that cannot synchronize any conflicting memory ops (or is duplicated) may be removed. Incorrect barrier removal is a miscompile—guards are strict.

### Deduplication

Multiple identical runtime registrations / queries can collapse.

### Dead outlined functions

If IPO proves an outlined function is unused (region deleted, fork removed), delete it—GlobalDCE may also help once references die.

### Attribute propagation

Outlined functions should inherit `nounwind` / memory effects when the region body allows, enabling more host IPO.

## 5. GPU / SPMD / state machines (confidence-bounded)

On device, OpenMP target regions historically used a **state machine** in the runtime to schedule sequential regions among many GPU threads. OpenMPOpt can:

- Convert suitable kernels toward **SPMD** execution.
- Customize / simplify state machines to reduce overhead.

Details change frequently. For study notes: know **why** (runtime overhead on GPUs), know **where** (`OpenMPOpt.cpp` device sections), and verify with `-fopenmp-opt` / offload tests in your tree before quoting exact transforms.

## 6. Enabling

- Pass: `openmp-opt`.
- Clang OpenMP optimization tooling historically exposed `-fopenmp-opt` / related remarks—check `clang --help` | `grep fopenmp` on your build.
- PassBuilder includes OpenMPOpt when building pipelines that expect OpenMP IR.

## 7. Debugging

```bash
opt -passes=openmp-opt -debug-only=openmp-opt t.ll -S 2>o.log
```

(Debug type string may be `openmp-opt` or similar—confirm in the cpp file’s `DEBUG_TYPE` macro.)

## 8. Interaction with inliner

Outlined functions are often `internal` and small. Inlining them into runtime wrappers is subtle because the **runtime** expects an outlined entry point ABI. OpenMPOpt and inlining heuristics cooperate carefully; blind `cgscc(inline)` experiments can break the OpenMP calling convention if they inline across the runtime boundary incorrectly—prefer OpenMPOpt-driven rewrites first.

## 9. Source reading plan

1. `DEBUG_TYPE` and file header in `OpenMPOpt.cpp`.
2. Registration of known runtime functions.
3. One CPU optimization (thread num or barrier).
4. Clang `emit*` parallel region in `CGOpenMPRuntime.cpp`.
5. Optional GPU section.

## 10. Testing without a full OpenMP install

You can still read IR from `clang -fopenmp` if the frontend and headers are present. Running binaries needs `libomp`. For pass-only study, `opt -passes=openmp-opt` on saved IR is enough.

## 11. Common failure modes

- No `-fopenmp` → no runtime calls → pass no-op.
- Hand-reduced IR missing tid args → mismatch with expected outlined ABI.
- Assuming every barrier dies → many must remain.

## 12. Takeaway

OpenMPOpt is an **IPO specialist for compiler-generated OpenMP IR**, sitting between Clang’s outlining and the `openmp/` runtime. Learn the outline+fork shape first; only then dig into GPU state machines.
