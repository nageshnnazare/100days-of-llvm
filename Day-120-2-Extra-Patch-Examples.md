# Day 120 Extra: Patch and test examples

Main note: [Day-120-0-Upstream-a-Patch.md](Day-120-0-Upstream-a-Patch.md). Deep dive: [Day-120-1-Extra-Review-DeepDive.md](Day-120-1-Extra-Review-DeepDive.md).

These are workflow examples, not promises that every local build has the same
target names.  Adapt paths to the configured LLVM checkout and build directory.

## Diagram

```text
 input.ll --opt pass--> output.ll --FileCheck--> PASS
     |                       |
     +-- baseline test ------+-- regression test
                  |
                  v
             GitHub PR
```

The input is a minimal reproducer for the pass under test.  `opt` produces
observable IR, and FileCheck verifies the invariant that matters.  A baseline
failure or a new regression gives the patch a concrete purpose.  The same test
is reviewed in the PR and rerun by CI.  Exact temporary names should not be the
only evidence.

## Example 1: Add an IR regression test

### Input

```llvm
; RUN: opt -passes=instcombine -S %s | FileCheck %s
define i32 @fold(i1 %c) {
  %r = select i1 %c, i32 1, i32 1
  ret i32 %r
}
; CHECK-LABEL: define i32 @fold
; CHECK: ret i32 1
```

### Commands

```bash
build/bin/llvm-lit -v llvm/test/Transforms/InstCombine/fold-example.ll
```

### Expected result

The test passes when InstCombine folds the identical select arms to `ret i32 1`.

### Why

The check records a stable semantic simplification rather than a block suffix.

### Counterexample

Checking the exact temporary SSA name can fail after an unrelated renaming
without indicating a semantic regression.

## Example 2: Refresh generated checks

### Input

Use an existing test that contains a `RUN` line invoking
`update_test_checks.py` in the repository's supported style.

### Commands

```bash
python3 llvm/utils/update_test_checks.py \
  --opt-binary build/bin/opt \
  llvm/test/Transforms/InstCombine/fold-example.ll
git diff -- llvm/test/Transforms/InstCombine/fold-example.ll
```

### Expected result

The script updates generated CHECK lines for the output produced by the chosen
tool and pipeline.

### Why

Generated checks reduce repetitive maintenance for broad IR snapshots.

### Counterexample

Running the script with a different pass pipeline can rewrite checks for the
wrong behavior; always inspect the diff.

## Example 3: Run a focused lit test

### Input

An LLVM lit test under `llvm/test/Transforms`.

### Commands

```bash
build/bin/llvm-lit -v llvm/test/Transforms/InstCombine/fold-example.ll
```

### Expected result

Lit reports PASS when the `RUN` command and FileCheck assertions succeed.

### Why

The single test gives fast feedback while iterating on the implementation.

### Counterexample

A single passing test does not establish that all targets or neighboring
transforms remain correct.

## Example 4: Run a component target

### Input

An InstCombine change with its focused regression test.

### Commands

```bash
ninja -C build check-llvm-transforms-instcombine
```

### Expected result

The configured build runs the InstCombine transform test suite, if that target
is available in the build.

### Why

The component target catches interactions beyond one hand-picked reproducer.

### Counterexample

A build configured without the matching check target needs the corresponding
`llvm-lit` suite or a reconfigured build.

## Example 5: Open a GitHub PR

### Input

```text
Subject: [InstCombine] Preserve poison semantics when folding select

The existing fold removes a condition whose poison behavior is observable
through the selected value. Restrict the fold to safe cases and add a
regression test.
```

### Commands

```bash
git status
git diff --check
git log -1 --oneline
git push -u origin my-instcombine-fix
```

### Expected result

The branch is available for a GitHub pull request against
`llvm/llvm-project`, with tests and rationale visible to reviewers.

### Why

The PR body and commit message tell reviewers what changed and why it matters.

### Counterexample

Opening a PR with no test or no explanation forces reviewers to reconstruct the
problem and makes regressions harder to prevent.

## Example 6: A stacked PR dependency

### Input

```text
PR A: add analysis utility and tests
PR B: use the utility in the transform
```

### Commands

```bash
git switch -c analysis-utility
git switch -c transform-user
```

### Expected result

The second branch can be reviewed as depending on the first, with the
dependency stated clearly in the PR description.

### Why

Separating preparation from behavior reduces the review surface of each PR.

### Counterexample

If the two changes are inseparable and the stack obscures testing, a single
focused PR may be clearer.

## Final review pass

Run `git diff --check`.

Read the complete diff, including generated checks.

Confirm the test path is under the relevant `llvm/test` directory.

Confirm the `RUN` line uses tools from the configured build when needed.

Confirm the commit message contains the why.

Confirm the PR identifies dependencies and validation.

## Check yourself

1. What does FileCheck protect?

   Answer: textual invariants in tool output, chosen by the test author.

2. Why inspect generated checks?

   Answer: a script can produce broad or accidental churn that hides the
   intended behavior.

3. What does a focused lit test provide?

   Answer: fast feedback for one reproducer and its assertions.

4. What does a component check add?

   Answer: coverage of neighboring tests and interactions.

5. What is the current PR path?

   Answer: a GitHub pull request against `llvm/llvm-project`.

