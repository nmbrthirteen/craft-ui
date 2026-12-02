# Motion

Decide whether to animate before deciding how. This file holds the decision and the rules every animation follows. Techniques (stagger, springs, gestures, clip-path, icon swaps) live in [motion-techniques.md](./motion-techniques.md); paste-ready recipes live in [transitions/catalog.md](./transitions/catalog.md).

## The decision

Walk these in order before writing a line of animation. Done when the animation has a frequency tier, a one-sentence reason, a curve, and a duration.

### 1. Should this animate at all?

How often the user sees it decides first.

| Frequency | Decision |
| --- | --- |
| 100+ times a day (keyboard shortcuts, command palette) | Instant, always |
| Tens of times a day (hover, list navigation) | Cut it or shrink it hard |
| Occasional (modals, drawers, toasts) | Standard animation |
| Rare or first-time (onboarding, success, celebration) | Room for delight |

A command palette opened a hundred times a day reads animation as lag on every open. A rare success check can take its time.

### 2. What's the reason?

Every animation answers "why does this move?" in one sentence:

- **Spatial consistency.** A drawer enters and exits the same edge, so swipe-to-dismiss feels obvious.
- **State change.** A control morphs to show it flipped.
- **Explanation.** A sequence shows how a feature works.
- **Feedback.** A button scales on press, confirming the tap.
- **Continuity.** Something appearing or vanishing without a transition reads as a glitch.

"It looks cool" justifies only rare motion.

### 3. Which curve?

```
Entering or exiting?         -> ease-out
Moving or morphing in place? -> ease-in-out
Hover or color change?       -> ease
Constant motion (marquee)?   -> linear
Otherwise                    -> ease-out
```

UI motion starts fast so it responds the instant the user looks. An ease-in curve stalls at exactly that moment, so it stays out of UI. The house curve has no overshoot; bounce belongs to drag release and playful moments ([motion-techniques.md](./motion-techniques.md#springs)).

For enters, exits, and movement, the built-in keywords are too weak to feel intentional. Use the strong curves in [`transitions/_root.css`](./transitions/_root.css), the single source for the project's motion tokens:

```css
--ease-out:    cubic-bezier(0.25, 1, 0.5, 1);
--ease-in-out: cubic-bezier(0.45, 0, 0.55, 1);
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);  /* drag-driven drawers and sheets */
```

### 4. How fast?

| Element | Duration | Token |
| --- | --- | --- |
| Button press | 100-160ms | `--motion-fast` (120ms) |
| Hover color, fill, shadow | 120-150ms | `--motion-fast` |
| Tooltips, small popovers | 125-200ms | `--motion-fast` to `--motion-base` |
| Dropdowns, selects, tabs | 150-250ms | `--motion-base` (200ms) |
| Modals, drawers, accordions | 200-320ms | `--motion-slow` (320ms) |
| Rare moments: success draw, first reveal | up to 480ms | `--motion-deliberate` |
| Marketing and explanatory sequences | longer, when the user is watching on purpose | |

Functional UI finishes within 320ms. A 180ms dropdown beats a 400ms one. Speed is also perceived: ease-out at 200ms feels faster than ease-in at 200ms because movement shows immediately, and a faster spinner makes the same wait feel shorter.

### 5. Match the character to the product

Every product runs this framework with its own values. A playful consumer app can run a little longer with a little spring. A banking dashboard or pro tool stays crisp, short, and bounce-free. Pick a motion character per product and hold it like a type scale.

### 6. Exits are quicker than enters

By the time something leaves, attention has moved on. Exits run one token shorter than their enter (`--motion-slow` in, `--motion-base` out). Disclosure the user drives both ways, such as an accordion, keeps one duration. Motion is slow where the user decides (a 2s hold-to-delete) and fast where the system responds (a 200ms release).

**Hold-to-confirm:** progress fills while the pointer is down and release cancels. Animate the fill with `clip-path` across the full track, under the [reveal exception](#the-reveal-exception). A scale morphs the rounded caps mid-way.

## Content is visible by default

Important text and controls start visible. An element at `opacity: 0` that waits on a scroll timeline, IntersectionObserver, or JS to reveal it stays invisible when the animation never fires: background tabs, throttling, hydration, screenshots, failed scripts. Animate things already on screen, or use `@starting-style`, which shows the element when unsupported ([motion-techniques.md](./motion-techniques.md#entry-with-starting-style)).

## Transitions for anything re-triggerable

A CSS transition interpolates toward the latest target, so it reverses cleanly when the state flips mid-flight. A keyframe animation runs a fixed timeline and restarts from zero.

| | CSS transition | Keyframe animation |
| --- | --- | --- |
| Behavior | Interpolates toward the latest state | Fixed timeline |
| Interruptible | Yes, retargets mid-flight | Restarts |
| Use for | Toggles, hover, open and close | One-shot sequences: entrances, loaders |

```css
/* Click again mid-open and it reverses smoothly */
.drawer      { transform: translateX(-100%); transition: transform 200ms var(--ease-out); }
.drawer.open { transform: translateX(0); }
```

## Entrances start at 0.95

Surfaces (popovers, modals, cards, toasts) enter from `scale(0.95)` or higher, with opacity. Small glyphs that replace another in place start smaller: icon swaps at 0.25, badge pops at 0.5 ([motion-techniques.md](./motion-techniques.md#icon-swaps)). Growing from `scale(0)` looks like materializing from the void; a barely smaller start gives the entrance a believable origin.

```css
.entering { transform: scale(0.95); opacity: 0; }
```

## Quiet exits

Exits use a small fixed offset (about `-12px`), run shorter than the enter, and keep a little direction so the element reads as going somewhere. The full slide-out is for spatial context: a card returning to its list, a drawer closing.

```css
.item-exit {
  opacity: 0;
  transform: translateY(-12px);
  transition: opacity 150ms var(--ease-out), transform 150ms var(--ease-out);
}
```

## Press

A press scales to `0.96` on `:active`, through a transition so a release mid-press returns smoothly. Larger buttons can use `0.97`. Stay at `0.95` or above; smaller looks exaggerated. Give the component an opt-out for places where the motion distracts.

```tsx
const tapScale = "active:not-disabled:scale-96";

function Button({ static: isStatic, className, children, ...props }) {
  return (
    <button
      className={cn("transition-transform duration-(--motion-fast) ease-(--ease-out)", !isStatic && tapScale, className)}
      {...props}
    >
      {children}
    </button>
  );
}
```

## Hover

Hover transitions color, background, or shadow over 120-150ms with `ease`. Touch devices fire hover on tap, so every hover style sits behind a capability query:

```css
@media (hover: hover) and (pointer: fine) {
  .row:hover { background-color: var(--surface-hover); }
}
```

Buttons hold their position on hover ([components.md](./components.md#hover-and-press)). Lift belongs to interactive cards, kept subtle.

## Origin-aware popovers

Popovers grow from the trigger that opened them. Component libraries expose the origin as a variable:

```css
.popover { transform-origin: var(--radix-popover-content-transform-origin); }
.popover { transform-origin: var(--transform-origin); } /* Base UI */
```

Modals anchor to nothing, so they keep `transform-origin: center`.

## Tooltips: delay once, then instant

The first tooltip waits (`--motion-delay-hint`, 400ms) so a passing cursor does not trigger it. Once one in a group is open, neighbors open instantly with no animation, because the user is clearly reading them.

```css
.tooltip {
  transition: transform var(--motion-fast) var(--ease-out), opacity var(--motion-fast) var(--ease-out);
  transform-origin: var(--transform-origin);
}
.tooltip[data-instant] { transition-duration: 0ms; } /* set on neighbors while one is open */
```

## Skip the entrance on first load

Elements already at rest on page load appear without animating; only later state changes animate. In `motion`, set `initial={false}` on `AnimatePresence` for icon swaps, toggles, tabs, and segmented controls. Leave it off where the entrance is the point (a staggered hero, a first-time loading state), and check a full refresh after applying it.

## Performance

- **Movement animates `transform` and `opacity`.** They skip layout and paint. `width`, `height`, `margin`, and `padding` run the whole pipeline and drop frames. The one named exception is the [reveal exception](#the-reveal-exception).
- **Name every transitioned property.** `transition: all` animates unrelated color and padding changes. Tailwind's bare `transition` maps to a broad list; `transition-transform` covers transform, translate, scale, and rotate; other combinations use `transition-[scale,opacity,filter]`.
- **Percentage transforms.** `translateY(100%)` moves an element by its own height, whatever its size.
- **`scale()` scales children.** Text and icons inside a pressed button scale with it, which is the intent.
- **CSS for predetermined motion.** CSS animations run off the main thread and stay smooth during loading; `requestAnimationFrame` drops frames there. JS is for dynamic or interruptible motion.
- **`motion` shorthands run on the main thread.** `x`, `y`, and `scale` in Framer Motion can drop frames under load. Animate the full `transform` string for motion that must stay smooth: `animate={{ transform: "translateX(100px)" }}`.
- **Write transforms on the moving element.** Updating an inherited CSS variable on a parent recalculates styles for every child, so a drag writes `transform` directly.
- **`will-change` sparingly.** Only for `transform`, `opacity`, `filter`, or `clip-path`, and only after seeing first-frame jank (Safari benefits most). Each promoted layer costs memory.

## The reveal exception

Size-to-content and clip reveals may animate non-composite properties (`block-size` or `grid-template-rows` to or from `auto`, `clip-path`, `stroke-dashoffset`) when all of these hold:

- The property change is the reveal itself and has no transform equivalent.
- It runs on one bounded element per user action, never per frame of input.
- Its duration comes from a motion token, and a `prefers-reduced-motion` path exists.

The accordion, toast, tabs, and success draw recipes rely on it. Anything that can be a `transform` or `opacity` change, such as a backdrop fade, stays one.

## Reduced motion

`prefers-reduced-motion` means fewer and gentler animations. Movement and position changes go. Opacity and color fades may stay where they aid comprehension.

```css
@media (prefers-reduced-motion: reduce) {
  .element { animation: fade 0.2s ease; } /* opacity only */
}
```

```tsx
const reduce = useReducedMotion();
const closedX = reduce ? 0 : "-100%";
```

The catalog does this with one switch in [`_root.css`](./transitions/_root.css): every duration drops to `--motion-fast` so fades survive, and `--motion-travel` goes from 1 to 0. Every translate, scale, and rotate in the recipes multiplies it, so movement flattens.
