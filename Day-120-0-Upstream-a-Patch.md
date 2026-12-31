# Day 120: How to send an LLVM patch

Extras: [review deep dive](Day-120-1-Extra-Review-DeepDive.md) · [patch examples](Day-120-2-Extra-Patch-Examples.md)

LLVM development uses GitHub pull requests against
[`llvm/llvm-project`](https://github.com/llvm/llvm-project).  Phabricator is
retired; a GitHub PR is the current primary review path.  Read the
[Developer Policy](https://github.com/llvm/llvm-project/blob/main/llvm/docs/DeveloperPolicy.rst)
and [Contributing guide](https://github.com/llvm/llvm-project/blob/main/llvm/docs/Contributing.rst)
before sending a change.

## Why

An optimizer patch changes a shared compiler used by many targets.

The review process checks correctness, tests, diagnostics, compile-time cost,
and maintainability.

A small reproducer lets reviewers understand the intended behavior.

A lit test makes the behavior executable and repeatable.

FileCheck turns important output properties into explicit assertions.

A focused commit message explains why the change is needed.

Local tests catch many mistakes before CI spends resources.

The PR discussion records design trade-offs and follow-up decisions.

LLVM reviewers may ask for a smaller patch or a separate preparatory change.

The goal is a reviewable, reproducible improvement rather than merely a diff
that happens to compile.

## Diagram

```text
 +----------------+    +----------------+    +----------------+
 | edit pass      | -> | add llvm/test  | -> | run llvm-lit   |
 +----------------+    +----------------+    +----------------+
          |                    |                       |
          v                    v                       v
 +----------------+    +----------------+    +----------------+
 | explain why    | -> | commit + PR    | -> | review + CI    |
 +----------------+    +----------------+    +----------------+
                                                    |
                                      +-------------+-------------+
                                      v                           v
                               update patch                 merge when ready
```

The author changes the implementation and adds a focused regression test.
Local lit and target-specific checks provide fast feedback before the PR.
The pull request supplies the commit message, diff, and discussion context.
Review comments may request code, test, or explanation changes.  CI validates
the revised patch, and maintainers merge it when review and checks are complete.

## The idea

A patch should answer three questions.

What behavior is wrong or missing?

Why is this implementation the right place to fix it?

How does the test prove the intended behavior?

Start by reproducing the issue on the current tree.

Find the smallest pass input that demonstrates it.

Read nearby tests before inventing a new test style.

Make the implementation change narrowly scoped.

Add a test under the relevant `llvm/test` subtree.

Use `FileCheck` patterns that verify semantics rather than incidental names.

Run the narrowest useful test first.

## Where in the pipeline

LLVM's development policy covers code review, testing, commits, and
contributor expectations.

The contributing guide covers building, testing, and submitting changes.

For a transform or analysis, tests normally live under a directory such as:

```text
llvm/test/Transforms/<pass-name>/
```

The exact directory should match the pass being changed.

Run focused suites with `llvm-lit` or a configured Ninja target.

For example:

```bash
ninja check-llvm-transforms-instcombine
```

The available target names depend on the build configuration.

For sanitizer instrumentation, choose the corresponding LLVM or compiler-rt
test suite rather than guessing a target.

## Core concepts

### Regression test

A test captures the behavior that was missing or incorrect.

It should fail before the fix when practical.

### FileCheck

FileCheck matches ordered textual patterns in tool output.

Use `CHECK`, `CHECK-NEXT`, `CHECK-LABEL`, and related directives deliberately.

Avoid overconstraining register names or incidental block numbering.

### update_test_checks.py

When a test checks generated IR broadly, LLVM's
`update_test_checks.py` can refresh generated checks.

Use it when appropriate for the test style.

Review the generated diff instead of blindly accepting it.

### Commit message

The subject should identify the area and change.

The body should explain why the change is needed and any important constraints.

### PR review

A GitHub PR is the current review conversation.

Respond to comments with code, tests, or a concise technical explanation.

## Algorithm or walk

First synchronize with the current upstream branch.

Build the relevant project and confirm the baseline.

Reproduce the issue with a minimal input.

Locate the implementation entry point and neighboring tests.

Write or update the lit test.

Make the smallest correct implementation change.

Run the test directly with `llvm-lit`.

Run the relevant Ninja check target.

Run formatting or style checks required by the area.

Inspect the complete diff.

Create a focused commit with a why-oriented message.

Push the branch and open a GitHub PR against `llvm/llvm-project`.

Read review comments and update the branch.

Re-run affected tests after every substantive revision.

## Code map

The policy is
[`llvm/docs/DeveloperPolicy.rst`](https://github.com/llvm/llvm-project/blob/main/llvm/docs/DeveloperPolicy.rst).

Contribution guidance is
[`llvm/docs/Contributing.rst`](https://github.com/llvm/llvm-project/blob/main/llvm/docs/Contributing.rst).

Lit infrastructure is documented under LLVM's testing documentation and
implemented across the LLVM utilities.

Pass-specific tests are under the corresponding `llvm/test` directory.

`FileCheck` tests use the FileCheck tool and its documented directives.

`update_test_checks.py` lives in LLVM's testing utilities.

Use function and class names when describing implementation locations.

Do not put invented source line numbers in a review note or study guide.

## Worked example

Suppose a transform incorrectly leaves a dead instruction in its output.

Create a minimal `.ll` or `.c` input that reproduces the issue.

Add a lit test in the transform's test directory:

```llvm
; RUN: opt -passes=your-pass -S %s | FileCheck %s
```

Use checks for the required instruction and its absence or replacement.

A sample commit message:

```text
[InstCombine] Preserve poison semantics when folding select

The existing fold removes a condition whose poison behavior is observable
through the selected value.  Restrict the fold to cases where the replacement
has the same poison semantics, and add a regression test covering the
miscompile.
```

The subject names the component.

The body says why the old behavior was wrong and what the test protects.

## Hands-on

Configure an LLVM build and build the relevant tools.

```bash
cmake -G Ninja -S llvm-project/llvm -B build \
  -DLLVM_ENABLE_PROJECTS="clang" \
  -DCMAKE_BUILD_TYPE=Release
ninja -C build opt llvm-lit
```

Use your existing build configuration when one is already available.

Run a focused test file:

```bash
build/bin/llvm-lit -v llvm-project/llvm/test/Transforms/InstCombine/example.ll
```

Run a component check:

```bash
ninja -C build check-llvm-transforms-instcombine
```

For generated checks, use `update_test_checks.py` from the LLVM tree, then
inspect every changed check line.

## Pitfalls

Do not send only an implementation diff without a regression test when a test
is practical.

Do not make FileCheck depend on unstable temporary names.

Do not use `CHECK-NEXT` when unrelated instructions may legally appear.

Do not regenerate hundreds of checks without reviewing the output.

Do not describe only what the patch does; explain why it is necessary.

Do not assume one local target proves all target-specific behavior.

Do not tell readers to mail `llvm-commits` as the primary submission path;
GitHub PRs are current.

Do not stack unrelated cleanup into a correctness fix.

Do not force-push a shared branch without understanding who consumes it.

## Neighbors

Git history and blame explain local conventions.

Build bots and CI provide broader platform coverage.

Reviewers familiar with a pass can identify invariants not obvious from one
test.

Release notes may be appropriate for user-visible changes.

Code owners and component maintainers help route the PR.

Follow-up PRs can split large refactors from behavior changes.

## Check yourself (with answers)

1. What is the current primary path for an LLVM patch?

   Answer: a GitHub pull request against `llvm/llvm-project`.

2. Where should a transform regression test normally live?

   Answer: under the relevant `llvm/test` subtree, commonly
   `llvm/test/Transforms/<pass-name>/`.

3. What should a commit message explain?

   Answer: the affected area, what changed, and especially why the change is
   needed, with important constraints or test context.

4. When is `update_test_checks.py` appropriate?

   Answer: when the test style uses generated IR checks; generated changes must
   still be reviewed.

5. Name a focused test target style.

   Answer: `ninja check-llvm-transforms-instcombine`, when that target exists in
   the configured build.

