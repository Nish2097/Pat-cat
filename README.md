# Pat cat

An interactive, hand-drawn cat you can pat. Your pointer becomes an inked arm that reaches down from the top of the paper; press on the cat's head to pat it, or hold and stroke.

## What it does

- **Expressions:** the cat watches your hand, gets wide-eyed when you hover, closes its eyes in happy arcs and blushes when patted, purrs when content, yawns, gets sleepy and dozes off when left alone, startles if you wake it, and huffs ("hmph") if you rub too fast.
- **Scene:** textured paper, line-drawn clouds drifting across the page, swaying marker-green grass.
- **Day / night:** a button switches to a dark version of the paper with a crescent moon and twinkling stars. The choice is remembered.
- **Sound:** synthesised in the browser (pats, purring, meows, yawns, crickets at night), with an on/off button.
- **Live counters:** the top-left card shows how many people have visited and how many times the cat has been patted by everyone, updating live. Counts are stored with the free [Abacus](https://abacus.jasoncameron.dev) counter API under the namespace `nish2097-pat-cat` (keys `pats` and `visitors`). Each browser counts as one visitor; pats are sent one at a time to stay inside the API's rate limit. If the API can't be reached the card simply stays hidden.
- Works with mouse, touch and keyboard (Enter or Space on the drawing pats the cat), and respects reduced-motion settings.

## Run it

It is a single static page with no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

then visit http://localhost:8000. To publish it, enable GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch, root folder).

## Files

- `index.html`: the page, drawing and all behaviour (inline SVG, CSS and JavaScript)
- `paper-day.webp`, `paper-night.webp`: the paper backgrounds
