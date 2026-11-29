# Day 53 Extra: VPlan Deep Dive

Companion to [Day-53-0-VPlan.md](Day-53-0-VPlan.md). Examples: [Day-53-2-Extra-VPlan-Examples.md](Day-53-2-Extra-VPlan-Examples.md).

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

## 1. H-CFG intuition

A VPlan is not a flat list of recipes. **Regions** nest:

- Outer: scalar preheader / vector loop region / middle block / scalar remainder.
- Inner: VPBasicBlocks sequencing recipes like a basic block of “vector IR.”

This mirrors the control-flow shape LV will emit, including masked paths for tail folding.

## 2. Building the initial plan

LV walks the scalar loop and creates recipes:

- Ordinary binop → `VPWidenRecipe` (if widenable).
- Non-widenable / uniform → `VPReplicateRecipe`.
- Load/store → memory widen or interleave recipes.
- Phis → header phi / induction / reduction recipes.

The initial plan is deliberately close to a mechanical widening of the scalar loop; smarts come from VP2VP transforms.

## 3. VP2VP transforms (`VPlanTransforms.cpp`)

Examples of what happens *on the plan*:

- Optimize inductions (canonical IV forms).
- Sink scalar operands that only feed replicates.
- Remove redundant trunc/ext pairs.
- Prepare active-lane masks for tail folding.
- Interleave-group formation hooks.

Transforms should leave a still-valid plan (`verifyVPlanIsValid` when enabled).

## 4. Printing flags

Modern LV defines hidden options (dump builds):

- `-vplan-print-after-all` — print after each `VPlanTransforms::runPass`.
- `-vplan-print-after=regex` — filter by transform name.
- `-vplan-print-vector-region-scope` — only print the vector region.

Also: `-debug-only=loop-vectorize` historically dumped plans. Prefer checking which flags exist in *your* `LoopVectorize.cpp` / `VPlanTransforms.h`.

Do **not** rely on a mythical always-on `opt -passes='print<vplan>'` unless you verify registration—the curriculum treats debug printers as the reliable interface.

## 5. Execution

`VPlan::execute` (see `VPlan.cpp`) creates IRBuilder state, walks blocks/recipes, and emits instructions. Each recipe class implements `execute`. After execution, the scalar loop is connected via middle-block branches (vector.go / scalar.ph patterns you see in LV output).

## 6. Predication / masks

Tail folding introduces recipes that compute an “active lanes” mask and masked memory recipes. This connects to Day 57’s VP intrinsics conceptually—even when LV emits plain select/mask IR or target masked ops instead of `llvm.vp.*`.

## 7. Why not mutate IR earlier?

IR mutation mid-analysis forces constant DominatorTree/LoopInfo updates and makes sunk experiments expensive. VPlan mutations are cheaper and reversible until execute. Failed plans simply aren’t executed.

## 8. Relation to cost

As costing moves onto recipes, LV may build multiple plans or cost the same plan at different VFs. The architectural direction is: **plan first, cost the plan, execute the winner.**

## 9. Native path note

There is a VPlan-native outer-loop path gated by flags (`-enable-vplan-native-path` historically). Know it exists; innermost LV is still the main study path.

## 10. Source reading order

1. `docs/VectorizationPlan.rst`
2. Recipe base class + `VPWidenRecipe::execute`
3. One transform in `VPlanTransforms.cpp`
4. Printer / `operator<<` for VPlan
5. Execute entry from `LoopVectorize.cpp`

## 11. Debugging workflow

```bash
opt -passes=loop-vectorize -force-vector-width=4 \
  -vplan-print-after-all -disable-output t.ll 2>vplan.log
less vplan.log
```

Correlate log stages with final `-S` IR.

## 12. Takeaway

VPlan = **explicit planned vector program**. Learn recipes + VP2VP + execute; don’t look for a separate user pass.
