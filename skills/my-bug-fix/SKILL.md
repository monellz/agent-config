---
name: my-bug-fix
description: "Fix a bug from evidence: reproduce it, narrow the cause by elimination, fix the root cause, and verify on the same repro. Use for /my-bug-fix, crashes, wrong results, hangs, races, and numerical errors."
disable-model-invocation: true
---

# Bug fix

You own this task. Every line you ship traces to runtime evidence. A change that "might help" is a hypothesis, not a fix, and it doesn't ship. When evidence refutes a hypothesis, revert what it motivated. Ship the smallest change the evidence justifies.

1. **Reproduce it yourself.** Run the failing case before you read code for a theory. If it won't reproduce, build the trigger: shrink the input, pin the thread count and the seed, force the schedule, or add instrumentation until it fires. For intermittent bugs, run it in a loop and record how often it fails. Ask the user only for something you can't reach, such as their hardware or their data, and say exactly what you need.
2. **Narrow the cause by elimination.** List the candidate causes, then rule them out until one survives. Each round, take the test that removes the most candidates, run it, and drop what it rules out. Use the tools that fit: `git bisect` for regressions, `gdb` or `lldb`, sanitizers (`-fsanitize=address,undefined,thread`), `valgrind`, `compute-sanitizer` for CUDA, `RUST_BACKTRACE=1` and Miri for Rust, and `pdb` or `faulthandler` for Python. When program state is unclear, log it and read it from a real run. Don't guess. Use **my-why** for the history of the code involved. Confirm the surviving mechanism with runtime evidence before you plan a fix.
3. **Plan the fix at the root cause** (the fix-root-causes rule in **my-principles**). Don't add a guard, a retry, or a clamp around the symptom unless the state that triggers it is legitimate.
4. **Verify on the same repro.** The original failing case now passes. For intermittent bugs, run it as many times as it took to fail before, and more. A pass that ran a different path, or an inconclusive run, is not a pass. Say so. Unit tests show branch behavior, not that the bug is gone.
5. **Commit the failing repro before the fix.** When the bug has a cheap local test, follow **my-tdd**. Skip that when the test would be slow, need special hardware, or be unclear, and keep the repro script instead.

**Reply:** what was broken, the root cause, the fix, and how you verified it. Paste the failing and then passing output verbatim.
