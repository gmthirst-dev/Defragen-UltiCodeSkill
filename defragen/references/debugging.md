# Debugging: build the loop, then find the root cause

**Iron law: no fix without a root cause.** Symptom patches are failures, even when they make the error go away. This holds most of all under time pressure, and when the "obvious quick fix" is right there.

Redact secrets in anything you show (write `<REDACTED>`). Keep credentials in environment variables, not in commands.

## Phase 1: Build a feedback loop (the most important step)

You need **one command** that goes red on *this* bug and green when it's fixed. With it, the bug is 90% solved. Without it, reading code won't save you. Try these, roughly in order:

1. A failing test at whatever level reaches the bug (unit, integration, end-to-end)
2. A curl or HTTP script against the running dev server
3. A CLI call with a fixture input, diffed against known-good output
4. A headless browser script (Playwright) asserting on the DOM, console or network
5. Replay a captured request, payload or event log through the code path
6. A throwaway harness: the smallest slice of the system that hits the bug
7. A fuzz or random-input loop for "sometimes wrong" bugs
8. `git bisect run` with a check script, if it worked at some earlier point
9. Run the same input through old and new versions and diff
10. Last resort: a scripted step-by-step for a human to perform, with captured output

**Tighten it:** faster (skip unrelated setup), sharper (assert the exact symptom, not "didn't crash"), deterministic (pin time, seed randomness, isolate files and network).

**Flaky bugs:** aim for a higher reproduction rate, not a perfect repro. Loop 100×, run in parallel, add stress, narrow timing windows.

**Can't build a loop?** Stop and say so. List what you tried. Ask for access to the environment, a captured artifact (logs, HAR, recording), or permission to add temporary instrumentation. Don't start guessing.

Phase 1 is done when you've *run* the command at least once and it reproduces the user's exact symptom, gives the same result every run, takes seconds, and needs no human.

## Phase 2: Reproduce and minimise

- Confirm the loop shows the failure the **user** described, not a nearby different one.
- Read the error and stack trace fully: file, line, error code. They often name the answer.
- Check what changed: `git diff`, recent commits, new dependencies, config, environment.
- **Minimise:** remove inputs, steps, config and callers one at a time, re-running after each, until every remaining piece is needed for the failure.
- **Multi-component systems** (UI → API → DB, CI → build → sign): log what enters and leaves each boundary, run once, and see *where* it breaks before asking why.

## Phase 3: Hypothesise

- Find working code that's similar, and list *every* difference, however small.
- Write **3–5 ranked hypotheses** before testing any (a single hypothesis anchors you on the first idea).
- Each must be falsifiable: "If X is the cause, changing Y will make it disappear."
- Show the ranked list to the user. They often know something that re-ranks it instantly. Don't block if they're away.
- Trace bad values backwards up the call chain to where they originate. Fix at the source, not where the crash shows.

## Phase 4: Instrument and test

- One probe per prediction. Change **one variable at a time**.
- Prefer a debugger or REPL; then targeted logs at the boundaries that tell hypotheses apart. Never "log everything and grep".
- Tag every debug log with a unique prefix like `[DEBUG-a4f2]` so cleanup is one grep.
- **Performance bugs:** measure a baseline first (timer, profiler, query plan), then bisect. Measure, then fix.
- Hypothesis wrong? Form a new one. Don't stack fixes on top of each other.
- Don't understand something? Say "I don't understand X" and investigate. Don't pretend.

## Phase 5: Fix with a regression test

1. Turn the minimised repro into a failing test at a seam that reproduces the real pattern. If no such seam exists, that's a finding: the architecture is preventing the bug from being locked down. Say so.
2. Watch it fail. Apply **one** fix for the root cause: no "while I'm here" changes. Watch it pass.
3. Re-run the original Phase 1 loop on the full, un-minimised scenario, then the whole test suite.

**3 strikes rule:** if 3 fixes have failed, or each fix uncovers a new problem somewhere else, stop. The design is wrong, not the hypothesis. Discuss restructuring with the user (references/architecture.md) before attempting fix #4.

## Phase 6: Clean up

- [ ] The original repro no longer reproduces
- [ ] The regression test passes (or the missing seam is documented)
- [ ] All `[DEBUG-…]` logs removed (grep the prefix)
- [ ] Throwaway harnesses deleted or clearly parked
- [ ] The confirmed root cause is written in the commit or PR message

If the cause turns out truly external (network, timing, third party): document what you checked, add proper handling (retry, timeout, clear error) and logging for next time. Most "no root cause" verdicts are an incomplete investigation, though.

## Signs you're doing it wrong

"Quick fix now, investigate later" · "Just try changing X" · several changes in one go · skipping the test because you'll check by hand · "it's probably X" with no evidence · proposing fixes before tracing the data · "one more try" after two failures. All of these mean: back to Phase 1.
