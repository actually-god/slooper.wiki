Two ways in: draw notes in the **piano roll**, or play them in through
**MIDI** (with every action bindable and MPE supported).

## The piano roll

The grid toolbar's **♫ Piano roll** opens a full-window note editor.

- **Open-what-you-selected:** with a MIDI clip (or a `.mid` asset in the
  rack) selected, the roll opens **that** for editing (double-clicking
  a MIDI clip on the timeline does the same, and re-clicking the
  toolbar button re-targets an already-open roll to the current
  selection) — save overwrites
  the asset in place and every clip using it updates live. With nothing
  selected it starts a fresh pattern; **save** writes a new `roll.mid`
  into your primary folder and places a clip at the playhead.
- **Drawing:** click on the snap grid to place; drag a note body to
  move; grab its **edges** to resize (same arm-on-press feel as clips);
  marquee-select; `Ctrl/Shift`-click for groups; `Ctrl+A/C/V`, `Delete`.
  The roll's **note clipboard** travels: notes copied in one roll paste
  into another track's roll, at the playhead (the empty-canvas
  right-click menu carries *Copy notes* / *Paste at playhead*).
  Right-click a note — or a selection — for the **length menu**:
  whole … 1/64 across dotted and triplet columns, plus double/halve
  and delete. The roll's toolbar carries its own **snap** checkbox +
  subdivision, editing the same grid the timeline uses.
- **Pitch curves & velocity:** each note carries its own **pitch
  curve**, drawn right on the note body — **Z+drag** paints a freehand
  curve (release over another note and the slide lands on its pitch,
  808-style); selecting a note reveals draggable **control points**
  (Shift snaps time, Ctrl snaps 100-cent steps); **Alt+Z** warps the
  whole curve; **Shift+right-click** clears just the curve. Up to 16
  points per note, ±2 octaves, smooth between them — and every edit
  bakes and re-auditions while you draw. The old separate **glide
  lane** is retired: it shows only for legacy projects whose bends
  lived in gaps. The **velocity lane** shows per-note velocity as
  bars; drag anywhere on a bar to set it (group-aware).
- **Toolbar:** −bar/+bar pattern length, one-click **quantize** (onto
  the current quantize subdivision), preview, clear, save. The status
  shows `notes · bars · bpm` — the tempo **is** the metronome's: change
  bpm up top and the roll follows.
- **Preview** routes through a picked **track's synth + effects chain**
  and fires the moment a note lands. Hold the mouse for as long as you
  like — preview is an independent headless voice: it never starts the
  transport, never touches the live track, and goes silent on release.
  No stuck notes, ever.
- **Scrolling:** wheel scrolls the keyboard, **Ctrl+wheel** zooms time,
  **Alt+wheel** zooms rows (same as the two toolbar sliders). The roll
  takes keyboard focus when clicked — main-window shortcuts (Space
  included) stay quiet until focus leaves.

MIDI clips show their notes right on the timeline; select one and the
property row gives per-clip **gain**, **fades**, length, and **✂ split**
(`S`) at the playhead.

## MIDI input & the monitor

slooper exposes an input port (**Linux:** `slooper:midi_in` on JACK —
connect your hardware through your audio tool of choice;
**Windows:** the MIDI device is picked in **☰ settings → MIDI INPUTS**,
hot-plug aware). The bottom panel is a **live monitor** of every parsed
event — check it first when a controller "isn't working".

## Binding actions to your controller

**Settings → MIDI + KEYBOARD BINDINGS** (search `bindings`): click an
action's cell (it turns blue, *listening…*) and send a **Note On/Off,
CC, or Program Change** — the first matching message binds.
Velocity/CC value is ignored for trigger actions. `Esc` cancels, `Del`
clears. **Reset to Defaults** (asks first) restores every shortcut **and**
clears the app-global MIDI bindings and knob calibrations — the
per-project bindings in the **MIDI bindings** window are untouched.

Bindable: per-track **record / MREC / clear / play-gate** (×16), track
select 1–16 + next/prev, **play all / stop all**, **export**,
**metronome**, and per-track **volume / gain / pan (knob)** — knobs read
the raw 0–127 and support a three-step **axis calibration** wizard (lock
min, lock max; reversed travel auto-inverts).

Separately, a dockable **MIDI bindings window** (tick it in the Windows
menu or Settings → GUI) maps controller knobs and buttons onto
**project values** — a hardware fader → track volume, a pad → mute.
Pick the target with **bind to →** (searchable), hit **learn**, and each
bound row carries **relearn** and **✕** to unbind. These save with the
project (details: [Tracks & Synths](Tracks-and-Synths) / automation).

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
answer too: GLIDE-lane bends reach them over the script ABI, and so
does per-note pressure — the whole bundled set reacts (the drums
choke, brighten or raise head tension by pad class; granular thickens
and brightens its cloud). Off by default — plain single-channel
setups are byte-identical to before.

## Bend range (hosted instruments)

Glide curves and wheel bends are drawn in **semitones**, but each
instrument track carries a **bend range** setting (PARAMETERS window;
default ±2 st, `0` disables bend, saved with the project). slooper
programs the plugin with the standard MIDI pitch-bend-sensitivity
message (RPN 0) and rescales the wheel to match, so a written 7-semitone
glide hears exactly 7 semitones on every plugin — deeper bends simply
need a wider range.

## Keyboard defaults

Every key is rebindable in the same settings table; keys never fire
while typing in a text box, and auto-repeat never re-triggers.

| Key | Action |
| --- | --- |
| `Space` | play/stop everything (holds position) |
| `R` / `C` / `E` / `M` | record / clear / export / metronome |
| `1`–`4` | select track (5–16 bindable) |
| `Home` / `End` | playhead to selection start / end (loop / project when nothing is selected) |
| `Ctrl+S` / `Ctrl+Shift+S` | save / save-as |
| `Ctrl+A` `Ctrl+C` `Ctrl+V` `Ctrl+D` | select all / copy / paste / duplicate |
| `Ctrl+M` | merge selected clips into one new asset |
| `S` | split at playhead |
| `Delete` | remove selected clips |
| `Ctrl+K` | command palette |
| `F9` | toggle the MIX page |
| `p` / `l` (on a strip) | preview-bounce / loop-record arming |
