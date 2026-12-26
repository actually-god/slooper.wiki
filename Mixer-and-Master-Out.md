Levels, panning, routing, solo — and the one window that owns the
master bus.

## Mixer strips

The Mixer dock (right of the timeline) shows one strip per track. A
strip is **dense by design**: at its natural width every control paints
at the shortest lane height, so nothing folds into a "… more" menu and
nothing is silently dropped. Top to bottom:

- **Identity row** — the track **name** with its **color chip** (click
  the name to select the track, **Ctrl-click** to add or remove one,
  **Shift-click** for a run, double-click to rename), **REC/STOP**, the four
  record **source toggles** `a` `p` `m` `x`, **mute** (`on` ⇄ `mute`), and
  **solo**. Right-click the header for **Rename…**, **Track color**,
  **Track templates…**, and the record-group commands.
- **vol / gain / pan** — three sliders with editable text and dB
  readouts: **vol** (−∞…+6 dB) and **gain** (a raw trim) both scale the
  track **before** its effect chain, **pan** is equal-power
  −100…+100 and lands **after** the chain, with a **0** reset. A raw
  MIDI readout shows bound knobs live.
- **chain row** — the **FX** chip (with a `+N` cap that lists the rest
  on hover) opens the track's [chain](Effects-and-Plugins); the **fx**
  button beside it switches the whole chain off and on without losing any
  settings.
- **tail row** — the **♪ synth** picker (or **GUI** on a plugin-bound
  track), **Route**, **SC**, and the lane `+`/`−` with an `Nc/NL`
  clips·lanes counter.

The four record **source toggles** decide what the strip's single REC
button arms (hover any of them for the full contract):

| Toggle | Source |
| --- | --- |
| `a` | **audio** take — raw input, becomes an asset + clip at the playhead |
| `p` | **preview** take — bounces the track's post-effects playback bus |
| `m` | **MIDI** take — captures every unbound incoming message |
| `x` | **write automation** — every control moved during the take is captured |

Loop recording is one top-bar button for all tracks, **LOOP REC**. See
[Recording](Recording) for how each take lands.

### Solo

Every track carries a **solo** button on its mixer strip and column. Solo is an **audition**: while *any* track is soloed,
the mix plays the **union** of the soloed tracks. Clear them one by one
or use **Unsolo all** in the track-head menu and everything sounds again. The rules that keep
solo from biting:

- **mute still wins over solo** — a muted track stays muted while it is
  soloed;
- a **sidechain key** from a soloed-away track keeps ducking its target
  (solo never gates an SC tap);
- **recordings** are never filtered by solo, and a **per-track stem
  export** always comes out complete;
- the project file remembers your solos;
- bind **track solo** to any knob or switch in the MIDI BINDINGS window.

A project export renders what you hear — solos included, exactly like
mutes.

### Route — where the track's sound goes

The **Route** popup picks the track's **destinations**: **Master** first,
then every other track by name (a track used purely as a destination is
a **bus** — just a track with no clips). Plain-click toggles an entry,
Shift-click extends a run; entries that would close a loop are disabled
with a reason. A `None` row (selected exactly while nothing is picked)
routes the track **nowhere** — silent everywhere routing decides while
its sidechain sends keep keying — and the badge beside **Route** reads
`None`. Any other non-default set is spelled out there, for example
`Master, T2`. The full graph, the pre-chain tap
and the cascade law live on
[Routing & Sidechain](Routing-and-Sidechain).

### SC — what keys this track's chain

The **SC** popup picks which tracks **key this track's chain** (the same
click-toggle / Shift-click language as Route; a track never keys
itself). Each source row carries its own **receive** level, and the badge
beside **SC** names the tracks that key this one. An effect with its
sidechain turned on gets its own list in the same popup. Full model:
[Routing & Sidechain](Routing-and-Sidechain).

## Linking and scrolling

- **Link toggle** — a compact `link: main GUI` / `link: own layout`
  switch sits in the mixer's window header beside the float/dock buttons
  (docked or floating). **Linked** (the default) keeps the historic
  contract: while docked, the strips mirror the main GUI's track heights
  and scroll. Click to **own layout** and the mixer becomes its own
  view — uniform strips, its own scroll. It drives the same remembered
  setting as the Settings ▸ *mixer follows tracks* checkbox, so the two
  surfaces never disagree.
- **Scrollbar** — when the strip stack overflows, the mixer panel
  carries a thin draggable scrollbar on its right edge (invisible when
  everything fits). While **linked**, dragging it drives the main GUI's
  track viewport *and* the strips together; unlinked, it scrolls only
  the mixer's own view. Wheel gestures — including **shift+wheel** for
  the sideways strip scroll — work in every placement.

## Strips or columns (`F9`)

Press **`F9`** (or the grid toolbar's **MIX** toggle) to flip the mixer
window between **strips** and **columns**: one tall channel per track with
the same controls and vertical **vol** and **gain** faders. The timeline
stays where it is. If the mixer is closed, `F9` opens it.

Docked left or right, the mixer starts as strips; docked top or bottom, as
columns. It remembers what you last chose for each. There is deliberately
**no master column**: master volume and meters live only in MASTER OUT.

In column view, the **scroll: linked** / **scroll: per-strip** button picks
whether every column moves together or only the one under the cursor.
**Shift + wheel** (or the trackpad sideways) scrolls across columns when they
don't all fit; in a short window the plain wheel also scrolls column content.
`F9` always works; a second key can be bound to the same action (**mixer
layout**) in ☰ settings.

Previews play on every **selected** track: Ctrl- or Shift-click several and
the audition voice sounds on all of them at once — a sidechain source and its
target become audible as a pair, ducking and all.

## MASTER OUT — the master section

Opened from the top bar's **Windows** menu or `Ctrl+K` → *master*. The
mixer dock deliberately carries **no** master controls. Contents:

- **FX · N — the master chain.** Every track routed to MASTER
  contributes its post-fader output, and that sum passes through the
  master channel's **own effect chain** *before* the master fader — a
  master EQ can cut a universal noise floor or tune the whole mix for a
  room. The `FX · N` entry opens the chain window (`MIXER CHAIN —
  MASTER`). The master bus carries **script effects** for now (plugin
  hosting is a documented follow-up); an empty chain is bit-identical to
  earlier releases. The full-project export runs the master chain; stems
  and per-track exports stay master-free.
- **master volume** −∞…+6 dB, with **reset I** restarting the integrated
  loudness pass;
- **peak L/R (dBFS)** meters with sample-peak hold and a red **clip
  LED** that latches on any full-scale sample — **click the LED** (or the
  meter column) to reset it;
- **BS.1770-4 loudness**: momentary / short-term / **integrated LUFS**
  plus **LRA** — the same measurement basis as dedicated loudness
  meters;
- a **real-time spectrum viewer** (log-frequency, equal-width bars,
  post-master-gain) for spotting build-ups and EQ holes.

### Inspecting the spectrum

- **Hold left click** anywhere on the spectrum and the panel reads out
  the **frequency** at the cursor and the **current level** (dBFS) at
  that reading, with the **dominant frequency** of the current frame in
  the panel corner.
- The **keep peaks** checkbox above the spectrum arms **peak hold** — an amber
  trace that keeps the loudest reading at every frequency until you
  toggle it off (which clears it).
- A **smooth spectrum line** toggle in SETTINGS — plus `points` / `line`
  words right above the panel — switches the trace from discrete points
  to one continuous curve (peak hold included). Points stay the default.

The low end is resolved with a bank of octave-band FFTs (windows up to
65536 samples), so two close low tones read as two bars instead of one
wide plateau. The heavy loudness/spectrum math runs only while the panel
is on screen; the cheap peak-holds and clip LED keep moving with it
closed, and integrated loudness + the spectrum trace start fresh when
you reopen.

### A practical loudness check

1. Open MASTER OUT, press **reset I**.
2. Run the whole song (`Space`), stop.
3. Read **integrated LUFS**. Streaming targets sit around −14 LUFS; set
   your master fader (or a limiter as the last chain slot) and repeat
   until the number lands where you want it, watching the clip LED stay
   dark.

The window docks (right edge by default), floats and tabs like everything
else, and folds its meter column gracefully when shrunk.

## Signal order, all of it

```
per track:   clips(sum) × clip-gain → gain×vol trim → own chain → pan → Σ to destinations
routed edge: the sender's pre-chain mono tap (post trim, pre-pan) → the destination's chain input
master:      Σ tracks routed to MASTER → master FX chain → master fader → meters / loudness / spectrum → outputs
SC key:      pre-chain dry × gain × pan-fold (fader/mute/solo-proof) × per-source receive level → receiving chain (track row or per-effect row)
outputs:     per-port L / R / both routing (☰ settings)
```

Export walks this exact path — a track's chain runs **once across the
whole exported span**, so delay and reverb tails ring through gaps and
past the last clip, sidechains duck identically, and the full project
export runs the master chain. What you monitored is what you render.

Continue at [Routing & Sidechain](Routing-and-Sidechain) for the
routing graph and sidechain law, [Tracks & Synths](Tracks-and-Synths)
for the strips' instrument side, and
[Effects & Plugins](Effects-and-Plugins) for the chain itself.

<!--
2026-12-26 (t_52d306e8), staging 5b028d32: F9 flips the mixer window only
(docs/USAGE.md "The mixer layouts"), per-track `l` retired, badges name
tracks (route_badge / sc_badge), per-effect key lists live in the SC popup.
Evidence (maintainer-facing; GitHub strips HTML comments from the render).
Audited against origin/main 1931719 + CHANGELOG [Unreleased] + docs.
- Strip anatomy / dense layout: src/ui.rs:31657 MIX_STRIP_CONTENT_W=296,
  :33290 identity row, :33330-33390 RecSrc source toggles a/p/l/m/x +
  hover copy, v218 pin src/ui.rs:88088 (need list includes a p l m x,
  on, solo, Route, SC). Solo: src/ui.rs:33466-33492 (strip), :1365-1387
  (head menu Solo / Unsolo all), v215 semantics in CHANGELOG [Unreleased]
  "Solo any number of tracks".
- Route popup + None + R0: src/ui.rs:32883 Route button, :32794 None
  entry; docs/MIXER-ROUTING.md §7 (v254 nowhere), §10 (R0 badge).
- SC listen popup + badge: src/ui.rs:33168-33180 (SC listen hover),
  docs/SIDECHAIN.md (v260 LISTEN-ONLY), CHANGELOG [Unreleased] "Sidechain
  lives in the mixer now".
- Link toggle: src/ui.rs:31791-31816 mixer_link_toggle ("link: main GUI"
  / "link: own layout"), :25252 Settings "mixer follows tracks" mirror,
  CHANGELOG [Unreleased] "The mixer carries its own link switch".
- Scrollbar: CHANGELOG [Unreleased] "The mixer scrolls with a bar" +
  "The mixer's scrollbar now matches the main GUI's".
- Master chain (FX · N): docs/MIXER-ROUTING.md §13 (v272), src/ui.rs:1977
  FX_MASTER, src/project.rs:222-231, CHANGELOG [Unreleased] "The master
  channel has an effect chain of its own". Script-only + export law:
  §13.2/§13.3.
- Spectrum inspect + pk peak hold + smooth line + octave-band FFT:
  CHANGELOG [Unreleased] "The master spectrum can be inspected",
  "...can draw as one smooth line", "now resolves the low end for real";
  math-only-while-visible: same fold "The master meter only does the
  heavy math while you watch it".
- MIX page no-master-column + scroll mode: docs/USAGE.md "The mix page
  (F9)"; send/s-pan rows REMOVED by v260 (src/ui.rs:32258 comment,
  docs/SIDECHAIN.md "MIX page sender-side send rows are REMOVED").
- No per-strip spectrum/meter claim: metering (LufsMeter, spectrum) is
  MASTER OUT only — src/meter.rs; grep for per-strip spectrum/meter in
  src/ui.rs strip render returns nothing. (Removed the stale "per-track
  spectrum bars and metering ride every strip" line.)
- Signal order: docs/MIXER-ROUTING.md §4 (v253 pre-chain tap), §13.1;
  docs/SIDECHAIN.md tap law (v95).
NOTE: docs/USAGE.md still describes the retired send/s-pan MIX rows and
a "synth picker + sliders" strip — that is the docs-repo card's (t_081378bb)
P1 USAGE staleness; this wiki page follows CODE + CHANGELOG.
-->