Two ways in: draw notes in the **piano roll**, or play them in through
**MIDI** (with every action bindable and MPE supported).

## The piano roll

The grid toolbar's **♫ Piano roll** opens a full-window note editor.

- **Open-what-you-selected:** with a MIDI clip (or a `.mid` asset in the
  rack) selected, the roll opens **that** for editing (double-clicking
  a MIDI clip on the timeline does the same, and re-clicking the
  toolbar button re-targets an already-open roll to the current
  selection) — save overwrites the asset in place and every clip using
  it updates live. With nothing selected it starts a fresh pattern;
  **save** writes a new `roll.mid` into your primary folder and places a
  clip at the playhead.
- **Drawing:** click on the snap grid to place; drag a note body to
  move; grab its **edges** to resize (same arm-on-press feel as clips);
  `Ctrl`-drag a box to select; `Ctrl`-click for groups; `Ctrl+A/C/X/V`,
  `Delete`. The roll has its own undo: `Ctrl+Z` / `Ctrl+Shift+Z`.
- **Paint and sweep:** hold **Shift** and drag to paint a row of notes, one
  per snap step. **Shift + right-drag** deletes every note you cross. Each
  stroke is one undo step.
- **More editing:**
  The roll's **note clipboard** travels: notes copied in one roll paste
  into another track's roll, at the playhead (the empty-canvas
  right-click menu carries *Copy notes* / *Paste at playhead*).
  Right-click a note — or a selection — for the **length menu**:
  whole … 1/64 across dotted and triplet columns, plus double/halve and
  delete. The roll's toolbar carries its own **snap** checkbox +
  subdivision, editing the same grid the timeline uses.
- **Toolbar:** **Quantize notes** (nearest line of the current quantize
  subdivision), **Paint notes**, **Velocity curve**, preview, clear, save.
  Right-click the icon row to choose which icons show. A pattern ends at its
  last note. The status shows `notes · seconds · bpm` — the tempo **is** the metronome's: change
  bpm up top and the roll follows.
- **Preview** plays through the **selected track's synth + effects chain**
  (or the one you pick in **preview:**), at the note's own velocity, and
  fires the moment a note lands. Hold the mouse for as long as you
  like — preview is an independent headless voice: it never starts the
  transport, never touches the live track, and goes silent on release.
  No stuck notes, ever.
- **Scrolling:** wheel scrolls the keyboard; to change a note's velocity,
  move the pointer onto it first, then turn the wheel. **Ctrl+wheel** zooms time,
  **Alt+wheel** zooms rows (same as the two toolbar sliders). The roll
  takes keyboard focus when clicked — main-window shortcuts (Space
  included) stay quiet until focus leaves.

MIDI clips show their notes right on the timeline; select one and the
property row gives per-clip **gain**, **fades** and length. `S` splits it
at the playhead.

## Pitch curves on the notes

Every note can carry its own **pitch curve**, drawn right **on the note
body** — there is no separate lane to discover. A curved note renders
**deformed along its curve**, and unselected curved notes hint their
editable dots faintly.

- **Draw:** hold **Z** and drag across the note. The stroke becomes the
  curve — along the note's length in time, cents off the note's row in
  height. Release the stroke over **another note** and the slide lands on
  that note's pitch (808-style note-to-note slide in one gesture).
- **Draw mode** (the **draw mode:** row at the top of the roll) decides
  how a stroke commits:
  - **continuous** (default) — a **smart fit**: the fewest curve points
    that stay within 4 cents of your stroke, each carrying its best-fit
    curvature;
  - **simple** — exactly **one** curve point: the stroke becomes a single
    segment from the start to one bend endpoint, whatever its wobble.

  The choice persists with your settings, and switching it never touches
  curves you already drew.
- **Edit:** select the note and its **control points** appear as dots
  (up to 16 per note). Drag a dot — **Shift** snaps its time, **Ctrl**
  snaps its pitch to 100-cent steps; grabbing a dot on an unselected
  note selects *and* grabs in one press. **Alt+Z** + drag warps the whole
  curve. A grabbed dot pops up a **curve type** selector (straight /
  settle / rush) at the window's bottom, and the **wheel over the dot**
  bends its curvature ±0.1 per notch — the same law as the automation
  editor's nodes.
- **Clear:** **Shift+right-click** clears just the curve and keeps the
  note (the note's right-click menu offers the same).
- **You hear what you drew:** every commit re-auditions the note once
  through the track's synth + chain. The curve travels with the note on
  move / clone / resize, and feeds playback, the roll preview, MIDI
  export and every instrument kind — script synths, VSTi and CLAP.
- **Readable axis:** the trail paints at a constant cents-per-pixel, the
  status line names the live pitch (and cents) while you draw, and
  curves reach ±24 semitones. Details, the microtonal labels and the
  **bend-range auto-raise** are on [Tuning & Pitch](Tuning-and-Pitch).

The old separate **glide lane** is retired: it shows only for legacy
projects whose bends were drawn in gaps with no owning note.

## The velocity lane

The strip along the bottom of the roll mirrors every note as a **bar**
(height = velocity); drag a bar to set it (group-aware), and selected
notes cap in amber. The lane is built to be read at a glance:

- bars **fade with their own value** — a soft 20 reads clearly dimmer
  than a hot 120 — and each wears a bright **hairline cap** exactly on
  its velocity pixel, so the value you drag is the value you see;
- faint **ppp / mf / fff** reference lines mark dynamic targets, over a
  darker field with its own step/beat/bar grid ticks and a baseline;
- **hovering** a bar draws a guide line and shows its exact number
  (`vel 84 · drag to set`).

**Draw a curve:** turn on the **Velocity curve** icon, or hold **Z**, and drag
across the lane. Every bar under the stroke moves to it (only the selected
notes, if any are selected).

The bars always map the **full 0–127** range onto the lane. The lane's
**height** is yours to scale: drag the seam at its top edge to give the
bars more or less room — the height persists with your settings.

## MIDI input & the monitor

slooper exposes an input port (**Linux:** `slooper:midi_in` on JACK —
connect your hardware through your audio tool of choice;
**Windows:** the MIDI device is picked in **☰ settings → MIDI INPUTS**,
hot-plug aware). The bottom panel is a **live monitor** of every parsed
event — check it first when a controller "isn't working". With a
non-12 tuning the monitor's note echoes use the EDO labels too.

## Binding actions to your controller

**Settings → MIDI + KEYBOARD BINDINGS** (search `bindings`): click an
action's cell (it turns blue, *listening…*) and send a **Note On/Off,
CC, or Program Change** — the first matching message binds. Velocity/CC
value is ignored for trigger actions. `Esc` cancels, `Del` clears.
**Reset to Defaults** (asks first) restores every shortcut **and** clears
the app-global MIDI bindings and knob calibrations — the per-project
bindings in the **MIDI bindings** window are untouched.

The app-global rows are triggers:

- the **global** group — record / clear / play (selected track), **play
  all / stop all**, **export**, **metronome**, select **next/prev**, go
  to **start/end**, and **master volume** (the one standard knob that
  binds here);
- a **per-track transport** group: pick a track in the **Track** combo
  (1 up to your track count — **up to 128**) and bind its **select**,
  **record loop / MREC**, **clear** and **play gate** rows;
- an **editing** group — split, duplicate, merge, select all, delete,
  copy, cut, paste, command palette, mixer layout, loop, snap, the nudge
  keys, undo and redo.

Per-track **volume / gain / pan** knobs no longer have Settings rows:
bind them — and anything else with a value, such as **track solo**, mute
or a synth/plugin parameter — in the dockable **MIDI bindings window**
(tick it in the Windows menu or Settings → GUI). Pick the target with
**bind to →** (searchable), hit **learn**, and each bound row carries
**relearn** and **✕**; knobs read the raw 0–127 and support a
three-step **axis calibration** wizard (lock min, lock max; reversed
travel auto-inverts). These bindings save with the project.

Messages that are **not bound to anything** are exactly the ones
[MREC](Recording#midi-takes--mrec) records — so your transport buttons
never contaminate a take.

## MPE (polyphonic expression)

**Settings → MPE support** turns on MIDI Polyphonic Expression: pitch
bend and **per-note aftertouch** from the input reach instruments on
their own channel/voice — what LinnStrument / SEABOARD / KeyStep-37-in-MPE
send per note group. MIDI takes record both lanes (14-bit bends,
per-note pressure), playback replays them, and hosted plugins react per
channel — VST2/VST3 **and** CLAP. Built-in and scripted instruments
answer too: pitch bends reach them over the script ABI (a full wheel
deflection is ±12 semitones, and held notes follow the line), and so does
per-note pressure — the bundled set reacts (the drums choke, brighten or
raise head tension by pad class; granular thickens and brightens its
cloud). Off by default — plain single-channel setups are byte-identical
to before. Writing a synth that listens: [Writing Plugins](Writing-Plugins).

## Bend range (hosted instruments)

Pitch curves and wheel bends are written in **semitones**, but each
instrument track carries a **bend range** (PARAMETERS window; default
±2 st, `0` disables bend, saved with the project). slooper programs the
plugin with the standard pitch-bend-sensitivity message (RPN 0) and
rescales the wheel to match, so a written 7-semitone glide hears exactly
7 semitones on every plugin. A curve drawn deeper than the range
**auto-raises** it — see [Tuning & Pitch](Tuning-and-Pitch).

## Keyboard defaults

Every key is rebindable in the same settings table; keys never fire
while typing in a text box, and auto-repeat never re-triggers.

| Key | Action |
| --- | --- |
| `Space` | play/stop everything (holds position) |
| `R` / `C` / `E` / `M` | record / clear / export / metronome |
| `1`–`4` | select track 1–4 (any track up to 128 is bindable) |
| `Home` / `End` | playhead to selection start / end (loop / project when nothing is selected) |
| `Ctrl+S` / `Ctrl+Shift+S` | save / save-as |
| `Ctrl+Z` / `Ctrl+Shift+Z` | undo / redo |
| `Ctrl+A` `Ctrl+C` `Ctrl+X` `Ctrl+V` `Ctrl+D` | select all / copy / cut / paste / duplicate |
| `Ctrl+F` | search the asset rack |
| arrow keys | nudge the selection (`Shift` = a bigger step) |
| `Ctrl+M` | merge selected clips into one new asset |
| `S` | split at playhead |
| `Delete` | remove selected clips |
| `Ctrl+K` | command palette |
| `F9` | flip the mixer between strips and columns |

<!--
2026-12-26 (t_52d306e8), staging 5b028d32: re-checked against docs/USAGE.md
"Piano roll" + "Keyboard shortcuts" (v386 paint/sweep, v382 velocity curve,
v1620 wheel, v1640 velocity, v1660 selected-track preview).
Evidence (maintainer-facing; GitHub strips HTML comments from the render).
Audited against origin/main 1931719. Core card flagged "select 1-16" here.
- Track-select range: per-track combo loops 0..app.n_tracks src/ui.rs:39518-39536
  (Select/RecLoop/ClearLoop/PlayLoop/MidiRec rows); defaults 1-4 on keys
  SHORTCUT_DEFAULTS src/ui.rs:693-720 (a[4..7]=Num1..Num4). The old "(x16)"
  and "1-16" claims removed.
- Global rows: SETTINGS_GLOBAL_ROWS src/ui.rs:40110 (RecSelected ClearSelected
  PlaySelected PlayAll StopAll Export Metronome SelectNext SelectPrev GotoStart
  GotoEnd + VolMaster). VolMaster = only continuous action: src/midi.rs enum doc.
  Knob trio gone: v255 comment src/midi.rs:417-428; CHANGELOG [Unreleased]
  "Deprecated key/MIDI bindings swept out of the settings".
- F9 rebindable: src/ui.rs:39455 comment ("v68 kept F9 a fixed key; v210 added a
  rebindable MIX PAGE row"); the Ctrl+/-/0 zoom keys + Ctrl+S/C/V stay fixed.
  docs/USAGE.md "F9 is fixed" is stale (docs-repo card t_081378bb).
- Draw mode: src/ui.rs:15325-15355 ("draw mode:" row at the top config row;
  continuous = smart-fit within 4 cents, simple = ONE curve point), Config
  nb_draw_mode (0 continuous/1 simple) src/ui.rs:2239; switching never touches
  stored curves: docs/SAMPLER-PITCH.md "Draw modes (v268; MOVED by v273)".
- Deformed bar, faint dots, grab-in-one-press, auto-raise: CHANGELOG
  [Unreleased] "The note bar itself bends".
- Velocity lane: CHANGELOG [Unreleased] "The velocity lane under the piano roll
  got a readability pass" (faded bars, hairline caps, ppp/mf/fff lines
  src/ui.rs:16171 (21/85/121), hover "vel {} · drag to set" :16555); lane
  height user geometry vel_lane_h clamp VEL_LANE_MIN_H..MAX_H src/ui.rs:1159,
  :7156; full 0-127 mapping: docs/USAGE.md "Velocity lane".
- MPE script-bend wording: synths/synth_api.rs:289-291 (+-12 st), poly_at :46;
  the "GLIDE-lane" phrasing removed (lane retired).
-->