# Unslop

Fix the basics first. Motion and interaction come last, after the page reads well standing still.

## The pass

Run in order. Each step ends on its completion line.

1. **Cut clutter.** Remove eyebrows and kickers, decorative labels and badges, captions that restate a heading, "scroll to explore" hints, and buttons that repeat another action. Done when every remaining label carries information the reader needs.
2. **Type.** Apply the defaults in [typography.md](./typography.md#scale-and-weight): two families, a short scale, weights 400 and 500, upright headings, tracking and line height set by size, 1px smaller text in cards and buttons. Done when every text style maps to one scale step.
3. **Spacing.** Equal gaps between siblings, larger gaps between groups, generous room between sections ([surfaces.md](./surfaces.md#spacing-rhythm)). Done when the same relationship uses the same gap everywhere.
4. **Imagery.** Real photos and real product UI replace stock, icon tiles, and fake windows. The key image gets room and may bleed off the viewport edge ([pages.md](./pages.md#imagery)). Done when no placeholder or decorative stand-in remains.
5. **Color and theme.** One accent, tinted neutrals, and a dark mode ([color.md](./color.md)). Done when both themes pass the contrast lines in the floor.
6. **Interaction.** Buttons and links get a transitioned hover ([components.md](./components.md#buttons)). Brand pages get one tactile interaction, such as a draggable carousel ([pages.md](./pages.md#tactile-interaction)). Done when every interactive element has hover, focus, and press states.
7. **Motion.** Only what [motion.md](./motion.md) justifies. A preloader only on the terms in [pages.md](./pages.md#preloader). Done when every animation has a one-sentence reason.

Then scan the page for every tell below. Done when none remains without an explicit ask.

With the basics clean, experiment: pull references and build variants of the sections that still feel generic ([start-here.md](./start-here.md#gather-references)).

## Tells

| Tell | Looks like | Ship instead |
| --- | --- | --- |
| Eyebrow kicker | Capsule or tiny label above the H1 with an icon and a mood phrase | The headline alone, carrying any real fact ([copy.md](./copy.md#kickers)) |
| Section eyebrows | A tracked all-caps word or "01 · Pricing" above every H2 | Headings that stand alone; numbers only for real sequences |
| Clutter labels | Tiny captions, "scroll to explore", "New" badges, labels restating the heading | Fewer words, each one load-bearing |
| Redundant buttons | Two or three CTAs pointing at the same place | One action per intent |
| Oversized hero type | Centered headline past 72px | 72px cap, with weight and space doing the emphasis |
| Italic serif accent | One italic serif word inside a sans headline | One upright heading family |
| Icon-in-colored-tile | Big icon in a soft rounded square as hero or feature chrome | A real product artifact, a photo, or type alone |
| Gradient text | Multi-stop wash across a headline word | Flat ink or flat accent; weight or size for emphasis |
| Gradient-square logo | Rounded square with a blue-to-purple fill as the mark | A solid brand color or a real mark |
| Aurora background | Blended multi-hue blobs or a pastel wash | A flat surface or a low-contrast wash in one hue |
| Colored glow | Purple halo under a button, or a glow cut off by `overflow` | Neutral, low-opacity, directional shadow |
| Floating bob cards | Cards over the hero with a looping float | A static composition; motion only on interaction |
| Default hero stack | Kicker, headline, subline, primary and secondary CTA, all centered | Lead with the artifact, change the axis, keep one CTA |
| Dual CTA by reflex | "Get started" beside "Learn more" on every section | One primary; a secondary only when it has its own job |
| Glowy pill CTA | Fully rounded gradient button with a blurred glow | Solid fill, readable contrast, quiet shadow |
| Hover boop | Buttons that lift or grow on hover | A 120-150ms color or fill transition; the button stays put |
| Static hover | Hover color that snaps with no transition | The same change, transitioned |
| Fake app window | Decorative macOS chrome or a code screenshot that shows nothing real | Real product UI |
| Hairline as depth | A light 1px border standing in for elevation | Layered transparent shadow ([surfaces.md](./surfaces.md#depth-from-shadow)) |
| Border plus fat shadow | 1px border and a wide blurry shadow on the same element | One edge treatment, or a shadow blurred 8px or less |
| Over-rounded cards | 24-40px radius on cards and inputs by default | 12-16px on cards; pills for tags and buttons |
| Side-stripe accent | Thick colored `border-left` on cards or alerts | A full border, a tint, a leading icon, or nothing |
| Identical card grid | Same-size icon, title, blurb cards filling the page | Varied composition, fewer cards, real artifacts |
| Nested cards | A card inside a card, or cards as the default layout | One surface; spacing and type carry the grouping |
| Hero-metric template | Giant number, tiny label, gradient accent | A specific claim in context, real data in product UI |
| Uniform icon diet | The same thin-stroke icon on every empty spot | Fewer icons, each naming its label |
| Default display face | Inter, Roboto, or Arial as the brand voice | A face chosen for the brief, or the project's tokens |
| Free-font carousel | Fraunces, Space Grotesk, Sora, Syne, Figtree as identity | A type decision made for this product |
| Default indigo and slate | Violet accent on slate neutrals with no project reason | A palette chosen for the brief, or the project's tokens |
| Cream editorial | Sand page, terracotta accent, high-contrast serif | Warmth earned through accent, type, or imagery |
| Decorative grid background | Graph paper or diagonal stripes behind content | A plain surface or real product structure |
| Botched glass | Heavy blur, illegible text on frost | A solid surface, or translucency with contrast and a fallback |
| Card lift everywhere | Every card rises and grows a shadow on hover | Lift only on interactive cards, subtle, behind `(hover: hover)` |
| Stock collage hero | Handshakes, generic people, gradient mesh | The real product, place, or artifact |
| Hard color seams | Adjacent sections in unrelated saturated fills | One palette with tone handed between sections |
| Accent sprayed everywhere | One vivid swatch on dots, buttons, words, labels | Tonal shifts of the accent, saturated color for action only |
| Sketchy illustrations | Doodle SVGs or turbulence-filter whimsy | Real assets, or no illustration |
| Edge-flung clusters | Groups marooned on opposite rims with a dead gulf between | Content aligned to the grid, asymmetry only when composed |
| Emoji as chrome | Emoji in badges, bullets, section icons, buttons | The project's icon set, or a status dot plus text |
| Meta-irony copy | Naming a trope, then winking at it | The specific claim ([copy.md](./copy.md)) |

## Icons

- Each icon names its label. A padlock beside "Groceries" is worse than no icon.
- Use the project's set at its designed size and stroke. Emoji render differently per OS, ignore the type color, and read as placeholders, so they stay in user content.
- Icons sit quieter than their text: muted color, lower emphasis.
- Align an icon to the first line of a label plus description (`items-start`). Center it only in single-line rows.
