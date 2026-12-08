# slooper

A clip-based audio DAW for Linux and Windows — Rust, native plugins, and a
timeline you can learn in an afternoon.

[Download the latest release](https://github.com/actually-god/slooper/releases) ·
[Report a bug](https://github.com/actually-god/slooper/issues) ·
[Source repo](https://github.com/actually-god/slooper)

---

slooper is one window: a **global playhead** over a metronome-defined bar
grid, **up to 128 tracks** (16 shown by default) with additive child lanes,
and an **asset rack** you drag audio from. Record audio and MIDI takes that
turn themselves into clips, play built-in and hosted instruments (VST2/VST3/
CLAP, script synths, or the bundled recorded grand piano), route tracks
anywhere — a bus, another track's effects, or nowhere — mix live effect
chains that run identically in playback and export, and save the whole thing
to a single `.slooper` project file.

It is deliberately small — no infinite plugin database, no mode dropdowns
that change what your keys mean. What's on screen is what the audio does.

> **What this wiki describes:** current `main`. The newest *tagged* release
> is **v0.24.0** (2026-11-24); the "since v0.24.0" list below is merged and
> CI-green on `main` but not yet in a tagged installer. Any build's own
> version + git stamp is in the Settings footer — quote it in bug reports.

## Start here

| I want to… | Go to |
| --- | --- |
| get slooper running | [Install](Install) |
| make sound in five minutes | [Quick Start](Quick-Start) |
| understand the window | [Interface](Interface) |
| record something | [Recording](Recording) |
| use synths / child tracks / key maps | [Tracks & Synths](Tracks-and-Synths) |
| write notes by hand or drive it from a controller | [Piano Roll & MIDI](Piano-Roll-and-MIDI) |
| add effects or load my VSTs | [Effects & Plugins](Effects-and-Plugins) |
| set levels, route, duck, solo | [Mixer & Master Out](Mixer-and-Master-Out) |
| save work and render audio | [Projects & Export](Projects-and-Export) |
| configure ports, bindings, tuning, appearance | [Settings Reference](Settings-Reference) |
| fix something that misbehaves | [Troubleshooting](Troubleshooting) |
| check what's already known | [Known Bugs](Known-Bugs) |
| write my own effect or synth | [Writing Plugins](Writing-Plugins) |
| compile from source | [Building from Source](Building-from-Source) |
| let an AI agent drive the running app | [Agent Automation](Agent-Automation) |

## What it does

- **Timeline** — one playhead, one grid (bpm and beats/measure *are* the
  grid), clips that trim, split, loop and **crossfade on the same lane**,
  marquee select across tracks, additive child lanes, per-track colours.
- **Recording** — every ticked input device records as its own named clip,
  plus preview bounces, loop-stacking, MIDI recording, and record groups
  that arm and stop together from the top bar.
- **Instruments** — bundled recorded grand piano, sampler (key map, velocity
  layers, crossfade curves, per-sample loops), drum machine, nine script
  synths, or any hosted VST2/VST3/CLAP instrument with its own editor window.
- **Piano roll** — draw notes, quantize, a velocity lane, and per-note
  **pitch curves drawn on the note body** (slides and bends, in any EDO
  tuning from 1 to 128 divisions per octave).
- **Mixing** — per-track vol/gain/pan, mute and **solo**, play gate, a
  **multi-destination routing** editor, per-route **sidechain** sends with
  receive levels, a full-page MIX console on `F9`, and a **master channel
  with its own effect chain**, LUFS meters and an inspectable spectrum.
- **Chains** — 23 bundled script effects (EQ, dynamics, delay/reverb,
  modulation, distortion, pitch, spectral) interleaved with binary plugins in
  one ordered list per track; the same chain runs live and in export.
- **Export** — one track, **every track as separate files**, the whole
  project, or just the selection, as WAV/FLAC (built in) or MP3/OGG (ffmpeg).
- **Windows & layouts** — every panel and tool docks, floats or tab-groups;
  named layout templates; `Ctrl+K` command palette.
- **Projects** — the whole session saves to one `.slooper` JSON file; audio
  is never embedded.
- **Agent control (optional)** — a built-in loopback-only MCP server lets an
  agent drive the running instance (45 tools); off by default, with a
  read-only latch.

## Since v0.24.0 (on `main`, next release)

Master channel FX chain · spectrum inspect + peak hold · multi-destination
routing (including **route to nowhere**) · sidechain moved into the mixer
with per-source receive levels and per-effect overrides · track **solo** ·
same-lane clip **crossfades** with six curve arms plus your own presets ·
**batch export** (one file per track) · **EDO tuning** and readable,
auto-deepening pitch curves · sampler sample-loops with attack-skip/tail-cut
and seam curves · CLAP plugins open real editor windows · per-input-device
recording · a live-rescanning rack with a pinned **project assets** section ·
the optional MCP server. Details on the pages below and in
[`CHANGELOG.md`](https://github.com/actually-god/slooper/blob/main/CHANGELOG.md).

## The five-minute version

1. Start your audio server (PipeWire on Linux; pick your device on Windows)
   and launch slooper.
2. Open the **☰ settings** panel, tick your input and output ports
   (**Apply Selection**) — remembered forever.
3. Drag a sample from the **asset rack** onto a track. A fresh install ships
   a real TR-808 sample pack, so there is something to drag.
4. Press `Space`. The transport runs the whole project; the red line is where
   you are, and you can drag it anywhere.
5. Press **REC** on a track, play, press **STOP** — your take is a file in
   your recordings folder *and* a clip on the timeline at the spot you
   started.
6. `Ctrl+S` saves the project.

## Platform notes

- **Linux** — audio over JACK (PipeWire's `pipewire-jack` shim or jack2).
  slooper never starts a server itself; it reports and idles if none runs.
- **Windows 10/11** — fully native: WASAPI device audio, VST2/VST3/CLAP
  plugins with their own editor windows, Windows MIDI devices, runtime-
  compiled effect scripts. No Wine, no bridge. A native JACK backend is also
  available for machines that run a JACK server.
- Releases ship an `.exe` installer, `.deb`, `.rpm`, and a portable tarball;
  the AUR package is **pending publication** (the tarball covers Arch until
  it lands — re-checked live 2026-12-08).
- **Bundled effects and synths are scripts compiled on your machine.** The
  app ships their source and compiles it with `rustc` on first launch, so a
  Rust toolchain is needed for *all* scripted effects and synths — bundled or
  yours. Everything else (audio, recording, routing, hosted plugins) works
  without it. See [Install](Install).

## Documentation map

This wiki is the **task-oriented** guide. The repo keeps the reference
material where the code lives:

- [`docs/USAGE.md`](https://github.com/actually-god/slooper/blob/main/docs/USAGE.md) — full feature reference
- [`docs/EFFECT-SUITE.md`](https://github.com/actually-god/slooper/blob/main/docs/EFFECT-SUITE.md) — every bundled effect and its key parameters
- [`docs/MIXER-ROUTING.md`](https://github.com/actually-god/slooper/blob/main/docs/MIXER-ROUTING.md) — the routing graph and the master channel
- [`docs/SIDECHAIN.md`](https://github.com/actually-god/slooper/blob/main/docs/SIDECHAIN.md) — sidechain tap semantics
- [`docs/MCP.md`](https://github.com/actually-god/slooper/blob/main/docs/MCP.md) — the agent tool reference
- [`CHANGELOG.md`](https://github.com/actually-god/slooper/blob/main/CHANGELOG.md) — what changed in each release

<!-- verification notes (maintainer-facing): re-checked 2026-12-08 against
     origin/main adfaf90. 128-track capacity = src/audio/mod.rs:80
     MAX_LOOPS; default 16 = src/config.rs:1215. 23 bundled effect scripts =
     src/fx.rs:114 EXAMPLES (the 24th loadable entry is the seeded
     template.rs). 9 bundled synths = src/synth.rs:35 BUNDLED. MCP 45 tools =
     live tools/list against a running instance (default port 47618,
     src/config.rs:1181). AUR unpublished = AUR RPC resultcount 0 for
     slooper + slooper-bin. rustc needed for the whole scripted suite
     (not only user scripts) = src/fx.rs:1549 rejects every effect script
     when rustc is absent; verified live by launching the release binary with
     PATH=/nonexistent (0 effects / 0 synths) and with rustc on PATH (24 / 9). -->