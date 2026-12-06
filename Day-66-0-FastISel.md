# Day 66: FastISel

FastISel lowers one IR instruction at a time straight to MachineInstrs for compile-time speed at `-O0`. No DAG combine, little folding. On failure it falls back to SelectionDAG for that instruction/block. Extras: [Day-66-1-Extra-FastISel-DeepDive.md](Day-66-1-Extra-FastISel-DeepDive.md), [Day-66-2-Extra-FastISel-Examples.md](Day-66-2-Extra-FastISel-Examples.md).

## Why this exists

SelectionDAG ISel is powerful and slow (build DAG, combine, legalize, match). At `-O0`, users want quick builds and debuggability more than LEA folds. FastISel (and GlobalISel on some targets) trades code quality for speed.

## Diagram

```text
   IR instruction
        |
        +-- FastISel can it select this alone?
        |         |
        |        yes: emit one or two MachineInstrs
        |             and skip building a DAG for it
        |
        no: fall back to SelectionDAG for this
            instruction (or the whole block)

   -O0 prefers FastISel because building and
   combining a DAG costs more than the code
   quality FastISel gives up
```

FastISel selects one IR instruction at a time into machine code, with no DAG and no combiner. It handles the common operations. Anything awkward (a strange type, a complicated GEP, an exception edge) falls back to the full SelectionDAG builder for that instruction. The result is correct and fast to compile, and it leaves performance on the table, which is the right trade at `-O0`.

## The idea

```
  for each IR inst in BB:
    if (!fastLowerInstruction(I))
      fall back to SelectionDAG for this region
```

Target code in `X86FastISel.cpp` implements common ops. Unsupported constructs return false → DAG path.

## Where in the codegen pipeline

Replaces (partially) the SelectionDAG path inside ISel at low optimization levels. Disable with `-fast-isel=0`. Clang `-O0` may use FastISel or GlobalISel depending on target and `-fglobal-isel` / defaults (AArch64 often prefers GlobalISel at -O0).

| Item | Value |
|------|--------|
| Core | [FastISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/FastISel.cpp) |
| X86 | [X86FastISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86FastISel.cpp) |
| Debug | `-debug-only=fastisel` |
| Disable | `-fast-isel=0` |

```bash
llc f.ll -O0 -mtriple=x86_64-unknown-linux-gnu -debug-only=fastisel -o /dev/null
llc f.ll -O0 -mtriple=x86_64-unknown-linux-gnu -fast-isel=0 -debug-only=isel -o /dev/null
```

## Core concepts

### One-at-a-time

No multi-instruction DAG patterns: expect extra `mov`s, fewer memory folds, naive materialization of constants.

### Fallback

`fastLowerInstruction` returning false is normal for weird IR—not necessarily a bug. Mix of FastISel and DAG in one function is possible depending on implementation details.

### Debug info friendliness

Fewer aggressive folds keep IR values closer to machine values—helpful at -O0.

### vs GlobalISel

Both aim at faster/more maintainable ISel. FastISel is the older -O0 SelectionDAG-adjacent path; GlobalISel is the newer GMIR pipeline (Day 67).

## Algorithm

1. Materialize IR values into vregs via local map.
2. Emit MI for each opcode handled.
3. On miss, invoke DAG ISel for the leftover work.
4. Continue.

## Code map

1. FastISel.cpp — shared helpers, local value map.
2. X86FastISel.cpp — `fastLower*` methods.
3. SelectionDAGISel.cpp — integration / when FastISel is attempted.

## Worked example

```c
int add(int a, int b) { return a + b; }
```

```bash
clang -O0 -S -emit-llvm add.c -o add.ll
llc add.ll -O0 -mtriple=x86_64-unknown-linux-gnu -o - 
llc add.ll -O0 -mtriple=x86_64-unknown-linux-gnu -fast-isel=0 -o -
```

**Expected:** Both correct; FastISel path often has more register moves. DAG -O0 still less optimized than -O2 but may fold slightly more than FastISel.

## Reading order

1. `selectInstruction` / lower dispatch in FastISel.cpp.
2. A few X86FastISel `fastEmit` paths.
3. Day 67 GlobalISel as the other -O0 strategy.

## Hands-on

```bash
llc add.ll -O0 -debug-only=fastisel -mtriple=x86_64-unknown-linux-gnu -o /dev/null
```

## Pitfalls

- **Judging -O0 asm quality:** intentionally poor.
- **Assuming FastISel always runs:** GlobalISel or `-fast-isel=0` changes that.
- **Missing fallbacks:** “FastISel failed” in debug is expected for some ops.
- **Opaque pointer quirks:** rare; prefer simple IR when testing.

## Neighbors

Day 65 DAG ISel · Day 67 GlobalISel · RegAllocFast at -O0 (Day 71).

## Check yourself

1. **Q:** Primary goal? **A:** Compile-time speed at -O0.
2. **Q:** Disable flag? **A:** `-fast-isel=0`.
3. **Q:** On failure? **A:** Fall back to SelectionDAG.
4. **Q:** Debug type? **A:** `fastisel`.
5. **Q:** Does it DAG-combine? **A:** No.
6. **Q:** X86 file? **A:** X86FastISel.cpp.

<!-- expanded -->

## When FastISel is attempted

Roughly: low optimization levels, target provides a `FastISel` subclass, and command-line flags allow it (`-fast-isel` default depends on opt level). AArch64 -O0 may prefer GlobalISel instead—always verify with debug, do not assume x86 behavior on every triple.

Disable explicitly:

```bash
llc f.ll -O0 -fast-isel=0 -mtriple=x86_64-unknown-linux-gnu -o -
```

## Lowering algorithm (more detail)

1. Create `FastISel` for the function/MF.
2. For instructions in a BB (order matters for side effects):
   - Look up operand vregs in the local map (materialize if needed).
   - Switch on opcode / call target-specific `fastEmit_*`.
   - On success, map the IR `Value*` to the result vreg.
   - On failure, abort FastISel for the instruction/block and enter SelectionDAG builder for the remainder (exact granularity is version/target specific—read the call site).
3. Emit terminators carefully (branches need correct MBB successors).

No DAGCombine, no multi-node pattern folding, little addressing-mode artistry.

## Code quality hallmarks (teaching eyes)

| Symptom | Why |
|---------|-----|
| `mov` then `add` | No ADD32rm fold |
| Extra copies before `ret` | Naive physreg moves |
| Rematerialized constants | Weak CSE of immediates |
| Verbose frame setup | -O0 prologue + FastRA |

Correctness first; density last.

## Fallback is normal

Unsupported IR (some intrinsics, weird vectors, exceptional control flow) returns false from lower routines. Debug shows fallback; this is expected engineering, not a soft error—unless you pass abort-on-fallback flags while developing FastISel coverage.

```bash
llc f.ll -O0 -mtriple=x86_64-unknown-linux-gnu -debug-only=fastisel -o /dev/null
# optional: check llc -help-hidden for -fast-isel-abort=
```

## vs SelectionDAG ISel vs GlobalISel

```
  -O0 x86:   often FastISel → DAG fallback
  -O2 x86:   SelectionDAG ISel (no FastISel)
  -O0 aarch64: often GlobalISel (config-dependent)
```

Day 65 is the quality path; Day 66 is the speed path; Day 67 is the new infrastructure path.

## Worked example: count instructions

```bash
clang -O0 -S -emit-llvm add.c -o add.ll
llc add.ll -O0 -mtriple=x86_64-unknown-linux-gnu -o fast.s
llc add.ll -O0 -mtriple=x86_64-unknown-linux-gnu -fast-isel=0 -o dag0.s
llc add.ll -O2 -mtriple=x86_64-unknown-linux-gnu -o opt.s
wc -l fast.s dag0.s opt.s
```

**Expected:** `opt.s` shortest; `fast.s` and `dag0.s` longer; FastISel vs DAG at -O0 may be close, both far from -O2.

## Debug info angle

-O0 + FastISel aims to keep evaluation order closer to source. Heavy DAG combines at -O0 would sink/fold values and hurt stepping. That product requirement explains “deliberately dumb” codegen.

## Code map

1. [FastISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/FastISel.cpp)
2. [X86FastISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86FastISel.cpp)
3. Integration from [SelectionDAGISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/SelectionDAGISel.cpp)

## Extended pitfalls

- **Benchmarking -O0 FastISel vs -O2:** meaningless for quality.
- **Assuming TableGen patterns apply:** FastISel is hand-written emitters.
- **Ignoring GlobalISel defaults:** experiments “fail” because FastISel never ran.
- **Opaque ptr:** fine; use `ptr` in IR samples.

## Extended check yourself

7. **Q:** Does FastISel use X86GenDAGISel.inc?  
   **A:** No—separate hand-written fast emitters (DAG fallback may).

8. **Q:** Typical opt level?  
   **A:** -O0 / fast codegen settings.

9. **Q:** Partner allocator often?  
   **A:** RegAllocFast (Day 71).

10. **Q:** Debug type?  
    **A:** `fastisel`.

11. **Q:** What happens on unsupported op?  
    **A:** Fallback to SelectionDAG ISel.


## Practical teaching lab (15 minutes)

1. Build `add.ll` from C at `-O0`.
2. Run three llcs: FastISel -O0, `-fast-isel=0` -O0, and -O2.
3. Paste the three asms side by side; circle extra `mov`s.
4. Re-run with `-debug-only=fastisel` once and save a log snippet showing a successful lower.
5. Write one sentence: “FastISel optimizes for ____, not ____.”

```bash
clang -O0 -S -emit-llvm -o add.ll add.c
llc add.ll -O0 -mtriple=x86_64-unknown-linux-gnu -o o0-fast.s
llc add.ll -O0 -fast-isel=0 -mtriple=x86_64-unknown-linux-gnu -o o0-dag.s
llc add.ll -O2 -mtriple=x86_64-unknown-linux-gnu -o o2.s
```
