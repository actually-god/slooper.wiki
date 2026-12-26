The **sampler** is the bundled script synth that plays rack samples
pitched around a root note. This page is the deep-dive: the key map,
crossfade curves, per-sample loops and trims, and how overlapping clips
on a lane blend. For the other instruments see
[Tracks & Synths](Tracks-and-Synths).

## Binding a sample

Pick **sampler** in the track's **♪ synth** picker, then **drag any audio
file onto its drop zone** — from the rack or straight from your file
manager. The file is decoded, joins the rack, and replaces the live patch
immediately, even mid-performance. Releasing a key stops **that** key's
note with a short (~0.3 s) release fade while every other held note keeps
sounding. The slider shows the root as a note name (`C3`); with a
non-12 tuning it names rows the way the rest of the app does (see
[Tuning & Pitch](Tuning-and-Pitch)).

## The key map

The key map is part of the sampler's own window: click the bound
track's **GUI** button (beside the ♪ synth picker) and the map sits in
that window's body. Spread **up to 64 samples across the full 128-note
range**, laid out as a real piano.

- each **slot** = one rack asset + a **root note** (drag its block on
  the piano, or click a key);
- **drag & drop** a rack asset onto the map — a lane row replaces just
  that velocity layer, a key replaces every layer of that key, and a
  drop on an empty map creates the first layer at C3; every zone explains
  its drop on hover, and only the zone under the pointer lights up;
- the map **scrolls both axes**, and its black keys follow the real 2+3
  piano pattern down the full 128 notes;
- **velocity layers**: a slot can stack layers recorded at different
  dynamics — a layer's `v` means "this sample was captured at that
  dynamic", and harder hits push past unity (up to ×4);
- **chromatic** mode: the selected slot's sample spans the whole
  keyboard, pitched to the note; **split** mode: each slot owns the keys
  up to the next slot's root (drop kick/snare/hats on three slots and
  you have a working kit);
- click any key on the piano strip to **audition** it through the
  track's sampler; every map edit previews immediately;
- maps save with the project and live on a **preset bar** (named maps:
  save / load / delete / defaults). Slots point at the **canonical rack
  file**, so maps, presets and drum kits re-resolve their samples after a
  restart or a moved rack folder; a `(missing)` marker appears only for a
  genuinely gone file, and the load message names each such slot.

## Crossfade curves between zones and layers

The map has two blend modes: **hard cutoff** (the default behaviour —
each note plays one sample) and **crossfade**. In crossfade mode a note
between two roots blends the two bracketing samples (the **root axis**),
and a velocity between two layers blends those layers (the **velocity
axis**). One **xf curve** picker under the mode buttons shapes both:

| Curve | Behaviour |
| --- | --- |
| **linear** (default) | straight blend — exactly the original math |
| **sine** | equal-power pair (the only non-constant-sum curve) |
| **cosine** | S-curve (smoothstep) |
| **exp in** / **exp out** | slow start / mirrored rush |
| **log** | a log-law arm (added with clip crossfades) |
| **custom** | a curve **you draw**, saved by name with the track's map |

Your own curves are **crossfade presets**: draw them in the map's curve
editor (up to 32 nodes, endpoints pinned, each segment carries the same
curvature as the automation editor's nodes), name them, rename or delete
them from the same manager. A deleted or missing preset falls back to
**linear** — never silence. The curve is part of the map, so it is saved
and loaded with it; a hard-cutoff map renders identically whatever the
curve field says.

## Looping a sample

Open **Edit sample** (rack or clip right-click). A sample can carry a
**loop**: `loop` on/off plus a start and end, stored per sample with the
project. A looping voice plays to the region end, wraps to the start and
keeps looping while the voice lives (the per-note release still fades
the still-looping sample). Alongside it:

- **attack skip** — skip leading silence or a click: the voice starts
  that many milliseconds into the sample, before playback and before any
  looping;
- **tail cut** — truncate that many milliseconds off the end: the voice
  stops there and the loop region can never extend into the cut tail;
- **seam curve** — the crossfade shape used at each wrap to smooth the
  loop seam (equal-power **sine** by default; any built-in curve or one
  of your presets), with the same live shape preview as the map.

The looped region is exactly the window between the skip and the cut.
The region is clamped to the sample with a minimum span, so a backwards
or degenerate region is corrected into a valid loop; changes apply live
with no rebind. With nothing switched on every render is byte-identical
to before. These are **sampler-voice** settings — offline clip edits
(reverse, ping-pong, stretch, fades) still render one-shot.

## Envelope per recording

**Edit sample** also has an envelope: **attack**, **decay**, **sustain**,
**release** and a **curve**. Every value starts on **auto**, which adds just
enough ramp to remove clicks at the sample's edges and leaves drum attacks
alone. **apply to all** copies the five values to every other recording in the
project; it asks first. The envelope affects sampler notes only, not clips on
the timeline.

## Overlapping clips on one lane

The same curves blend **audio clips** that overlap on a track's primary
lane: the later clip fades in while the earlier fades out across exactly
the overlap, sample-accurately, with the same curve everywhere clips meet
(live, stems and exports). Right-click the track head → **Clip
crossfade** and pick a curve — **equal gain (linear)**, **equal power
(sine, the default)**, **S-curve (cosine)**, **exp in / out**, **log** —
or one of your own crossfade presets. Child lanes keep stacking
additively as always. The choice is remembered with the project.

## Pitch bends on sampler notes

Per-note pitch curves — the slides and bends you draw on a note body —
reach the sampler like any other instrument. Drawing, the bend range and
the microtonal axis are on [Piano Roll & MIDI](Piano-Roll-and-MIDI) and
[Tuning & Pitch](Tuning-and-Pitch).

<!--
2026-12-26 (t_52d306e8), staging 5b028d32: envelope section added from
docs/USAGE.md "Sampler envelope (declick)".
Evidence (maintainer-facing; GitHub strips HTML comments from the render).
Audited against origin/main 1931719.
- Key map facts (64 slots, 128 notes, layers up to x4, chromatic/split,
  drop semantics, canonical rack file, (missing) marker): carried verbatim
  from the previous wiki Tracks-and-Synths "Sampler key maps" section
  (code-checked earlier by t_366a7630/earlier waves) + CHANGELOG [Unreleased]
  "Drum pads and the sampler map mark only the real drop target".
- Release fade ~0.3 s per-key: docs/USAGE.md:355-358.
- Crossfade curve ids/names/laws: docs/SAMPLER-XFADE.md §3 table; src/xfcurve.rs
  :42-54 (Linear Sine Cosine ExpIn ExpOut + v219 id 5 log); default linear =
  config.rs:204 `xf_curve: u8` serde default 0 (SAMPLER-XFADE §4); custom
  nodes cap 32 §5; dangling name -> linear §4; hard cutoff inert §7.
- Loop / attack skip / tail cut / seam curve: CHANGELOG [Unreleased]
  "Sampler sample-looping engine" + "Loop controls in the sample editor";
  src/sample_edit.rs:110-137 (loop_on, loop_start_ms, loop_end_ms,
  attack_offset_ms, tail_cut; RUNTIME fields render() never reads);
  seam default sine = SAMPLER-XFADE §7 (default_loop_xf -> 1).
- Clip crossfade menu arms + default sine: src/ui.rs:1416-1446 (six arms +
  custom presets, "no custom presets — draw and save one in the sampler map
  window"); default Sine.id() at src/ui.rs:3550, :10713. CHANGELOG
  "Overlapping clips crossfade on the same lane".
- Wiki "Edit sample" path: wiki/Interface.md:34 (core card, verified there).
- Key map lives in the synth window body: src/ui.rs:20052-20054
  (`if sampler { self.sampler_map_inline(ui, t) }` inside synth_sliders_body);
  GUI button = src/ui.rs:33660-33685. No separate "map" button was found in
  src/ui.rs (docs/USAGE.md still says 'click map' — docs-repo card).
-->