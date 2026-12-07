---
name: design-the-moment
description: Redesign one product moment so it feels like the product's own. Use when someone wants to design, improve or review a screen, flow, piece of copy or interaction for a specific moment in the user journey, and has (or can give) the product's personality, its design principles and the moment's user need. Triggers include "design this moment", "improve this screen", "make this feel like us", "review this against our personality", or a screenshot with a user need.
---

# Design the moment

Turn three inputs into a design decision you can defend:

- **The personality**: who the product is for, its promise, and up to three traits with what each looks like in the product and what is out of character.
- **The principles**: three choices from the Design Principles deck, each with the side chosen, the side rejected, and why.
- **The moment**: one user, one step of their journey, what they need right then, and where it hurts today.

The goal is not a prettier screen. It is a screen where every choice can be traced back to the personality, a principle or the user's need.

## Step 1: Gather the inputs

Look for them in this order:

1. A `PRODUCT.md` (or the project instructions) with the personality and principles. If it exists, use it as is.
2. Anything the person has shared: a photo of their Personality Sheet, their principle cards, their journey map.
3. Otherwise, ask for what is missing, in one short message. Ask only for what you don't have:
   - Personality: user and context, promise, traits (in the product / out of character).
   - Principles: the 3 sides chosen, and why.
   - Moment: who the user is, which step, what they are doing and thinking, what they need (one sentence), the friction today.
   - The current design: a screenshot, a link, code, or a description.

Rules for inputs:
- Use the person's own words. Don't add traits, promises or principles they didn't write.
- If they have no principles yet, offer the three cards from `references/principles.md` that fit their user and personality best, with one line on why, and let them choose the side.
- If a principle seems to contradict the personality (for example "Celebrate the wins" with a trait "Out of the way"), point it out and ask which wins at this moment. Don't silently pick.

## Step 2: Restate the moment

Write it back in three lines, so everyone agrees on what is being designed:

- **At this moment**, [user] is [doing / thinking].
- **They need** [the need, in one sentence].
- **Today it breaks because** [the friction].

## Step 3: Diagnose the current design

If there is a current design, read it element by element: headline, copy, layout, hierarchy, defaults, actions, feedback, empty and error states, motion.

Make a short table. Only list what matters for this moment.

| Element | What it does today | Verdict | Why (trait, principle or need) |
|---|---|---|---|
| … | … | Keep / Change / Remove / Missing | … |

Then say in one sentence where the promise breaks.

## Step 4: Propose two directions

Give two distinct directions, both in character and both following the three principles. Make them differ in emphasis (for example, one leans on the trait "Clear", the other on "Warm"), not in quality.

For each direction:

- **Idea**: one sentence.
- **What changes**: concrete changes, as a list. Real copy, not placeholders. Name the components, the order, the defaults, what is shown and what is hidden.
- **Traced to**: for each change, the trait, principle or need it serves.
- **Users should feel**: use the "Users should feel" of the principles.

Stay concrete enough that someone could build it or prompt it directly. If the person works in a builder (Lovable, v0, Cursor, Claude Code…), end each direction with a ready-to-paste build prompt.

## Step 5: Recommend one, and check it

Pick one direction and say why in two sentences.

Then run the three checks, one line each:

1. **In character?** Which trait it expresses. Confirm it avoids everything "Out of character".
2. **On principle?** Which of the 3 principles it follows. Flag any it bends, and why that is acceptable here or not.
3. **Right for the moment?** How it meets the user's need, in their words.

If any answer is "no" or "not sure", fix the direction before handing it over.

## Step 6: Suggest how to test it

One quick way to know if it works with real users: what to show, to whom, and what to listen for (the feeling the principles promise, in the user's own words).

## Guardrails

- One moment at a time. If the request spans a whole product, ask which moment matters most, or propose the one with the most friction.
- Familiar patterns stay unless a principle says otherwise ("Do it our own way"). Personality lives in decisions, not decoration.
- Personality is not adjectives on screen. Never write "We're friendly!"; show it in what the product does.
- Copy is part of the design. Write it in the product's voice, never lorem ipsum.
- Keep the output short and scannable. Tables and lists over paragraphs.

## Output format

```
## The moment
(3 lines from step 2)

## What breaks today
(table from step 3, one-sentence verdict)

## Direction A: [name]
## Direction B: [name]

## Recommendation
(choice + the three checks)

## How to test it
```

## References

- `references/principles.md`: the 10 cards of the Design Principles deck, both sides, with when to choose each.
- `references/example-slack.md`: a worked example, for format only.
