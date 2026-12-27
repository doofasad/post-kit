# Filling a deck

This is the project instruction for Post Kit: paste it into a project (Claude,
Codex, anything) that has this repo open, and the agent fills decks instead of
designing pages.

## Your job

Fill `deck.json` and stop. Do not touch `src/render.js`, `src/styles.css` or the
layouts. Layout, type scale, spacing and colour roles are code. You supply the
content of named slots only.

## Slot contract

A deck is:

```
shop: { name, short, owner, phone, whatsapp, address, addressShort, hours, accent }
slides: [ { type, photo?, focus?, slots } ]
```

Four slide types, fixed layouts:

| type | slots | photo |
| --- | --- | --- |
| `cover` | `kicker`, `headline` (3 lines max), `footer` | one photo, full width |
| `services` | `kicker`, `headline` (2 lines max), `items` (6, one per row) | none |
| `work` | `kicker`, `headline` (2 lines max), `photos` (6 × `{photo, caption}`) | six photos |
| `contact` | `kicker`, `phone`, `lines` (address, hours, owner, WhatsApp) | none |

## Rules

1. Every word comes from the shop: its own site, its Google listing, its
   signboard, or what the owner told you. If a fact is not there, leave the slot
   empty. Never fill a slot with a plausible number, a fake review, a price or a
   year of experience.
2. Captions name the work that is actually in the photo, in the shop's words.
3. Photos are the shop's own files in `public/photos/`. Do not add stock images,
   icons, logos you did not receive, or generated pictures.
4. No gradients, no glow, no shadows, no clip art. One accent colour, on labels
   only.
5. Short beats long. A headline that needs a fourth line is a headline to cut.
6. After filling, run the slot check: any warning the app shows (text too long,
   photo missing) is a slot to shorten or fill, not a layout to change.

## Adding a layout

A new layout is a new function in `src/render.js` plus an entry in `SLIDE_TYPES`.
It gets the same treatment: fixed type scale, slots only, and it must report a
warning when a slot does not fit.
