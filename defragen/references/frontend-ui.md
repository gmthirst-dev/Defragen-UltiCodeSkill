# Front-end UI: distinctive design, interfaces that feel right

Two halves: **look** (visual design that isn't templated) and **feel** (interaction and motion polish). Then a quality floor and self-critique.

## Part 1: Visual design

Work like a studio design lead whose client rejected everything generic. Make deliberate choices specific to *this* brief. Spend your boldness in one place.

### Ground it in the subject

If the brief doesn't say what the product is, who it's for and the screen's main job, propose those and confirm. The subject's world (its industry, materials, vocabulary) is where distinctive choices come from. Use real content, never lorem ipsum.

### Two passes: plan, then build

**Pass 1: a compact design plan**
- **Colour:** 4–6 named hex values.
- **Type:** one or two families (if two, clearly distinct), with roles and a clear type scale.
- **Layout:** the concept in a sentence plus an ASCII wireframe; alignment rules.
- **Principles:** what makes this screen unique.

**Review the plan against the brief.** For each part ask: would I produce this for *any* similar page? If yes, change it and say what you changed and why. Common generated defaults to avoid unless the brief asks for them:
- a cream background with a serif display font and a terracotta accent
- near-black with one neon accent
- newspaper columns with hairline rules
- everything in identical rounded cards with the same soft shadow and decorative gradients
- an ALL-CAPS eyebrow label over every heading, "A · B · C" meta strings, "→" on every link, monospace for small labels
- one word in a headline singled out in italic or colour
- numbered markers (01/02/03) on content that isn't a sequence
- big-number-plus-small-label heroes by default

**Pass 2: build to the revised plan.** Watch CSS specificity (type-level and element-level selectors cancelling each other's spacing is a classic bug).

### Design principles

- **The hero** is the first thing seen: open with the most characteristic thing in the subject's world, in whatever form fits it best.
- **Typography carries personality.** Choose fonts deliberately; keep body lines under ~80 characters, and give serif body text a little more line height.
- **Structure is information.** Borders, numbering, labels and dividers should encode something, not decorate.
- **Motion:** one orchestrated moment beats scattered effects. Fade-and-slide on every section reads as generated. Motion that answers a user action is welcome.
- **Restraint:** one memorable element, everything around it quiet. Before finishing, remove one accessory.

### Interface copy

- Name things the way users understand them ("Notifications", not "Webhook config").
- Buttons say exactly what happens: "Save changes", not "Submit". Keep the same verb through the flow: a "Publish" button leads to a "Published" toast.
- Errors say what went wrong and how to fix it. No apologies, no vagueness. Empty states invite the next action.
- Sentence case, plain verbs, no filler. Each piece of text does one job.

## Part 2: Interaction and motion (Emil Kowalski's design engineering)

### Should it animate at all?

| How often users see it | Decision |
|---|---|
| 100+ times a day (keyboard shortcuts, command palette) | Never animate |
| Tens of times a day (hovers, list navigation) | Remove or keep minimal |
| Occasionally (modals, drawers, toasts) | Standard animation |
| Rarely (onboarding, celebrations) | Room for delight |

Never animate keyboard-triggered actions. Every animation needs a purpose: spatial consistency, showing a state change, explaining something, confirming input, or avoiding a jarring jump. "It looks cool" on something frequent is not a purpose.

### Easing and duration

- Entering or exiting → **ease-out**. Moving on screen → **ease-in-out**. Hover or colour → **ease**. Constant motion → **linear**. Never ease-in for UI: it feels sluggish.
- Use strong custom curves:
  ```css
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
  --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
  --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
  ```
- Durations: button press 100–160ms · tooltips 125–200ms · dropdowns 150–250ms · modals and drawers 200–500ms. Most UI motion stays under 300ms; faster feels more responsive.
- Springs (`{ type: "spring", duration: 0.5, bounce: 0.2 }`) suit drags, gestures and anything interruptible: they keep velocity when reversed. Keep bounce at 0.1–0.3, and use none in most UI.

### Component details that compound

- Pressable elements: `transform: scale(0.97)` on `:active` with a ~160ms ease-out transition.
- Never animate from `scale(0)`; start at `scale(0.95)` with `opacity: 0`.
- Popovers scale from their trigger (`transform-origin: var(--transform-origin)`). Modals stay centred.
- Tooltips: delay the first one; once one is open, neighbours open instantly with no animation.
- Animate `transform` and `opacity` only (cheap for the browser). Never `transition: all`; list exact properties.
- Make animations interruptible; prefer transitions over keyframes for state changes.

### Reviewing UI code

Present findings as one table:

| Before | After | Why |
|---|---|---|
| `transition: all 300ms` | `transition: transform 200ms var(--ease-out)` | Name exact properties |
| `scale(0)` entrance | `scale(0.95); opacity: 0` | Nothing appears from nothing |

## Part 3: Quality floor and critique (always, without announcing it)

- Responsive down to mobile; tap targets at least 44px.
- Visible keyboard focus; semantic HTML; labels on inputs; sufficient colour contrast.
- `prefers-reduced-motion` respected.
- Stress-test with worst-case content: long names, unbroken emails, empty lists, huge numbers, non-Latin text.
- **Critique your own output:** take screenshots and look at them (Playwright, or the webapp-testing skill if installed), compare against the plan, and fix what doesn't match before showing the user.
