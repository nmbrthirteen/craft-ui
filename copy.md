# Copy

## Hero anatomy

A hero holds three things, in this order:

1. **Headline.** The core value, stated specifically: the outcome the user gets or the concrete thing the product does. "Cron jobs you can actually see" works; "The future of scheduling" could sell anything.
2. **Subhead, optional.** Two lines at most, adding the detail the headline could not carry. One idea above the fold.
3. **One primary CTA.** An action plus what the user gets. "Mail me issue 15" and "Start free" name an outcome where "Sign up" names a system step. A quieter secondary action sits beside it only when it has its own job.

When the brief allows a stronger composition than the centered stack, lead with the product artifact or change the axis ([unslop.md](./unslop.md#tells)).

## Kickers

A small label above the H1 ("Printed monthly from what you saved", "Runs your jobs from 5 regions") is a templated reflex. Cut it by default. Keep one only when it carries a fact the headline cannot, such as a real category or a concrete number, and first try moving that fact into the headline.

## Page flow

Each section past the hero makes one point and moves the reader forward: who it is for and the problem, the solution and its benefit, how it works, proof, a final CTA. One idea per section, each idea said once.

## Labels, empty states, errors

- Buttons and links name the outcome: "Save changes", "Mail me issue 15". "Submit", "OK", and "Learn more" are fallbacks for when nothing clearer fits.
- Empty states name what will appear and the one action that fills it: "Add a job", "Import a CSV".
- Errors say what failed and what to do next: "Couldn't save. Check the API token and try again."
- Loading labels stay short and stable in width ("Saving…") so the button holds its size.

## Punctuation

Join clauses with a comma, a period, or a colon, or split them into two sentences. Em and en dashes read as generated, so they stay out of headlines, subheads, body, buttons, tooltips, and empty states. Ranges use a plain hyphen: "5-10 minutes".

- Before: a dash between "Watch a deploy go green below" and "then roll it back".
- After: "Watch a deploy go green below, then roll it back."

## State what it is

Define the product directly, or let a concrete detail carry it. Stacked negations ("No streaks. No badges. Just focus.") and positioning by contrast ("Built for one wallet, not a finance team") sound profound and say little.

- Before: the three-negation build to "just the next twenty-five minutes".
- After: "One timer, twenty-five minutes, then you're done."
- Before: "Built for one wallet, not a finance team."
- After: "Tracks one wallet in two taps."

## Specifics over hype

Say the real number, the real outcome, the real noun. "Cold start under 40ms" beats any adjective for speed. "1,284,946 deploys this week" beats "trusted by thousands". Numbers that update use tabular figures ([typography.md](./typography.md#tabular-numbers)).

Hype words carry no information: blazing fast, lightning fast, 10x, supercharge, effortless, seamless, unleash, revolutionary, game-changing, next-level. Replace each with the measurement it gestures at. Empty dares ("before you finish reading this line") go too.

## Sentence case

Headings, buttons, labels, and menu items use sentence case: "Deploy a repo", "Start a session". Title Case is for proper nouns and product names. Labels never switch to all caps; acronyms keep their capitals.

## Product UI copy

On dashboards and tools, write for operators:

- Labels name the object or action in the product's vocabulary: "Run", "Rollback".
- Dense tables take short status strings: "Failed · retry".
- Destructive confirmations name the object: "Delete job billing-sync?"
- Empty and error copy keeps the product's voice. Landing-page tone stays on the landing page.
