# Color and contrast

The contrast targets here are correctness. Hit them, then make the palette yours.

## Text contrast

WCAG AA is the floor for shipping:

- **Normal text: 4.5:1** against its background.
- **Large text: 3:1.** Large means 24px and up, or 18.66px (14pt) bold and up.

AAA (7:1 normal, 4.5:1 large) is worth it for long-form reading.

Contrast failures hide in the prettiest light grays. Check these first:

- **Muted and placeholder text.** Placeholders such as `$0.00` still need 4.5:1, and a visible label still sits above them.
- **Gray text on a colored background.** Use a darker shade of the background's own hue, or ink tinted toward it.
- **White text on a mid-tone accent.** Many greens, teals, and oranges fail 4.5:1 with white. Darken the fill or switch the label to dark ink. Measure it.
- **Text over images or gradients.** Contrast holds over the lightest part of the image, with a scrim when needed.

## Non-text contrast

Anything that carries meaning without being text needs **3:1**: input borders, meaningful icon parts, focus indicators, chart bars, lines, and legend swatches. A border that says "this is a field" has to be visible.

## A second cue beyond color

About 1 in 12 men have some red-green color blindness. Pair every color state with a second signal: an icon, a label, a shape, a position. A red input border gets an error message and an icon. A green "safe to spend" figure says "safe to spend" in words.

Test: view the screen in grayscale. Every state should still be distinguishable.

## Visible focus

Every interactive element gets a `:focus-visible` style at 3:1 against its surroundings. A brand-colored ring works when it passes and sits clear of the component.

```css
:focus-visible {
  outline: 2px solid var(--focus-ring);
  outline-offset: 2px;
}
```

Keyboard users navigate by this ring. Removing the outline requires a replacement.

## Building the palette

Once contrast holds, the palette is a primary way products differ.

- One confident accent. Saturated color is for action and meaning; large surfaces stay calm.
- Neutrals carry a slight warm or cool hue. Large surfaces use near-black and near-white.
- Choose the palette for the brief, or extend the project's tokens. Indigo, violet, and slate appear only when the project owns them.
- Give each scale step a brightness role, so hover, active, border, and text step the scale.
- Raise contrast for primary tasks; lower it for dividers, inactive chrome, and decorative marks.
- Vary the accent tonally (lighter, darker, desaturated) across dots, buttons, and highlights.
- Adjacent sections share or hand off tone. A hard seam, such as a dark footer, is a deliberate choice.
- Pick a specific canvas for the brand. Cream, sand, and bone are earned by the brief.

### Token roles

Name tokens by role so components stay portable and dark mode swaps roles:

| Role | Job |
| --- | --- |
| `bg` / `canvas` | Page background |
| `surface` | Raised or recessed panels |
| `ink` / `fg` | Primary text |
| `muted` | Secondary text, still 4.5:1 |
| `border` | Hairlines and input edges, 3:1 when meaningful |
| `accent` | Primary action, links |
| `accent-fg` | Text on accent fills |
| `danger` / `success` / `warning` | Status, always with a second cue |
| `focus` | Focus ring |

Assign scale steps to states once and reuse them: quiet backgrounds for idle, stronger for hover and active, solid fill for primary, darker ink for text and icons. Hover comes from stepping the scale. Ship CSS variables, or the project's token format, from the first commit.

## Dark mode

Ship a dark mode with every new UI unless the brief is single-theme. Follow `prefers-color-scheme` or the project's existing mechanism; add a manual toggle when asked. Dark mode is a redesign of surfaces and contrast.

- Keep the light-mode targets: body 4.5:1, large 3:1, non-text 3:1.
- Replace drop shadows with lighter surfaces and hairline rings around `rgba(255, 255, 255, 0.08)`. Black shadows vanish or turn muddy on dark canvases ([surfaces.md](./surfaces.md#depth-from-shadow)).
- Cards sit slightly lighter than the page.
- Large saturated brand panels from light mode become shared canvas plus quiet dividers.
- Headings use one light color.
- Raster images, screenshots, and external SVG marks get real dark variants. Inline SVG uses theme-aware fills and strokes. `filter: invert` and brightness hacks stay out of the final build.
