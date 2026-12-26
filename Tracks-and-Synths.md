Tracks, their **child lanes**, and the instruments behind them are the
heart of slooper. This page explains how they relate and how to configure
each piece.

## Tracks

Up to **128 tracks** — the engine capacity (`MAX_LOOPS`). The number in
use is a setting (**☰ settings → tracks**, 1–128, default **16**); the
hover spells it out: *"How many tracks the program shows (up to 128 —
the engine capacity)"*. The setting is how many tracks the program
**shows**: per-track MIDI **bindings** for hidden tracks are kept, and
raising the number again brings them back exactly as bound. Every track block in the timeline holds lanes;
every mixer strip carries the track's whole control surface: name,
**REC/STOP**, the four record **source toggles** `a p m x`, play gate
(**on** ⇄ **mute**), **solo**, `+/−` child-lane buttons, vol/gain/pan,
**FX** chip, **Route**, **SC**, and the **♪ synth** picker. Per-track
**mono/poly** switch: see lanes below. The full strip anatomy is on
[Mixer & Master Out](Mixer-and-Master-Out).

## Child lanes (child "tracks")

A track starts with one **base lane**; `+` adds child lanes under it.
The rules that make layering predictable:

- **Everything sums.** Clips on different lanes of the same track add
  together — across lanes and overlaps alike. Two kicks on two lanes =
  twice the kick. There is no replace-on-overwrite to fear. *Exception:*
  two clips that overlap **on the same lane** now **crossfade** across
  the overlap instead of hard-summing — pick the curve per track with
  right-click the track head → **Clip crossfade** (see
  [Sampler](Sampler)).
- **Recording never destroys.** If a new take or dropped clip would land
  on an occupied span of the base lane, slooper **opens a child lane
  automatically** and puts it there instead.
- **Comp/mute workflow:** `−` removes the last lane. If that lane still
  holds clips, a confirmation names what is lost (the clips on that lane)
  and what is kept (the assets, safe in the rack) — **Cancel** or `Esc`
  keeps everything, and a *Never warn again* box is remembered across
  restarts. The base lane always survives. Right-click a lane and choose
  **Clear this track's clips** to empty the track but keep its lanes.
- **Mono vs poly instruments:** by default (mono) all of a track's lanes
  feed **one** instrument instance. Switch the strip to **poly** and
  every child lane renders through its **own private copy** of the
  instrument (script copies stay parameter-synced; plugin copies are
  independent), all summing into the **same** FX chain. Extra lanes past
  12 share the last copy. That's how you stack a four-part pad without
  four tracks. Export honors the mode exactly.

## Instruments (the ♪ synth picker)

Every track plays its MIDI clips through one binding. The picker carries
the **nine bundled script synths** plus any hosted instrument:

| Choice | What it is |
| --- | --- |
| **default (piano)** | bundled **recorded grand piano** — a real multisample instrument (looped zones, hammer + damper behaviour) built from the open TimGM6mb soundfont |
| **drums** | bundled analog kit on MIDI keys: kick C1, snare D1, hats F#1/G#1 (open chokes on note-off), tom, crash, clap, ride; any other key = pitched tom |
| **pad** | bundled warm subtractive pad — three detuned partials, slow filter + LFO shimmer, plays chords |
| **tri-osc** | three-oscillator subtractive analog with a resonant envelope filter |
| **fm** | two-operator FM with feedback and a sub an octave below — bells, EPs, organs |
| **pluck** | Karplus-Strong plucked strings |
| **granular** | granular cloud engine for rack samples |
| **additive** | harmonic partial bank with two morphable spectra |
| **sampler** | plays any rack asset pitched around a root note — see [Sampler](Sampler) for the key map, crossfades and loops |
| **VSTi / CLAP** | any scanned VST2/VST3/CLAP *instrument* shows as *name (VSTi)*; the bound track's button reads **GUI** and opens the instrument's own window |

**Script synths** are plain Rust files in the synths folder
(Linux `~/.local/share/slooper/synths`, Windows
`%LOCALAPPDATA%\slooper\synths`), compiled on first load (⟳ rescans);
the nine bundled ones ship in that folder as the working reference
library. A bound track's **GUI** button opens **this** instrument's
surface: for a hosted plugin it is the plugin's **own window**; for a
script synth it is that synth's parameter **sliders** window (its values
ride the same atomics an effect's sliders do).

Mono sources track best for pitch detection; preview/audition of any
MIDI goes through the **selected tracks'** synths *and* chains — what you
hear is what mixes. A MIDI keyboard plays every selected track too.
Script synths show a live display of their sound above the sliders.

## Drum kits & stock sounds

- The **drum machine** page carries a **kit bar**: the whole 16-pad
  setup saves as a named kit (save / load / delete / **stock kit**).
- A fresh install boots the shipped **808-Kit** — a stock preset that
  arms **16 of the bundled TR-808 pack** onto a track in one click. The
  pack is **twenty-four one-shots** sampled from a real Roland TR-808
  (the classic, unencumbered "TR808WAV" set); the WAVs are embedded in
  the binary and seeded into `samples/808` on first launch, so every
  install ships them and a deleted or tampered file comes back. That
  folder is the asset rack's default when you've configured no rack
  folders, so takes record into it and every 808 voice is one drag away.
- **Per-pad import:** any pad's **wav** button (or a file dragged from
  your file manager onto the pad) assigns your own sample to that pad —
  the kit bar's per-pad row also carries import, gain and mute.

## Track templates

**Track templates** capture one track's whole rig — synth, FX chain,
mixer levels, color — as a named preset (**mixer strip right-click →
Track templates…**). Apply one to any track and it adopts everything.

## Sampler key maps — instant kits

A plain sampler plays one sample. The sampler window carries the **key
map** in its body: spread **up to 64 samples across the full 128-note
range**, laid out as a real piano — each slot a rack asset + a root
note, drag-and-drop to place, **velocity layers**, **chromatic** or
**split** mode, a live **crossfade-curve** picker and a named-map preset
bar. The full story — including the crossfade curves, clip overlaps and
the per-sample loop engine — is on the [Sampler](Sampler) page.

## Track signal flow

```
clip sum (× per-clip gain × fades) → × vol × gain (track trim) → [chain: effects & plugins in list order] → × pan → Σ to destinations
                     ↑ sidechain key (optional, per track / per effect)
```

- **vol** (−∞…+6 dB, unity at ~¾ slider) and **gain** (a raw trim) both
  scale the track **before** its effect chain; **pan** is equal-power,
  −100…+100, with editable text and a 0-reset, and lands **after** the
  chain. The **master** fader is −∞…+6 dB and sits after the master
  channel's own effect chain.
- A track's sound goes to its **destinations** (MASTER and/or other
  tracks = buses); the default is MASTER. Route it **nowhere** and it
  goes silent everywhere routing decides while its sidechain sends keep
  keying. See [Routing & Sidechain](Routing-and-Sidechain).
- The chain order **is** the top-to-bottom order in the chain window;
  ↑↓ reorders, × removes. Instances are **per track** — the same plugin on
  two tracks is two independent copies.
- **MIDI clips play silently** until the track has an instrument — the
  status line tells you when a synth failed to load.

Continue at [Sampler](Sampler) for the sampler deep-dive,
[Effects & Plugins](Effects-and-Plugins) for the chain itself, and
[Mixer & Master Out](Mixer-and-Master-Out) for the rest of the strip
controls.

<!--
2026-12-26 (t_52d306e8), staging 5b028d32: `l` toggle retired, lane menu,
multi-track live MIDI and previews, FM sub (v1293) re-checked.
Evidence (maintainer-facing; GitHub strips HTML comments from the render).
Audited against origin/main 1931719 + CHANGELOG [Unreleased] + docs.
- 128 capacity: src/audio/mod.rs:80 MAX_LOOPS=128; setting range 1..=MAX_LOOPS
  src/ui.rs:39064-39070 (tracks DragValue), default 16 (project.rs:358
  n_tracks Some(16)); claim limited to the shipped hover text src/ui.rs:39083
  ("shows ... bindings for hidden tracks are kept") — clip/route survival on
  shrink NOT asserted (not verified). Core card flagged the stale "16" here.
- Child-lane removal confirmation: CHANGELOG [Unreleased] "Removing a child
  track now asks first" (standard confirm pattern, never-warn persisted).
- Same-lane clip crossfade: CHANGELOG [Unreleased] "Overlapping clips
  crossfade on the same lane"; src/ui.rs:1416 "Clip crossfade" menu (6 arms +
  custom presets), publish_clip_xf :10701, ProjTrack.clip_xf project.rs.
- Nine bundled synths: src/synth.rs:35 BUNDLED (piano, drums, pad, tri_osc,
  fm, pluck, granular, additive, sampler) + THIRD-PARTY-NOTICES.md.
- GUI button = plugin window OR script-synth sliders: src/ui.rs:33660-33685
  (label "GUI" for both is_vst and script; is_vst -> toggle_synth_gui else
  synth_win = sliders window :24576 synth_sliders_window).
- 808 pack / 808-Kit / per-pad import: src/samples808.rs (24 one-shots,
  serial 103852, seed_stock_kit arms 16 pads, v69 format, seeded samples/808,
  default rack folder); CHANGELOG [Unreleased] kit S1; src/ui.rs:67527 "+ S1
  per-pad .wav import".
- Signal-flow order CORRECTED: src/audio/mod.rs:8146 av=amp=vol*gain feeds
  fx_mix (chain) at :8177, pan (pgl/pgr) applied post-chain at :8178 — so
  vol AND gain are pre-chain, pan post-chain. (Old wiki put vol after chain.)
  AGENT-GUIDE.md:478 export identity confirms "post vol x gain trim -> ONE
  chain pass -> pan fold".
- mono/poly past-12 share last copy: docs/USAGE.md:400.
-->