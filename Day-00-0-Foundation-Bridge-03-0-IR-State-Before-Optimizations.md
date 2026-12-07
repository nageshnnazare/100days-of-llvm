# Bridge 3: What Shape the IR Is In When It Reaches Optimizations

Foundations 2–8 showed you unoptimized `.ll` files. Days 1–90 cover dozens of passes: `ConstantFolding`, `InstCombine`, `SROA`, `GVN`, `SCCP`, `Inliner`, `LICM`, `LoopVectorize`, and backend lowering. Each pass expects the IR to be in a particular shape. If you feed raw Clang CodeGen IR directly to a late pass, it often does nothing.

This note maps the **evolving shape of the IR** across the entire optimization pipeline.

Deep dive: [pipeline stages and canonicalization passes](Day-00-0-Foundation-Bridge-03-1-Extra-IR-State-DeepDive.md). Examples: [IR state progression examples](Day-00-0-Foundation-Bridge-03-2-Extra-IR-State-Examples.md).

## Diagram

```text
  Stage 0: Raw Clang CodeGen IR (-Xclang -disable-llvm-passes)
     allocas + stores + loads, no phis, unsimplified CFG
     |
     v  Early Cleanup & Promotion (SimplifyCFG, SROA / Mem2Reg)
  Stage 1: Promoted SSA IR
     scalar allocas gone -> phis at joins -> ready for EarlyCSE, InstCombine, GVN, SCCP
     |
     v  Interprocedural / CGSCC (Inliner, ArgumentPromotion, IPSCCP)
  Stage 2: Inlined & Attribute-Enriched IR
     small calls inlined -> more constants & local context exposed -> re-run Stage 1
     |
     v  Loop Canonicalization (LoopSimplify, LCSSA, IndVarSimplify)
  Stage 3: Canonical Loop IR
     single preheader, dedicated exits, LCSSA phis -> ready for LICM, Unroll, Vectorizer
     |
     v  Late Cleanup & Target Lowering (BackendPrepare -> llc / SelectionDAG / GlobalISel)
  Stage 4: Target-Ready IR -> MachineInstr -> Assembly / Object
```

Read top to bottom. Passes are not an arbitrary checklist: each stage reshapes the IR to unlock the next family of optimizations.

## 1. Stage 0 — Raw CodeGen IR (what Clang emits)

As Foundation 6 showed, Clang emits unoptimized IR with an `alloca` in the `entry` block for every local variable and parameter:

```llvm
; int sum_to(int n) { int s = 0; for (int i = 0; i < n; ++i) s += i; return s; }
entry:
  %n.addr = alloca i32
  %s = alloca i32
  %i = alloca i32
  store i32 %n, ptr %n.addr
  store i32 0, ptr %s
  store i32 0, ptr %i
  br label %for.cond
```

In this raw form:
- **Scalar passes are mostly blind:** `ConstantFolding`, `InstCombine`, `GVN`, and `Reassociate` see `LoadInst*` operands instead of SSA values, so they cannot fold `a + b` or eliminate redundant expressions across variables.
- **Loop passes cannot recognize induction variables:** `i` lives in memory (`%i`), not in a `phi` node.
- **At `-O0`, every function also carries `optnone`**, causing the Pass Manager to skip optimization passes altogether.

## 2. Stage 1 — Promoted SSA IR (after `SimplifyCFG` and `SROA`/`Mem2Reg`)

The first major transformation in `-O1`/`-O2`/`-O3` is:
1. **`SimplifyCFG`** cleans up empty blocks and trivial branches left by CodeGen.
2. **`SROA` (Scalar Replacement of Aggregates)** *(which includes `Mem2Reg`)* splits non-escaping struct/array `alloca`s and promotes scalar `alloca`s into SSA values and `phi` nodes:

```llvm
header:
  %i = phi i32 [ 0, %entry ], [ %inc, %for.inc ]
  %s = phi i32 [ 0, %entry ], [ %add, %for.inc ]
```

**What this unlocks:** Every scalar optimization in Days 1–16 (`ConstantFolding`, `InstCombine`, `DCE`, `EarlyCSE`, `Reassociate`, `GVN`, `SCCP`, `JumpThreading`) now sees direct SSA def-use chains.

## 3. Stage 2 — Interprocedural / CGSCC IR (Inlining & Function Attributes)

Next, the **CGSCCPassManager** walks the call graph bottom-up (callees before callers):
- **`PostOrderFunctionAttrs`**: Infers attributes like `readonly`, `readnone` (`memory(none)`), `nocapture`, and `willreturn` on leaf functions (Day 48). Callers can now hoist or eliminate loads across those calls.
- **`Inliner`**: Replaces `call` instructions with the callee's body (Day 42), substituting constant arguments or local pointers directly into the caller.
- **Re-running Stage 1**: Because inlining exposes new constants, dead branches, and local `alloca`s, the pipeline immediately re-runs `SROA`, `EarlyCSE`, `InstCombine`, and `SimplifyCFG` on the caller.

## 4. Stage 3 — Canonical Loop IR (before `LICM`, `Unroll`, `LoopVectorize`)

Loop optimizations (Days 21–32 and 54–59) do not run directly on arbitrary CFGs. First, **loop canonicalization passes** reshape loops into a predictable structure:
- **`LoopSimplify`**: Ensures every loop has a single **preheader** (one block jumping into the header, giving `LICM` a safe place to hoist loop-invariant code), a single **backedge**, and **dedicated exit blocks**.
- **`LCSSA` (Loop-Closed SSA)**: Inserts single-entry `phi` nodes at loop exits for values used outside the loop, keeping loop transformations local.
- **`IndVarSimplify`**: Normalizes loop induction variables into canonical forms using `ScalarEvolution` (`SCEV`, Day 22).

**What this unlocks:** `LICM` can hoist invariant loads/arithmetic into the preheader, `LoopUnroll` can duplicate bodies, and `LoopVectorize` can widen scalar ops into vector instructions (`<4 x i32>`).

## 5. Stage 4 — Late Cleanup & Backend Lowering

After vectorization and late scalar cleanup (`InstCombine`, `SimplifyCFG`, `GlobalDCE`), the IR is still valid LLVM IR, but often contains target-specific intrinsics, wide vectors, and lowered switch/select forms. `llc` (Days 61–80) then lowers that IR into `SelectionDAG` / `GlobalISel`, virtual-register `MachineInstr`s, and finally target assembly/object code.

## Hands-on

Save this as `pipeline_stages.c`:

```c
static int add_const(int x) { return x + 10; }

int loop_sum(int n) {
  int s = 0;
  for (int i = 0; i < n; ++i)
    s += add_const(i);
  return s;
}
```

1. **Stage 0 (Raw CodeGen IR):**
   ```bash
   clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes pipeline_stages.c -o stage0.ll
   ```
   Look at `stage0.ll`: `alloca`s for `s` and `i`, and a `call i32 @add_const`.

2. **Stage 1 (After `sroa,instcombine`):**
   ```bash
   opt -passes='sroa,instcombine' -S stage0.ll -o stage1.ll
   ```
   Look at `stage1.ll`: `s` and `i` are now `phi` nodes, but `call i32 @add_const` is still there.

3. **Full `-O2` pipeline (watch every stage that modifies the IR):**
   ```bash
   opt -passes='default<O2>' -print-changed -S stage0.ll -o stage4.ll
   ```
   Watch `InlinerPass` inline `add_const`, `SROA`/`InstCombine` simplify the loop, and `LoopVectorizePass` vectorize it.

## Pitfalls

- **Running a loop pass (like `licm` or `loop-vectorize`) on Stage 0 IR without `sroa` and `loop-simplify`.** Without `phi`s and a preheader, loop passes cannot hoist or vectorize.
- **Expecting a single pass to do everything.** Optimization in LLVM is cooperative: `SROA` enables `InstCombine`, `Inliner` enables `SROA`, and `LoopSimplify` enables `LICM`.

## Check yourself

1. Why do scalar passes like `InstCombine`, `GVN`, and `ConstantFolding` need `SROA`/`Mem2Reg` to run first?
2. Why does LLVM re-run `SROA` and `InstCombine` inside the CGSCC pipeline right after `Inliner`?
3. What structural guarantee does `LoopSimplify` provide for `LICM`?

**Answers.** (1) Because Clang emits local variables as `alloca` + `store` + `load`, hiding values behind memory operations instead of direct SSA def-use chains. (2) Inlining a callee exposes new constants, dead branches, and callee `alloca`s in the caller's context. (3) A single preheader block where loop-invariant instructions can be safely hoisted.
