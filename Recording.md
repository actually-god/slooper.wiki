slooper records **takes**: press REC, play, press STOP — the take becomes
a file in your rack *and* a clip on the timeline. This page covers every
flavour: raw input, preview bounce, loop stacking, MIDI, automation, and
the latency dial.

## Audio takes (the normal path)

1. Pick the track; tick the input(s) you want in **☰ settings → INPUTS**
   (remote output ports = your sources).
2. Make sure the track's **`a`** source toggle is on (it is on by
   default) — the four toggles `a p m x` decide what REC arms;
   see [Mixer & Master Out](Mixer-and-Master-Out#mixer-strips).
3. Press **REC** on its strip (or `R` on the selected track, or a bound
   MIDI button). The button reads **STOP**.
4. Play. Press **STOP** — or let the **~60 s** per-track take buffer
   (about 30 s at 96 kHz) auto-stop you.

**Recording starts the transport.** The moment you arm, the project
rolls from the **current playhead position** — set the position first
(drag the playhead) to punch in anywhere. **STOP ends the whole pass on
the same click**, transport included: the project does not keep playing
over the take you just captured. While you record, the track's lane
shows a live **`REC x.x s`** ghost clip that grows with the take, and a
take that is empty or entirely silent is discarded with the notice
*track N: empty take discarded* (no clip, no file).

**Count-in.** Turn on **COUNT-IN** in the top bar and pick 1, 2 or 4 bars.
REC on a stopped transport then plays that many bars of clicks first, even
with METRO off, and the take starts exactly on the downbeat.

**Several tracks at once.** Select the tracks (Ctrl- or Shift-click their
names) and press REC on any of them. Each records from its own ticked
sources, and STOP ends them together. A selected track with nothing ticked
is skipped and named in the status line.

On stop, all at once:

- the audio is written as a **WAV** named after the project and track (see
  *Where takes land* below) — instantly reusable in *any* project,
- a **clip appears at the playhead position where recording started**,
  snapped to the snap grid, on the base lane — or pushed into a **new
  child lane** when something already occupies that span (the track's
  **row height does not change** — lanes divide the row; only dragging
  the separator resizes it),
- it's quantized if **auto-quantize** is on.

**Several devices, several clips.** With more than one input device
ticked in INPUTS, each ticked device is captured **separately** — one
clip per device on the armed track, named
`project name-input device name-Track number` (for example
`Live set-Motif M2-Track 3`), with `-2`, `-3`, … appended when you record
the same device again, so no take is ever overwritten. Nothing ticked (or
exactly one) records one clip as before.

Your take captures the **raw, unprocessed input**. Effects on the track
affect what you *hear* (monitoring rides the selected track's chain),
never what lands on disk. slooper's **own outputs are never captured** —
an old setup that wired slooper's output back into an input just gets a
notice that the port was ignored; capturing slooper's own sound is what
the **preview** source is for.

### Where takes land

Takes are written to the **recordings target**: the folder you
right-clicked in the rack and chose **use for recordings** (marked `*`),
and if you never picked one, the **top sub-folder of the primary rack
folder** — exactly where the `*` says the next take goes. Merged audio
lands there too. A recordings target that no longer exists falls back to
the implicit rule. The default projects folder is
`~/slooper-projects` (Windows `%USERPROFILE%\slooper-projects`).

### Latency compensation

If every take starts with a silent sliver (your interface's round-trip
delay), set **Settings → MONITORING → latency (ms)** to that many
milliseconds and press **Apply**: each
fresh take discards its first N ms, so your button-press click lands on
the clip start. Playback and monitoring are never delayed by this. For
where the rest of the round trip goes, see
[`docs/LATENCY.md`](https://github.com/actually-god/slooper/blob/main/docs/LATENCY.md).

## Preview bounce — `p` (render your synth+FX to audio)

Tick **p** on a strip, press REC, let the MIDI play through, press STOP.
Now the take captures the track's **playback bus** — MIDI through your
instrument and whole FX chain, exactly what it adds to the mix — as a
`preview-…` asset plus a clip. This is how a MIDI performance becomes a
rendered, shareable audio clip without leaving the timeline. A preview
take follows the transport and can't be combined with `a` (the status
line says so when you tick both).

## Loop record (additive passes)

Turn on **LOOP REC** in the top bar and **loop** on the grid toolbar, then
press REC on a track with **a** ticked. **LOOP REC** covers every track.

- every wrap **commits that pass** as its own asset + clip on fresh
  child lanes,
- by pass three you're hearing pass 1 + pass 2 + your live input —
  an additive looper built from the arrangement itself,
- STOP (or stopping the transport, or the take cap) ends the session.

A ~50 ms hand-off gap at each wrap is normal — that's the pass being
written between takes. Loop record captures raw input like a normal take.
If the **loop** toggle is off, the status line tells you.

## Record groups

Select several tracks, then the track **head menu → REC group
(selection)** joins them (later joins keep order; **Leave group** removes
just the selected members). One top-bar **REC GROUP** button arms every
member at once — each with its own ticked input sources — and flips to
**STOP GROUP** while any member is recording, stopping them together. With
an empty group the button is greyed and says why on hover.

## MIDI takes — MREC

Tick the **m** source toggle (or use the **MREC** action) and slooper records every
incoming MIDI message **that is not bound to an action** — your
controller's spare traffic becomes note data, and your bound buttons
never leak into the take. Stop and the take is written as a **`.mid`
file** in the primary folder and placed as a clip, exactly like an audio
take: playable by the track's synth, editable in the
[piano roll](Piano-Roll-and-MIDI), notes drawn right on the clip.

## Automation takes — `x`

Tick **x** and every control you **move** during the take is captured;
each control bounces to its own automation clip (track controls land on
that track; master controls go to the first armed track).

## What "recording" never touches

- the **metronome click** (output-only, never captured),
- **auditions/preview** playback (rack clicks, piano-roll previews),
- **other tracks** (per-track REC is per-track; each track's take rides
  its own lane/child-lane rules),
- your **track's height** (see above).

## Fixing take placement afterwards

- **auto-quantize** ticked on the toolbar: fresh takes snap their
  start/end to the quantize subdivision as they land.
- **Quantize** / **Trim** buttons on a rack asset fix existing ones
  (zero-crossing seams, no clicks) — edits hit the asset, so every clip
  referencing it follows.
- Manual: drag the clip, or drag its **edges** to re-window the asset —
  trimming never destroys audio, dragging the head *outward* brings
  cut-off material back.

<!--
2026-12-26 (t_52d306e8), staging 5b028d32: per-track `l` replaced by the
top-bar LOOP REC; COUNT-IN; REC on a multi-selection; take names =
take_asset_name (src/ui.rs:1943). Same text as docs/USAGE.md "Recording takes".
Evidence (maintainer-facing; GitHub strips HTML comments from the render).
Audited against origin/main 1931719.
- REC starts the transport: src/ui.rs:21269-21277 ("v169: recording means
  playback — the transport starts right now from the current position",
  self.start_transport_now()); STOP ends the pass incl. transport:
  src/ui.rs:21253-21258 (v203 set_transport(false)); CHANGELOG [Unreleased]
  "Playback now rolls with the record pass — and ends with it". The old wiki
  line "recording works with the transport stopped ... punch-in" was stale.
- Live ghost "REC x.xs": src/ui.rs:35447 format!("REC {secs:.1}s"); sweep
  t_71aeed6d matrix P7 observed it growing 2.4s->5.9s. Empty/silent take
  discard: src/audio/mod.rs:3460/3528/3538 "track {}: empty take discarded"
  (empty data OR !take_captured(&data) OR every slot silent) + Evt::TakeDiscarded
  src/ui.rs:23293 clears the ghost.
- Source toggles a/p/l/m/x + status "tick a source ..." + 'a wins' clash:
  src/ui.rs:33330-33390, :21261-21282. 'a' default ON: src/ui.rs:3517
  cfg.rec_src unwrap_or([true,false,false]) (audio,midi,auto) — preview/loop
  default off.
- Per-device clips + naming + -2/-3: CHANGELOG [Unreleased] "Every input
  device now records as its own clip". Own outputs never captured:
  "Recordings capture your inputs, never slooper's own mix".
- No row inflation: CHANGELOG "Recording no longer resizes your tracks".
- Take cap ~60 s @48k: src/audio/mod.rs:93 LOOP_CAP = 2_880_000 (~30 s @96k).
- Recordings target: src/ui.rs:8707 record_dir() (explicit record_target if
  it still exists, else primary folder's top sub-folder); CHANGELOG
  "Recordings land in the folder you chose"; menu "use for recordings"
  src/ui.rs:30262. Default projects folder ~/slooper-projects: slooper-dev
  release-build.md § WIKI-REVIVE-CORE audit (paths.rs::default_projects_dir).
- Preview/loop/MREC/automation toggles: src/ui.rs:33330-33390 hover copy.
-->