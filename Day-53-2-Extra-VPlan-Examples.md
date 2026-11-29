# Day 53 Extra: VPlan Examples

Companion to [Day-53-0-VPlan.md](Day-53-0-VPlan.md). Deep dive: [Day-53-1-Extra-VPlan-DeepDive.md](Day-53-1-Extra-VPlan-DeepDive.md).

```bash
opt -passes='loop-simplify,lcssa,loop-vectorize' -force-vector-width=4 \
  -debug-only=loop-vectorize t.ll -S 2>vplan.log
# if available:
opt -passes=loop-vectorize -force-vector-width=4 -vplan-print-after-all t.ll -disable-output 2>vplan.log
```

---

## Diagram

```text
   VPlan for VF=4

   +----------------------+
   | vector preheader     |  compute trip, maybe peel
   +----------------------+
              |
   +----------------------+
   | vector body          |
   |  WIDEN load  b[i:i+4]|
   |  WIDEN load  c[i:i+4]|
   |  WIDEN add           |
   |  WIDEN store a[...]  |
   +----------------------+
              |
   +----------------------+
   | middle block         |  branch to scalar remainder
   +----------------------+
              |
   +----------------------+
   | scalar epilogue      |  iterations n % 4
   +----------------------+
```

A VPlan is the vectorizer's own IR for one candidate vectorization. Recipes such as "widen this load" are operations in that plan, not LLVM instructions yet. The planner can try a plan with a predicated tail and a plan with a scalar epilogue, cost both, and only then expand the winner into real IR. Changing the plan is cheaper than rewriting the function and rolling back.

## Example 1: Widen-only plan for map loop

**Input:** float add map loop (Day 51 Example 1).

**Commands:** dump VPlan with force VF=4.

**Expected result:** Widen recipes for load/load/fadd/store; induction phi recipe; no reduction recipe.

**Why:** Straight elementwise loop.

**Counterexample:** Reduction loop—expect `VPReductionRecipe` (or equivalent reduction phi handling).

---

## Example 2: Reduction recipes

**Input:** integer sum reduction.

**Commands:** VPlan dump.

**Expected result:** Plan shows reduction-related recipes / header phis; execute emits vector reduce intrinsics or pairwise adds + extract.

**Why:** Reduction idiom.

**Counterexample:** Map loop without cross-iteration bind—no reduction recipe.

---

## Example 3: `-vplan-print-after` filter

**Input:** any legal loop; build with print flags.

**Commands:**

```bash
opt -passes=loop-vectorize -force-vector-width=4 -vplan-print-after=optimize t.ll -disable-output
```

**Expected result:** Plan printed after transforms whose names match the regex `optimize` (availability version-dependent).

**Why:** Focused debugging of VP2VP stages.

**Counterexample:** Wrong regex → no print; use `-vplan-print-after-all`.

---

## Example 4: Tail folding masks

**Input:** loop vectorized with tail folding enabled on a target that supports it.

**Commands:** enable folding (pipeline/flag as in your version), dump VPlan.

**Expected result:** Mask computation + masked memory recipes appear.

**Why:** Predicated main loop.

**Counterexample:** Scalar remainder mode—no active-lane mask in the main vector body.

---

## Example 5: Replicate vs widen

**Input:** loop with a uniform call or a divergent non-widenable op mixed with widenable arithmetic (carefully constructed).

**Commands:** inspect VPlan for `VPReplicateRecipe` vs `VPWidenRecipe`.

**Expected result:** Widen where possible; replicate scalar lane-by-lane where not.

**Why:** Recipe choice encodes strategy.

**Counterexample:** Fully widenable body—mostly widen recipes.

---

## Example 6: Execute matches IR

**Input:** Example 1.

**Commands:** save VPlan log + `-S` output; confirm each widen load/store has a matching `<4 x …>` IR op.

**Expected result:** Correspondence between plan and IR.

**Why:** Execute is the source of truth for codegen.

**Counterexample:** Looking only at VPlan without running execute (disable-output mid-pass)—remember execute still must run for IR effects unless you only wanted the dump.
