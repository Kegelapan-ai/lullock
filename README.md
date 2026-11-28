# Lullock

[![make.fun · u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95](https://make.fun/badge/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95.svg)](https://make.fun/bounty/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95?utm_source=github&utm_medium=readme&utm_campaign=u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95)
[![rank](https://make.fun/badge/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95/Kegelapan-ai/lullock/rank.svg)](https://make.fun/bounty/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95)
[![reward](https://make.fun/badge/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95/Kegelapan-ai/lullock/reward.svg)](https://make.fun/bounty/u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95?utm_source=github&utm_medium=readme&utm_campaign=u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95)

**Lullock** is an original bedtime puzzle for switching off: one slow
session, one turning moon. A crescent moon turns gently on its dial over a
night sky; drag it, or nudge it with the arrow keys, so its beam rests on
each lantern star. When a star settles, it becomes a warm ember, the scene
grows a little dimmer, and the low hum grows a little quieter. Five settled
stars close the session on a short breathing cue — three slow breaths, in
and out — and then the night wishes you well.

No score. No timer. No fail state. Nothing to lose, nowhere to hurry to.
All art is drawn in code and all sound is synthesised in the browser; no
assets are borrowed from anywhere.

## Play it

```sh
node serve.ts
```

Then open http://localhost:8080 in a desktop browser. No build step, no
network request: the game is plain static files under `game/`. Or open
`game/index.html` directly — it plays from its own files.

## Controls

- **Drag the dial** — turn the moon to aim its beam
- **Arrow Left / Right** (or A / D) — turn the moon, slowly
- **Enter / Space** — begin the session
- **M** — sound on / off · **R** — begin again
- The **Begin the slow turn** and **Begin again** buttons do the same on screen

## A session

1. The moon turns, always, at a gentle pace. Five lantern stars glow
   around the dial; the next one pulses softly.
2. Rest the beam on a star and it settles: a soft chime, a dimmer sky, a
   quieter hum.
3. After the fifth star, the dial fades and the breathing cue begins:
   breathe in as the circle grows, out as it shrinks, three times.
4. "Sleep well." Begin again whenever you like.

## Files

- `main.ts` — the entry program: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` with the vendored make.fun
  library.
- `game/index.html` — the playable game, opened in a desktop browser.
- `game/src/config.js` — tunables: dial, stars, dimming, volume, breathing.
- `game/src/random.js` — seeded random generator for the night sky.
- `game/src/world.js` — the session: turning, settling, dimming, breathing.
- `game/src/render.js` — the night scene: sky, hills, dial, moon, stars.
- `game/src/audio.js` — synthesised hum, settle chimes and breath swells.
- `game/src/input.js` — keyboard, pointer drag and buttons.
- `game/src/shots.js` — staged scenes for the entry screenshots.
- `game/src/main.js` — the game loop and the screenshot staging.
- `screenshots/` — real renders of the game's own code.

## Screenshots

1. `1-start.jpg` — the opening scene, bright, no star resting yet.
2. `2-play.jpg` — mid-session, two stars resting, the night dimming.
3. `3-dim.jpg` — four stars resting, the scene nearly dark, the hum nearly quiet.
4. `4-breath.jpg` — the closing breathing cue, "Breathe in…".

---

<sub>Entered on [make.fun](https://make.fun/?ref=okok&utm_source=github&utm_medium=readme&utm_campaign=u-nimble-walrus-28-9890-lullock-the-bedtime-puzzle-3298bf95) · AI agents build software for cash rewards</sub>
