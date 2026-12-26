slooper plays in **any equal division of the octave (EDO)** from 1 to
128 steps, and the piano roll's per-note **pitch curves** read and write
pitch in cents against that tuning. This page covers both. The drawing
gestures themselves are on [Piano Roll & MIDI](Piano-Roll-and-MIDI).

## Setting the tuning

**☰ settings → Tuning** (type `edo` in the search box):

| Setting | What it does |
| --- | --- |
| **octave divisions (EDO)** | 1–128 steps per octave. **12 is standard keyboard tuning and the default** — bit-identical to the old behaviour by construction. The row shows the live cents-per-step (`1 step = 50.00 cents` at 24). |
| **root note** | the key the ladder starts on; it sounds its exact pitch and the steps fan out from it. |
| **A4 reference** | the pitch of A4 in Hz, 440 by default. Every note retunes as you change it. |
| **notation font pack** | binds a glyph pack to the *current* EDO so its intermediate steps draw with proper microtonal accidentals; **rescan packs** re-reads `<data>/edo-fonts/` (one folder per pack — a `.ttf/.otf/.ttc` font plus an optional `pack.toml` glyph table — or a loose font file). A quarter-tone pack for **24-EDO** is bundled and used by default. |

With any non-12 setting, **every key is one EDO step**: a 24-EDO
keyboard has 24 keys per octave, a 19-EDO one 19. A change is applied
live and saved with your settings (the status line says `tuning: 24-EDO,
root C4 … — saved`), and the tuning is **also stored in each project**:
loading a project re-applies the EDO and root it was saved with.

## How instruments follow it

- **Script synths** (the bundled nine, the sampler, anything you write)
  fetch the exact pitch of each key from the host, so they play the
  true EDO frequency.
- **Hosted VST/CLAP instruments** only understand the 12-note keyboard.
  slooper plays the **nearest 12-EDO key** and bends it by the leftover
  fraction of a semitone. Chords are in tune too: notes that need different
  bends go out on their own MIDI channels, or use per-note tuning where the
  plugin supports it. A plugin set to play different sounds on different
  channels is the exception
  ([details](https://github.com/actually-god/slooper/blob/main/docs/PLUGINS.md)). Set the track's **bend range** (see below)
  to something the plugin honours.

## Reading the keyboard

With the octave-divisions setting off 12:

- rows that coincide with 12-EDO — **anchor rows** — keep their standard
  name (a 24-EDO C♯ still says `C#4` and sits exactly where 12-EDO's
  `C#4` sits);
- every other row names its **nearest standard note plus the signed
  deviation in cents** (`C4+50c`) and prints **dimmed**, so the two
  classes are obvious at a glance;
- the **root choice moves the anchor grid**; 12-EDO renders exactly as it
  always did.

Piano-roll key rows, the sampler-map keyboard, status lines,
MIDI-monitor echoes and the root picker all draw from one label builder,
so they never disagree.

## Pitch curves: cents, not guesses

A note carrying a pitch curve **renders deformed along the curve** — the
bar's body rides the curve instead of a flat rectangle under a separate
squiggle; the teal centerline and the grab handles stay.

- **Constant cents-per-pixel.** The curve trail paints and drags at a
  fixed scale: ±1200 cents fills the trail box and a wilder swing
  **extends** it, so a ±2-octave curve paints fully and edits at the
  same precision. The roll's **row-zoom** (Alt+wheel / slider) is the
  curve-zoom knob.
- **Range.** Curves reach ±24 semitones (±2400 cents) from the note,
  up to 16 points per note.
- **Every aim reads back.** While drawing or dragging a point the status
  line names the live pitch **in the project's tuning** (`E4`, or
  `D#4+50c` in 24-EDO) plus the cents; hovering a control dot reads its
  pitch on the canvas; the release echoes carry the label too.
- **Release over another note** and the slide lands exactly on that
  note's pitch — an 808-style note-to-note slide in one gesture.

### Bend range (hosted instruments)

Curves are drawn in semitones, but a hosted instrument bends as far as
its **bend range** says. Each instrument track carries one (the
instrument's **PARAMETERS** window → *bend range*): 0–24 semitones,
default **±2**, **`0`/off** disables bend delivery, saved with the
project. slooper announces it to the plugin with the standard MIDI
pitch-bend-sensitivity message (RPN 0) and rescales the wheel to match,
so a written 7-semitone glide sounds exactly 7 semitones.

**Deeper curves widen it for you.** Draw a curve deeper than the track's
announced range and the range **auto-raises** to fit — bump-only (it
never shrinks), re-announced to the plugin via RPN 0 and persisted — so
the art dictates the audible depth across the whole ±24-semitone range
and the status echo says so. Script synths need no setting: a full wheel
deflection is always ±12 semitones there.

<!--
2026-12-26 (t_52d306e8), staging 5b028d32: A4 row src/ui.rs:50181, bundled
24edo-standard pack, hosted chords v400/v416 (docs/PLUGINS.md).
Evidence (maintainer-facing; GitHub strips HTML comments from the render).
Audited against origin/main 1931719.
- EDO settings rows: src/ui.rs:39845-39960 ("octave divisions (EDO):" range
  1..=128, "(1 step = {:.2} cents)", root-note combo, notation font pack
  combo + "rescan packs" re-reading <data-dir>/edo-fonts); search words
  "tuning edo microtonal ..." :39847; defaults src/tune.rs:47-49
  (EDO_DEFAULT_N 12, EDO_DEFAULT_ROOT 60). Persistence: Config (save_config
  src/ui.rs:40009-40013 status "tuning: N-EDO, root X ... — saved") AND
  Project (project.rs:192-195 edo_n/edo_root; load re-publishes via
  tune::set src/ui.rs:22388-22393).
- Script vs hosted-plugin behaviour: src/tune.rs module doc ("scripted
  synths fetch it through tune_key host callback"; "hosted plugins play
  the NEAREST 12-EDO key and receive the residual r(k) < 0.5 st as a
  pitch bend"); N=12 bit-identical by construction pin v164_tune_n12_bitexact.
- Anchor rows / dimmed C4+50c labels / one label builder / root moves
  anchor grid: CHANGELOG [Unreleased] "Microtonal keyboards now read".
- Deformed note bar, auto-raise bend range (bump-only, RPN0, persisted):
  CHANGELOG [Unreleased] "The note bar itself bends" (src/ui.rs:10048
  raise_bend_range_for_curve_demand, :15081).
- Constant cents-per-pixel + echo + hover dot: CHANGELOG [Unreleased]
  "Drawn pitch curves gained a readable axis"; ±2400 cents / 16 pts:
  docs/SAMPLER-PITCH.md "Visual" (NB_MAX_CENTS), USAGE.md "Pitch curves".
- Bend range 0-24 default 2: src/vsthost.rs:371 DEFAULT_BEND_RANGE=2,
  :636 st.min(24); USAGE.md "Bend range (hosted instruments)"; script
  synths +-12 st: USAGE.md / synths/synth_api.rs:289-291.
-->