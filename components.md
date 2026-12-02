# Components

Foundations (radius, depth, hit areas) live in [surfaces.md](./surfaces.md).

## Buttons

- **One primary per view.** A dialog counts as its own view. Everything else is secondary, outline, or ghost, and no secondary outranks the primary in contrast.
- **Destructive actions** stay secondary until they become the confirm action of a dedicated confirm step.
- **Sizes.** Product UI uses compact controls, about 28-38px tall including rings, in at most two sizes at least 6px apart. Marketing CTAs can run larger, consistent page-wide.
- **Label size.** Button text runs 1px smaller than the text beside it ([typography.md](./typography.md#scale-and-weight)).
- **Inline form actions** (upload, resend, change photo) use the smaller size and a secondary style.
- **Icon plus label** uses asymmetric padding ([surfaces.md](./surfaces.md#optical-alignment)).
- **Stable size.** Height and width hold when the label or loading text changes.

### Hover and press

Every button has a hover that feels alive and a press that confirms the tap:

- **Hover** transitions `background-color`, `color`, or `box-shadow` over `--motion-fast` with `ease`, inside `@media (hover: hover) and (pointer: fine)` ([motion.md](./motion.md#hover)). A trailing arrow icon may slide 2px in its direction.
- **Press** is `scale(0.96)` on `:active` ([motion.md](./motion.md#press)).
- The button stays in place on hover. Lift and scale-up read as the hover-boop tell.

```css
.button {
  transition-property: background-color, color, box-shadow, scale;
  transition-duration: var(--motion-fast);
  transition-timing-function: ease;
}
@media (hover: hover) and (pointer: fine) {
  .button:hover { background-color: var(--accent-hover); }
  .button:hover .button-arrow { translate: 2px 0; }
}
.button:active:not(:disabled) { scale: 0.96; }
.button-arrow { transition: translate var(--motion-fast) var(--ease-out); }
```

## Forms and controls

- Every field has a visible label. Placeholders are hints.
- Related fields sit under a short section heading with one steady vertical gap, set with `gap` on the parent.
- Validation shows a message and an icon beside the field that failed, in addition to color ([color.md](./color.md#a-second-cue-beyond-color)). The [error shake](./transitions/error-shake.md) recipe covers motion.
- Native controls first, styled through CSS state (`:checked`, `:disabled`, `:focus-visible`).
- Checkboxes, radios, and toggles keep a full hit area and grow on touch screens when the project allows.
- Selects share one chevron and focus ring with the rest of the custom form.

## Navigation

- One current-page indicator: a soft background or darker text. Font weight stays constant across nav states so items keep their width.
- Mobile nav and sidebar collapse follow [surfaces.md](./surfaces.md#responsive).
- Tab and pill rows that cannot fit scroll horizontally on one line.
- Header links are usually text only. Icons earn a place in sidebars and toolbars where they aid recognition.

## Overlays and stacking

- Dropdowns, popovers, and menus inside `overflow: hidden` or scroll parents escape through a portal, `position: fixed`, the popover API, or `<dialog>`.
- Keep a small semantic z-stack: dropdown, sticky, modal backdrop, modal, toast, tooltip. Each layer gets a named token. Isolate the app root when portaled UI fights stacking contexts.
- Modals trap focus while open, restore it on close, and dismiss on Escape and scrim click unless the flow is deliberately blocking.
- Toasts and banners leave primary actions and the focus target uncovered, or offer a dismiss.

## Data and product density

For dashboards, tables, and settings:

- Status and primary actions are visible without scrolling. Hero furniture stays on the marketing site.
- Tables get a clear header row, right-aligned `tabular-nums` columns, horizontal scroll when needed, and headers on one line.
- Metric strips separate with dividers or whitespace. A card per stat is rarely needed.
- Long titles truncate with an ellipsis and show the full value on hover and focus.

## Empty, loading, and error

- **Empty:** say what belongs here and offer one next action.
- **Loading:** skeletons or quiet placeholders shaped like the final layout, so nothing jumps when content arrives ([skeleton recipe](./transitions/skeleton.md)).
- **Error:** say what went wrong and how to fix or retry ([copy.md](./copy.md#labels-empty-states-errors)).
- First-run and onboarding moments can carry more motion. Daily empty lists stay quiet.
