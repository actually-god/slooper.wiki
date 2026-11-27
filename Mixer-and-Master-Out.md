Levels, panning, and the one window that owns the master bus.

## Mixer strips

The Mixer dock (right of the timeline) shows one strip per track,
pixel-aligned to its timeline block and scrolling in lockstep with it.
Top to bottom:

- **Header row** — track name (click it to select the track),
  **REC/STOP**, play gate (**on** ⇄ **mute** — mutes the track while its
  clips stay exactly where they are), **MREC**/`M■`, **`+/−`** child
  lanes, and an `Nc/NL` clips·lanes readout. A colored track leads its
header with a **color chip**; the header's right-click menu carries the
**Track color** submenu and **Track templates…** **Shift-click** adds
the track to the selection (a plain click replaces it).
- **vol / gain / pan** — three sliders with editable text: **vol**
  post-chain −∞…+6 dB, **gain** a raw pre-chain trim (−100…+100),
  **pan** equal-power −100…+100 with a **0** reset. A raw MIDI readout
  shows bound knobs live.
- **p / l** — preview-bounce and loop-record arming
  (see [Recording](Recording)).
- **FX** chip → the track's [chain](Effects-and-Plugins);
  **♪ synth** picker (or **GUI** on plugin-bound tracks) → the
  [instrument](Tracks-and-Synths); **SC** picker → the
  [sidechain](Effects-and-Plugins#sidechaining) key sources. Inside a
  chain window, every routed "Sidechain in" source chip carries a
  **receive** slider — one source can key one chain hard and another
  barely, independent of how loudly it is sent.
- **mono / poly** — whether child lanes share one instrument or get
  private copies.

The *mixer follows tracks* setting (Windows menu / settings) chooses
whether the dock mirrors the timeline's track heights (default) or
keeps its own uniform strip layout.

## The MIX page (`F9`)

Press **`F9`** (or the grid toolbar's **MIX** toggle) and the center
area flips to the **MIX page**: a full-page console with one
**channel column** per track — color chip, select, rec/mute, vertical
**vol** and **gain** faders, pan, the **send** and **s-pan** rows, and
the FX + synth chips. The **send**
slider scales the key bus this track feeds to *every* chain that
routes it — ducking strength set once, and immune to the track's
fader and mute — while **s-pan** pans the key left/right before it is
summed into the mono detector. It's the same state as the dock
strips (one setter behind both), and the dock switches to independent
layout while the page is open.

Preview routes to a SET of tracks: multi-select (Shift-click the
headers, or toggle rows in the track-pick menu) and the audition
voice sounds on every selected track at once — a sidechain source and
its target become audible as a pair, ducking and all.

Per-track spectrum bars and metering ride every strip; the exact
numbers for the master bus live where they belong — see below.

## MASTER OUT — the master section

Opened from the top bar's **Windows** menu or `Ctrl+K` → *master*. The
mixer dock deliberately carries **no** master controls: there is one
master fader, in one window, and it docks/floats/tabs like everything
else (right edge by default). Contents:

- **master volume** −∞…+6 dB;
- **peak L/R (dBFS)** meters with sample-peak hold and a red **clip
  LED** that latches on any full-scale sample — **click the LED** (or
  the meter column) to reset it; `reset I` clears it along with the
  integrated pass;
- **BS.1770-4 loudness**: momentary / short-term / **integrated LUFS**
  plus **LRA** — the same measurement basis as dedicated loudness
  meters. `reset I` restarts the integrated pass, so you can measure a
  specific stretch of the song;
- a **real-time spectrum viewer** (log-frequency, post-master-gain) for
  spotting build-ups and EQ holes;
- two-way draggable dividers, and graceful folding when you shrink it
  (meter column collapses before anything becomes unusable).

### A practical loudness check

1. Open MASTER OUT, press **reset I**.
2. Run the whole song (`Space`), stop.
3. Read **integrated LUFS**. Streaming targets sit around −14 LUFS;
  set your master fader (or a limiter as the last chain slot) and
  repeat until the number lands where you want it, watching the clip
  LED stay dark.

## Signal order, all of it

```
per track:   clips(sum, post-trim) × clip-gain → gain → chain(order) × volume → pan → Σ
SC send:     post-pan dry (fader/mute-proof) × send level → into any receiving chain, × receive level
master:      Σ tracks → master volume → meters / loudness / spectrum → outputs
outputs:     per-port L / R / both routing (☰ settings)
```

Export walks this exact path — the chain runs **once across the whole
exported span**, so delay and reverb tails ring through gaps and past
the last clip, and sidechains duck identically. What you monitored is
what you render.
