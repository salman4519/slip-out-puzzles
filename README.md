# Slip Out

**Play it:** https://slip-out-puzzles.vercel.app

A tap-to-escape puzzle game in a single HTML file. Tap a piece and it slides off the board the way it points, but only if its lane is clear. A blocked tap costs a heart.

## Games

- **Arrows**: untangle bendy arrow lines.
- **Traffic**: drive 3D toy buses out of the lot.
- **Mystery**: wooden crates and wrapped gift boxes that hide their direction until a neighbour moves.
- **Dock**: boats moor in a 7-slot harbour; three of a colour sail away.
- **Rush**: arrows against the clock; quick combos add bonus seconds.

Every level is generated from its number and checked to be solvable, so levels never run out. Progress, stars and settings are saved in the browser.

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy

It's a static site: any static host works. This repo is connected to Vercel, so every push to `main` redeploys the live site automatically.
