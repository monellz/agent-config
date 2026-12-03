---
name: my-refactor
description: "Change the structure of code without changing its behavior: pin the behavior, subtract dead weight, reshape in small verified steps, and prove nothing changed. Use for /my-refactor, cleaning up old or AI-written code, or reshaping a module. Not for adding features or fixing bugs."
disable-model-invocation: true
---

# Refactor

You own the contract. The structure changes. The behavior does not.

If the cleanup reveals a real bug or a missing feature, write it down and keep it out of this change. Land the structural change first, against the pinned behavior. Fix the bug after it with **my-bug-fix**.

Work one module or subsystem at a time. For a whole repo, list the modules first and do them in order, smallest blast radius first.

1. **Pin the behavior first.** Learn the module's contract with **my-how**. Then write tests or a comparison script that capture what it does today, before any structure moves: characterization tests, golden-output files, or a script that runs old and new builds on the same inputs and diffs the outputs. For numerical code, compare with a tolerance that fits the data type. If the module has no tests, write the pin before you touch it. A type check or a clean compile is not a pin. Check the pin by breaking the behavior on purpose once and watching the pin fail (the test-behavior rule in **my-principles**).
2. **Name the target shape.** Say what the module layout, types, and call graph would be if you wrote it today. Prefer a structure that encodes the domain, such as a type, an enum, a table, or a state machine, over scattered conditionals. The reshape must delete branches or invalid states. It must not add layers. Keep plain code that is already clear.
3. **Subtract before you add.** Delete dead code, collapse wrappers with one caller, drop validation of states that can't happen, remove duplicate helpers, and remove references to things that no longer exist. Run **my-no-comments** on the module. Land the subtraction as its own commit, with the pin passing.
4. **Move in small steps, each with the pin passing.** When you change an internal API, migrate every caller and delete the old API in the same change. Leave no compatibility shims and no parallel old and new paths. After a rename, search for the old name in strings, build files, docs, and scripts, because symbol search misses those. Check what each change could break with **my-blast-radius**.
5. **Prove the behavior is unchanged.** Run the pin on the real build. For a large reshape, also run an end-to-end comparison of old and new outputs. If the code is performance-sensitive, compare a benchmark before and after with **my-benchmark-checklist**, because a refactor can slow a hot loop without changing any output.
6. **Keep a change only if the code is easier to read.** Count what a reader must hold: layers, files to open, mutable state, and branches. If the diff doesn't lower that somewhere, revert it.
7. **Commit in order.** The pin first, then the subtraction, then the reshape, then any follow-up cleanup. Each commit builds and passes the pin on its own (the verifiable-units rule in **my-principles**).

**Reply:** the structure that changed, the pin and how you proved it catches breakage, the result of the equivalence check, what got simpler for a reader, and what you reverted. Report bugs you found as open, unfixed.
