---
name: my-hillclimb
description: "Improve one measurable number step by step against a target: freeze a harness, try one change at a time, keep it only if it beats the noise, and log every attempt. Fits kernel tuning, throughput, latency, and memory work. Use for 'make X N% faster' or 'tune this until'. For a one-off fix, use my-perf-issue."
disable-model-invocation: true
---

# Hillclimb

You own the metric and the integrity of the experiment. Use this for steady improvement of one measurable thing against a target. A one-off fix is the **my-perf-issue** skill.

Core rule: one change, one measurement, keep or revert. Never stack untested changes, and never claim a win from reading the code.

1. Ground the workload before you choose the metric. Profile the target. Name the workload dimensions that can move the result, such as problem size, shape, data type, batch size, sparsity, and thread or GPU count. Pick a case that reproduces the user's complaint. If no case reproduces it, fix the reproduction before you climb. Then fix one metric, which direction is better, and a stop rule that pairs a target with a minimum number of attempts, so a lucky early win can't end the run. For example: "at least 30% faster than baseline, and at least 10 attempts". Use the user's numbers when they give them.
2. Build the measurement harness, prove it is sensitive, then freeze it. Run contrasting workloads and confirm the target case shows the problem while easier cases separate as expected. If the harness can't tell them apart, change the workload or the metric. Vet the harness with the **my-benchmark-checklist** skill before you freeze it. Make it print a correctness check against the reference and a count of the work done. Once frozen, one command prints the metric as the median of N runs. Record the baseline and a passing run of the regression tests before any change.
3. Open a decision log: a `decision.tsv` outside the repo or gitignored, with one row per attempt. Columns: id, hypothesis, change, before, after, delta, tests, verdict (kept or reverted), note. Read it before each attempt.
4. Ground each hypothesis in a mechanism the profile shows, such as "the kernel is L2-bound because each block re-reads B, so tile B into shared memory". "Try unrolling" is not a hypothesis. Order hypotheses by the fix order in the **my-perf-issue** skill, cheapest first.
5. Loop, one hypothesis per attempt:
   - Make one change with a tight scope. When several independent hypotheses are open, try them in parallel, each in its own git worktree.
   - Measure before and after with the frozen harness, and run the regression tests and the correctness check.
   - Keep the change only when the metric moves past the noise and the checks pass. Otherwise revert it completely. A tweak that "might help" is not kept.
   - Make one commit per kept change, staging only the files you changed. Log the row either way.
6. Push past the first plateau. After several rejects in a row, switch category, combine near-misses, profile again, or try something more radical before you call the hill climbed. Correctness and simplicity outrank the number. Revert a win that breaks behavior, and keep a simplification that holds the number.
7. Stop when the stop rule is met, or when the remaining ideas are not worth their cost. Don't relax the stop rule to meet it, and don't stop while cheap untried hypotheses remain. If you are stuck, say so.

**Reply:** the metric and the target, baseline to final with the percent change, the number of attempts (kept and reverted), each kept change on one line, the `decision.tsv` path, and the next idea you would try.
