Each track owns **one ordered chain** that mixes runtime-compiled Rust
**effect scripts** and binary **VST2/VST3/CLAP plugins** in the same
list — and the same chain runs live, during preview bounce, and in
export, bit-for-bit. Open it with the strip's **FX** chip.

## The chain window

- One row per slot; **top of the list = first in the signal path**.
  ↑/↓ reorder, × remove. A slot whose file vanished stays visible as
  *not loaded* until the next rescan instead of silently shifting your
  sound.
- **+ effect** picks a script effect (bundled or your own);
  **+ VST plugin** picks a scanned binary plugin (effects *and*
  instruments; instruments can also bind as the track's
  [synth](Tracks-and-Synths)).
- Click a loaded slot to open its editor: the script's own scripted GUI
  or automatic sliders; plugins get parameter sliders **and** their
  native editor window (VST2 and VST3 alike, on both OSes).
- Instances are per-track and independent; parameters are live in both
  directions (move a plugin knob → the slider follows, and vice versa).

## The 23 bundled effects

All shipped as ordinary scripts in the effects folder — editable, hot-
rescannable, and updated (with a `.bak` of your overwritten stock copy)
when the app updates. Every one is stereo-aware and sidechain-capable
where that makes sense. Full parameter tables live in
**[docs/EFFECT-SUITE.md](https://github.com/actually-god/slooper/blob/main/docs/EFFECT-SUITE.md)**;
the short list:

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

## Sidechaining

Every strip has an **SC** picker: check which tracks **key this track's
chain**. The sidechain compressor ducks, the vocoder speaks, anything
v2-aware reacts — with zero routing graph, zero added latency beyond one
audio block (~2.6 ms), and **export ducks exactly like the live mix**. A
track can never key itself. Design notes:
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
