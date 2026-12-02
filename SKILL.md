---
name: craft-ui
description: UI design and polish for web interfaces. Use when building a screen, landing page, or dashboard; choosing visual direction, a brand kit, references, or layout variants; unslopping UI that looks generated; adding motion, dark mode, or responsive layout; or reviewing UI before ship.
---

# Craft UI

Hold the floor below on every build and take the look from the brief. When two projects come out alike, a default made the call.

User direction wins. When an ask conflicts with the floor (they want gradient text), do that one thing and keep the rest of the floor. Ask once when the conflict is ambiguous.

## Steps

1. **Route.** Match the ask to one row of the [intent map](#intent-map) and load only that row's files. Narrower row wins. Done when you can name the row and every file it loaded.
2. **Read the project.** Open the tokens, theme or global CSS, and one representative component. Done when you can state the type scale, color roles, radius scale, and the component you will reuse. With no project yet, those four go into the plan in [start-here.md](./start-here.md#write-a-one-screen-plan).
3. **Pick the register.** Brand: marketing, landing, portfolio, where the design is the product. Product: app, dashboard, tool, where the design serves the task. A marketing site for a SaaS is brand; the app behind its login is product. Done when your plan or reply states the register.
4. **Build in order.** Each layer lands before the next starts:
   1. Structure: real content and hierarchy in the project's components.
   2. Layout: spacing rhythm, section shells, responsive collapse ([surfaces.md](./surfaces.md)).
   3. Type and color ([typography.md](./typography.md), [color.md](./color.md)).
   4. States: hover, focus, pressed, disabled, loading, empty, error ([components.md](./components.md)).
   5. Depth and chrome: separation, shadows, nav, overlays.
   6. Motion, once [motion.md](./motion.md#the-decision) says yes.

   A layer is done when it covers every screen in scope. Stuck on hierarchy? Sketch the primary surface as an ASCII wireframe of regions first.
5. **Ship gate.** Check every line of the [floor](#floor) against the rendered UI at 375px and 1280px, in light and dark. Use a browser or screenshot when one is available, the code when not, and say which. Done when every line holds or you named the line the user overrode.
6. **Report.** Reviews and audits use the [review format](#review-format). Builds name what changed and which floor lines needed a fix. Done when every change and every overridden floor line is named.

## Intent map

| Ask | Load |
| --- | --- |
| Build a screen, landing page, or dashboard | [start-here.md](./start-here.md) when no direction exists yet, then the files each build layer touches |
| Direction, brand kit, references, variants | [start-here.md](./start-here.md) |
| Unslop, polish, "feels generated" | [unslop.md](./unslop.md), then the files its pass touches |
| Audit or review | The floor, then only the files the findings touch |
| Motion, transition, micro-interaction | [motion.md](./motion.md); [motion-techniques.md](./motion-techniques.md) for stagger, springs, gestures, clip-path, icon swaps; [transitions/catalog.md](./transitions/catalog.md) when implementing |
| Dark mode | [color.md](./color.md#dark-mode), [surfaces.md](./surfaces.md#depth-from-shadow) |
| Responsive, mobile | [surfaces.md](./surfaces.md#responsive) |
| Radius, shadow, spacing, alignment, hit areas | [surfaces.md](./surfaces.md) |
| Buttons, forms, nav, overlays, tables, empty states | [components.md](./components.md) |
| Marketing sections, imagery, carousels, preloader | [pages.md](./pages.md), [copy.md](./copy.md) |
| Type and fonts | [typography.md](./typography.md) |
| Color, contrast, tokens | [color.md](./color.md) |
| Copy, labels, error text | [copy.md](./copy.md) |
| Extract or reuse components | [start-here.md](./start-here.md#structure) |

Open the transition catalog only after motion.md has decided to animate.

## Floor

Correctness and token lines are hard lines. The rest are defaults: change one when the brief asks, and say which.

**Correctness**

- [ ] Transitions list their properties by name. Movement animates `transform` and `opacity`; size and clip reveals follow the [reveal exception](./motion.md#the-reveal-exception).
- [ ] Every animation has a `prefers-reduced-motion` path. Content is readable with motion off ([motion.md](./motion.md#content-is-visible-by-default)).
- [ ] Body text 4.5:1, large text 3:1, controls, icons, and focus rings 3:1. Every state has a cue beyond color ([color.md](./color.md)).
- [ ] Every interactive element shows a `:focus-visible` ring.
- [ ] Hit areas reach 40×40px (44×44 on touch) and never overlap.
- [ ] Nested radii are concentric: outer radius = inner radius + padding.
- [ ] The layout works from 375px to desktop with no horizontal page scroll, a real mobile nav, and inputs at 16px or larger on small screens.
- [ ] Dark mode redesigns surfaces: raised surfaces lighter, rings for depth, real dark assets ([color.md](./color.md#dark-mode)).
- [ ] Each control covers the states it can reach: default, hover on fine pointers, focus-visible, pressed, disabled, loading, empty, error. Its size holds when the label changes.
- [ ] Text stays inside buttons, chips, cards, and sidebars. Long values truncate with the full text on hover or focus.
- [ ] Nothing is sliced by `overflow`, `clip-path`, or a fixed height, shadows included.
- [ ] Every form field has a visible label. Overlays escape clipping parents and sit on the named z-stack ([components.md](./components.md#overlays-and-stacking)).
- [ ] The project's tokens and components carry the work. One styling system per project.

**Tokens**

- [ ] Scale tokens carry every value that has one. In Tailwind, `gap-3` replaces `gap-[12px]`, `text-base` replaces `text-[16px]`, `rounded` replaces `rounded-[4px]`, and the same holds for color and shadow. A value with no token that recurs becomes a theme token. Bracket values are for one-offs, with the reason stated.

**Type** ([typography.md](./typography.md))

- [ ] Two families at most: one for every heading, one sans for body. Headings stand upright.
- [ ] One short scale. A centered hero headline tops out at 72px. Marketing body is 18px; body on mobile is 16px or larger.
- [ ] Body weight 400, heading weight 400 or 500.
- [ ] Tracking tightens and line height drops as size grows.
- [ ] Card titles sit below section headings. Text inside cards and buttons runs 1px smaller than its match outside.
- [ ] Headings balance, body wraps pretty, changing numbers use tabular figures, the root is antialiased.

**Space and surfaces** ([surfaces.md](./surfaces.md))

- [ ] Sibling gaps are equal. Gaps grow from item to group to section, and brand sections get generous vertical room.
- [ ] Separation uses the lightest tool that works: whitespace, then a divider, then a card. Cards stay one level deep.
- [ ] Depth comes from one technique per view, built from layered transparent shadows or rings.
- [ ] Glyphs, icons, and badge numbers are centered by eye and verified.
- [ ] Photos and screenshots carry a 1px outline: black at 10% in light, white at 10% in dark.
- [ ] Product register runs dense: status and primary actions are visible without scrolling.

**Motion** ([motion.md](./motion.md))

- [ ] Each animation passes the frequency test. Keyboard actions and 100×/day actions are instant.
- [ ] Enters and exits use a strong ease-out. Functional UI finishes within 320ms; exits run one token shorter than enters.
- [ ] Surfaces enter from `scale(0.95)` plus opacity. Press is `scale(0.96)` on `:active`.
- [ ] Hover transitions color, fill, or shadow behind `(hover: hover) and (pointer: fine)`. Buttons hold their position.
- [ ] Re-triggerable motion uses transitions. Popovers grow from their trigger.

**Copy** ([copy.md](./copy.md))

- [ ] Commas, periods, and colons join clauses. Ranges use a plain hyphen. The dash family stays out of UI copy.
- [ ] Claims carry a number or a named outcome. Headings, buttons, and labels use sentence case; only acronyms are capitalized.
- [ ] The hero holds one headline, a subhead of two lines at most, and one primary CTA that names an outcome.

**Character** ([unslop.md](./unslop.md))

- [ ] Every tell in unslop.md is absent unless the user asked for it.
- [ ] Images are real, or clearly temporary and flagged for replacement.
- [ ] Palette, type, density, radius, layout, and motion were chosen for this brief, and one signature element carries the boldness.
- [ ] Cold test: strip the logo. Someone shown the page cold can name the product. When they cannot, re-anchor in [start-here.md](./start-here.md#anchor-in-the-products-world).

## Review format

Markdown tables with **Before | After | Why**, one row per change, grouped by principle. Cite file and property when the snippet alone is unclear. Omit empty groups. Every before/after pair lives in a table.

| Before | After | Why |
| --- | --- | --- |
| `transition: all 300ms` | `transition: transform 200ms var(--ease-out)` | Named properties keep color and padding changes from animating |
| Card nested in a card | One surface, spacing does the grouping | One depth level reads as hierarchy |
| Light palette inverted for dark | Redesigned surfaces, ring in place of drop shadow | Shadows vanish on dark canvases |
| Em dash joining two clauses | Comma, or two sentences | The dash reads as generated |
