# 🎱 Gravity Billiards

A single-file, dependency-free billiards game on HTML canvas — with **gravity**. Draggable planets exert inverse-square pull that bends every shot, and a live dashed prediction line shows exactly where your cue ball will curve.

## ▶️ Play it

**[Play now →](https://raw.githack.com/luvbuniz/billiards/claude/gravity-billiards-game-t7u5e9/index.html)**

No install, no build — it's one `index.html`. You can also just download the file and open it in any browser.

> Prefer GitHub Pages? Enable Pages for this repo (Settings → Pages) and it'll serve at `https://luvbuniz.github.io/billiards/`.

## How to play

- **Aim:** drag from the white cue ball. Pull back to set power — the arrow shows direction and a live power % (green → red as it grows). Release to shoot.
- **Predict:** a dashed line traces the cue ball's gravity-bent path, including wall bounces, up to its first contact.
- **Planets:** drag the glowing orbs to reposition their gravity. Use **Add / Remove Planet** for 1–3 planets.
- **Score:** sink the colored balls in the 4 corner pockets for **+1** each. Scratching the cue ball is **−1** (it respawns).
- **Toggles:** show the gravitational **field lines**, or hide the **prediction line** for a harder game.

## Physics

- **Inverse-square gravity** — each planet pulls with force ∝ mass / distance², softened near the center to avoid singularities.
- **Elastic collisions** — ball-to-ball momentum exchange along the contact normal, plus cushions with restitution.
- **Playable design** — gravity acts on balls *in motion*, so the rack stays put until struck; every shot then curves through the full field.

## Tech

Vanilla JavaScript + Canvas 2D. No libraries, no framework, no assets — the entire game (physics, rendering, input) lives in [`index.html`](index.html).
