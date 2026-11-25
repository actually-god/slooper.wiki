Tracks, their **child lanes**, and the instruments behind them are the
heart of slooper. This page explains how they relate and how to configure
each piece.

## Tracks

Up to 16 tracks (count is a setting). Every track block in the timeline
holds lanes; every mixer strip carries the track's whole control surface:
name, **REC/STOP**, play gate (**on** ⇄ **mute**), **MREC**, `+/−`
child-lane buttons, vol/gain/pan, **FX** chip, and the **♪ synth**
picker. Per-track **mono/poly** switch: see lanes below.

## Child lanes (child "tracks")

A track starts with one **base lane**; `+` adds child lanes under it.
The rules that make layering predictable:

- **Everything sums.** Clips on different lanes of the same track add
  together — across lanes and overlaps alike. Two kicks on two lanes =
  twice the kick. There is no replace-on-overwrite to fear.
- **Recording never destroys.** If a new take or dropped clip would land
  on an occupied span of the base lane, slooper **opens a child lane
  automatically** and puts it there instead.
- **Comp/mute workflow:** `−` removes the last lane (its clips go with
  it — the base lane always survives). Right-click the lane area clears
  the track's clips but keeps lanes.
- **Mono vs poly instruments:** by default (mono) all of a track's
  lanes feed **one** instrument instance. Switch the strip to **poly**
  and every child lane renders through its **own private copy** of the
  instrument (script copies stay parameter-synced; plugin copies are
  independent), all summing into the **same** FX chain. That's how you
  stack a four-part pad without four tracks. Export honors the mode
  exactly.

## Instruments (the ♪ synth picker)

Every track plays its MIDI clips through one binding:

| Choice | What it is |
| --- | --- |
| **default (piano)** | bundled **recorded grand piano** — a real multisample instrument (looped zones, hammer + damper behaviour) built from the open TimGM6mb soundfont |
| **drums** | bundled analog kit on MIDI keys: kick C1, snare D1, hats F#1/G#1 (open chokes on note-off), tom, crash, clap, ride; any other key = pitched tom |
| **pad** | bundled warm subtractive pad — three detuned partials, slow filter + LFO shimmer, plays chords |
| **sampler** | plays any rack asset pitched around a root note (slider shows note names like `C3`); **drag any audio file onto its drop zone** — from the rack or your file manager — and it replaces the live patch instantly, even mid-performance |
| **script synths** | plain Rust files in `<data>/slooper/synths`, compiled on first load (⟳ rescans) |
| **VSTi** | any scanned VST2/VST3 instrument shows as *name (VSTi)*; a plugin-bound track's button reads **GUI** and opens the plugin's own window (VST2 *and* VST3, on both OSes) |

Mono sources track best for pitch detection; preview/audition of any
MIDI goes through the **picked track's** synth *and* chain — what you
hear is what mixes.

## Sampler **key maps** — instant kits

A plain sampler plays one sample. The sampler window carries the
**key map** in its body: spread **up to 64 samples across the full
128-note range**, laid out as a real piano:

- each **slot** = one rack asset + a **root note** (drag its block on
  the piano roll, or click a key),
- **drag & drop**: drag a rack asset straight onto the map — a lane row
  replaces just that velocity layer, a key (piano strip or lane row)
  replaces every layer of that key, and a drop on an empty map creates
  the first layer at C3; every zone explains its drop on hover,
- the map **scrolls both axes** when content overflows, and its black
  keys follow the real 2+3 piano pattern down the full 128 notes,
- **velocity layers**: a slot can stack layers recorded at different
  dynamics — a layer's `v` means "this sample was captured at that
  dynamic", and harder hits push past unity (up to ×4),
- **chromatic** mode: the selected slot's sample spans the whole
  keyboard, pitched to the note,
- **split** mode: each slot owns keys up to the next slot's root — drop
  kick/snare/hats onto three slots and you have a working kit,
- click any key on the piano strip to **audition** it through the
  track's sampler,
- every map edit previews immediately (the map *is* the audition),
  saves with the project, and lives on a **preset bar**: named
  maps with save / load / delete / defaults. Slots point at the
  **canonical rack file**, so maps, presets and drum kits re-resolve
  their samples after a restart or a moved rack folder — a `(missing)`
  marker only appears for a genuinely gone file, and the load message
  names each such slot.

## Drum kits & track templates

- The **drum machine** page carries a **kit bar**: the whole 16-pad
  setup saves as a named kit (save / load / delete / **stock kit**).
  A fresh install boots the shipped **808-Kit** — sixteen pads mapped
  to the bundled TR-808 pack. Any pad's **wav** button (or a file
  dragged from your file manager) assigns your own sample to that pad.
- **Track templates** capture one track's whole rig — synth, FX chain,
  mixer levels, color — as a named preset (**mixer strip right-click →
  Track templates…**). Apply one to any track and it adopts everything.

## Track signal flow

```
clip × gain → [chain: effects & plugins in list order] → × volume → pan → master
                     ↑ sidechain key (optional, per track)
```

- **vol** and master are −∞…+6 dB (unity at ~¾ slider); **gain** is a
  raw pre-chain trim; **pan** is equal-power, −100…+100, with editable
  text and a 0-reset.
- The chain order **is** the top-to-bottom order in the chain window;
  ↑↓ reorders, × removes. Instances are **per track** — the same plugin on
  two tracks is two independent copies.
- **MIDI clips play silently** until the track has an instrument — the
  status line tells you when a synth failed to load.

Continue at [Effects & Plugins](Effects-and-Plugins) for the chain
itself, and [Mixer & Master Out](Mixer-and-Master-Out) for the rest of
the strip controls.
