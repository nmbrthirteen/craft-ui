# Pages

Hero and section copy live in [copy.md](./copy.md).

## One system per page

- One primary and one secondary button style.
- One radius for sibling containers at the same level.
- One column gap for multi-column sections.
- One container treatment (outline or tint) once chosen.
- Feature and content sections align left. Heroes, CTAs, and symmetrical blocks center. A centered section directly under a left-aligned one needs a full-bleed break or divider between them.

## Sections

- **Feature rows:** an artifact or icon, a title, one short proof line, aligned to the page grid.
- **Pricing:** one emphasized plan at most, buttons aligned across columns, clean stacking on small screens, prices in `tabular-nums`.
- **Proof:** real logos, quotes, and numbers. Attribution sits secondary to the line; hanging punctuation helps quotes.
- **Final CTA:** restates the outcome with one primary action.
- **Footer:** quiet, structured links on the content grid. An oversized wordmark is a deliberate choice.

## Imagery

- **Real and good.** High-quality photos of the actual product, place, team, or object, and real product UI. Honest diagrams beat stock collages and fake browser chrome.
- **Go big.** The key image takes real space. Let it run off the viewport edge: bleed one side of a split layout, or cut a carousel's last item at the edge to show there is more. Clip at the section (`overflow-x: clip`) so the page never scrolls sideways.
- **Outlines.** Photos and screenshots take the [image outline](./surfaces.md#image-outlines).
- **Placeholders** are clearly temporary and replaced before ship.
- **Busy on quiet.** Complex imagery sits on quiet backgrounds; quiet imagery can sit on richer ones.
- **SVG.** Icons use `currentColor` so themes work. External marks that are not single-color ship light and dark variants.

## Tactile interaction

Give a brand page a few small interactions the visitor can touch, each placed where it shows off the product: a draggable carousel, a before/after slider, a detail that reveals on hover.

- One leads as the signature; the rest stay small.
- Drag follows the pointer 1:1, flings on velocity, and rubber-bands at the ends ([motion-techniques.md](./motion-techniques.md#gestures-and-drag)).
- Build on a working base: a carousel is a `scroll-snap` row that scrolls by touch, trackpad, and keyboard before pointer drag is layered on.
- Reach for a library only when scroll-snap plus pointer events cannot do the job.

## Materials

Glass, blur, and vibrancy are accents for chrome such as nav bars and sheets, used when the brand earns them.

- Text on frosted layers meets contrast. When it fails, raise the opacity or drop the effect.
- Provide a solid fallback for reduced transparency and for heavy or unsupported `backdrop-filter`.
- Real translucency replaces fake glass made of a white wash and a glow.

## Preloader

A short preloader can set the tone on a brand page, and it covers heavy first-view assets such as video or WebGL.

- Keep it short: the whole sequence finishes within 1 second.
- Show it once per session (a `sessionStorage` flag), and skip it under `prefers-reduced-motion`.
- The content ships in the HTML. The preloader is an overlay removed on load or after a timeout, whichever comes first. A failed script then still shows the page.
- Product UI uses skeletons instead ([components.md](./components.md#empty-loading-and-error)).
