# Architecture: shape it so it stays easy to change

Two jobs: design modules that are easy to use and test, and make real technology decisions explicitly.

## Vocabulary (use these words consistently)

- **Module:** anything with an interface and an implementation: a function, class, package or a whole vertical slice.
- **Interface:** everything a caller must know to use it correctly: types, but also invariants, ordering rules, error modes, required config, performance.
- **Depth:** how much behaviour a caller gets per unit of interface they must learn. **Deep** = small interface, lots behind it (good). **Shallow** = interface nearly as complex as what's behind it (avoid).
- **Seam:** the place where behaviour can be swapped without editing that place: where an interface lives.
- **Adapter:** a concrete thing plugged into a seam (Postgres repo, in-memory fake).
- **Leverage** (callers' gain from depth) and **locality** (maintainers' gain: change, bugs and knowledge sit in one place).

## Design principles

1. **Aim for deep modules.** For each interface ask: can I remove a method? simplify a parameter? hide more inside?
2. **The deletion test.** Imagine deleting the module. If the complexity vanishes, it was a pass-through: merge it. If complexity reappears in every caller, it earns its keep.
3. **The interface is the test surface.** Tests and callers cross the same seam. If you need to test *past* the interface, the module is the wrong shape.
4. **One adapter is a hypothetical seam; two is a real one.** Don't add an abstraction until something actually varies across it.
5. **Testability:** accept dependencies instead of constructing them inside; return results instead of mutating shared state; keep the surface small.
6. **Hard to test = hard to use.** Treat painful test setup as design feedback.

## Design it twice

For any important interface, sketch 2–3 radically different versions before choosing (different granularity, different ownership of state, sync vs async, etc.). Compare them on depth, locality and where the seam sits. Pick one and write down why. When subagents are available, have each design one version independently.

## Technology decisions: write an ADR

When choosing between real options (database, queue, framework, hosting, state management), write a short Architecture Decision Record:

```markdown
# ADR-NNN: <title>
Status: Proposed | Accepted | Superseded   Date: YYYY-MM-DD

## Context
The situation and the forces at play (constraints, deadlines, scale, team skills).

## Options considered
### A: <name>   complexity / cost / scalability / familiarity, pros, cons
### B: <name>   same format

## Decision
What we'll do and the main reason.

## Consequences
What becomes easier. What becomes harder. What to revisit, and when.
```

Always state constraints and non-functional needs up front: latency, cost, offline use, team expertise, maintenance burden. They usually decide the answer more than features do.

## Reviewing an existing design or codebase

1. Read the code that matters and any ADRs or architecture notes first.
2. Look for: shallow pass-through layers; the same knowledge spread across many callers; seams with one adapter that only add indirection; modules you can't test without reaching inside; shared mutable state crossing modules.
3. Propose the smallest restructuring with the biggest locality win. Show before/after interfaces, not just prose.
4. Order refactors so tests stay green at every step. Never mix a refactor with a behaviour change in one step.

## Output of this phase

- Module map: each module, its interface in a few lines, and where the seams are.
- ADRs for real technology choices.
- A step-by-step build plan in small, independently testable increments, each with how it will be verified.
