---
name: defragen
description: All-in-one software engineering workflow covering brainstorming, architecture, coding, debugging and front-end UI. Use when the user types /defragen (with or without a task), or asks to run the defragen workflow on a feature, bug, design or UI.
---

# defragen

One skill for the full life of a piece of software: figure out what to build, shape it, build it, fix it, and make it look and feel right. It merges the strongest practices from Superpowers, Matt Pocock's skills, Andrej Karpathy's guidelines, Anthropic's frontend-design and Emil Kowalski's design engineering (see CREDITS.md).

## Step 0: pick the mode

Read the request after `/defragen` and choose. Say the mode in one line, then go.

| The request is… | Mode | Load |
|---|---|---|
| A new feature, app, idea, or "build X" with open questions | **Full build**: brainstorm → architect → code → UI (if any) → verify | all, in order |
| "Help me think through / plan / what should we build" | **Brainstorm** | references/brainstorm.md |
| "How should we structure / which tech / review this design / refactor" | **Architect** | references/architecture.md |
| A clear, small coding task | **Code** | references/coding.md |
| Something broken, failing, throwing, slow, flaky | **Debug** | references/debugging.md, then coding.md for the fix |
| A screen, page, component, styling, animation, "make it look/feel better" | **UI** | references/frontend-ui.md, plus coding.md when writing code |
| `/defragen` with nothing after it | Ask one question: "What are we working on, and is it new, broken, or a look-and-feel change?" | — |

Load only the reference files the mode needs, and read each one fully before acting on it.

If a mode's full original skill is installed (superpowers:brainstorming, superpowers:systematic-debugging, mattpocock-skills:diagnosing-bugs, mattpocock-skills:codebase-design, frontend-design, emil:emil-design-eng, emil:animate), you may load it for extra depth. The reference files here are self-contained and enough on their own.

## The five iron rules (every mode)

1. **Understand before building.** State assumptions. If something that changes what gets built is unclear, ask one question. Don't guess silently.
2. **Simplest thing that works.** No features, options or abstractions that weren't asked for. If 200 lines could be 50, rewrite.
3. **Surgical changes.** Touch only what the task needs. Match the existing style. Mention unrelated problems; don't fix them uninvited.
4. **No fix without a root cause.** Never patch a symptom. Find out why first.
5. **Evidence before claims.** Never say "done", "fixed" or "passing" without running the command that proves it in this turn and reading its output.

## Full build flow

```
Brainstorm ──► approach picked + short design approved
   │
Architect ───► modules, interfaces, seams; ADR if a real tech choice
   │
Code ────────► test-first, small steps, each verified
   │
UI ──────────► design plan → build → self-critique (only if there is UI)
   │
Verify ──────► full test suite, build, run the app; report with evidence
```

Gates:
- No production code until the user approves the design (small change: a few lines; project: a written design doc). A throwaway spike the user agreed to is the exception, and it stays throwaway.
- If, while coding, 3 fixes in a row fail, stop and go back to Architect: the design is the problem.
- If the work grows mid-task, say so and step up a size.

## Size the work

| Size | What you produce before coding |
|---|---|
| Tiny (one clear change) | Nothing. Do it, verify, report. |
| Small change | A 3–6 line design in chat, approved |
| Project | A design doc file (`docs/design/YYYY-MM-DD-<topic>.md` in a repo) plus a step plan, approved |

## Reporting

End every mode with: what changed, the verification you ran and its result, anything you left alone on purpose, and one next step if there is a real one. No victory language before evidence.
