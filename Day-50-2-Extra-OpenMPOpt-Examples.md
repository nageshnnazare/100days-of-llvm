# Day 50 Extra: OpenMPOpt Examples

Companion to [Day-50-0-OpenMPOpt.md](Day-50-0-OpenMPOpt.md). Deep dive: [Day-50-1-Extra-OpenMPOpt-DeepDive.md](Day-50-1-Extra-OpenMPOpt-DeepDive.md).

```bash
clang -fopenmp -S -emit-llvm -O1 -Xclang -disable-llvm-passes f.c -o f.ll
opt -passes=openmp-opt f.ll -S -o f.out.ll
```

---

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

## Example 1: See outline + fork_call

**Input:**

```c
void work(int);
void demo(void) {
#pragma omp parallel
  {
    work(1);
  }
}
```

**Commands:**

```bash
clang -fopenmp -S -emit-llvm -O1 -Xclang -disable-llvm-passes e1.c -o e1.ll
grep -n 'fork_call\|omp_outlined' e1.ll
```

**Expected result:** A `__kmpc_fork_call` and a `.omp_outlined.`-style function appear.

**Why:** Canonical Clang host lowering.

**Counterexample:** Compile without `-fopenmp`—no fork/outline OpenMP runtime pattern.

---

## Example 2: Run OpenMPOpt

**Input:** IR from Example 1.

**Commands:**

```bash
opt -passes=openmp-opt e1.ll -S -o e1.opt.ll
diff -u e1.ll e1.opt.ll | head -80
```

**Expected result:** Some runtime redundancy reduced and/or attributes added on outlined functions; fork may remain (region still parallel).

**Why:** Pass optimizes without deleting the parallel region’s meaning.

**Counterexample:** Empty file without OpenMP decls—no changes.

---

## Example 3: Repeated thread-num queries

**Input:**

```c
#include <omp.h>
int sink;
void demo(void) {
#pragma omp parallel
  {
    int t1 = omp_get_thread_num();
    int t2 = omp_get_thread_num();
    sink = t1 + t2;
  }
}
```

**Commands:** emit IR, `opt -passes=openmp-opt`, inspect outlined body for duplicate runtime getters.

**Expected result:** Often a single thread-id query feeds both uses (CSE/fold), when legal.

**Why:** Thread number stable within the region for this pattern.

**Counterexample:** Nesting another parallel region between queries—identity may change; folding must be careful / blocked.

---

## Example 4: Barrier in a tiny region

**Input:**

```c
void demo(void) {
#pragma omp parallel
  {
#pragma omp barrier
  }
}
```

**Commands:** emit + `openmp-opt` + diff.

**Expected result:** Barrier may be removed if proven redundant; if unsure, it stays. Use this as an observation experiment, not a guaranteed delete.

**Why:** Teaches barrier removal is **conditional**.

**Counterexample:** Barrier separating producer/consumer stores/loads across threads—must remain.

---

## Example 5: Attributes on outlined function

**Input:** parallel region that only does integer math on privates (no calls).

**Commands:** compare outlined `define` attributes before/after `openmp-opt`.

**Expected result:** Additional `nounwind` / memory attributes may appear.

**Why:** Attribute propagation into outlined callees.

**Counterexample:** Call an unknown external function inside the region—weaker attrs.

---

## Example 6: Dead outlined function after deleting the only fork (constructed IR)

**Input:** Hand-reduced module where `@__kmpc_fork_call` was removed but `@.omp_outlined.` remains internal unused.

**Commands:** `opt -passes='openmp-opt,globaldce'`

**Expected result:** Outlined function removed.

**Why:** Unused internal outline is dead.

**Counterexample:** Still referenced from a live fork_call—must stay.
