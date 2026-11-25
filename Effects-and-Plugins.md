Each track owns **one ordered chain** that mixes runtime-compiled Rust
**effect scripts** and binary **VST2/VST3/CLAP plugins** in the same
list — and the same chain runs live, during preview bounce, and in
export, bit-for-bit. Open it with the strip's **FX** chip.

## The chain window

- One row per slot; **top of the list = first in the signal path**.
  ↑/↓ reorder, × remove, and the slot's **bypass** check-box silences
  it (script or plugin) without removing it — live and in export. A
  slot whose file vanished stays visible as *not loaded* until the
  next rescan instead of silently shifting your sound.
- **+ effect** picks a script effect (bundled or your own);
  **+ VST plugin** picks a scanned binary plugin (effects *and*
  instruments; instruments can also bind as the track's
  [synth](Tracks-and-Synths)).
- Click a loaded slot to open its editor: the script's own scripted GUI
  or automatic sliders; plugins get parameter sliders **and** their
  native editor window (VST2 and VST3 alike, on both OSes). Editor
  windows are titled `Name — track N`, raise themselves on open, and
  echo their state changes to the status line.
- Instances are per-track and independent; parameters are live in both
  directions (move a plugin knob → the slider follows, and vice versa).
- **Factory programs (VST2/VST3):** the PARAMETERS window carries a
  **program** picker with the plugin's own presets. Your pick saves
  with the project, re-applies on load, and stays in sync with the
  plugin's own editor (pick it there → the picker follows). Multi-part
  VST3 instruments are covered too.
- **CLAP presets:** the v1 ABI has no factory list; when a CLAP plugin
  loads a preset on its own, slooper echoes it and persists the
  plugin-side state. The PARAMETERS window also offers **load
  preset…** (a file picker that commands the plugin to load it).
- Sliders show their parameters' **metadata**: real units (Hz, dB, ms,
  ×, %) in readouts and tooltips, integer steppers where the effect or
  plugin snaps values, and **dropdown pickers** where a parameter is a
  switch or a list — true for the 23 bundled effects and read straight
  from VST3/CLAP plugins.

## The PARAMETERS window

One row per parameter, for script effects and hosted plugins alike.

- **Built for param-dense plugins**: the body scrolls, so a deep row
  can never hide off-screen; a **filter** box narrows the list with a
  live "N of M" match count; and the list is honest about what it
  shows — "showing the first 400 of N" on huge plugins, an in-window
  *no parameters* on empty ones.
- **Right-click a parameter** for its automation menu — bind it to an
  automation lane; hosted parameters do this exactly like stock effect
  parameters. **Double-click** a value to type it in.
- **Program** (VST2/VST3) and factory-preset rows share one aligned
  picker layout across plugins and synths.

## The 23 bundled effects

All shipped as ordinary scripts in the effects folder — editable, hot-
rescannable, and updated (with a `.bak` of your overwritten stock copy)
when the app updates. Every one is stereo-aware and sidechain-capable
where that makes sense. The roster — every effect with its key parameters
— lives in
**[docs/EFFECT-SUITE.md](https://github.com/actually-god/slooper/blob/main/docs/EFFECT-SUITE.md)**;
the complete set of any effect's parameters shows right in the app —
hover any widget in the effect editor for its name, current value and
full range with unit. The short list:

| Family | Effects |
| --- | --- |
| Time & space | **Delay** (filtered/ducked ping-pong), **Echo + Reverb**, **convolver** (load your own impulse responses), **Chorus Doubler**, **Flanger**, **Phaser**, **Auto Pan** |
| Dynamics | **Compressor**, **Sidechain Compressor**, **Limiter**, **Multiband** (compress/maximise), **Transient** designer, **Gater** |
| Tone | **Parametric EQ** (6-band, live spectrum), **Overdrive**, **Wave Shaper** (draw the curve), **Crusher**, **Filter** (SVF + auto-wah), **Enhancer** |
| Pitch & spectral | **pitch shifter** (also corrector + tuner), **Shifter** (SSB), **Vocoder** (18-band), **stereo spread** |

## Presets

One format, everywhere: a flat JSON in `<effects folder>/user presets/`
named `{plugin}-{preset}.json`, values in the plugin's **native units**
(Hz, dB…). The **built-in presets are ordinary files in that folder** —
slooper seeds them once, then they're yours: edit, delete, or hand-write
one beside them and it appears in the plugin's list instantly, no
restart. Unknown labels are skipped on load and omitted labels keep
current values, so a preset can never brick a plugin.

The **same bar shape** appears wherever presets live: effect scripts,
hosted plugins, **script synths** (per synth), **sampler key maps**,
**drum kits**, and **track templates** — name box, **save**, a **load**
picker with delete inside it, and a reset to defaults.

## Sidechaining

Every strip has an **SC** picker: check which tracks **key this track's
chain**. The sidechain compressor ducks, the vocoder speaks, anything
v2-aware reacts — with zero routing graph, zero added latency beyond one
audio block (~2.6 ms), and **export ducks exactly like the live mix**. A
track can never key itself. The key is tapped **after the sender's
pan** and ignores its fader and mute entirely — mixing a loud source
down never weakens the ducking it drives. Two levels scale it: a
per-sender **send** slider (MIX page) and a per-receiver **receive**
slider on each source chip in the chain window. Design notes:
[docs/SIDECHAIN.md](https://github.com/actually-god/slooper/blob/main/docs/SIDECHAIN.md).

## Loading your VSTs

**Nothing to import.** Put plugin files in any scan folder — `~/.vst`,
`~/.vst3`, system dirs, `$VST_PATH`, your own added folders (the chain
window's **Plugin folders** manager), and on Linux also Wine prefixes'
plugin folders (via [yabridge](https://github.com/robbert-vdh/yabridge),
which slooper registers automatically during scans) — and they appear
in the picker on the next scan (scans happen on window open and after
every drop). **Windows `.dll`s on Linux** load and behave exactly like
native plugins, GUI included. On Windows, native `.dll`s are simply
scanned directly.

distrho-ports/JUCE-wrapped builds that advertise dead buses (Vitalium,
SwankyAmp, …) are detected and activated — they play as instruments
out of the box. Plugin crash-safety: a plugin that throws internally
gets parked and bypassed (with a status notice) instead of taking the
session down.

## Writing your own

One standalone Rust file. See [Writing Plugins](Writing-Plugins) — the
bundled suite *is* the reference: the same scripts, the same folder.
