Each track owns **one ordered chain** that mixes runtime-compiled Rust
**effect scripts** and binary **VST2/VST3/CLAP plugins** in the same
list — and the same chain runs live, during preview bounce, and in
export, bit-for-bit. Open it with the strip's **FX** chip. The **master
channel** has a chain of its own (script effects only — see below).

## The chain window

- One row per slot; **top of the list = first in the signal path**.
  ↑/↓ reorder, × remove, and the slot's **bypass** check-box silences
  it (script or plugin) without removing it — live and in export. The mixer's
  **fx** button does the same for the whole chain. A
  slot whose file vanished stays visible as *not loaded* until the
  next rescan instead of silently shifting your sound.
- **+ effect** picks a script effect (bundled or your own);
  **+ VST plugin** picks a scanned binary plugin — VST2, VST3 **and
  CLAP**, effects *and* instruments (instruments can also bind as the
  track's [synth](Tracks-and-Synths)). The **master** chain window offers
  **+ effect** only: plugin hosting on the master bus is a documented
  follow-up.
- Click a loaded slot to open its editor: the script's own scripted GUI
  or automatic sliders; hosted plugins get parameter sliders **and**
  their native editor window — **VST2, VST3 and CLAP**, on both OSes.
  Editor windows are titled `Name — track N`, raise themselves on open,
  and echo their state changes to the status line.
- Instances are per-track and independent; parameters are live in both
  directions (move a plugin knob → the slider follows, and vice versa).
- **Latency is handled for you.** Clips on a track with a look-ahead or
  linear-phase plugin are read early, so playback and exports stay in time.
  The chain header shows the total (`lat 100 smp (2.1 ms)`). Live input, and
  tracks that feed another track or a sidechain, are not shifted in playback.
- **VST3 suites:** a file that holds several plugins, such as LSP Plugins,
  lists each one separately.
- **Loading several plugins at once is safe:** each row tracks its own
  load and ends at **ready** or its own named **failed** reason.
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

### CLAP plugins

`.clap` files are scanned like everything else — no separate setup.
Anything that declares itself an instrument or note-effect can bind to a
track's synth slot; the rest load into effect chains.

- **Their own window.** A CLAP that ships an editor (`clap.gui`) gets its
  real plugin window exactly like a VST3: identity in the title,
  open/close/raise, resize within the plugin's declared limits, and
  gestures in the plugin's GUI move the sound through the same parameter
  mirror the sliders use. JUCE-built CLAP editors paint too — slooper
  supplies the timer and file-descriptor services they wait for.
- **The sliders window is the fallback.** A CLAP with no embeddable GUI
  (or one whose window fails to appear within the paint deadline) opens
  the automatic parameter window instead, live in both directions, and
  the status line says which case you are in. A plugin is judged by the
  pixels that actually appear, not by one handshake answer.
- **Scan folders.** Linux: `~/.clap`, `/usr/lib/clap`,
  `/usr/local/lib/clap` plus `$CLAP_PATH` (`:`-separated). Windows:
  `%COMMONPROGRAMFILES%\CLAP` and `%LOCALAPPDATA%\CLAP` plus `CLAP_PATH`
  (`;`-separated). One `.clap` file can hold several plugins; each is its
  own picker entry.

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
when the app updates; save your own variant under a different name. They
are compiled with `rustc` on first load, so the scripted suite needs
**rustc installed** (without it the effects and script synths are absent
— see [Install](Install)). Every one is stereo-aware, and each carries
its parameters' units and steps. The roster — every effect with its key
parameters — lives in
**[docs/EFFECT-SUITE.md](https://github.com/actually-god/slooper/blob/main/docs/EFFECT-SUITE.md)**;
hover any widget in an effect's editor for its name, current value and
full range with unit. Most editors also show the effect working: levels,
curves, spectra or waveforms. The short list:

| Family | Effects |
| --- | --- |
| Time & space | **Delay** (filtered/ducked ping-pong), **Echo + Reverb**, **convolver** (load your own impulse responses), **Chorus Doubler**, **Flanger**, **Phaser**, **Auto Pan** |
| Dynamics | **Compressor** (with sidechain **ext sc** and **duck**), **Limiter**, **Multiband** (compress/maximise), **Transient** designer, **Gater** |
| Tone | **Parametric EQ** (6-band, live spectrum), **Overdrive**, **Wave Shaper** (draw the curve), **Crusher**, **Filter** (SVF + auto-wah), **Enhancer** |
| Pitch & spectral | **pitch shifter** (also corrector + tuner), **Shifter** (SSB), **Vocoder** (18-band), **stereo spread** |

The 23rd, **Sidechain Compressor**, is now part of Compressor. It still loads
in older projects but is no longer offered in **+ effect**.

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

Sidechain is a **listening** choice. The **SC** popup on a track's mixer
strip picks which tracks **key that track's chain**; the same popup has a
list for each effect whose sidechain is turned on (**track row** hands it
back). Each source carries
a **receive** level (0–200 %). No routing graph, no added latency beyond
one audio block (~2.6 ms), and **export ducks exactly like the live
mix**. The key is tapped from the sender's dry signal after its gain and
pan, and **ignores its fader, mute and solo** — mixing a loud source down
never weakens the ducking it drives.

Which effects listen:

- **Vocoder** is built around the key;
- **Compressor**, **Limiter** and **Multiband** carry an **`ext sc`**
  slider (0 = the old behaviour, 1 = the detector follows the chosen
  sources); **Filter** becomes a keyed wah; **Delay** ducks its echoes
  on the key;
- hosted **VST3** plugins with a side-chain input bus and **CLAP**
  plugins with a second non-main audio input port hear the key too.

The full model — listen-only picks, the tap law, plugin buses and the
limits — is on [Routing & Sidechain](Routing-and-Sidechain); design
notes in
[docs/SIDECHAIN.md](https://github.com/actually-god/slooper/blob/main/docs/SIDECHAIN.md).

## Loading your VSTs

**Nothing to import.** Put plugin files in any scan folder — `~/.vst`,
`~/.vst3`, system dirs, `$VST_PATH`, your own added folders (the chain
window's **Plugin folders** manager), and on Linux also Wine prefixes'
plugin folders (via [yabridge](https://github.com/robbert-vdh/yabridge),
which slooper registers automatically during scans) — and they appear
in the picker on the next scan (scans happen on window open and after
every drop). **Windows `.dll`s on Linux** load and behave exactly like
native plugins, GUI included. On Windows, native `.dll`s are scanned
directly (no yabridge, no Wine). Details, including 32-bit plugins and
the Windows folder list:
[docs/PLUGINS.md](https://github.com/actually-god/slooper/blob/main/docs/PLUGINS.md).

distrho-ports/JUCE-wrapped builds that advertise dead buses (Vitalium,
SwankyAmp, …) are detected and activated — they play as instruments
out of the box. Plugin crash-safety: a plugin that throws internally
gets parked and bypassed (with a status notice) instead of taking the
session down.

## Writing your own

One standalone Rust file. See [Writing Plugins](Writing-Plugins) — the
bundled suite *is* the reference: the same scripts, the same folder.

<!--
2026-12-26 (t_52d306e8), staging 5b028d32: latency readout src/ui.rs:48141,
live PDC src/audio/mod.rs pdc_leads, VST3 suites (v1570, docs/PLUGINS.md),
SC scopes in the popup (v436), sidechain_comp hidden from the picker (v349).
Evidence (maintainer-facing; GitHub strips HTML comments from the render).
Audited against origin/main 1931719.
- Roster = fx::EXAMPLES, 23 unique effect files (script: regex over
  src/fx.rs:114 EXAMPLES -> parametric_eq space_echo compressor chorus
  sidechain_comp overdrive waveshaper crush enhancer limiter multiband vfilter
  phaser flanger gater delay shifter transient pitchshft spread autopan vocoder
  convolver = 23); effects/ dir holds 23 + template.rs + effect_api.rs.
  docs/EFFECT-SUITE.md roster tables match. v4 metadata: exactly the 23
  bundled files define `fn slooper_effect_info_v4` on a non-comment line;
  template.rs and effect_api.rs do not (checked comment-stripped).
- rustc needed for the whole scripted suite: src/fx.rs rejects every effect when
  rustc is absent (slooper-dev release-build.md "Is it precompiled?" probe).
- CLAP windows (v259, fallback, pixel-judged v263, scan folders, presets):
  docs/PLUGINS.md "CLAP plugins"; CHANGELOG [Unreleased] "CLAP plugins open
  their own windows". JUCE timer/fd services (v287, card t_ac31c384, merged
  PR #276): src/claphost.rs:126-131 (CLAP_EXT_TIMER_SUPPORT_C, POSIX_FD),
  :425-436 ClapHostTimerSupport. NOTE: v287 has no [Unreleased] bullet yet — the
  JUCE sentence is code-verified only; the CLAP blue-sentinel defect from the
  sweep (t_ac31c384) is fixed on main, so the page does not call CLAP editors
  broken.
- Several plugins at once: CHANGELOG [Unreleased] Fixed "Loading several
  plugins onto one track at once no longer mislabels the later ones as failed"
  (v283). + VST plugin picker lists CLAP: src/ui.rs:38448; master window has
  + effect only: src/ui.rs:44480-44484 (v272 pin asserts "+ VST plugin" absent).
- Sidechain wording: docs/SIDECHAIN.md LISTEN-ONLY (v260), Mixer integration
  (receive 0-200% src/ui.rs:33048), ext sc sliders in effects/compressor.rs,
  delay.rs, limiter.rs, multiband.rs, vfilter.rs; plugin SC buses: "Hosted
  plugin side-chain bus (v260)". The old "per-sender send slider (MIX page)"
  was RETIRED by v260 and removed here.
- Wine/yabridge, Windows scan list: docs/PLUGINS.md lines 26-76.
-->