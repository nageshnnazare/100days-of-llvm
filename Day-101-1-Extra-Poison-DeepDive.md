# Day 101 Extra: Poison — Deep Dive

Companion to [Day-101-0-Poison-and-Freeze.md](Day-101-0-Poison-and-Freeze.md). Examples: [Day-101-2-Extra-Poison-Examples.md](Day-101-2-Extra-Poison-Examples.md). Spec: [LangRef.rst](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.rst).

## Diagram

```text
                    ValueTracking / callers
                              |
                              v
                 +---------------------------+
                 | isGuaranteedNotToBePoison |
                 +-------------+-------------+
                               |
           +-------------------+-------------------+
           |                   |                   |
           v                   v                   v
    +-------------+    +--------------+    +---------------+
    | constants   |    | noundef attr |    | freeze result |
    | (not poison)|    | on args/ret  |    | (by definition|
    +-------------+    +--------------+    |  not poison)  |
                                           +---------------+
           |
           | recursive through defs
           v
    +------------------+     no      +------------------+
    | opcode allows    |----------->| return false     |
    | poison-free if   |             | (may be poison)  |
    | ops poison-free? |             +------------------+
           | yes
           v
    recurse on operands / known bits / ranges
```

This diagram is the **call-flow / analysis** picture for “may I speculate?” ValueTracking does not enumerate every LangRef case in one function forever—helpers combine attribute facts (`noundef`), instruction classes (`freeze`), and recursive operand reasoning. When the answer is false, transforms either give up, drop poison-generating flags, or insert `freeze` at the use site. Reading InstCombine diffs without this call flow leads to cargo-cult flag copying.

## 1. LangRef mental model

Read the LangRef sections on poison values, undefined values, and `freeze` as a unit. Key takeaways for daily IR work:

1. Poison is a value-level concept in SSA.
2. Most computational instructions return poison if an input is poison or a documented precondition fails.
3. Some operations are explicitly defined on poison (rare; do not invent them).
4. Side effects and control have stricter rules—consult the instruction’s section when unsure.

## 2. `FreezeInst` in the IR hierarchy

`FreezeInst` is a unary instruction (`freeze ty %v`). In [Instructions.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/Instructions.h) it sits with other unary ops. Codegen lowers it to a copy or nothing when the value is already known defined; mid-end treats it as a barrier for poison and for “different undef choices per use.”

Typical insertion sites:

- Before branching on a value that might be poison after speculation.
- When promoting or widening values that lose poison discipline.
- When needing a stable bit pattern for `and`/`or` masks derived from maybe-poison inputs.

## 3. `isGuaranteedNotToBePoison`

Declared in [ValueTracking.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/ValueTracking.h). Callers pass a `Value *` (and often context instruction / depth). The analysis is conservative: **false** means “not sure,” not “definitely poison.”

Useful related queries (names evolve—grep the header):

- Guaranteed non-poison / non-undef combinations.
- Known bits that exclude “all patterns” thinking for undef.
- Demanded bits interactions with freeze.

## 4. Why InstCombine drops flags

Suppose you have:

```text
%a = add nsw i32 %x, 1
%b = add nsw i32 %a, %y
```

and you want to reassociate to `add %x, (add %y, 1)`. The `nsw` on the new adds is **not** automatically implied by the old ones for all inputs. The safe rewrite:

- Emit adds **without** `nsw`, or
- Prove no overflow on the new form, or
- Keep structure that preserves poison equivalence.

“Drop flags” is the common industrial choice: slightly weaker IR, correct wrt poison.

## 5. `noundef` as a contract

On function parameters and return values, `noundef` is an ABI-level claim. Frontends that always initialize scalars mark `noundef` aggressively. Mid-end can then:

- Assume loads feeding such args are defined when inlined carefully.
- Avoid inserting freezes on paths that already have `noundef`.
- Treat violation as UB at the call (similar energy to `nonnull` violations).

Do not strip `noundef` casually in a pass unless you are fixing a wrong frontend contract.

## 6. Interaction with select and phi

```text
%v = select i1 %c, i32 %a, i32 %b
```

If `%c` is poison, `%v` is poison (typical rule). If `%c` is defined and one arm is poison, the result may still be poison even if that arm is not dynamically chosen—depends on LangRef’s select rules; **do not** invent “dead arm poison is OK” without reading the current LangRef. Phis are edge-sensitive: poison arrives only along taken edges that feed the phi.

## 7. Stores, loads, and poison payloads

Storing poison into memory can poison the stored bytes; loading them yields poison. Atomic and volatile rules have extra constraints (see Day 103). Freezing before store is sometimes used when a later consumer needs defined bits (e.g., hashing, I/O).

## 8. Historical undef

Old blog posts describe `undef` as a set with independent picks per use—enabling “wild” folds. That model surprised people (e.g., `xor %u, %u` not always zero in the full old theory). Poison + freeze is the cleaner modern toolkit. When you see `undef` in tests, ask whether the test still relies on multi-choice behavior.

## 9. Debugging poison-related miscompiles

1. Reduce with `llvm-reduce` / creduce focusing on `nsw` / `inbounds` / `freeze`.
2. Check whether Alive2 (if you use it) disagrees on poison refinement.
3. See if a pass removed `freeze` or added `nsw`.
4. Confirm frontend language UB matches the flags it emitted.

## 10. Reading order

1. LangRef poison + freeze.
2. `FreezeInst` and a few InstCombine freezes.
3. ValueTracking `isGuaranteedNotToBePoison` callers (grep).
4. Day 102 `inbounds` as another poison factory.
5. Examples file for concrete IR.

## 11. Worked reasoning: branch after add nsw

Given:

```llvm
define i32 @g(i32 %x, i32 %y) {
  %s = add nsw i32 %x, %y
  %c = icmp sgt i32 %s, 0
  br i1 %c, label %t, label %f
t:
  ret i32 1
f:
  ret i32 0
}
```

If the frontend may only emit `nsw` when overflow is UB in the source, then poison on overflow means those program paths were already outside the language—branching is “fine” in the LLVM sense because those inputs are banned. If a mid-end pass **introduces** `nsw` without that proof, it has created a miscompile waiting for a large `%x+%y`.

## 12. Freeze placement checklist

| Situation | Action |
|-----------|--------|
| Speculate a load used as branch | freeze or prove noundef |
| Widen i1 conditions from poison math | freeze |
| Bitcast/store to external world | consider freeze |
| Already `noundef` | usually skip |

## 13. Neighbors in-tree

- [Poisoning.h / utils](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR) — grep `Poison` helpers as APIs move.
- Sanitizer passes that materialize checks instead of poison.
- Constant folder behavior on poison constants (`poison` keyword in textual IR).

## 14. Check yourself (deep)

**Q1.** Is `isGuaranteedNotToBePoison` allowed to return false negatives (say false when actually non-poison)?  
**A1.** Yes—conservative analysis.

**Q2.** Does `freeze` of a defined value change its bits?  
**A2.** No; it is a no-op semantically for already-defined values.

**Q3.** Why is reassociation + keeping all `nsw` flags dangerous?  
**A3.** New grouping can overflow when the old one did not, inventing poison.

Continue with [Examples](Day-101-2-Extra-Poison-Examples.md).
