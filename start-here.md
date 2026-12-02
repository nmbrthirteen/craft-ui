# Start here: from brief to direction

Use this for direction, brand kits, references, variants, or any work that starts from a brief before markup. Work in order: anchor, references, plan, critique. Then build with the steps in [SKILL.md](./SKILL.md#steps).

## Anchor in the product's world

Extract the concrete subject matter: the artifacts the product handles, the words its users use, the moment it matters.

- Lead the first viewport with the most characteristic thing about this product. A generic headline over two cards fits every product.
- If two different briefs would produce the same screen, re-anchor.

Done when you can name the one artifact or moment the first viewport will show.

## Gather references

Designers rarely start from a blank page. They take the type from one site, the layout from another, and a scroll reveal from a third. Do the same.

1. Collect 3-5 references, in this order of preference:
   1. References the user gave: URLs, screenshots, Figma frames, sites they admire.
   2. A connected reference library (Mobbin, Details, or a similar MCP), searched with this product's context: "five ways to present a services section for a design studio".
   3. The user's existing site, app, or brand assets.
2. For each, write one line: the reference, the single detail you take, and where it goes. "Studio site: image reveal on scroll, for the work grid."
3. Recombine details across references so the result belongs to this product. A page lifted whole from one reference is a copy.

With no references available, say so and lean on the anchor. Done when every reference has a named detail and a destination in the plan.

## Write a one-screen plan

Decide each axis before placing a div:

- **Palette.** One accent plus a neutral ramp, 4-6 values. Neutrals carry a slight warm or cool hue. Contrast follows [color.md](./color.md).
- **Theme.** Light and dark both, unless the brief is single-theme.
- **Type.** One heading family and one body sans, or one family for both. A short scale, two weights per view ([typography.md](./typography.md)).
- **Density.** Airy editorial, or compact and dense.
- **Radius.** Sharp (about 4px) reads precise; soft (12-16px) reads friendly. Hold it concentrically ([surfaces.md](./surfaces.md#concentric-border-radius)).
- **Motion character.** Crisp and minimal, or springy and alive ([motion.md](./motion.md)).
- **Signature element.** One place where the boldness goes. Decoration that serves no part of the brief gets cut.
- **Depth.** One technique per view: whitespace, dividers, soft shadow, or surface shift.

Done when every axis has a value and the references map onto it.

## Critique the plan against generator defaults

Change any axis that matches one of these unless the brief asked for it, and say why:

- Warm cream, high-contrast serif, terracotta: the "tasteful editorial" default.
- Near-black with acid green or vermilion: the "technical dark mode" default.
- White with blue or violet, a hero over two rounded cards, a pill kicker with a dot: the "generic SaaS" default.
- A sans headline with one italic serif word dropped in for flair.
- Centered kicker, headline, subline, and two CTAs as the only hero composition.
- Identical icon, title, and blurb card grids as the whole body.
- The free-font carousel (Inter, Space Grotesk, Fraunces, Figtree) as identity.

Each is fine when chosen on purpose. Done when no axis matches a default by accident.

## Brand kit

When asked for a brand kit or visual identity, output a decision board:

1. A one-sentence visual thesis: mood, material, energy.
2. Palette as CSS variables with roles: bg, surface, ink, muted, accent, in light and dark.
3. Type pairing, scale, and weights.
4. Spacing rhythm, radius, depth strategy.
5. Layout pattern for the primary surface, with its register.
6. Two short scenes of the brand in real UI: a marketing hero and one product moment.

With image generation available, render a board with two mockups. Text alone is enough to hand off. Done when a builder could start from the board without asking a question.

## Variants

When asked for options, variants, or "show me five":

1. Build each one as a working prototype: a scratch route, a story, or a standalone HTML file the user can open. Describe in text only when the user asks or nothing can render.
2. Make each a different interpretation. Composition, interaction model, or motion character changes between them; an accent swap alone is the same variant.
3. Label each with a one-line thesis and the plan axes it changes.
4. Ask which to keep or combine. Iterate on the pick ("variant 2, subtler") until the user approves.
5. Implement the approved variant in the real project and remove the prototypes.

Build the number asked for; three when no number is given. Done when the approved variant lives in the project.

## Structure

When extracting or cleaning UI code:

- Follow the project's component patterns, file layout, and naming.
- Reuse shared components before writing new ones. Parameterize a difference instead of copying a component with two lines changed.
- Extract repeated sections and self-contained blocks with flexible props.
- Preserve layout and behavior. This pass changes structure only.

Done when every repeated block lives in one component and the rendered page is unchanged.
