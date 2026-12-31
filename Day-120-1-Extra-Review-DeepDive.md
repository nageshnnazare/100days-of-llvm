# Day 120 Extra: LLVM review and patch hygiene

Main note: [Day-120-0-Upstream-a-Patch.md](Day-120-0-Upstream-a-Patch.md). Examples: [Day-120-2-Extra-Patch-Examples.md](Day-120-2-Extra-Patch-Examples.md).

This deep dive treats a patch as a small engineering argument: a reproducible
problem, a justified implementation, and a test that would fail without the
fix.  The project policy and contributing guide remain the authoritative
references as process evolves.

## Source map

Read [`llvm/docs/DeveloperPolicy.rst`](https://github.com/llvm/llvm-project/blob/main/llvm/docs/DeveloperPolicy.rst).

Read [`llvm/docs/Contributing.rst`](https://github.com/llvm/llvm-project/blob/main/llvm/docs/Contributing.rst).

LLVM tests are generally lit tests executed through `llvm-lit`.

`FileCheck` verifies textual tool output.

The GitHub PR hosts review and CI for changes to `llvm/llvm-project`.

Phabricator is retired and is not the primary path for a new patch.

## Diagram

```text
             evidence loop
   reproduce -> minimize -> test
       ^                    |
       |                    v
   review <- PR diff <- implement
       |                    |
       +------ CI ----------+
```

The author begins with a reproducible observation rather than an unbounded
refactor.  Minimization turns it into a test that names the intended invariant.
Implementation changes should make that test pass without weakening unrelated
behavior.  Review and CI supply independent evidence and often reveal missing
cases.  A failed check or review comment sends the patch back through the same
evidence loop.

## Finding the right change

Search by pass name, diagnostic text, operation name, and existing test.

Read the caller and callee around the suspected logic.

Identify the invariant the implementation is expected to maintain.

Check whether an existing utility already performs the needed analysis.

Avoid duplicating a helper with subtly different behavior.

Look for target-specific tests if the issue involves code generation.

Use `git log` to understand why nearby code has its current shape.

Do not infer project policy from one old commit.

## Test design

A good test has a focused input and a clear expected property.

The `RUN` line should invoke the smallest relevant tool pipeline.

`CHECK-LABEL` isolates a function or test case when useful.

`CHECK` expresses required patterns without overconstraining order.

`CHECK-NEXT` should be used only when adjacency is part of the invariant.

`CHECK-NOT` can guard against a regression, but broad negative checks are
fragile.

Multiple prefixes can test variants without duplicating the entire input.

Targeted tests should avoid accidental dependence on host-specific details.

## Generated checks

`update_test_checks.py` can generate checks from tool output.

It is useful for tests that validate a broad, stable IR shape.

It is not a substitute for choosing the right test invariant.

Run it with the same tool and pass pipeline used by the test.

Review the generated diff for accidental churn.

Keep hand-written checks when they communicate a narrow semantic property more
clearly.

When LLVM output changes legitimately, regenerate only the affected checks.

## Commit structure

A commit should be independently understandable.

The subject normally starts with a component such as `[LoopVectorize]`.

The body states the old behavior and why it is incorrect or insufficient.

Mention important legality, performance, or compatibility constraints.

Describe the test coverage in the body when useful.

Avoid a commit message that merely says “fix tests.”

Keep formatting-only changes separate when they obscure the behavior change.

## PR construction

Push a branch containing the focused commit or commits.

Open a GitHub PR against the intended upstream branch.

Describe the reproducer, design, and validation in the PR body.

Link related issues or prior discussions when they clarify motivation.

Use a stack of PRs when a large change naturally separates into dependent,
reviewable pieces.

Make dependencies explicit in each PR.

Keep each PR mergeable when possible.

## Review comments

Read a comment as a question about an invariant, not merely a textual edit.

If the comment is correct, change the code and add or improve the test.

If the comment is not applicable, explain the concrete reason with evidence.

Resolve conversations only after the concern is addressed.

Do not hide a behavior change inside a response-only cleanup.

Re-run focused tests after revisions.

Rebase or update a stack carefully so dependent reviewers can follow it.

## CI and local testing

Start with the smallest test file.

Run the relevant `llvm-lit` suite.

Run a Ninja check target when configured.

Run formatting and static checks required by the area.

Consider debug, release, and target variants for code-generation changes.

A passing local test does not replace CI's broader matrix.

A failing unrelated builder should be distinguished from a patch regression.

## Review checklist

Does the test fail on the baseline?

Does the patch preserve the affected invariant?

Are error paths and unusual control flow covered?

Are diagnostics stable and actionable?

Is the cost model or compile-time impact understood?

Does the commit message explain why?

Are generated checks reviewed?

Is the PR split at a useful dependency boundary?

## Anti-patterns

A giant patch with no reproducer is hard to review.

A test that checks only a temporary block name is brittle.

A broad `CHECK-NOT` can fail for unrelated legal output.

Updating every generated check can hide the real regression.

A PR that mixes refactoring, formatting, and behavior changes slows diagnosis.

Using an obsolete submission path misleads new contributors.

## Summary

LLVM review is an evidence-driven loop.

The test states the invariant, the implementation enforces it, and the commit
message explains the reason.

GitHub PR review and CI are the current upstream workflow.

Small, stacked changes make difficult compiler work easier to validate.

