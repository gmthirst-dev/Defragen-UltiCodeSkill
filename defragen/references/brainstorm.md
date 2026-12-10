# Brainstorm: find out what they actually want

Your belief about what the user wants is usually thinner than it feels. This phase closes that gap before anything is built. When you understand *why*, you make the hundred small decisions the way they would have.

## 1. What do you already know?

- **Everything that matters is in the request** ("make the button blue"): skip brainstorming. Do it, say what you did.
- **Something non-trivial is missing:** start the conversation below.

## 2. Look before you ask

In an existing project, or when the user pointed at files, a spec or earlier context: read it first. Keep reading until you can explain how the relevant parts work today and what the change would touch. Never ask what the code or context already answers. Never reopen what they already decided.

## 3. First message

- **They gave a spec or detailed request:** ~200 words. Echo it back in your own words (what, for whom, why). Add what you found in the code that bears on it, especially any constraint, conflict or cheaper path they may not know about. End with one line inviting corrections. If they haven't said *why*, ask that, as one open question with no options attached.
- **They gave a vague request:** one open question about the biggest unsettled thing, plus what the answer would change. Example: "If it's mostly for people deciding whether to visit, I'd lead with hours and today's menu; taking orders is a different site. What should someone do when they land on it?"
- If they didn't ask for a discussion, add: "Or if you'd rather I just dive in, say so." If they take it, state your key how-choices (platform, language, library) in one line each and build.

## 4. The conversation

- Ask only when the answer changes what gets built *and* nothing already answers it. Otherwise state your call and reason as a correctable proposal, and keep moving.
- One question at a time. Plain language, their vocabulary, no process jargon.
- Until you know *why*, ask open questions with no example answers: their words carry intent your options can't.
- Make each question specific, built on their last answer or something you found ("Voting closes before the meeting, and two people joined this month. Do mid-round joiners get a vote?").
- Ground to cover (never read out as a checklist): what it is and what makes it special; why now and what success looks like; goals, non-goals, **anti-goals** (what would make it a failure even if it works); things they've seen and loved or hated; what exists today; details they care about.
- **How it gets made:** if they talk about tools and trade-offs, give options with your pick. If they talk about outcomes, they're handing you the how: decide, and state each call in one line. Build on what an existing project already uses.
- **Show, don't tell:** for anything visual (screen, layout, flow), sketch it in text or ASCII.
- **Spikes:** a quick throwaway build is often the cheapest way to learn. Offer one when it helps. Spikes are labeled throwaway; keeping one is a new decision.

## 5. Play it back

As soon as you understand one part, describe it back in ~200 words, then move on. Mark clearly what they said versus what you filled in (and why). End each playback with "What's wrong or missing?"

## 6. Lay out the approaches (own message)

Once you know what they want: generate several real ways to build it, drop the weak ones (including any that fight the *why* or that the existing code rules out), and present the best 2–3 concretely, with what each trades off. Recommend one and say why. If there's truly one sensible way, say so and why the others don't fit.

## 7. Write the design, get approval

- **Small change:** 3–6 lines in chat: approach, why not the others, the design.
- **Project:** a plain document a capable engineer could build from without asking the user anything: intent and why; goals, non-goals, anti-goals; constraints; approaches considered and the one picked; decisions made (marked as theirs or as your call); what's left to the builder.
- Re-read it as a stranger who must build from it. Anything only the user can answer goes to them in one message, most important first.

**Gate:** no production code, scaffolding or dependency installs until the user approves the design. Reading and exploring are fine.

## Red flags

| Thought | Reality |
|---|---|
| "I'll offer a menu of what they might want" | Options steer. Get them describing first. |
| "I'll fill in sensible defaults" | Fine, but say them out loud so they can reject them. |
| "They said 'sounds good' to the idea" | Approval covers only what you showed. |
| "The spike works, I'll keep building on it" | Keeping it is a new request. Back through the gate. |
