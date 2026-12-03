---
name: my-interrogate
description: "Adversarial review: independent reviewers try to break a change or a design, and only findings proven by a run survive. Use for /my-interrogate, 'challenge this', 'stress test this code', 'find blind spots', or 'tear this apart'."
disable-model-invocation: true
---

# Interrogate

Independent adversaries try to break a change or a design. A finding survives only when a run proves it. Report the findings. Don't apply fixes.

## Frame

The scope is what the user names. Otherwise it is the branch diff from its merge base with the base branch, through the working tree. State the intent with **my-in-your-own-words**, from the user's message, the commits, and the PR description. Ask the user when the intent is unclear.

## Fan out

1. Create one git worktree per adversary from the current commit, and copy the scope's uncommitted changes into each.
2. Spawn three adversaries in parallel, each as a fresh subagent working in its own worktree. Use different models when your tool lets you choose, because different models find different failures. If you can't spawn subagents, run the brief yourself three times with a different focus each time: correctness, concurrency and resources, and edge-case inputs.
3. Give each adversary the scope, the intent, its worktree path, and this brief:

> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, a sanitizer report, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

## Verify

Rerun each finding's command yourself. Keep a finding when the output shows the failure and the failure breaks the intent. Drop the rest. Merge findings that share a root cause. Keep every verified finding from every adversary, not one adversary's list. Remove the worktrees when you finish.

## Output

- **Intent:** the restatement.
- **Findings:** for each verified finding, the command, its output, how it breaks the intent, and the adversaries that found it. Say "no verified findings" when none survive.
- **Dropped:** for each adversary, the count of dropped findings and why.
