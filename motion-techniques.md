# Motion techniques

Specific techniques, used once [motion.md](./motion.md#the-decision) has decided to animate.

## Stagger

Break an entrance into its real pieces (title, description, actions) and offset them. One big container fading in reads as a single slab.

- **Offsets.** 30ms per item for lists and groups. Hero copy stretches to 60-80ms. Titles split into words read well at about 80ms per word. Past about eight items, clamp the index so the tail arrives together.
- **Properties.** Opacity plus a short `translateY` (10-12px). A small `blur(4px)` start softens hero entrances.
- **Entrances only,** once per view. Exits leave as one motion. A stagger on every dropdown open becomes a toll.
- **Interaction stays live** while the stagger plays.

The [staggered entrance recipe](./transitions/stagger.md) implements this with `@starting-style`, so content stays visible where it is unsupported. In `motion`, use `staggerChildren`:

```tsx
<motion.div
  initial="hidden"
  animate="visible"
  variants={{ visible: { transition: { staggerChildren: 0.03 } } }}
>
  {/* each child: hidden -> { opacity: 0, y: 12 }, visible -> { opacity: 1, y: 0 } */}
</motion.div>
```

## Entry with `@starting-style`

Animate an element appearing with no JavaScript and no "mounted" flag. Declare the resting state, then the start state inside `@starting-style`:

```css
.toast {
  opacity: 1;
  transform: translateY(0);
  transition: opacity var(--motion-base) var(--ease-out), transform var(--motion-base) var(--ease-out);

  @starting-style {
    opacity: 0;
    transform: translateY(16px);
  }
}
```

It replaces the React pattern of a `useEffect` that sets `mounted: true` after first render. Where support is missing, the element simply appears; a `data-mounted` toggle is the fallback when the entrance matters.

## Web Animations API

For JS-driven motion with CSS performance and no library, `element.animate()` is hardware-accelerated and interruptible:

```js
el.animate(
  [{ clipPath: "inset(0 0 100% 0)" }, { clipPath: "inset(0 0 0 0)" }],
  { duration: 480, fill: "forwards", easing: "cubic-bezier(0.25, 1, 0.5, 1)" }
);
```

## Icon swaps

When an icon changes with state (play to pause, copy to check), cross-fade the two icons. Toggling visibility makes the swap jump.

- `scale` from 0.25 to 1, `opacity` from 0 to 1, `filter` from `blur(4px)` to `blur(0)`.
- In `motion`, use `AnimatePresence` with `{ type: "spring", duration: 0.3, bounce: 0 }`.
- Without `motion`, keep both icons in the DOM in one grid cell and cross-fade with CSS: the [icon swap recipe](./transitions/icon-swap.md). Adding a dependency for this alone is overkill.

Animate icons that appear contextually: hover actions, state toggles, loading and success indicators. Static nav, decorative, and always-on icons stay still.

## Springs

Springs settle on physics instead of a clock and keep their velocity when interrupted, which makes them right for gestures the user might reverse mid-motion.

```js
{ type: "spring", duration: 0.5, bounce: 0.2 }          // easiest to reason about
{ type: "spring", mass: 1, stiffness: 100, damping: 10 } // more control
```

- Keep `bounce` at 0.1-0.3 and reserve it for drag-to-dismiss and playful moments. Most UI uses 0.
- Run decorative pointer tracking through a spring (`useSpring`). Raw binding has no momentum and feels mechanical.
- Decoration earns its place only away from function: a live graph in a finance app reads best with no animation.

## clip-path reveals

`clip-path: inset(top right bottom left)` defines a rectangular window; each value eats in from its edge. It reveals without extra DOM, under the [reveal exception](./motion.md#the-reveal-exception).

```css
.hidden  { clip-path: inset(0 100% 0 0); } /* clipped from the right */
.visible { clip-path: inset(0 0 0 0); }
```

- **Image reveals:** `inset(0 0 100% 0)` to `inset(0 0 0 0)` as an image enters the viewport, with the image visible when the script never runs.
- **Before/after sliders:** stack two images and drive the top one's right inset from the drag position.
- **Hold-to-delete:** transition a colored overlay to full over 2s linear on `:active`, then snap back in 200ms on release.
- **Tab color:** duplicate the tab list styled as active, clip the copy to the active tab, and animate the clip.

## Gestures and drag

- **Dismiss on velocity.** `velocity = |dragDistance| / elapsedTime`; past about 0.11, a flick dismisses whatever the distance.
- **Damp past the boundary.** Beyond a natural edge, movement shrinks the further it goes, so the element slows before it stops.
- **Capture the pointer** once a drag starts so it continues outside the element.
- **Track the first touch only.** Extra touch points mid-drag make the element jump to the new finger.
- **Test on a real device,** or ask the user to. A finger behaves differently from a mouse.

## Blur over a rough crossfade

When a crossfade between two states looks off whatever the curve, add `filter: blur(2px)` during the transition. The blur merges two overlapping objects into one apparent change. Keep it under 20px; heavy blur is expensive, in Safari especially.

## Debugging motion

- Slow it down 2-5x, or use the DevTools animation inspector. Look for two states visibly overlapping, curves that start or stop abruptly, a wrong `transform-origin`, and properties drifting out of sync.
- Step frame by frame in the Animations panel to catch timing mismatches between coordinated properties.
