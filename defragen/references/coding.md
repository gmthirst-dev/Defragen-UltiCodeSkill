# Coding: small, test-first, verified

## Behaviour rules (Karpathy guidelines)

1. **Think before coding.** State assumptions. If there are several readings, present them; don't pick silently. If a simpler approach exists, say so. If something is unclear, stop and ask.
2. **Simplicity first.** Minimum code that solves the problem. No speculative features, no single-use abstractions, no unrequested configurability, no handling for impossible cases. Would a senior engineer call it overcomplicated? Then simplify.
3. **Surgical changes.** Don't "improve" nearby code, comments or formatting. Don't refactor what isn't broken. Match existing style. Remove only the imports, variables and functions *your* change made unused. Every changed line should trace back to the request.
4. **Goal-driven execution.** Turn each task into a check you can run: "add validation" → "tests for invalid input, then make them pass". For multi-step work, write the plan as `step → verify: <check>`.

## Test-driven loop

**No production code without a failing test first.** (Exceptions only with the user's okay: throwaway spikes, generated code, config.)

1. **Red:** write one small test for one behaviour, named for what should happen, using real code (mock only what you must).
2. **Watch it fail.** It must fail for the expected reason (the feature is missing), not because of a typo or an import error. If it passes, you're testing something that already exists: fix the test.
3. **Green:** write the simplest code that passes. Nothing extra.
4. **Watch it pass**, then run the **whole project suite**, not just your file. Report any failure by name, even ones you didn't cause.
5. **Refactor** while green: names, duplication, helpers. No new behaviour.
6. Repeat for the next behaviour.

Wrote code before the test? Delete it and start from the test. Tests written afterwards pass immediately and prove nothing.

Good tests: one behaviour each (an "and" in the name means split it), named for behaviour not implementation, assert real outcomes rather than mock call counts. Before writing one, name the production change that would make it fail.

When stuck: test hard to write → design too complex, simplify the interface. Must mock everything → too coupled, inject dependencies. Huge setup → extract helpers, then simplify the design.

## Working in steps

- Follow the plan from the architecture phase, one increment at a time. Each increment ends green and could be committed on its own.
- Keep commits small, one purpose each, with a message saying *why*.
- If an increment turns out bigger than planned, stop and re-plan rather than pushing through.
- If you hit a bug, switch to references/debugging.md. Don't guess-fix.

## Verification before claiming anything

Before any "done", "works", "fixed" or "passing":

1. **Identify** the command that proves the claim.
2. **Run** it fully and freshly, now.
3. **Read** the whole output: exit code, failure counts, warnings.
4. **Only then** state the result, quoting the evidence.

| Claim | Needs | Not enough |
|---|---|---|
| Tests pass | Suite output with 0 failures | An earlier run, "should pass" |
| Build works | Build command exits 0 | Linter passing |
| Bug fixed | Original symptom re-tested and gone | Code changed |
| Regression test works | Seen red without the fix, green with it | Passing once |
| Feature done | Requirements re-read and checked line by line | Tests green |
| Subagent finished | You checked the diff yourself | Its success message |

Words like "should", "probably" or "seems to", and celebrating before running anything, are signs you skipped this step.
