# html5gamesv1orbit

**An endless orbit-hopping game in one HTML file, and an excuse to see how
far a browser goes without a single library.**

You circle a planet. Tap to let go. Gravity bends the path, and you either
fall into the next orbit or drift off into nothing. That's the whole game.
Everything around it (the sound, the art, the replays, the video export, the
GPU dust) is there because the browser can do it.

![a run in the first sector: planets, three black holes, the comet circling the planet it starts on](docs/screenshot.jpg)

**Play it: https://servanklc93-cmd.github.io/html5gamesv1orbit/**

No build step, no dependencies, no assets to load: about 3,300 lines in
`index.html`, plus an icon, a manifest and a service worker for offline play.

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` straight from disk also works, but service workers (and
so offline play) need it served over http.

## Playing

| | |
|---|---|
| tap, click, Space, Enter, ↑ | let go of the orbit (or start a run) |
| P, Esc | pause |
| M | sound on/off |
| gamepad A or right trigger | let go |
| gamepad Start | pause |

Land close to the orbit line for a *perfect*, chain landings for a combo.
Stars buy comet colours and second chances. Three missions run at a time;
finish a set and the score multiplier goes up for good. **DAILY** gives
everyone the same sky for the day.

Planets don't stay simple for long:

- **slingshot** planets throw you out 45% faster
- **crumbling** planets break apart if you stay too long
- **pulsar** planets breathe their orbit in and out
- **wormholes** come in pairs: in at one mouth, out at the other
- **black holes** pull your path in, and swallow you if you get too close

The sky is laid out from a seeded generator in patterns (zigzags, ladders,
belts, long gaps…), so a seed always gives the same climb.

## What it uses

### A fixed-step simulation you can replay exactly

The game runs at a fixed 120 steps a second no matter the frame rate;
slow-motion and hit-stop only change how fast real time feeds those steps.
Input is queued and applied on a step boundary, and the level comes from a
seeded generator, so a run is fully described by its seed, its screen height
and the list of steps on which you pressed.

That record is small, and it's what three features are built on:

- **Replays.** A run can be played back silently and checked against the
  original: same score, same position to the pixel, same planet count. It
  holds through revives too.
- **Ghosts.** *RACE IT* restarts the same sky with your last run flying next
  to you as a dashed ghost. In DAILY, the day's best run is the ghost.
- **Video.** *VIDEO* plays the run back off-screen and encodes it.

### MP4 export with WebCodecs, muxed by hand

`VideoEncoder` produces H.264 frames; the MP4 container around them
(`ftyp`, `moov` with its sample tables, `mdat`) is written byte by byte in a
few dozen lines. The last 45 seconds of a run come out as a 720 px wide MP4
that plays anywhere, shared through the share sheet on phones or downloaded
on desktop.

### A WebGL post-process

The 2D canvas is drawn as usual, then a fragment shader bends light around
black holes, swirls it into wormholes, ripples shockwaves out and splits
colour on big hits. It only runs while one of those is on screen, and if
WebGL is missing or the frame rate drops, the game falls back to plain 2D.

### WebGPU dust

30,000 dust motes are simulated in a compute shader: black holes drag them
into spirals, wormhole mouths stir them, exits blow them out and the comet
leaves a wake. They're drawn as instanced quads with additive blending on a
transparent canvas over the game. No WebGPU, reduced motion, or a game that
had to lower its quality: no dust.

### Textures in a worker

Planet surfaces (banded gas giants, cratered rock, ice) and the stippled
nebula of each sector are drawn procedurally. The drawing functions are sent
to a worker as source and run there on an `OffscreenCanvas`, coming back as
`ImageBitmap`s, so a new sector doesn't cost a frame. Without workers the
same functions run on the main thread.

### Sound, synthesised

There are no audio files. Effects are short Web Audio tones, panned with the
comet, over a slow four-chord pad. Near black holes and wormholes an
AudioWorklet runs a small FM synth on the audio thread: a low hum that sinks
in pitch and wavers the closer the pull gets, and a faint whistle while
flying.

### The rest

- **Adaptive quality.** A pixel budget caps the canvas size; on slow
  devices the resolution steps down, measured against what a normal frame
  takes on that screen (so a 30 Hz display isn't mistaken for a slow one).
- **Postcard.** Your run as a PNG: the path you flew, drawn like a
  seismograph.
- **PWA.** Installable, works offline (network first, cache as fallback),
  keeps the screen awake while you play.
- **Vibration** on touch devices, **Gamepad API**, `prefers-reduced-motion`
  respected throughout.

## Browser support

Made in Chromium on a Mac. Everything past the core game is optional and
checked before use: without WebGPU there's no dust, without WebCodecs the
VIDEO button says so, without WebGL the effects are skipped, without an
AudioWorklet there's no hum. The core game is a 2D canvas and runs anywhere
recent.

## For poking around

`window.__orbit` exposes a few things for testing from the console:
`state`, `score`, `launch()`, `force("hole")` to make the next pattern a
given one, `verify()` to replay the last run and compare, and `features` to
see which of the optional parts are running.

## License

MIT
