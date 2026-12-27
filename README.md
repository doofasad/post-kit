# Post Kit

Shop posts from a fixed template: fill the slots, export 1080 × 1350 PNGs.

- React + Vite, static build, no backend, no account, no API key.
- Every slide is drawn on a canvas at exactly 1080 × 1350. The preview and the
  exported PNG run the same drawing code, so the export is the frame you saw.
- The deck is data (`deck.json`). Layout, type, spacing and colour roles are
  code; slots take text and photos only.
- The slot check reports text that will not fit, missing photos and captions
  that run long. It never silently shrinks a headline to nothing.
- `PROMPT.md` is the project instruction for an agent filling decks.
- `?raw=1` (up to the slide count) renders one slide alone at full size, which is
  how the build is checked.

Bundled deck: Darbhanga Jindal Stainless Steel & Aluminium Works, from the shop's
own site and Google listing — its photos, its services, its phone number.
