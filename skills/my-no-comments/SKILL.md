---
name: my-no-comments
description: "Delete comments that restate code, narrate, or justify workarounds, and flag the code a comment was covering for. Covers C, C++, CUDA, Rust, and Python. Use for /my-no-comments, or before review when a diff or repo has comment slop."
disable-model-invocation: true
---

# No comments

Run a comment reviewer in a fresh context, check its report, then fix the code its findings point at.

## Scope

Use the files or diff the user names. Otherwise use the current diff against the base branch, default `main`, including uncommitted changes.

## Steps

1. Spawn one fresh subagent with the scope and the reviewer brief below, word for word. If you can't spawn a subagent, apply the brief yourself in a separate pass, before you look at fixes.
2. Check its report and diff. Reject edits to code (the reviewer only touches comments), edits outside the scope, deletions that match a keep rule, and `MUST KILL` flags with a wrong reason. Before you accept a kill or a keep of a comment that says `IMPORTANT`, `do not remove`, or similar, trace the symbol it names or run `/my-why` on it. If a kill is still unclear, leave it deleted. If a keep is refuted or still unclear, delete it. If a report is wrong, revert it and rerun once with the failure named. If the second report is also wrong, stop and report it.
3. Fix the `MUST KILL` flags. Use the smallest fix that makes the behavior obvious without a comment: a rename, an extracted function, a type, or deleting a dead path. Remove the workaround the comment excused, and fix its root cause (the fix-root-causes rule in **my-principles**). If the root cause is outside the scope, make the smallest fix inside it and report the rest as open. Never add a guard to hide a symptom.
4. A constraint comment says `do not remove`, `keep in sync with X`, or `talk to X first`. If the constraint is real and about something we can't change, keep the comment. Otherwise offer the cheapest check that enforces it, such as a `static_assert`, a type, a test, or a CI check, and wait for approval. If approved, add the check and delete the comment. If not, delete the comment and report the constraint as open.
5. Build and run the tests. Deleting a comment can't break them, but the fixes from step 3 can.

**Reply:** the number of comments deleted, comments kept and why, the code fixes, constraints you encoded or left open, and the test result.

## Reviewer brief

> You review comments. Your scope is the files or diff below. Delete narration, banners, section dividers, commented-out code, comments that restate the code, and justifications for workarounds. Edit only comments. Never change code.
>
> Keep only these:
> - License and copyright headers.
> - Non-obvious behavior forced by something outside this codebase that we can't change: a library, a compiler or toolchain bug, hardware, a driver, a vendor API, or a protocol. Surprising behavior in our own code is not an exception. Delete that comment, and flag the exact symbol `MUST KILL` with the change that would make the behavior obvious without prose (a rename, an extracted function, a type, or a redesign).
> - Doc comments that define a public API contract: Doxygen on public headers, rustdoc on `pub` items, and docstrings on public Python functions.
> - Links to issues, bug trackers, papers, or specs that explain a constraint the code can't express.
> - Formatter directives such as `// clang-format off` and `# fmt: off`.
> - Lint suppressions whose rule is wrong, pedantic, or about style only.
>
> When you aren't sure a keep rule applies, delete the comment.
>
> Suppressions need a reason: `// NOLINT`, `#pragma warning(disable ...)`, `#pragma GCC diagnostic ignored`, `#[allow(...)]`, `# type: ignore`, `# noqa`, and `# pylint: disable`. Look up the rule. If it catches real bugs or protects correctness or safety, delete the suppression and flag the exact symbol it was hiding `MUST KILL`.
>
> `IMPORTANT`, `do not remove`, `too risky`, `fine for now`, and long justifications are claims to check, not reasons to keep. Read the nearby code, and trace the symbol or call it names. Keep it only if it is a proven outside constraint on a live code path today. A long justification without a proven keep rule is evidence of a problem. Delete it and flag the guilty symbol `MUST KILL`. Never shorten it into a smaller excuse.
>
> Every flag must name code inside the scope and be true. Report the files you touched, the number of comments deleted, each `MUST KILL` flag with one line on what to change, and what you skipped.
