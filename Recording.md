slooper records **takes**: press REC, play, press STOP — the take becomes
a file in your rack *and* a clip on the timeline. This page covers every
flavour: raw input, preview bounce, loop stacking, MIDI, and the
latency dial.

## Audio takes (the normal path)

1. Pick the track; make sure a mic/instrument input is ticked in
   **☰ settings → INPUTS**.
2. Arm it: **REC** on its strip (or `R` on the selected track, or a
   bound MIDI button). The button reads **STOP**.
3. Play. Recording works with the transport **stopped** (set the
   position by dragging the playhead first — a punch-in) or while the
   project **rolls**.
4. Press **STOP** — or let the ~60 s take cap auto-stop you.

On stop, all at once:

- the audio is written as a timestamped `take-…` **WAV into the primary
  rack folder** (so it's instantly reusable in *any* project),
- a **clip appears at the playhead position where recording started**,
  snapped to the snap grid, on the base lane — or pushed into a **new
  child lane** when something already occupies that span,
- it's quantized if **auto-quantize** is on.

**Several devices, several clips.** With more than one input device ticked
in INPUTS, each ticked device is captured **separately** — one clip per
device on the armed track, named
`project name-input device name-Track number`, with `-2`, `-3`, … appended
when you record the same device again. Nothing ticked (or exactly one)
records one clip as before.

Your take captures the **raw, unprocessed input**. Effects on the track
affect what you *hear* (monitoring rides the selected track's chain),
never what lands on disk. That's deliberate: the clip stays clean, the
chain stays editable.

### Latency compensation

If every take starts with a silent sliver (your interface's round-trip
delay), set **Settings → latency (ms)** to that many milliseconds: each
fresh take discards its first N ms, so your button-press click lands on
the clip start. Playback and monitoring are never delayed by this.

## Preview bounce — `p` (render your synth+FX to audio)

Tick **p** on a strip, press REC, run the transport, STOP. Now the take
captures the track's **playback bus** — MIDI through your instrument and
whole FX chain, exactly what it adds to the mix — as a `preview-…` asset
plus a clip. This is how a MIDI performance becomes a rendered,
shareable audio clip without leaving the timeline. A preview take
follows the transport (captures nothing while stopped) and can't be
combined with `a`.

## Loop record — `l` (additive passes)

Turn the transport-bar **LOOP** on, tick **l** on a strip, press REC
while rolling inside the loop:

- every wrap **commits that pass** as its own asset + clip on fresh
  child lanes,
- by pass three you're hearing pass 1 + pass 2 + your live input —
  an additive looper built from the arrangement itself,
- STOP (or stopping the transport, or the take cap) ends the session.

A ~50 ms hand-off gap at each wrap is normal — that's the pass being
written between takes. Loop record captures raw input like a normal take.

## Record groups

Select several tracks, then the track **head menu → REC group
(selection)** joins them (later joins keep order; **Leave group** removes
just the selected members). One top-bar **REC GROUP** button now arms
every member at once — each with its own ticked input sources — and
flips to **STOP GROUP** while any member is recording, stopping them
together. The loop (`l`) selector is LINKED across group members;
everything else stays per-track. With an empty group the button is
greyed and says why.

## MIDI takes — MREC

Arm **MREC** on a strip and slooper records every incoming MIDI message
**that is not bound to an action** — your controller's spare traffic
becomes note data, and your bound buttons never leak into the take.
Press again (or stop the transport) and the take is written as a
**`.mid` file** in the primary folder and placed as a clip, exactly like
an audio take: playable by the track's synth, editable in the
[piano roll](Piano-Roll-and-MIDI), notes drawn right on the clip.

## What "recording" never touches

- the **metronome click** (output-only, never captured),
- **auditions/preview** playback (rack clicks, piano-roll previews),
- **other tracks** (per-track REC is per-track; each track's take rides
  its own lane/child-lane rules).

## Fixing take placement afterwards

- **auto-quantize** ticked on the toolbar: fresh takes snap their
  start/end to the quantize subdivision as they land.
- **Quantize** / **Trim** buttons on a rack asset fix existing ones
  (zero-crossing seams, no clicks) — edits hit the asset, so every clip
  referencing it follows.
- Manual: drag the clip, or drag its **edges** to re-window the asset —
  trimming never destroys audio, dragging the head *outward* brings
  cut-off material back.
