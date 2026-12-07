# 100 Days of LLVM

A reading plan for the [LLVM project](https://github.com/llvm/llvm-project): IR, the optimization pipeline, code generation, LTO, Clang's lowering into IR, and MLIR. Foundations 1–8 teach how to read a `.ll` file. Days 0–100 are the original plan. Days 101–120 cover the semantics and passes that plan only mentioned in passing: poison, atomics, exceptions, coroutines, and the memory opts that sit next to the vectorizer. Each lesson has a diagram of the shape being taught. Each day names the source file to open and a command to run.

Read the foundations before Day 0. Do [Setup and toolchain](Setup-and-Toolchain.md) once, before Foundation 6. The short cheat-sheet of common passes is the [pass glossary](Glossary-of-LLVM-Passes.md), and the C++ class/function reference across frontend, IR, and backend is the [API & types glossary](Glossary-of-LLVM-APIs-and-Types.md). Day 100 maps questions ("why did this loop disappear?") back to the day that answers them.

## How a day is organized

The foundations and, from Day 3 onward, each day are three files:

| File | What it is |
| --- | --- |
| `Day-NN-0-….md` | The lesson: the idea, where it sits in the pipeline, the algorithm, the file to read, one worked example |
| `Day-NN-1-Extra-….md` | A walk through the implementation |
| `Day-NN-2-Extra-….md` | Several examples, including a case the transform must refuse |

Days 0–2 follow the same idea and each include an extra deep dive. Read the lesson, open the source it names, run one example, then read the deep dive.

The IR in these notes uses opaque pointers (`ptr`). Pipelines use the new pass manager (`opt -passes=…`).

## The `optnone` trap

`clang -O0` marks every function `optnone`, and `opt` then skips it. Produce unoptimized IR that passes are still allowed to change with:

```bash
clang -S -emit-llvm -O1 -Xclang -disable-llvm-passes file.c -o file.ll
opt -passes=instcombine -S file.ll
```

Codegen dumps (`llc`), `-print-changed`, and optimization remarks are in the setup note.

## Schedule changes

A few entries in the original outline pointed at the wrong code, or repeated Day 0. Those days were rewritten.

| Day | Original plan | What the notes cover |
| --- | --- | --- |
| 3 | CFG iterators only | The IR object model and the CFG. Later days depend on it. |
| 49 | Cross-module inlining, citing `CrossDSOCFI.cpp` | Linkage and internalization. `CrossDSOCFI.cpp` is control-flow integrity (Day 90). Importing a function across modules is ThinLTO (Days 82–83) plus the inliner (Day 42). |
| 58 | A single CodeGen pass | Interleave groups are formed in the loop vectorizer and lowered by `InterleavedAccessPass`. |
| 67 | One `GlobalISel.cpp` entry point | The pipeline: IRTranslator, Legalizer, RegBankSelect, InstructionSelect. |
| 79 | Only `PostRASchedulerList` | That legacy list scheduler, and MachineScheduler's post-RA mode. Targets choose. |
| 87 | `SampleContextTracker` alone | Instrumentation CS-PGO and context-sensitive sample PGO, treated as two mechanisms. |
| 91 | The New Pass Manager again | lit, FileCheck, and `update_test_checks.py`. The pass manager stays on Day 0. |

## Daily index

Source links inside the lessons point at [llvm/llvm-project](https://github.com/llvm/llvm-project) `main`. They name files and functions. They do not pin line numbers.

### Phase 0 — Foundations

Read these before Day 0. They are the text format, the types, and the instructions. Later days assume them.

**Foundation 1 — [What LLVM is](Day-00-0-Foundation-01-0-The-Compiler-Pipeline.md).** Clang, `opt`, and `llc`, and which directory in the monorepo holds each one.
Deep dives and examples: [monorepo map](Day-00-0-Foundation-01-1-Extra-Monorepo-DeepDive.md), [pipeline examples](Day-00-0-Foundation-01-2-Extra-Pipeline-Examples.md).

**Foundation 2 — [How to read a `.ll` file](Day-00-0-Foundation-02-0-Reading-IR.md).** `@` and `%`, types next to values, labels, terminators, and why an unnamed number is sometimes skipped.
Deep dives and examples: [syntax rules](Day-00-0-Foundation-02-1-Extra-IR-Syntax-DeepDive.md), [syntax examples](Day-00-0-Foundation-02-2-Extra-IR-Syntax-Examples.md).

**Foundation 3 — [Types](Day-00-0-Foundation-03-0-Types.md).** `i32`, `i1`, `ptr`, structs, arrays, and vectors, and why signedness is an opcode.
Deep dives and examples: [type representation](Day-00-0-Foundation-03-1-Extra-Types-DeepDive.md), [type examples](Day-00-0-Foundation-03-2-Extra-Types-Examples.md).

**Foundation 4 — [The core instructions](Day-00-0-Foundation-04-0-Instructions.md).** Terminators, arithmetic, memory, `phi`, and `getelementptr`, as four groups.
Deep dives and examples: [opcode list](Day-00-0-Foundation-04-1-Extra-Instructions-DeepDive.md), [instruction examples](Day-00-0-Foundation-04-2-Extra-Instructions-Examples.md).

**Foundation 5 — [SSA for readers](Day-00-0-Foundation-05-0-SSA.md).** One definition per name, and how to read a `phi`, including a loop.
Deep dives and examples: [defs and uses](Day-00-0-Foundation-05-1-Extra-SSA-DeepDive.md), [SSA examples](Day-00-0-Foundation-05-2-Extra-SSA-Examples.md).

**Foundation 6 — [C, as Clang first emits it](Day-00-0-Foundation-06-0-C-to-IR.md).** Allocas, stores, and branches, before mem2reg deletes them.
Deep dives and examples: [statement lowering](Day-00-0-Foundation-06-1-Extra-Clang-IR-DeepDive.md), [C-to-IR examples](Day-00-0-Foundation-06-2-Extra-C-to-IR-Examples.md).

**Foundation 7 — [Modules and globals](Day-00-0-Foundation-07-0-Modules-and-Globals.md).** The triple, `define` versus `declare`, and what `@name` points at.
Deep dives and examples: [Module class](Day-00-0-Foundation-07-1-Extra-Module-DeepDive.md), [module examples](Day-00-0-Foundation-07-2-Extra-Module-Examples.md).

**Foundation 8 — [Attributes](Day-00-0-Foundation-08-0-Attributes.md).** `noundef`, `readonly`, `optnone`, and the `#0` group at the bottom of a file.
Deep dives and examples: [attribute classes](Day-00-0-Foundation-08-1-Extra-Attributes-DeepDive.md), [attribute examples](Day-00-0-Foundation-08-2-Extra-Attributes-Examples.md).

### Phase 0.5 — Bridge: From C & Text IR to Passes

Read these between Foundations and Day 0–1. They explain how C becomes in-memory IR and what shape the IR is in when passes receive it.

**Bridge 1 — [From C source to the Pass Manager](Day-00-0-Foundation-Bridge-01-0-From-C-to-PassManager.md).** Clang AST, CodeGen, `IRBuilder`, and how an in-memory `Module` enters `PassBuilder`.
Deep dives and examples: [CodeGen to PassBuilder](Day-00-0-Foundation-Bridge-01-1-Extra-From-C-to-PassManager-DeepDive.md), [C-to-PassManager examples](Day-00-0-Foundation-Bridge-01-2-Extra-From-C-to-PassManager-Examples.md).

**Bridge 2 — [The in-memory IR that passes actually receive](Day-00-0-Foundation-Bridge-02-0-In-Memory-IR-for-Passes.md).** `Module` -> `Function` -> `BasicBlock` -> `Instruction`, `Value`/`User`/`Constant`, `dyn_cast`, and `DataLayout`.
Deep dives and examples: [Value/User/Use internals](Day-00-0-Foundation-Bridge-02-1-Extra-In-Memory-IR-DeepDive.md), [in-memory IR examples](Day-00-0-Foundation-Bridge-02-2-Extra-In-Memory-IR-Examples.md).

**Bridge 3 — [What shape the IR is in when it reaches optimizations](Day-00-0-Foundation-Bridge-03-0-IR-State-Before-Optimizations.md).** Raw CodeGen IR -> promoted SSA (`SROA`/`Mem2Reg`) -> CGSCC/Inlined -> canonical loops (`LoopSimplify`/`LCSSA`) -> backend lowering.
Deep dives and examples: [pipeline stages](Day-00-0-Foundation-Bridge-03-1-Extra-IR-State-DeepDive.md), [IR state examples](Day-00-0-Foundation-Bridge-03-2-Extra-IR-State-Examples.md).

**Bridge 4 — [Common anatomy of an LLVM optimization pass](Day-00-0-Foundation-Bridge-04-0-Anatomy-of-an-Optimization-Pass.md).** `AnalysisManager` queries, canonicalization vs simplification, worklists, `IRBuilder`/`RAUW`, legality flags (`nsw`, `noundef`), and `PreservedAnalyses`.
Deep dives and examples: [pass execution & legality](Day-00-0-Foundation-Bridge-04-1-Extra-Pass-Anatomy-DeepDive.md), [pass anatomy examples](Day-00-0-Foundation-Bridge-04-2-Extra-Pass-Anatomy-Examples.md).

### Phase 1 — Core IR and early optimizations

**Day 0 — [LLVM infrastructure and the pass manager](Day-00-0-LLVM-Infra-Tutorial.md).** How `opt` and Clang schedule passes, cache analyses, and invalidate them.
Deep dives and examples: [PassManager deep dive](Day-00-1-Extra-PassManager-DeepDive.md), [PassBuilder deep dive](Day-00-2-Extra-PassBuilder-DeepDive.md), [PassManager examples](Day-00-3-Extra-PassManager-Examples.md).

**Day 1 — [Constant folding](Day-01-0-Constant-Folding.md).** Compile-time evaluation through `ConstantFold` and the `IRBuilder` folder.
Deep dives and examples: [ConstantFold deep dive](Day-01-1-Extra-ConstantFold-DeepDive.md), [ConstantFold examples](Day-01-2-Extra-ConstantFold-Examples.md).

**Day 2 — [Instruction combining](Day-02-0-InstCombine.md).** Peephole folds, canonicalization, and `PatternMatch`.
Deep dives and examples: [PatternMatch deep dive](Day-02-1-Extra-PatternMatch-DeepDive.md), [InstCombine deep dive](Day-02-2-Extra-InstCombine-DeepDive.md), [InstCombine examples](Day-02-3-Extra-InstCombine-Examples.md).

**Day 3 — [LLVM IR, basic blocks, and the CFG](Day-03-0-CFG-and-Basic-Blocks.md).** Values, blocks, terminators, phis, and critical edges. Later days assume this.
Deep dives and examples: [IR CFG deep dive](Day-03-1-Extra-IR-CFG-DeepDive.md), [CFG examples](Day-03-2-Extra-CFG-Examples.md).

**Day 4 — [Dominator trees](Day-04-0-Dominator-Trees.md).** Dominance, the DFS-number test, frontiers, and why phis sit where they do.
Deep dives and examples: [Dominators deep dive](Day-04-1-Extra-Dominators-DeepDive.md), [Dominators examples](Day-04-2-Extra-Dominators-Examples.md).

**Day 5 — [Mem2Reg](Day-05-0-Mem2Reg.md).** Promote allocas to SSA with the Cytron algorithm.
Deep dives and examples: [Mem2Reg deep dive](Day-05-1-Extra-Mem2Reg-DeepDive.md), [Mem2Reg examples](Day-05-2-Extra-Mem2Reg-Examples.md).

**Day 6 — [SROA](Day-06-0-SROA.md).** Split aggregate allocas into scalars, then promote them. This is the pass `-O2` actually relies on.
Deep dives and examples: [SROA deep dive](Day-06-1-Extra-SROA-DeepDive.md), [SROA examples](Day-06-2-Extra-SROA-Examples.md).

**Day 7 — [DCE and ADCE](Day-07-0-DCE-and-ADCE.md).** Trivially dead instructions versus control-dependent dead code.
Deep dives and examples: [DCE deep dive](Day-07-1-Extra-DCE-DeepDive.md), [DCE examples](Day-07-2-Extra-DCE-Examples.md).

**Day 8 — [EarlyCSE](Day-08-0-EarlyCSE.md).** Scoped-hash CSE, store forwarding, and why the MemorySSA mode is stronger.
Deep dives and examples: [EarlyCSE deep dive](Day-08-1-Extra-EarlyCSE-DeepDive.md), [EarlyCSE examples](Day-08-2-Extra-EarlyCSE-Examples.md).

**Day 9 — [Reassociate](Day-09-0-Reassociate.md).** Canonicalize associative chains so later CSE and folding can see them.
Deep dives and examples: [Reassociate deep dive](Day-09-1-Extra-Reassociate-DeepDive.md), [Reassociate examples](Day-09-2-Extra-Reassociate-Examples.md).

**Day 10 — [Jump threading](Day-10-0-JumpThreading.md).** Rewire an edge when the branch is already decided on that predecessor.
Deep dives and examples: [JumpThreading deep dive](Day-10-1-Extra-JumpThreading-DeepDive.md), [JumpThreading examples](Day-10-2-Extra-JumpThreading-Examples.md).

### Phase 2 — Scalar optimizations

**Day 11 — [Global value numbering](Day-11-0-GVN.md).** Function-wide CSE, load elimination, and load PRE. NewGVN is the alternative, not the default.
Deep dives and examples: [GVN deep dive](Day-11-1-Extra-GVN-DeepDive.md), [GVN examples](Day-11-2-Extra-GVN-Examples.md).

**Day 12 — [SCCP](Day-12-0-SCCP.md).** The Wegman–Zadeck lattice: constants and unreachable edges together.
Deep dives and examples: [SCCP deep dive](Day-12-1-Extra-SCCP-DeepDive.md), [SCCP examples](Day-12-2-Extra-SCCP-Examples.md).

**Day 13 — [BDCE](Day-13-0-BDCE.md).** Delete instructions whose demanded bits are all dead.
Deep dives and examples: [BDCE deep dive](Day-13-1-Extra-BDCE-DeepDive.md), [BDCE examples](Day-13-2-Extra-BDCE-Examples.md).

**Day 14 — [Correlated value propagation](Day-14-0-CVP.md).** LazyValueInfo ranges from dominating branches, applied to compares and switches.
Deep dives and examples: [CVP deep dive](Day-14-1-Extra-CVP-DeepDive.md), [CVP examples](Day-14-2-Extra-CVP-Examples.md).

**Day 15 — [Tail call elimination](Day-15-0-TailCallElim.md).** Tail recursion rewritten as a loop, and `tail` markers. Distinct from a backend sibling call.
Deep dives and examples: [TailCallElim deep dive](Day-15-1-Extra-TailCallElim-DeepDive.md), [TailCallElim examples](Day-15-2-Extra-TailCallElim-Examples.md).

**Day 16 — [Branch weights](Day-16-0-BranchWeights.md).** `!prof`, `llvm.expect`, and `BranchProbabilityInfo`.
Deep dives and examples: [BranchWeights deep dive](Day-16-1-Extra-BranchWeights-DeepDive.md), [BranchWeights examples](Day-16-2-Extra-BranchWeights-Examples.md).

**Day 17 — [Sink](Day-17-0-Sink.md).** Move an instruction into the successor that actually uses it.
Deep dives and examples: [Sink deep dive](Day-17-1-Extra-Sink-DeepDive.md), [Sink examples](Day-17-2-Extra-Sink-Examples.md).

**Day 18 — [SimplifyCFG](Day-18-0-SimplifyCFG.md).** Merge blocks, fold branches to selects, turn switches into lookup tables.
Deep dives and examples: [SimplifyCFG deep dive](Day-18-1-Extra-SimplifyCFG-DeepDive.md), [SimplifyCFG examples](Day-18-2-Extra-SimplifyCFG-Examples.md).

**Day 19 — [Constraint elimination](Day-19-0-ConstraintElimination.md).** Prove a later compare from dominating inequalities. This is how redundant bounds checks disappear.
Deep dives and examples: [ConstraintElimination deep dive](Day-19-1-Extra-ConstraintElimination-DeepDive.md), [ConstraintElimination examples](Day-19-2-Extra-ConstraintElimination-Examples.md).

**Day 20 — [Div/rem pairs](Day-20-0-DivRemPairs.md).** One divide instead of two, without breaking the poison rules.
Deep dives and examples: [DivRemPairs deep dive](Day-20-1-Extra-DivRemPairs-DeepDive.md), [DivRemPairs examples](Day-20-2-Extra-DivRemPairs-Examples.md).

### Phase 3 — Loops

**Day 21 — [Loop simplify](Day-21-0-LoopSimplify.md).** Preheaders, dedicated exits, and a single latch.
Deep dives and examples: [LoopSimplify deep dive](Day-21-1-Extra-LoopSimplify-DeepDive.md), [LoopSimplify examples](Day-21-2-Extra-LoopSimplify-Examples.md).

**Day 22 — [LCSSA](Day-22-0-LCSSA.md).** A value that escapes a loop leaves through a phi at the exit.
Deep dives and examples: [LCSSA deep dive](Day-22-1-Extra-LCSSA-DeepDive.md), [LCSSA examples](Day-22-2-Extra-LCSSA-Examples.md).

**Day 23 — [LICM](Day-23-0-LICM.md).** Hoist loop-invariant code, sink, and promote must-alias memory.
Deep dives and examples: [LICM deep dive](Day-23-1-Extra-LICM-DeepDive.md), [LICM examples](Day-23-2-Extra-LICM-Examples.md).

**Day 24 — [Loop unroll](Day-24-0-LoopUnroll.md).** Full unroll, runtime unroll, remainder loops, and peeling.
Deep dives and examples: [LoopUnroll deep dive](Day-24-1-Extra-LoopUnroll-DeepDive.md), [LoopUnroll examples](Day-24-2-Extra-LoopUnroll-Examples.md).

**Day 25 — [Loop deletion](Day-25-0-LoopDeletion.md).** Erase a finite, side-effect-free loop. Infinite loops are a `mustprogress` question.
Deep dives and examples: [LoopDeletion deep dive](Day-25-1-Extra-LoopDeletion-DeepDive.md), [LoopDeletion examples](Day-25-2-Extra-LoopDeletion-Examples.md).

**Day 26 — [Loop rotate](Day-26-0-LoopRotate.md).** Turn a while-loop into a guarded do-while so LICM has a place to hoist into.
Deep dives and examples: [LoopRotate deep dive](Day-26-1-Extra-LoopRotate-DeepDive.md), [LoopRotate examples](Day-26-2-Extra-LoopRotate-Examples.md).

**Day 27 — [Loop idiom recognition](Day-27-0-LoopIdiom.md).** A byte-clearing loop becomes `llvm.memset`.
Deep dives and examples: [LoopIdiom deep dive](Day-27-1-Extra-LoopIdiom-DeepDive.md), [LoopIdiom examples](Day-27-2-Extra-LoopIdiom-Examples.md).

**Day 28 — [Simple loop unswitch](Day-28-0-SimpleLoopUnswitch.md).** Hoist an invariant branch by cloning the loop, freezing the condition when it may be poison.
Deep dives and examples: [SimpleLoopUnswitch deep dive](Day-28-1-Extra-SimpleLoopUnswitch-DeepDive.md), [SimpleLoopUnswitch examples](Day-28-2-Extra-SimpleLoopUnswitch-Examples.md).

**Day 29 — [IndVarSimplify](Day-29-0-IndVarSimplify.md).** Canonical induction variables and linear-function test replacement.
Deep dives and examples: [IndVarSimplify deep dive](Day-29-1-Extra-IndVarSimplify-DeepDive.md), [IndVarSimplify examples](Day-29-2-Extra-IndVarSimplify-Examples.md).

**Day 30 — [Loop interchange](Day-30-0-LoopInterchange.md).** Swap nested loops when dependence and cache behavior allow it.
Deep dives and examples: [LoopInterchange deep dive](Day-30-1-Extra-LoopInterchange-DeepDive.md), [LoopInterchange examples](Day-30-2-Extra-LoopInterchange-Examples.md).

### Phase 4 — Analyses and memory

**Day 31 — [BasicAA](Day-31-0-BasicAA.md).** `NoAlias`, `MustAlias`, `PartialAlias`, and how GEPs are decomposed.
Deep dives and examples: [BasicAA deep dive](Day-31-1-Extra-BasicAA-DeepDive.md), [BasicAA examples](Day-31-2-Extra-BasicAA-Examples.md).

**Day 32 — [Type-based alias analysis](Day-32-0-TBAA.md).** Clang's `!tbaa` metadata and the C strict-aliasing contract.
Deep dives and examples: [TBAA deep dive](Day-32-1-Extra-TBAA-DeepDive.md), [TBAA examples](Day-32-2-Extra-TBAA-Examples.md).

**Day 33 — [Memory dependence](Day-33-0-MemoryDependence.md).** The legacy MemDep analysis, and why most clients moved to MemorySSA.
Deep dives and examples: [MemoryDependence deep dive](Day-33-1-Extra-MemoryDependence-DeepDive.md), [MemoryDependence examples](Day-33-2-Extra-MemoryDependence-Examples.md).

**Day 34 — [Scalar evolution](Day-34-0-SCEV.md).** Add recurrences: `{start,+,step}<loop>`.
Deep dives and examples: [SCEV deep dive](Day-34-1-Extra-SCEV-DeepDive.md), [SCEV examples](Day-34-2-Extra-SCEV-Examples.md).

**Day 35 — [Trip counts](Day-35-0-SCEV-TripCount.md).** Backedge-taken count versus trip count, including predicated counts.
Deep dives and examples: [TripCount deep dive](Day-35-1-Extra-TripCount-DeepDive.md), [TripCount examples](Day-35-2-Extra-TripCount-Examples.md).

**Day 36 — [Dependence analysis](Day-36-0-DependenceAnalysis.md).** Direction vectors, and LoopAccessAnalysis as the vectorizer's practical client.
Deep dives and examples: [DependenceAnalysis deep dive](Day-36-1-Extra-DependenceAnalysis-DeepDive.md), [DependenceAnalysis examples](Day-36-2-Extra-DependenceAnalysis-Examples.md).

**Day 37 — [MemorySSA](Day-37-0-MemorySSA.md).** `MemoryDef`, `MemoryUse`, `MemoryPhi`, and clobber queries.
Deep dives and examples: [MemorySSA deep dive](Day-37-1-Extra-MemorySSA-DeepDive.md), [MemorySSA examples](Day-37-2-Extra-MemorySSA-Examples.md).

**Day 38 — [Demanded bits](Day-38-0-DemandedBits.md).** Which bits of an integer its users actually consume.
Deep dives and examples: [DemandedBits deep dive](Day-38-1-Extra-DemandedBits-DeepDive.md), [DemandedBits examples](Day-38-2-Extra-DemandedBits-Examples.md).

**Day 39 — [TargetLibraryInfo](Day-39-0-TargetLibraryInfo.md).** Recognizing `strlen`, `memcpy`, and vector math libraries.
Deep dives and examples: [TLI deep dive](Day-39-1-Extra-TLI-DeepDive.md), [TLI examples](Day-39-2-Extra-TLI-Examples.md).

**Day 40 — [TargetTransformInfo](Day-40-0-TTI.md).** The cost model, and why `opt` without a CPU disagrees with `clang -O3`.
Deep dives and examples: [TTI deep dive](Day-40-1-Extra-TTI-DeepDive.md), [TTI examples](Day-40-2-Extra-TTI-Examples.md).

### Phase 5 — Interprocedural optimization

**Day 41 — [Call graphs and the CGSCC pass manager](Day-41-0-CallGraph.md).** `LazyCallGraph`, SCCs, and why the inliner is not a function pass.
Deep dives and examples: [CallGraph deep dive](Day-41-1-Extra-CallGraph-DeepDive.md), [CallGraph examples](Day-41-2-Extra-CallGraph-Examples.md).

**Day 42 — [The inliner](Day-42-0-Inliner.md).** Cost, threshold, `alwaysinline`, and `InlineFunction`.
Deep dives and examples: [Inliner deep dive](Day-42-1-Extra-Inliner-DeepDive.md), [Inliner examples](Day-42-2-Extra-Inliner-Examples.md).

**Day 43 — [IPSCCP](Day-43-0-IPSCCP.md).** Constants across calls. Function specialization is the neighboring pass, not this one.
Deep dives and examples: [IPSCCP deep dive](Day-43-1-Extra-IPSCCP-DeepDive.md), [IPSCCP examples](Day-43-2-Extra-IPSCCP-Examples.md).

**Day 44 — [Dead argument elimination](Day-44-0-DeadArgElim.md).** Drop unused arguments on internal functions.
Deep dives and examples: [DeadArgElim deep dive](Day-44-1-Extra-DeadArgElim-DeepDive.md), [DeadArgElim examples](Day-44-2-Extra-DeadArgElim-Examples.md).

**Day 45 — [Argument promotion](Day-45-0-ArgumentPromotion.md).** Pass loaded scalars instead of a pointer the callee only reads.
Deep dives and examples: [ArgumentPromotion deep dive](Day-45-1-Extra-ArgumentPromotion-DeepDive.md), [ArgumentPromotion examples](Day-45-2-Extra-ArgumentPromotion-Examples.md).

**Day 46 — [GlobalDCE](Day-46-0-GlobalDCE.md).** Mark-and-sweep from externally visible roots.
Deep dives and examples: [GlobalDCE deep dive](Day-46-1-Extra-GlobalDCE-DeepDive.md), [GlobalDCE examples](Day-46-2-Extra-GlobalDCE-Examples.md).

**Day 47 — [GlobalOpt](Day-47-0-GlobalOpt.md).** Localize globals, evaluate static constructors, shrink storage.
Deep dives and examples: [GlobalOpt deep dive](Day-47-1-Extra-GlobalOpt-DeepDive.md), [GlobalOpt examples](Day-47-2-Extra-GlobalOpt-Examples.md).

**Day 48 — [Attributor and function attributes](Day-48-0-Attributor.md).** The fixpoint behind `nonnull`, `readonly`, and `willreturn`. The default pipeline also uses the lighter `function-attrs` pass.
Deep dives and examples: [Attributor deep dive](Day-48-1-Extra-Attributor-DeepDive.md), [Attributor examples](Day-48-2-Extra-Attributor-Examples.md).

**Day 49 — [Linkage and internalization](Day-49-0-Linkage-and-Internalize.md).** When IPO may change a signature: `internal`, `available_externally`, and the Internalize pass.
Deep dives and examples: [Linkage deep dive](Day-49-1-Extra-Linkage-DeepDive.md), [Linkage examples](Day-49-2-Extra-Linkage-Examples.md).

**Day 50 — [OpenMPOpt](Day-50-0-OpenMPOpt.md).** What Clang's OpenMP outlining looks like in IR, and which runtime calls fold.
Deep dives and examples: [OpenMPOpt deep dive](Day-50-1-Extra-OpenMPOpt-DeepDive.md), [OpenMPOpt examples](Day-50-2-Extra-OpenMPOpt-Examples.md).

### Phase 6 — Vectorization

**Day 51 — [Loop vectorizer legality](Day-51-0-LV-Legality.md).** Dependences, reductions, and runtime pointer checks.
Deep dives and examples: [LV Legality deep dive](Day-51-1-Extra-LV-Legality-DeepDive.md), [LV Legality examples](Day-51-2-Extra-LV-Legality-Examples.md).

**Day 52 — [Loop vectorizer cost model](Day-52-0-LV-CostModel.md).** Vectorization factor, interleave factor, epilogue vectorization, and tail folding.
Deep dives and examples: [LV Cost deep dive](Day-52-1-Extra-LV-Cost-DeepDive.md), [LV Cost examples](Day-52-2-Extra-LV-Cost-Examples.md).

**Day 53 — [VPlan](Day-53-0-VPlan.md).** The explicit plan the vectorizer costs and then executes.
Deep dives and examples: [VPlan deep dive](Day-53-1-Extra-VPlan-DeepDive.md), [VPlan examples](Day-53-2-Extra-VPlan-Examples.md).

**Day 54 — [SLP vectorizer](Day-54-0-SLP.md).** Vectorize straight-line code, not only loops.
Deep dives and examples: [SLP deep dive](Day-54-1-Extra-SLP-DeepDive.md), [SLP examples](Day-54-2-Extra-SLP-Examples.md).

**Day 55 — [Load-store vectorizer](Day-55-0-LoadStoreVectorizer.md).** Merge consecutive memory operations into one wide access.
Deep dives and examples: [LSV deep dive](Day-55-1-Extra-LSV-DeepDive.md), [LSV examples](Day-55-2-Extra-LSV-Examples.md).

**Day 56 — [VectorCombine](Day-56-0-VectorCombine.md).** Peepholes on shuffles, extracts, and inserts, gated by TTI.
Deep dives and examples: [VectorCombine deep dive](Day-56-1-Extra-VectorCombine-DeepDive.md), [VectorCombine examples](Day-56-2-Extra-VectorCombine-Examples.md).

**Day 57 — [Vector predication](Day-57-0-VectorPredication.md).** `llvm.vp.*` intrinsics, masks, and explicit vector length.
Deep dives and examples: [VP deep dive](Day-57-1-Extra-VP-DeepDive.md), [VP examples](Day-57-2-Extra-VP-Examples.md).

**Day 58 — [Interleaved access](Day-58-0-InterleavedAccess.md).** Strided groups formed in the vectorizer and lowered to target `ldN` operations.
Deep dives and examples: [Interleaved deep dive](Day-58-1-Extra-Interleaved-DeepDive.md), [Interleaved examples](Day-58-2-Extra-Interleaved-Examples.md).

**Day 59 — [Vector legalization](Day-59-0-LegalizeVectorOps.md).** Widen, split, promote, or scalarize types the target does not support.
Deep dives and examples: [LegalizeVectorOps deep dive](Day-59-1-Extra-LegalizeVectorOps-DeepDive.md), [LegalizeVectorOps examples](Day-59-2-Extra-LegalizeVectorOps-Examples.md).

**Day 60 — [Matrix intrinsics](Day-60-0-MatrixIntrinsics.md).** `llvm.matrix.multiply` and its lowering pass.
Deep dives and examples: [Matrix deep dive](Day-60-1-Extra-Matrix-DeepDive.md), [Matrix examples](Day-60-2-Extra-Matrix-Examples.md).

### Phase 7 — SelectionDAG and GlobalISel

**Day 61 — [SelectionDAG introduction](Day-61-0-SelectionDAG.md).** Per-block DAGs, chain edges, glue, and `getNode` CSE.
Deep dives and examples: [SelectionDAG deep dive](Day-61-1-Extra-SelectionDAG-DeepDive.md), [SelectionDAG examples](Day-61-2-Extra-SelectionDAG-Examples.md).

**Day 62 — [Legalize types](Day-62-0-LegalizeTypes.md).** `i64` on a 32-bit target, soft floats, and illegal vectors.
Deep dives and examples: [LegalizeTypes deep dive](Day-62-1-Extra-LegalizeTypes-DeepDive.md), [LegalizeTypes examples](Day-62-2-Extra-LegalizeTypes-Examples.md).

**Day 63 — [Legalize operations](Day-63-0-LegalizeDAG.md).** Expand, custom-lower, or libcall an operation the target lacks.
Deep dives and examples: [LegalizeDAG deep dive](Day-63-1-Extra-LegalizeDAG-DeepDive.md), [LegalizeDAG examples](Day-63-2-Extra-LegalizeDAG-Examples.md).

**Day 64 — [DAG combine](Day-64-0-DAGCombiner.md).** Peepholes on SelectionDAG nodes, run before and after legalization.
Deep dives and examples: [DAGCombiner deep dive](Day-64-1-Extra-DAGCombiner-DeepDive.md), [DAGCombiner examples](Day-64-2-Extra-DAGCombiner-Examples.md).

**Day 65 — [Instruction selection](Day-65-0-ISel.md).** TableGen patterns become a matcher. An `add` becomes `ADD32rr`.
Deep dives and examples: [ISel deep dive](Day-65-1-Extra-ISel-DeepDive.md), [ISel examples](Day-65-2-Extra-ISel-Examples.md).

**Day 66 — [FastISel](Day-66-0-FastISel.md).** The `-O0` selector. It falls back to SelectionDAG when it cannot lower an instruction.
Deep dives and examples: [FastISel deep dive](Day-66-1-Extra-FastISel-DeepDive.md), [FastISel examples](Day-66-2-Extra-FastISel-Examples.md).

**Day 67 — [GlobalISel overview](Day-67-0-GlobalISel.md).** IRTranslator, Legalizer, RegBankSelect, InstructionSelect.
Deep dives and examples: [GlobalISel deep dive](Day-67-1-Extra-GlobalISel-DeepDive.md), [GlobalISel examples](Day-67-2-Extra-GlobalISel-Examples.md).

**Day 68 — [IRTranslator](Day-68-0-IRTranslator.md).** LLVM values become generic virtual registers and `G_*` opcodes.
Deep dives and examples: [IRTranslator deep dive](Day-68-1-Extra-IRTranslator-DeepDive.md), [IRTranslator examples](Day-68-2-Extra-IRTranslator-Examples.md).

**Day 69 — [Machine IR](Day-69-0-MIR.md).** `MachineInstr`, virtual registers, and how to print them.
Deep dives and examples: [MIR deep dive](Day-69-1-Extra-MIR-DeepDive.md), [MIR examples](Day-69-2-Extra-MIR-Examples.md).

**Day 70 — [Two-address instructions](Day-70-0-TwoAddress.md).** Tie a destructive x86 `add` so the coalescer can delete the extra copy.
Deep dives and examples: [TwoAddress deep dive](Day-70-1-Extra-TwoAddress-DeepDive.md), [TwoAddress examples](Day-70-2-Extra-TwoAddress-Examples.md).

### Phase 8 — Machine passes and emission

**Day 71 — [Greedy register allocation](Day-71-0-RegAllocGreedy.md).** Split, spill, and evict. `RegAllocFast` is the `-O0` allocator.
Deep dives and examples: [RegAlloc deep dive](Day-71-1-Extra-RegAlloc-DeepDive.md), [RegAlloc examples](Day-71-2-Extra-RegAlloc-Examples.md).

**Day 72 — [Live intervals](Day-72-0-LiveIntervals.md).** Slot indexes, live segments, and value numbers.
Deep dives and examples: [LiveIntervals deep dive](Day-72-1-Extra-LiveIntervals-DeepDive.md), [LiveIntervals examples](Day-72-2-Extra-LiveIntervals-Examples.md).

**Day 73 — [Register coalescing](Day-73-0-RegisterCoalescer.md).** Delete copies by merging live ranges that do not interfere.
Deep dives and examples: [Coalescer deep dive](Day-73-1-Extra-Coalescer-DeepDive.md), [Coalescer examples](Day-73-2-Extra-Coalescer-Examples.md).

**Day 74 — [Machine scheduling](Day-74-0-MachineScheduler.md).** The pre-RA scheduler. It is not the old SelectionDAG scheduler.
Deep dives and examples: [MachineScheduler deep dive](Day-74-1-Extra-MachineScheduler-DeepDive.md), [MachineScheduler examples](Day-74-2-Extra-MachineScheduler-Examples.md).

**Day 75 — [Prologue and epilogue](Day-75-0-PrologEpilog.md).** Frame setup, frame-index elimination, the red zone, and shrink-wrapping.
Deep dives and examples: [PEI deep dive](Day-75-1-Extra-PEI-DeepDive.md), [PEI examples](Day-75-2-Extra-PEI-Examples.md).

**Day 76 — [Machine LICM and MachineCSE](Day-76-0-MachineLICM-CSE.md).** The same ideas as EarlyCSE and LICM, applied to `MachineInstr`s.
Deep dives and examples: [MachineLICM deep dive](Day-76-1-Extra-MachineLICM-DeepDive.md), [MachineLICM examples](Day-76-2-Extra-MachineLICM-Examples.md).

**Day 77 — [Branch folding](Day-77-0-BranchFolding.md).** Tail merging, and turning a branch into a fallthrough.
Deep dives and examples: [BranchFolding deep dive](Day-77-1-Extra-BranchFolding-DeepDive.md), [BranchFolding examples](Day-77-2-Extra-BranchFolding-Examples.md).

**Day 78 — [Machine block placement](Day-78-0-MachineBlockPlacement.md).** Order blocks so the likely path falls through.
Deep dives and examples: [BlockPlacement deep dive](Day-78-1-Extra-BlockPlacement-DeepDive.md), [BlockPlacement examples](Day-78-2-Extra-BlockPlacement-Examples.md).

**Day 79 — [Post-RA scheduling](Day-79-0-PostRASched.md).** Both the legacy list scheduler and MachineScheduler's post-RA mode. Anti-dependencies are real once registers are assigned.
Deep dives and examples: [PostRA deep dive](Day-79-1-Extra-PostRA-DeepDive.md), [PostRA examples](Day-79-2-Extra-PostRA-Examples.md).

**Day 80 — [The MC layer](Day-80-0-MCLayer.md).** AsmPrinter, `MCInst`, object-file emission, and `llvm-mc`.
Deep dives and examples: [MC deep dive](Day-80-1-Extra-MC-DeepDive.md), [MC examples](Day-80-2-Extra-MC-Examples.md).

### Phase 9 — LTO, PGO, and post-link

**Day 81 — [Link-time optimization](Day-81-0-LTO.md).** Merge bitcode, internalize, optimize, and code-generate. This is `clang -flto`.
Deep dives and examples: [LTO deep dive](Day-81-1-Extra-LTO-DeepDive.md), [LTO examples](Day-81-2-Extra-LTO-Examples.md).

**Day 82 — [ThinLTO summaries](Day-82-0-ThinLTO-Summaries.md).** The lossy index: call edges, sizes, and liveness. It is not a copy of the IR.
Deep dives and examples: [Summary deep dive](Day-82-1-Extra-Summary-DeepDive.md), [Summary examples](Day-82-2-Extra-Summary-Examples.md).

**Day 83 — [ThinLTO importing](Day-83-0-ThinLTO-Import.md).** Bring a callee in as `available_externally`, then let the inliner see it.
Deep dives and examples: [FunctionImport deep dive](Day-83-1-Extra-FunctionImport-DeepDive.md), [FunctionImport examples](Day-83-2-Extra-FunctionImport-Examples.md).

**Day 84 — [PGO instrumentation](Day-84-0-PGO-Instrumentation.md).** IR instrumentation versus Clang's frontend instrumentation. Counters come from a spanning tree of CFG edges.
Deep dives and examples: [PGO Instr deep dive](Day-84-1-Extra-PGO-Instr-DeepDive.md), [PGO Instr examples](Day-84-2-Extra-PGO-Instr-Examples.md).

**Day 85 — [PGO use](Day-85-0-PGO-Use.md).** Function entry counts and branch weights, and which passes consume them.
Deep dives and examples: [PGO Use deep dive](Day-85-1-Extra-PGO-Use-DeepDive.md), [PGO Use examples](Day-85-2-Extra-PGO-Use-Examples.md).

**Day 86 — [Sample PGO](Day-86-0-SamplePGO.md).** Profiles from `perf`, mapped with pseudo-probes. The binary itself is not instrumented.
Deep dives and examples: [SampleProfile deep dive](Day-86-1-Extra-SampleProfile-DeepDive.md), [SamplePGO examples](Day-86-2-Extra-SamplePGO-Examples.md).

**Day 87 — [Context-sensitive PGO](Day-87-0-CSPGO.md).** Instrumentation CS-PGO and context-sensitive sample PGO. They are different pipelines.
Deep dives and examples: [CSPGO deep dive](Day-87-1-Extra-CSPGO-DeepDive.md), [CSPGO examples](Day-87-2-Extra-CSPGO-Examples.md).

**Day 88 — [BOLT](Day-88-0-BOLT.md).** Reorder functions and blocks in the linked binary. This is post-link, not another IR pass.
Deep dives and examples: [BOLT deep dive](Day-88-1-Extra-BOLT-DeepDive.md), [BOLT examples](Day-88-2-Extra-BOLT-Examples.md).

**Day 89 — [Whole-program devirtualization](Day-89-0-WPD.md).** A virtual call becomes a direct call when LTO can see every implementation.
Deep dives and examples: [WPD deep dive](Day-89-1-Extra-WPD-DeepDive.md), [WPD examples](Day-89-2-Extra-WPD-Examples.md).

**Day 90 — [Control-flow integrity](Day-90-0-CFI.md).** `-fsanitize=cfi`, type tests, and `LowerTypeTests`. Cross-DSO CFI is this day, not the inliner.
Deep dives and examples: [CFI deep dive](Day-90-1-Extra-CFI-DeepDive.md), [CFI examples](Day-90-2-Extra-CFI-Examples.md).

### Phase 10 — Testing, Clang, backends, and MLIR

**Day 91 — [lit and FileCheck](Day-91-0-LLVM-Testing.md).** How a one-file IR test locks a transform in place. The pass manager was Day 0.
Deep dives and examples: [FileCheck deep dive](Day-91-1-Extra-FileCheck-DeepDive.md), [Testing examples](Day-91-2-Extra-Testing-Examples.md).

**Day 92 — [Clang CodeGen](Day-92-0-Clang-CodeGen.md).** From the AST to LLVM IR: allocas, ABI lowering, and virtual calls.
Deep dives and examples: [Clang CodeGen deep dive](Day-92-1-Extra-Clang-CodeGen-DeepDive.md), [Clang CodeGen examples](Day-92-2-Extra-Clang-CodeGen-Examples.md).

**Day 93 — [An out-of-tree pass](Day-93-0-OutOfTreePass.md).** A pass plugin loaded with `opt -load-pass-plugin`. The upstream template is the Bye example.
Deep dives and examples: [PassPlugin deep dive](Day-93-1-Extra-PassPlugin-DeepDive.md), [PassPlugin examples](Day-93-2-Extra-PassPlugin-Examples.md).

**Day 94 — [TableGen](Day-94-0-TableGen.md).** Classes, defs, dags, and why the `.inc` files are generated.
Deep dives and examples: [TableGen deep dive](Day-94-1-Extra-TableGen-DeepDive.md), [TableGen examples](Day-94-2-Extra-TableGen-Examples.md).

**Day 95 — [Reading instruction definitions](Day-95-0-InstrInfo-TD.md).** From `addl` in the assembly back to the TableGen record that selected it.
Deep dives and examples: [X86InstrInfo deep dive](Day-95-1-Extra-X86InstrInfo-DeepDive.md), [InstrInfo examples](Day-95-2-Extra-InstrInfo-Examples.md).

**Day 96 — [Sanitizers](Day-96-0-Sanitizers.md).** ASan's shadow memory, TSan's happens-before relation, and UBSan as a neighbor.
Deep dives and examples: [ASan deep dive](Day-96-1-Extra-ASan-DeepDive.md), [Sanitizer examples](Day-96-2-Extra-Sanitizer-Examples.md).

**Day 97 — [ORC JIT](Day-97-0-ORC-JIT.md).** `LLJIT`, JIT dylibs, and compilation that happens when a symbol is looked up.
Deep dives and examples: [ORC deep dive](Day-97-1-Extra-ORC-DeepDive.md), [ORC examples](Day-97-2-Extra-ORC-Examples.md).

**Day 98 — [Debug info and DWARF](Day-98-0-DebugInfo.md).** `dbg.value`, location lists, and why a variable is `<optimized out>`.
Deep dives and examples: [DWARF deep dive](Day-98-1-Extra-DWARF-DeepDive.md), [DebugInfo examples](Day-98-2-Extra-DebugInfo-Examples.md).

**Day 99 — [MLIR](Day-99-0-MLIR.md).** Dialects and regions, lowered until `mlir-translate` emits LLVM IR.
Deep dives and examples: [MLIR deep dive](Day-99-1-Extra-MLIR-DeepDive.md), [MLIR examples](Day-99-2-Extra-MLIR-Examples.md).

**Day 100 — [The full pipeline](Day-100-0-Full-Pipeline.md).** One function from C to an object file, then a capstone you can finish in a day.
Deep dives and examples: [Kaleidoscope deep dive](Day-100-1-Extra-Kaleidoscope-DeepDive.md), [Capstone examples](Day-100-2-Extra-Capstone-Examples.md).

### Phase 11 — Semantics and passes the first hundred only touched

These days continue the same three-file shape. Each lesson opens with a diagram of the transform.

**Day 101 — [Poison, undef, and freeze](Day-101-0-Poison-and-Freeze.md).** Why `nsw` does not wrap, when a branch on poison is undefined, and what `freeze` and `noundef` stop.
Deep dives and examples: [Poison deep dive](Day-101-1-Extra-Poison-DeepDive.md), [Poison examples](Day-101-2-Extra-Poison-Examples.md).

**Day 102 — [GEP and DataLayout](Day-102-0-GEP-and-DataLayout.md).** How `getelementptr` computes an address, what `inbounds` means, and where padding comes from.
Deep dives and examples: [GEP deep dive](Day-102-1-Extra-GEP-DeepDive.md), [GEP examples](Day-102-2-Extra-GEP-Examples.md).

**Day 103 — [Atomics and the memory model](Day-103-0-Atomics.md).** Orderings, fences, and why a non-atomic race is undefined rather than "a bit racy."
Deep dives and examples: [Atomics deep dive](Day-103-1-Extra-Atomics-DeepDive.md), [Atomics examples](Day-103-2-Extra-Atomics-Examples.md).

**Day 104 — [Exception-handling IR](Day-104-0-ExceptionHandling.md).** `invoke`, landing pads, and the personality function. Itanium and Windows funclets are not the same mechanism.
Deep dives and examples: [EH deep dive](Day-104-1-Extra-EH-DeepDive.md), [EH examples](Day-104-2-Extra-EH-Examples.md).

**Day 105 — [Coroutines](Day-105-0-Coroutines.md).** `llvm.coro.*`, CoroSplit's frame, and CoroElide when the coroutine does not escape.
Deep dives and examples: [Coro deep dive](Day-105-1-Extra-Coro-DeepDive.md), [Coro examples](Day-105-2-Extra-Coro-Examples.md).

**Day 106 — [Dead store elimination](Day-106-0-DSE.md).** A store killed by a later store of the same bytes, using MemorySSA.
Deep dives and examples: [DSE deep dive](Day-106-1-Extra-DSE-DeepDive.md), [DSE examples](Day-106-2-Extra-DSE-Examples.md).

**Day 107 — [MemCpyOpt](Day-107-0-MemCpyOpt.md).** Load/store pairs become `llvm.memcpy`. The implementation file is `MemCpyOptimizer.cpp`.
Deep dives and examples: [MemCpyOpt deep dive](Day-107-1-Extra-MemCpyOpt-DeepDive.md), [MemCpyOpt examples](Day-107-2-Extra-MemCpyOpt-Examples.md).

**Day 108 — [LoopAccessAnalysis](Day-108-0-LoopAccessAnalysis.md).** The memory-legality oracle the vectorizer, loop versioning, and loop-load elimination share.
Deep dives and examples: [LAA deep dive](Day-108-1-Extra-LAA-DeepDive.md), [LAA examples](Day-108-2-Extra-LAA-Examples.md).

**Day 109 — [Loop predication and IRCE](Day-109-0-LoopPredication-IRCE.md).** Two different passes: one hoists a check, the other splits the loop into pre, main, and post.
Deep dives and examples: [IRCE deep dive](Day-109-1-Extra-IRCE-DeepDive.md), [IRCE examples](Day-109-2-Extra-IRCE-Examples.md).

**Day 110 — [Specialization and splitting](Day-110-0-Specialization-and-Splitting.md).** Function specialization, the partial inliner, and hot-cold splitting.
Deep dives and examples: [Specialization deep dive](Day-110-1-Extra-Specialization-DeepDive.md), [Specialization examples](Day-110-2-Extra-Specialization-Examples.md).

**Day 111 — [CodeGenPrepare](Day-111-0-CodeGenPrepare.md).** Sinking address math next to the load so instruction selection can fold it.
Deep dives and examples: [CGP deep dive](Day-111-1-Extra-CGP-DeepDive.md), [CGP examples](Day-111-2-Extra-CGP-Examples.md).

**Day 112 — [AtomicExpand](Day-112-0-AtomicExpand.md).** How an `atomicrmw` becomes a compare-exchange loop or an LL/SC loop.
Deep dives and examples: [AtomicExpand deep dive](Day-112-1-Extra-AtomicExpand-DeepDive.md), [AtomicExpand examples](Day-112-2-Extra-AtomicExpand-Examples.md).

**Day 113 — [Assumes, metadata, and bundles](Day-113-0-Assumes-and-Metadata.md).** `llvm.assume`, operand bundles, and metadata that a pass is allowed to drop.
Deep dives and examples: [Assume deep dive](Day-113-1-Extra-Assume-DeepDive.md), [Assume examples](Day-113-2-Extra-Assume-Examples.md).

**Day 114 — [Bitcode](Day-114-0-Bitcode.md).** What `llvm-as` writes, and why a ThinLTO summary is a block inside that file.
Deep dives and examples: [Bitcode deep dive](Day-114-1-Extra-Bitcode-DeepDive.md), [Bitcode examples](Day-114-2-Extra-Bitcode-Examples.md).

**Day 115 — [Remarks and statistics](Day-115-0-Remarks.md).** `-Rpass-missed`, optimization records, and `-stats`.
Deep dives and examples: [Remarks deep dive](Day-115-1-Extra-Remarks-DeepDive.md), [Remarks examples](Day-115-2-Extra-Remarks-Examples.md).

**Day 116 — [LLD and the LTO handoff](Day-116-0-LLD.md).** The linker resolves symbols, then asks LLVM to compile bitcode. It is not an IR pass.
Deep dives and examples: [LLD deep dive](Day-116-1-Extra-LLD-DeepDive.md), [LLD examples](Day-116-2-Extra-LLD-Examples.md).

**Day 117 — [Distribute, fuse, unroll-and-jam](Day-117-0-LoopDistribute-Fuse.md).** Three loop-nest transforms that legality checks must approve separately.
Deep dives and examples: [LoopDistribute deep dive](Day-117-1-Extra-LoopDistribute-DeepDive.md), [LoopDistribute examples](Day-117-2-Extra-LoopDistribute-Examples.md).

**Day 118 — [MemorySanitizer](Day-118-0-MSan.md).** Shadow memory for uninitialized bits, and why mixing instrumented and uninstrumented code lies.
Deep dives and examples: [MSan deep dive](Day-118-1-Extra-MSan-DeepDive.md), [MSan examples](Day-118-2-Extra-MSan-Examples.md).

**Day 119 — [MLIR bufferization](Day-119-0-MLIR-Bufferization.md).** One-shot bufferize: tensor values become memrefs, and copies appear only where an update cannot happen in place.
Deep dives and examples: [Bufferization deep dive](Day-119-1-Extra-Bufferization-DeepDive.md), [Bufferization examples](Day-119-2-Extra-Bufferization-Examples.md).

**Day 120 — [Sending a patch](Day-120-0-Upstream-a-Patch.md).** A lit test, `update_test_checks.py`, and a GitHub pull request. Phabricator is retired.
Deep dives and examples: [Review deep dive](Day-120-1-Extra-Review-DeepDive.md), [Patch examples](Day-120-2-Extra-Patch-Examples.md).

## A shorter path

The hundred days are the full path. For a working picture first, do these and follow the cross-links when a term is unfamiliar:

1. Foundations 1–8, then Days 0, 3, 4, 5, 6, and 101 — how to read IR, then dominance, SSA, and poison.
2. Days 2, 8, 11, and 18 — the scalar pipeline you will read most often.
3. Days 21, 23, and 34 — loops and ScalarEvolution.
4. Days 42 and 49 — inlining and linkage.
5. Days 61, 65, and 71 — from a SelectionDAG to a register.
6. Days 91 and 93 — a regression test and a pass of your own.

Day 100 is the check: take one function and name the pass responsible for each change you care about.

## Upstream

- Repository: [github.com/llvm/llvm-project](https://github.com/llvm/llvm-project)
- Language reference: [llvm.org/docs/LangRef.html](https://llvm.org/docs/LangRef.html)
- New pass manager: [llvm.org/docs/NewPassManager.html](https://llvm.org/docs/NewPassManager.html)
- Code generation: [llvm.org/docs/CodeGenerator.html](https://llvm.org/docs/CodeGenerator.html)
- MLIR: [mlir.llvm.org](https://mlir.llvm.org/)
