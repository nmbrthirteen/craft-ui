# Typography

The numbers below are starting points; the brief can move them.

## Scale and weight

- **One short scale.** Five or six steps, defined as tokens, used everywhere. A new size per section breaks the system.
- **Hero cap.** A centered hero headline tops out at 72px (4.5rem). A left-aligned poster composition may go larger when the layout is built around it.
- **Body size.** Marketing body is 18px. Product UI body is 14-16px. Body and UI copy on mobile stay at 16px or larger, then tighten at larger breakpoints if needed.
- **Hierarchy.** Section heading, then card title, then body. Card titles sit at least one scale step below section headings.
- **The 1px step.** Text inside a card runs 1px smaller than the matching text outside it, and button labels run 1px smaller than the text beside them (15px label next to 16px body). Define that step as a token (`--text-card: 15px`). It then stays on the scale.
- **Weights.** Body 400. Headings 400 or 500. Weight 600 is for small UI labels in dense product UI. Two weights per view.
- **Upright headings.** Italic is for emphasis and citations inside body text.
- **Sentence case labels.** Separate a label by size, weight, or color. Capitals belong to acronyms only (API, CSV).

## Tracking and line height by size

Bigger type gets tighter tracking and tighter leading.

| Size | Tracking | Line height |
| --- | --- | --- |
| 16px and below | 0 | 1.5-1.6 |
| 18-24px | -0.01em | 1.3-1.4 |
| 32-48px | -0.02em | 1.1-1.2 |
| 56px and up | -0.03em to -0.04em | 1.0-1.1 |

Tighten tracking before adding weight. Stop at -0.04em; past it, letters touch. Small labels keep 0 or take +0.01em. Large stat numbers keep a space before units and around separators.

## Families

- **Two families at most:** one family for every heading, one sans for body. One family in two weights is often stronger. A mono for code or data is a utility face and does not count toward the two.
- Pair on a contrast axis (serif headings with sans body, geometric with humanist) or use one family. Two near-identical sans read as an accident.
- Prefer the project's font tokens. Introduce a pairing only when the brief or brand kit calls for it, and avoid repeating the last project's pairing.
- The default faces and the free-font carousel are tells ([unslop.md](./unslop.md#tells)).

## Loading type

- Load with `font-display: swap` or the project's equivalent. Subset when possible.
- Register faces in the theme (`@theme`, CSS variables, design tokens), so components reference a role.
- Enable OpenType features the face supports when they serve a purpose: `tnum` for figures, stylistic sets by intent.

## Measure and wrapping

- Body measure runs 45-75ch. Put `max-width` in `ch` on the text node itself, so the heading group keeps its width.
- A centered subhead runs two lines at most. Past that, shorten the copy or left-align it.
- Test long words at tablet and mobile widths. An overflowing headline is a layout bug.

**`text-wrap: balance`** evens out line lengths so a heading never strands one word on its last line. Browsers cap the work at about 6 lines (Chromium) or 10 (Firefox), so it belongs on headings and titles.

**`text-wrap: pretty`** prevents a lone last-line word at any length. It is the default for paragraphs, descriptions, captions, list items, and card copy.

| Scenario | Use |
| --- | --- |
| Headings, titles | `text-wrap: balance` (Tailwind `text-balance`) |
| Paragraphs, descriptions, captions, UI text | `text-wrap: pretty` (Tailwind `text-pretty`) |
| Long body text (10+ lines), code, preformatted | Leave the default; the extra layout work buys nothing |

## Font smoothing on macOS

macOS renders text heavier than it was drawn. Set antialiasing once at the root so every element renders at the same weight:

```css
html {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
```

Per-element smoothing leaves headings and body at different apparent weights. Other platforms ignore these properties, so the global rule is safe.

## Tabular numbers

Numbers that update in place use tabular figures (`tabular-nums`, `font-variant-numeric: tabular-nums`). Proportional digits differ in width, so the element twitches each time a 1 becomes a 4.

| Use tabular-nums | Skip it |
| --- | --- |
| Counters, timers, animated numbers | Static display numbers |
| Prices that update | Decorative large numerals |
| Table number columns | Phone numbers, zip codes |
| Scoreboards, dashboards | Version strings (v2.1.0) |

Some faces, Inter among them, reshape the 1 under this feature. Check it in the actual typeface.

## Overflow and truncation

- Single-line titles in dense UI (tables, sidebars, metric cards) truncate with an ellipsis so row height holds.
- A truncated value that matters shows in full on hover and focus, through `title` or an accessible tooltip.
- Fix overflow with measure, truncation, or layout. A shrunken font size hides the problem.
- Buttons and chips keep padding and min-width so labels fit when translated or when counts appear.
