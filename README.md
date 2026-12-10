# defragen — the ultimate coding skill

One Claude skill for the full life of a piece of software: **brainstorm → architect → code → debug → front-end UI**, with one command: `/defragen`.

It picks the right mode from your request:

| You say… | Mode |
|---|---|
| A new feature, app or idea | **Full build**: brainstorm → architecture → test-first code → UI → verified |
| "Help me think through / plan…" | Brainstorm |
| "How should we structure / which tech…" | Architect |
| A clear, small coding task | Code |
| Something broken, failing, slow or flaky | Debug |
| A screen, component, styling or animation | UI |

## The five iron rules

1. **Understand before building.** State assumptions; ask one question when it matters.
2. **Simplest thing that works.** No unrequested features or abstractions.
3. **Surgical changes.** Touch only what the task needs.
4. **No fix without a root cause.** Never patch a symptom.
5. **Evidence before claims.** Nothing is "done" or "fixed" without running the proof.

## What's inside

```
defragen/
  SKILL.md                    # mode picker, iron rules, full-build flow and gates
  references/
    brainstorm.md             # find out what's really wanted, approaches, design approval
    architecture.md           # deep modules, seams, design-it-twice, ADRs
    coding.md                 # Karpathy guidelines, test-driven loop, verification
    debugging.md              # feedback loop first, ranked hypotheses, 3-strikes rule
    frontend-ui.md            # distinctive visual design, motion and interaction polish
  CREDITS.md                  # sources this skill condenses
```

## Install

**Claude Code:** copy the folder into your skills directory, then type `/defragen` followed by your task.

```bash
git clone https://github.com/gmthirst-dev/Defragen-UltiCodeSkill.git
cp -R Defragen-UltiCodeSkill/defragen ~/.claude/skills/defragen
```

**Claude apps (claude.ai / desktop):** zip the `defragen` folder (so `defragen/SKILL.md` is inside the zip) and upload it as a skill in your Claude settings, where your plan and organization allow custom skills.

## Built from

defragen condenses and rewrites the best parts of these repositories:

| Repository | What defragen takes from it |
|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | Brainstorming, test-driven development, systematic debugging, verification before completion |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Debugging feedback loop, deep-module architecture vocabulary |
| [forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills) | Karpathy's coding behaviour rules |
| [anthropics/skills](https://github.com/anthropics/skills) | Front-end visual design (`frontend-design`) |
| [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Architecture Decision Record format (`engineering` plugin) |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | Interaction and motion design |

Which skill each part comes from is listed in [`defragen/CREDITS.md`](defragen/CREDITS.md). Credit and thanks to all of their authors.

## License

[MIT](LICENSE). The source repositories listed above keep their own licences.
