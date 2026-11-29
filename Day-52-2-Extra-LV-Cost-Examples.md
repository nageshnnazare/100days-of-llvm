# Day 52 Extra: LV Cost Model Examples

Companion to [Day-52-0-LV-CostModel.md](Day-52-0-LV-CostModel.md). Deep dive: [Day-52-1-Extra-LV-Cost-DeepDive.md](Day-52-1-Extra-LV-Cost-DeepDive.md).

```bash
opt -passes='loop-simplify,lcssa,loop-vectorize' -mcpu=skylake t.ll -S -o sky.ll
opt -passes='loop-simplify,lcssa,loop-vectorize' t.ll -S -o gen.ll
opt -passes='loop-simplify,lcssa,loop-vectorize' -force-vector-width=4 t.ll -S
```

---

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

## Example 1: CPU changes VF choice

**Input:** Day 51 `add` loop IR.

**Commands:** produce `sky.ll` and `gen.ll` as above; `grep '<.*x float>'` both.

**Expected result:** Skylake IR more likely shows wide vectors; generic may be scalar or narrower.

**Why:** TTI costs differ.

**Counterexample:** `-force-vector-width=4` on both—same VF regardless of cpu (legal assumed).

---

## Example 2: Force VF/UF

**Input:** legal add loop.

**Commands:**

```bash
opt -passes=loop-vectorize -force-vector-width=8 -force-vector-interleave=2 -mcpu=skylake t.ll -S
```

**Expected result:** Body reflects VF=8; interleave may duplicate loads/stores with offset GEPs.

**Why:** Overrides profitability search.

**Counterexample:** Dependence-limited loop with max safe VF=2—force 8 fails or is rejected.

---

## Example 3: Tiny trip count not profitable

**Input:**

```c
void add4(float *a, float *b, float *c) {
  for (int i = 0; i < 3; ++i) c[i] = a[i] + b[i];
}
```

**Commands:** vectorize with remarks-missed (no force).

**Expected result:** Often **not** vectorized—overhead > benefit.

**Why:** Cost model.

**Counterexample:** `-force-vector-width=4` may still emit vector IR + remainder mess for study.

---

## Example 4: Epilogue vectorization

**Input:** large `n` add loop.

**Commands:**

```bash
opt -passes=loop-vectorize -mcpu=skylake -enable-epilogue-vectorization \
  -pass-remarks=loop-vectorize t.ll -S -o epi.ll
```

**Expected result:** Extra vector epilogue loop may appear; remarks may mention epilogue.

**Why:** Remainder handled with smaller VF.

**Counterexample:** Disable epilogue—single scalar cleanup loop.

---

## Example 5: Invalid / expensive ops

**Input:** loop with an op the target scalarizes heavily (target-dependent).

**Commands:** compare `-mcpu=gfx900`-style GPU triples vs skylake carefully if available; or force VF and watch CodeGen.

**Expected result:** Cost may mark Invalid or huge cost → skip vectorize.

**Why:** TTI.

**Counterexample:** Force VF anyway to see LV emit IR that backend scalarizes.

---

## Example 6: Remark: not beneficial vs illegal

**Input:** pair of loops—one with `printf`, one with tiny trip count.

**Commands:** remarks-missed on both.

**Expected result:** printf → legality language; tiny → cost/benefit language.

**Why:** Teaches classification.

**Counterexample:** Legal huge loop on skylake—`vectorized loop` success remark.
