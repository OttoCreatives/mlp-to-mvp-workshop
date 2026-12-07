# Worked example: Slack, first look around

Example only, to show the format. It is our reading of what anyone can observe in Slack, not Slack's official guidelines, and the principles are the ones we picked to illustrate (see PRODUCT.example-slack.md).

## The moment

- **At this moment**, a new team member on their first day lands on a workspace with a sidebar full of channels and wonders "Which of these are for me?"
- **They need** to know which channels matter for their role.
- **Today it breaks because** there are too many channels, all looking equally important.

## What breaks today

| Element | What it does today | Verdict | Why |
|---|---|---|---|
| Sidebar | Lists every channel they were added to, same weight | Change | Show only what matters now |
| Empty main area | Opens on #general, often busy or old | Change | Need: know where to start |
| Channel names | Internal shorthand (#prj-q3-ops) | Keep, add context | Clear: no hunting for meaning |
| Onboarding tips | Several pop-ups in a row | Remove | Out of the way: never between you and a channel |

The promise breaks because the first screen asks the newcomer to sort everything out alone.

## Direction A: Your first three channels

- **Idea**: Pin three channels picked for their role at the top of the sidebar, under "Start here".
- **What changes**:
  - A "Start here" section with 3 channels, each with one line on what happens there ("Where the design team shares work in progress").
  - Every other channel collapsed under "More channels".
  - Opens on the first "Start here" channel, not #general.
- **Traced to**: Show only what matters now (sidebar), Do it for them (picked by role), Clear (one-line descriptions).
- **Users should feel**: focused, not overwhelmed.

## Direction B: A friendly hello from Slackbot

- **Idea**: One Slackbot message that says hello and points to the three channels, in plain words.
- **What changes**:
  - One message, no pop-ups: "Welcome, Sam. Most of the design team talks in these three channels. Start with #design-crit."
  - Each channel is a link with its one-line description.
  - Nothing else changes in the sidebar.
- **Traced to**: Warm and Speak like a friend (message), Out of the way (no pop-ups).
- **Users should feel**: at ease and included.

## Recommendation

Direction A, with B's plain-word descriptions: it fixes the friction where it happens, in the sidebar, instead of adding a message to read.

1. **In character?** Clear and Out of the way. No pop-up, no celebration.
2. **On principle?** Show only what matters now and Speak like a friend. Do it for them: the channels are picked for the newcomer.
3. **Right for the moment?** They see which channels are theirs in the first few seconds.

## How to test it

Show both versions to three people who joined a company in the last few months. Ask "Where would you go first?" and listen for "I know where to start".
