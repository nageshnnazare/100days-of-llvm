# Bridge 4 extra: Pass anatomy examples

Companion to [Bridge 4](Day-00-0-Foundation-Bridge-04-0-Anatomy-of-an-Optimization-Pass.md). Deep dive: [pass execution, worklists, and legality](Day-00-0-Foundation-Bridge-04-1-Extra-Pass-Anatomy-DeepDive.md).

## Diagram

```text
  Pass asks:
    1. AnalysisManager  --> "Does A dominate B? Can this store alias that load?"
    2. Legality / Flags --> "Does add have `nsw`? Is function `readonly`?"
    3. Worklist         --> "Did changing %x unlock folding on %y?"
    4. PreservedAnalyses--> "Which cached analyses are still valid?"
```

## Example 1: Worklist cascade in `InstCombine`

```llvm
define i32 @cascade(i32 %x) {
  %a = add i32 %x, 0
  %b = mul i32 %a, 1
  %c = sub i32 %b, %x
  ret i32 %c
}
```

Run `opt -passes=instcombine -S` on this file:
1. `%a = add %x, 0` simplifies to `%x`; its user `%b` is pushed to the worklist.
2. `%b = mul %x, 1` simplifies to `%x`; its user `%c` is pushed to the worklist.
3. `%c = sub %x, %x` simplifies to `0`.
4. Result: `ret i32 0` in a single `InstCombinePass` run.

## Example 2: Legality — why `nsw` / `sdiv exact` unlocks or blocks transforms

Compare these two functions under `opt -passes=instcombine -S`:

```llvm
define i32 @with_exact(i32 %x) {
  %d = sdiv exact i32 %x, 4
  %m = mul nsw i32 %d, 4
  ret i32 %m
}

define i32 @without_exact(i32 %x) {
  %d = sdiv i32 %x, 4
  %m = mul i32 %d, 4
  ret i32 %m
}
```

**What you see:**
- `@with_exact` folds to `ret i32 %x` (because `exact` guarantees no remainder was lost).
- `@without_exact` **refuses** to fold to `%x` (for `%x = 5`, `(5 / 4) * 4 == 4 != 5`), instead canonicalizing to `and`/`shl` or keeping the division.

## Example 3: How `AliasAnalysis` and `readonly` control `GVN` / `LICM`

```llvm
declare void @pure_fn(ptr) readonly
declare void @impure_fn(ptr)

define i32 @test_aa(ptr %p) {
  %v1 = load i32, ptr %p
  call void @pure_fn(ptr %p)
  %v2 = load i32, ptr %p
  %s = add i32 %v1, %v2
  ret i32 %s
}
```

Run `opt -passes=gvn -S`:
- Because `@pure_fn` is `readonly`, `AliasAnalysis` proves the call cannot overwrite `%p`. `GVN` eliminates `%v2` and reuses `%v1` (`shl i32 %v1, 1` or `add i32 %v1, %v1`).
- Replace `@pure_fn` with `@impure_fn` (no `readonly`): `GVN` **refuses** to eliminate `%v2` because `@impure_fn` might write through `%p`.

## Example 4: Watching `AnalysisManager` caching & invalidation

```bash
opt -passes='instcombine,gvn,instcombine' -debug-pass-manager -S -o /dev/null << 'EOF'
define i32 @f(i32 %a, i32 %b) {
  %x = add i32 %a, %b
  %y = add i32 %a, %b
  %z = add i32 %x, %y
  ret i32 %z
}
EOF
```

In the output, watch `DominatorTreeAnalysis` run for `GVNPass`. Because `InstCombinePass` preserves CFG analyses, `AnalysisManager` does not need to recompute `DominatorTreeAnalysis` unless a pass actually invalidates the CFG.
