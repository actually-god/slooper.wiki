Goal: hear something real and save it. Ten minutes, no prior DAW
knowledge assumed. If slooper doesn't launch yet, see
[Install](Install) first.

## 1. Wire the audio

Open **☰ settings** (top-left). Two lists matter:

- **INPUTS** — tick the ports you want to record (your mic or audio
  interface's outputs). With several ticked, each device records as
  its own clip.
- **OUTPUTS** — for each port tick **L**, **R** or both. Both = a mono
  downmix to that port; L/R route just that side of the stereo mix.

Press **Apply Selection**. Your choice is remembered and re-applied on
every launch. The engine readout in the top bar then shows
`48000 Hz · ready` (your sample rate) — that's the engine being live.

## 2. Meet the rack and the 808

The left panel is the **asset rack**: a list of folders and the audio
files inside them. A fresh install ships a twenty-four-piece **TR-808
drum pack** — real samples of a real Roland TR-808.

- **Click** a row to audition it (plays through the master out; click
  again to stop; length cap in settings → *preview length*).
- **Drag** a row onto any track lane. Where it lands snaps to the grid.
- **Want the whole kit at once?** The drum machine's **kit bar** loads
  the shipped **808-Kit** preset — sixteen pads mapped in one click
  (kits save and load by name, too).

## 3. The grid, the playhead, Space

The timeline is a bar/beat grid defined by the **metronome**: the bpm
and beats-per-measure boxes in the transport bar are not decoration —
they *are* the grid. `120 / 4` means 4 beats per bar at 120 bpm; type a
new number, press Enter, everything follows.

The vertical **red line** is the playhead. Click or drag anywhere on the
ruler (or an empty lane) to move it. **`Space`** starts/stops
everything from wherever it stands, and stopping holds the position —
just like a DAW, not like a tape loop.

Try it: drop a kick at bar 1, a hat at bar 2, `Space`.

## 4. Loop it

On the grid toolbar, toggle **loop**. Mode dropdown options:

- **current longest** — wraps at the end of the longest playing clip
  (the classic jam loop);
- **whole song** — wraps at project end;
- **area** — two **bright yellow handles** appear on the ruler; drag
  them to any bars and it loops exactly there.

## 5. Record your first take

1. Press **REC** on a track strip (it flips to **STOP**; `R` works on
   the selected track).
2. Play something into the input — or just `Space` the arrangement and
   hum along.
3. Press **STOP**.

That single stop does three things: writes a timestamped **WAV into your
primary rack folder**, places it as a **clip at the exact playhead
position** you started recording (opening a child lane if something
already occupies that span), and quantizes it if **auto-quantize** is
ticked. There is no separate "import" step — the recording *is* an asset.

The metronome can keep running while you record; its click never lands
in the take.

## 6. Save

`Ctrl+S` — first save asks for a name, and from then on it saves
straight into `<projects folder>/<name>.slooper`. The project file
references your audio; it never embeds it (see
[Projects & Export](Projects-and-Export)).

## Where things live

| Thing | Location |
| --- | --- |
| config | Linux `~/.config/slooper/config.json` · Windows `%APPDATA%\slooper\` |
| projects (default) | `~/.local/share/slooper-projects/` — a setting |
| your recordings | your **first rack folder** (the "primary" one) |
| effects | `<data>/slooper/effects/` — editable, re-seeded on updates |

## Next steps

- Fix levels and pan: [Mixer & Master Out](Mixer-and-Master-Out) —
  or press `F9` to flip the center area to the MIX page
- Instruments and layered child tracks: [Tracks & Synths](Tracks-and-Synths)
- Notes without a keyboard: [Piano Roll & MIDI](Piano-Roll-and-MIDI)
