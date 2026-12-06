# Day 66 Extra: FastISel deep dive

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

## 1. Local value map

FastISel maps `Value*` → vreg. Constants may be rematerialized repeatedly rather than CSEd across a large region—fast and register-hungry.

## 2. What is usually supported

Integer ALU, simple loads/stores, branches, basic calls—enough for lots of -O0 C. Vectors, exotic intrinsics, unusual cast combos often fallback.

## 3. Integration point

SelectionDAGISel tries FastISel per block or per instruction based on target hooks (`fastISel()` factory). Read the call site in SelectionDAGISel.cpp for the exact granularity in your revision.

## 4. Code quality symptoms

- Separate load into vreg, then add reg,reg (no `addrm`).
- Materialize 0 with mov then use, instead of xor-zeroing idioms (sometimes still present).
- Extra copies before calls/returns.

## 5. GlobalISel relationship

If `-global-isel` is on, FastISel may not be the path in use. AArch64 -O0 defaulting to GlobalISel means FastISel experiments need an explicit configuration.

## 6. Testing FastISel

In-tree tests under `llvm/test/CodeGen/*/FastISel/` or similar. Use `-fast-isel-abort=1` (if available in your version) to hard-fail on fallback when developing FastISel coverage—verify flag name in `llc -help-hidden`.

## 7. Maintainability

TableGen patterns don’t automatically feed FastISel. Every new IR construct needs hand-written fast emit code—or accept DAG fallback. This maintenance cost motivated GlobalISel.

## 8. Debug workflow

```bash
llc t.ll -O0 -debug-only=fastisel -mtriple=x86_64-unknown-linux-gnu -o /dev/null
```

Look for successful lowers vs “falling back” messages.

## 9. Interaction with RegAllocFast

-O0 typically pairs FastISel/GlobalISel with RegAllocFast (Day 71)—also optimized for compile time, not density.

## 10. Takeaway

FastISel is a pragmatic accelerator, not a second optimizer. Read it to understand -O0 codegen, not as a model for quality lowering.

<!-- expanded -->

## 11. Local value map and materializeRegForValue

Constants, arguments, and prior results enter a dense map. Materialization helpers emit `MOV` immediate loads repeatedly when map entries fall out of pragmatic reuse. This is a compile-time win (no heavy CSE graph) and a register-pressure loss—RegAllocFast then spills more.

## 12. fastEmit Instantiations

X86FastISel implements tables/macros for many ALU ops: given VT and opcode, emit the right `ADD32rr`/`ADD64rr`/…. Extending FastISel for a new ISD-equivalent IR op means adding another emitter, not a TableGen `Pat`. That asymmetry is the maintenance story motivating GlobalISel.

## 13. Calls and ABI in FastISel

Calls still must obey the ABI (argument registers, stack alignment). FastISel contains simplified call lowering; complex cases fallback. When debugging a wrong call at -O0, check whether FastISel or DAG lowered it—debug-only=fastisel vs isel.

## 14. Abort flags for developers

Search `llc -help-hidden` for `fast-isel-abort` style options. When building out coverage, abort-on-fallback turns silent DAG fallbacks into hard failures so tests notice missing emitters. Do not enable abort in ordinary user -O0 builds.

## 15. What usually fallbacks

- Exotic target intrinsics
- Some vector widths / operations
- Exception handling edges
- Unusual cast graphs
- Certain atomic orderings

Use a vector add example (Day-66-2) to see your tree’s behavior.

## 16. Interaction with OptimizeRegAlloc / passes at -O0

-O0 machine pipeline is shorter: FastISel/GISel → RegAllocFast → AsmPrinter path with fewer optimizations. Peepholes that exist later still may not run. Interpreting -O0 asm as “what ISel can do” without mentioning RA is incomplete.

## 17. Testing strategy

In-tree: `llvm/test/CodeGen/X86/fast-isel*.ll` style tests (glob under CodeGen). Pattern: run `llc -O0 -fast-isel` and FileCheck for specific opcodes / presence of fallbacks.

Local minimal test:

```bash
llc t.ll -O0 -mtriple=x86_64-unknown-linux-gnu -fast-isel -o - | FileCheck t.ll
```

## 18. Historical context

FastISel made -O0 usable as LLVM’s IR grew more complex for DAG ISel. GlobalISel aims to replace both FastISel and eventually much of DAG ISel with one pipeline. During the transition, knowing all three is required to read llvm-dev / code reviews.

## 19. Study drills

1. Trace `selectOperator` / instruction switch in FastISel.cpp.
2. Read `X86FastISel::fastLowerInstruction` dispatch.
3. Force a fallback with an intrinsic; confirm DAG debug appears.
4. Compare instruction counts FastISel vs `-fast-isel=0` at -O0 for a tiny function.
5. On AArch64, check whether -O0 uses GISel; document your finding.

## 20. Links

- [FastISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectionDAG/FastISel.cpp)
- [X86FastISel.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86FastISel.cpp)

## 21. Checklist

- [ ] Disabled FastISel and saw DAG isel debug
- [ ] Named fallback as normal
- [ ] Explained why TableGen Pats do not auto-extend FastISel
- [ ] Connected RegAllocFast
- [ ] Distinguished GISel default on some targets

## 22. Extended Q&A

**Q:** Is FastISel a replacement for LegalizeDAG?  
**A:** No—it emits MI directly for simple ops; complex legalization happens on fallback DAG path.

**Q:** File defining x86 emitters?  
**A:** X86FastISel.cpp.

**Q:** Primary user-facing goal?  
**A:** Faster -O0 compiles.


## 23. End-to-end narrative for -O0 add

1. IR `add i32`.
2. FastISel map args → vregs.
3. `fastEmit` ADD32rr (typical).
4. Copy to return physreg; RET.
5. RegAllocFast assigns hard regs; asm verbose.

If step 3 fails → DAG builder for that op → Day 65 path.

## 24. Why GlobalISel wants to replace this

Duplicating every IR op in FastISel + every pattern in DAG ISel does not scale. GISel uses one GMIR legalizer + TableGen selection story. FastISel remains important while x86 -O0 still uses it—read both.

## 25. Extra failure modes

- Wrong vreg class for a VT → RA/ISel assert downstream.
- Forgetting to update value map → uses stale reg.
- Emitting call without stack alignment fixup → crash at runtime.

## 26. Mini checklist

- [ ] debug-only=fastisel log saved
- [ ] fast-isel=0 comparison done
- [ ] Fallback observed once
- [ ] X86FastISel.cpp opened
- [ ] GISel default checked on one non-x86 triple

## 27. One-liner

FastISel is a compile-time accelerator with DAG fallback—not a second optimizing ISel.

## 28. Reminder

Pin `-mtriple` and `-O0` when comparing FastISel logs across machines.
