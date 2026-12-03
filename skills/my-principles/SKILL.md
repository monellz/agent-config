---
name: my-principles
description: "Seven working rules for engineering work: explain the number, prove it works, fix root causes, work in verifiable units, subtract before you add, separate before you serialize shared state, and test behavior instead of implementation. Apply when measuring, debugging, sequencing changes, writing concurrent code, or writing tests."
---

# Principles

## Explain the number

Apply before you measure, and before you trust, report, or act on a number you measured.

- Write the decision before you run. Name the result that would change it, and the noise floor. Stop when the run-to-run spread is larger than the effect.
- Ask "why not double?" Name the resource or code path that bounds the result, from a profile or counters taken during a run. A guess from reading the code is not a limiter.
- List what else the number could be measuring and rule out each one with evidence: errors, skipped or cached work, code that never ran, an untuned side, noise, or a piece too small to matter.
- Keep the run count, the spread, and the limiter with the number.

For a performance number, run the **my-benchmark-checklist** skill.

## Prove it works

Apply after you finish a task, before you call it done. Check the real thing directly: run it, read the actual value, and inspect the diff. Proxies such as file times, self-reports, cached output, and "it compiles" don't count. When a check fails, suspect the way you observed it before you suspect the system.

Script the check when you can. A script that reruns the comparison beats a one-time look.

## Fix root causes

Apply when debugging. Fix the fault, not the place where it showed up. The root cause is the first place the system did something it should not do, or failed to handle a state it should handle.

- Reproduce first. Ask "why" until the answer is a wrong decision in the code. When stuck, instrument and read the actual state.
- Ask whether the state that triggered the symptom is legitimate. If it is, handle it where the code broke. If it should never exist, a check there hides the bug, so find what produced it. Guards, retries, swallowed errors, clamped values, and discarded state are the usual ways to hide a bug.
- Fix the pattern, not the instance. Find every place with the same fault.
- If the deciding fact took a deep dig, propose a cheap, always-on signal that would have shown it at first look.

## Work in verifiable units

Apply to multi-step work and to how you stack commits. Order the work as small units that each end in a state you can check, and don't move on until the current one passes. Each unit is: known-good state, one change, run the check, continue. Run the check even when a tool makes the edits.

Deliver in the order that proves the work: the failing test before the fix, the removal before the reshape, and the baseline before the change. Each commit stands on its own.

## Subtract before you add

Apply when you plan an addition, a refactor, or a rewrite. Remove complexity first, then build on the simpler base.

- Remove before you build.
- Get to the minimum before you polish.
- Design for the usage you observe, not for edge cases you imagine.
- Add no validators, parsers, or guards beyond what the spec demands.
- Delete a reference that has no new content instead of leaving a stub.

## Separate before you serialize shared state

Apply when concurrent actors might write the same file, buffer, key, or object. First ask whether they need one shared object, or are each producing independent results. Default to giving each actor its own output, such as a per-thread buffer, a per-rank file, or a per-block partial result, and combine them where they are read. Two workers that write their own field into one struct still share it.

Serialize access only when one shared write target is a real requirement, and then do it structurally: a lock, a single writer, atomics, a reduction, or sequential phases. A comment is not concurrency control.

## Test behavior, not implementation

Apply when you write, change, or keep a test. A test is a claim about what users of the code can observe through its interface: return values, errors, state they can read back, and effects on other systems. Private helpers, internal call order, and intermediate data are implementation.

Judge each test against two imagined edits:

- Break the behavior, with a wrong value or a skipped or doubled effect. If the test still passes, it proves nothing. The usual causes are a loose assertion, an expected value computed by the code under test, and an assertion on data the test built itself.
- Change the internals and keep every observable result. If the test fails, it is pinned to the implementation.

Keep a test that catches the first edit and survives the second. Rewrite or delete the rest. Drive the code through its public interface with a concrete input, and derive the expected value from the requirement. For numerical code, derive the tolerance from the data type and the algorithm, not from the current output.
