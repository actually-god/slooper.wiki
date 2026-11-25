# slooper

A minimalist **clip-based audio DAW** for Linux and Windows — Rust, native
plugins, and a timeline you can learn in an afternoon.

[Download the latest release](https://github.com/actually-god/slooper/releases) ·
[Report a bug](https://github.com/actually-god/slooper/issues) ·
[Source repo](https://github.com/actually-god/slooper)

---

slooper is one window: a **global playhead** over a metronome-defined bar
grid, up to **16 tracks** with additive child lanes, and an **asset rack**
you drag audio from. Record audio and MIDI takes that turn themselves into
clips, play built-in and hosted instruments (VST2/VST3/CLAP, script synths,
or the bundled recorded grand piano), mix live effect chains that run
identically in playback and export, and save the whole thing to a single
`.slooper` project file.

It is deliberately small — no infinite plugin database, no mode dropdowns
that change what your keys mean. What's on screen is what the audio does.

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
| set levels and hit a loudness target | [Mixer & Master Out](Mixer-and-Master-Out) |
| save work and render audio | [Projects & Export](Projects-and-Export) |
| configure ports, bindings, appearance | [Settings Reference](Settings-Reference) |
| fix something that misbehaves | [Troubleshooting](Troubleshooting) |
| write my own effect or synth | [Writing Plugins](Writing-Plugins) |
| compile from source | [Building from Source](Building-from-Source) |
| let an AI agent drive the running app | [Agent Automation](Agent-Automation) |

## The five-minute version

1. Start your audio server (PipeWire on Linux; pick your device on
   Windows) and launch slooper.
2. Open the **☰ settings** panel, tick your input and output ports
   (**Apply Selection**) — remembered forever.
3. Drag a sample from the **asset rack** onto a track. A fresh install
   ships a real TR-808 sample pack, so there is something to drag.
4. Press `Space`. The transport runs the whole project; the red line is
   where you are, and you can drag it anywhere.
5. Press **REC** on a track, play, press **STOP** — your take is a file
   in the rack *and* a clip on the timeline at the spot you started.
6. `Ctrl+S` saves the project.

## Platform notes

- **Linux** — audio over JACK (PipeWire's `pipewire-jack` shim or jack2).
  slooper never starts a server itself; it reports and idles if none runs.
- **Windows 10/11** — fully native: WASAPI device audio, VST2/VST3 plugins
  with their own editor windows, Windows MIDI devices, runtime-compiled
  effect scripts. No Wine, no bridge. A native JACK backend also exists
  for machines that run a JACK server.
- Releases ship an `.exe` installer, `.deb`, `.rpm`, and a portable
  tarball; the AUR package is pending publication (the tarball covers
  Arch until it lands).

## Documentation map

This wiki is the **task-oriented** guide. The repo keeps the reference
material where the code lives:

- [`docs/USAGE.md`](https://github.com/actually-god/slooper/blob/main/docs/USAGE.md) — full feature reference
- [`docs/EFFECT-SUITE.md`](https://github.com/actually-god/slooper/blob/main/docs/EFFECT-SUITE.md) — every bundled effect and its key parameters
- [`docs/PLUGINS.md`](https://github.com/actually-god/slooper/blob/main/docs/PLUGINS.md) — synth scripts & VST hosting internals
- [`docs/SIDECHAIN.md`](https://github.com/actually-god/slooper/blob/main/docs/SIDECHAIN.md) — sidechain routing design
- [`CHANGELOG.md`](https://github.com/actually-god/slooper/blob/main/CHANGELOG.md) — what changed in each release
