# Day 52 Extra: LV Cost Model Deep Dive

Companion to [Day-52-0-LV-CostModel.md](Day-52-0-LV-CostModel.md). Examples: [Day-52-2-Extra-LV-Cost-Examples.md](Day-52-2-Extra-LV-Cost-Examples.md).

## Diagram

```text
   scalar body cost, per iteration:     3
   trip count:                              n

   scalar total ~ 3n

   vector VF=4:
     body cost per vector iteration:    4
     plus a remainder loop:             3 * (n % 4)
     plus runtime checks, once:         C

   vector total ~ 4*(n/4) + 3*(n%4) + C
                = n + ... + C

   pick VF=4 when that is below 3n
```

The cost model compares the scalar loop against each feasible vector factor. A vector add is not free: TTI returns a cost, and a remainder loop still costs the scalar body. Runtime alias checks are paid once, so they only win on a long enough trip count. The cheapest legal VF, if it beats scalar, is the one the vectorizer uses.

## 1. Cost model’s inputs

`LoopVectorizationCostModel` receives:

- Legality results (which ops exist, reductions, predication needs).
- `LoopAccessInfo` (dependence distances → max VF).
- TTI for the configured subtarget.
- User overrides (`-force-vector-width`, `-force-vector-interleave`).

Outputs: VF, UF, tail plan, whether to vectorize at all.

## 2. `computeMaxVF`

Intersects:

1. Largest VF the target can usefully handle for the element types (TTI).
2. Largest VF safe given dependence distances.
3. Limits from scalable-vector / vscale considerations when enabled.

If max VF is 1, cost model has nothing to do—no vectorization.

## 3. `selectVectorizationFactor` / `expectedCost`

Pseudocode:

```
best = scalar
for vf in candidates:
  c = expectedCost(vf)
  if c invalid: continue
  if better(c, best): best = vf
return best
```

“Better” accounts for throughput (cost per iteration element), sometimes code size for `-Os`. Exact scoring evolves—read the function, don’t memorize a formula from blogs.

## 4. Interleave (UF)

After VF is chosen, UF increases ILP by cloning the vector body UF times with different offsets. Limited by:

- Register pressure estimates.
- TTI interleave limits.
- `-force-vector-interleave`.

Too-high UF causes spills that destroy the win—heuristics try to avoid that.

## 5. Tail folding vs scalar remainder

**Scalar remainder:** simple, always correct, poor for short tails / branch mispredicts.

**Tail folding:** main loop uses masks / VP predication so the last partial iteration is handled in-vector. Needs good masked load/store support (AVX-512, SVE, etc.). Flags and TTI decide enablement.

## 6. Epilogue vectorization

```
[-enable-epilogue-vectorization]
```

After a VF=16 main loop, remainder of up to 15 iterations might use VF=8 then scalar, etc. Reduces scalar cleanup cost when remainder is still large.

## 7. Register pressure

Cost model tracks live vector values roughly. Wide VF × high UF × many live temporaries ⇒ pressure penalty or UF reduction. This is heuristic, not a full allocator simulation.

## 8. Debugging costs

```bash
opt -passes=loop-vectorize -mcpu=skylake -debug-only=loop-vectorize t.ll -S 2>cost.log
```

Look for lines listing VF candidates and costs. Remarks analysis also helps.

## 9. Targets without useful SIMD

TTI can say vector ops are expensive or scalarize heavily. LV then keeps scalar IR even though legality passed. Forcing VF still produces vector IR that later legalize may scalarize—useful for testing VPlan, bad for performance.

## 10. Interaction with VPlan

Modern LV builds VPlans for candidate VFs and may cost at recipe granularity. Historically cost walked scalar IR imagining widenings. As VPlan matures, costing and planning converge (Day 53).

## 11. Source search tips

In `LoopVectorize.cpp`:

- `class LoopVectorizationCostModel`
- `selectVectorizationFactor`
- `expectedCost`
- `computeMaxVF`
- epilogue / folding members

## 12. Takeaway

Cost model = **TTI-guided search under legality caps**. Always specify `-mcpu` in experiments, and separate “not beneficial” from “illegal.”
