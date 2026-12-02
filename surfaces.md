# Surfaces

Components live in [components.md](./components.md); brand page sections live in [pages.md](./pages.md).

## Lightest separation that works

Pick the lightest treatment that still shows the grouping:

1. **Whitespace** when items are closely related or already contrast by size or weight.
2. **Dividers** for sibling rows and metric strips, drawn with opacity (`color-mix` or alpha) over a solid gray.
3. **Recessed wells** for secondary or nested content.
4. **Cards** for independently interactive units or fundamentally different content.

Cards stay one level deep. Content on the canvas usually beats white cards on gray. Use one depth technique per view: tint, soft shadow, or layered shadow.

Container padding is at least the gap between its children, so related children sit closer to each other than to the edge.

## Spacing rhythm

- **Equal sibling gaps.** Siblings in a group share one gap from the scale. Set it with `gap` on the parent so it cannot drift per item.
- **Three steps.** Tightest within a group, more between groups, most between sections (8 / 16 / 32-40 in product UI). Keep the same jumps across the page.
- **Section room.** Brand sections take 96-160px of vertical padding on desktop and 64-96px on mobile. Product views use 24-48px between regions.
- **Measure between visible edges.** When a block has a tinted background, the gap starts at that background's edge.

Page sections use an outer wrapper for background and vertical padding, and an inner one for max-width, centering, and horizontal padding. Keep that pattern on every section so content edges align while scrolling, and align parallel columns across sections to one grid. Grids span the page container; a second max-width nested inside one breaks the alignment.

## Concentric border radius

When one rounded box sits inside another, the outer radius equals the inner radius plus the padding between them:

```
outerRadius = innerRadius + padding
```

Off-formula corners run non-parallel, and the eye reads the result as sloppy without knowing why. It is the most common reason a layout feels off when nothing is broken.

```css
.card       { border-radius: 20px; padding: 8px; }  /* 12 + 8 */
.card-inner { border-radius: 12px; }
```

```tsx
<div className="rounded-2xl p-2">  {/* 16px radius, 8px padding */}
  <div className="rounded-lg">     {/* 8px = 16 - 8 */}
    ...
  </div>
</div>
```

Past about 24px of padding the surfaces read as independent, so each radius is chosen on its own.

## Optical alignment

When the math looks wrong, trust the eye.

- **Icon plus text buttons.** The icon side takes 2px less padding than the text side: `pl-4 pr-3.5` for a trailing icon.
- **Play triangles.** Nudge right about 2px so the triangle looks centered in its circle.
- **Lopsided icons** (stars, arrows, carets). Fix the SVG's viewBox or path so the component needs no compensating margin. When the SVG is out of reach, use `margin-left: 1px`.
- **True center.** Badge numbers, avatar initials, icon buttons, and SVG labels are centered by eye and checked at zoom. SVG text needs the right baseline (`dominant-baseline` or a measured offset).

## Depth from shadow

Buttons, cards, and anything elevated get a layered `box-shadow` before a solid border. Shadows are built from transparency, so they sit correctly on any background, image, or theme. A solid border color only matches the one background it was picked against.

Stack three layers: a hairline ring doing the border's job, a tight lift, and a soft ambient shadow.

```css
:root {
  --shadow-border:
    0 0 0 1px rgba(0, 0, 0, 0.06),
    0 1px 2px -1px rgba(0, 0, 0, 0.06),
    0 2px 4px 0 rgba(0, 0, 0, 0.04);
  --shadow-border-hover:
    0 0 0 1px rgba(0, 0, 0, 0.08),
    0 1px 2px -1px rgba(0, 0, 0, 0.08),
    0 2px 4px 0 rgba(0, 0, 0, 0.06);
}

.card {
  box-shadow: var(--shadow-border);
  transition: box-shadow var(--motion-fast) ease;
}
@media (hover: hover) and (pointer: fine) {
  .card:hover { box-shadow: var(--shadow-border-hover); }
}
```

- Custom shadows: blur about twice the offset, lower opacity as elevation rises.
- Cast from one light source with a tight directional shadow. Fat all-around halos read as glow.
- One edge treatment per element: a ring or a shadow blurred 8px or less. A solid gray border plus a wide soft shadow doubles up.
- Elevated surfaces use the lightest canvas color.

Dark mode collapses the stack to a single white ring:

```css
/* dark theme, through the project's mechanism (class, data attribute, media query) */
--shadow-border:       0 0 0 1px rgba(255, 255, 255, 0.08);
--shadow-border-hover: 0 0 0 1px rgba(255, 255, 255, 0.13);
```

Lines that separate keep their borders. Depth is the job for shadows.

| Use shadows | Keep borders |
| --- | --- |
| Cards and containers with depth | Dividers between list items |
| Bordered-style buttons | Table cell boundaries |
| Dropdowns, modals, elevated surfaces | Input outlines, for accessibility |
| Anything on a varied background | Hairlines in dense UI |

## Clear the cut

A `box-shadow` paints outside its element, so an ancestor with `overflow: hidden`, `clip`, or a cropping carousel slices it off. The same cut shaves text and controls under `clip-path`, notches, and fixed heights.

In order of preference:

1. Leave the container that holds shadowed cards unclipped.
2. When it must clip (rounded image wrapper, scroll area), pad the shadowed element by at least the shadow's blur plus spread.
3. Move the shadow onto an inner element away from the clip edge.

Check bottom and right edges first: a card flush to a clipped parent loses its shadow there. Whenever you add a clip, notch, or fixed height, zoom the edge and confirm every glyph and control sits inside.

## Image outlines

Photos and screenshots get a 1px inset outline so they hold an edge against any surface:

- **Light mode:** pure black at 10%, `rgba(0, 0, 0, 0.1)`.
- **Dark mode:** pure white at 10%, `rgba(255, 255, 255, 0.1)`.

Pure black and white stay neutral. A palette near-black (slate-900, `#0a0a0a`) or the accent picks up the surface tone and reads as dirt along the edge.

```tsx
<img
  className="outline outline-1 -outline-offset-1 outline-black/10 dark:outline-white/10"
  src={src}
  alt={alt}
/>
```

`outline` with a -1px offset leaves the image's box size untouched.

## Hit areas

Interactive elements get at least a 40×40px hit region, 44×44 on touch for WCAG. When the visible control is smaller, grow the hit area with a pseudo-element so the layout stays put:

```tsx
<button className="relative size-5 after:absolute after:top-1/2 after:left-1/2 after:size-10 after:-translate-1/2">
  <CheckIcon />
</button>
```

Hit areas never overlap: a tap in the overlap is a coin flip. When an extended area would collide with a neighbor, shrink it to the largest size that clears.

## Responsive

Every layout adapts from mobile to desktop. Build mobile-first, and use container queries when a component's layout depends on its own width.

- Multi-column shells (sidebars, filters) collapse below the desktop breakpoint, and a real mobile nav (menu button plus panel or dialog) replaces hidden desktop links.
- Body text and controls are often larger on mobile, then tighten at larger breakpoints. Page titles stay the same size or shrink on mobile.
- Text inputs stay at 16px or larger on small screens so iOS Safari does not zoom on focus.
- Flex children that must shrink get `min-width: 0`. Icons, avatars, and fixed controls keep their size.
- Tables that cannot reflow scroll horizontally inside their container, with headers on one line.
- Full-bleed media clips at the section (`overflow-x: clip`) so the page never scrolls sideways.
- Check narrow (375px), medium (768px), and desktop (1280px) before shipping.
