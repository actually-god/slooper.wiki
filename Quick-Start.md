Goal: hear something real and save it. Ten minutes, no prior DAW knowledge
assumed. If slooper doesn't launch yet, see [Install](Install) first.

## 1. Wire the audio

Open **☰ settings** (top-left). Two lists matter:

- **INPUTS** — tick the ports you want to record (your mic or audio
  interface's outputs). With several ticked, **each device records as its own
  clip**.
- **OUTPUTS** — for each port tick **L**, **R** or both. Both = a mono
  downmix to that port; L/R route just that side of the stereo mix.

Press **Apply Selection**. Your choice is remembered and re-applied on every
launch. The engine readout in the top bar then shows `48000 Hz · ready` (your
sample rate) — that's the engine being live.

## 2. Meet the rack and the 808

The left panel is the **asset rack**: a list of folders and the audio files
inside them. A fresh install ships a **twenty-four-piece TR-808 drum pack** —
real samples of a real Roland TR-808.

- **Click** a row to audition it (plays through the master out; click again
  to stop; length cap in settings → *preview length*).
- **Drag** a row onto any track lane. Where it lands snaps to the grid, and
  while you drag, the one row under your pointer wears the destination frame
  — that's exactly where the drop goes.
- **Want the whole kit at once?** The drum machine's **kit bar** loads the
  shipped **808-Kit** preset — sixteen pads mapped in one click (kits save
  and load by name, too).
- The rack watches the disk: copy a file into a rack folder outside slooper
  and it appears on its own within a couple of seconds — **scan** is still
  there for a forced re-read.

## 3. The grid, the playhead, Space

The timeline is a bar/beat grid defined by the **metronome**: the bpm and
beats-per-measure boxes in the transport bar are not decoration — they *are*
the grid. `120 / 4` means 4 beats per bar at 120 bpm; type a new number,
press Enter, everything follows.

The vertical **red line** is the playhead. Click or drag anywhere on the ruler
(or an empty lane) to move it. **`Space`** starts/stops everything from
wherever it stands, and stopping holds the position — just like a DAW, not
like a tape loop. `Home` / `End` jump to the start/end of your selection (or
of the loop region / project when nothing is selected).

Try it: drop a kick at bar 1, a hat at bar 2, `Space`.

## 4. Loop it

On the grid toolbar, toggle **loop**. Mode dropdown options:

- **current longest** — wraps at the end of the longest playing clip (the
  classic jam loop);
- **whole song** — wraps at project end;
- **area** — two **bright yellow handles** appear on the ruler; drag them to
  any bars and it loops exactly there.

With **loop** off, playback rolls on past the last clip until you press STOP.

## 5. Record your first take

1. Press **REC** on a track strip (it flips to **STOP**; `R` works on the
   selected track). Arming starts the transport with it — you don't press
   play twice.
2. Play something into the input — or just `Space` the arrangement and hum
   along. A ghost clip grows in the lane showing exactly what is being
   captured, and it matches the committed clip.
3. Press **STOP**.

That single stop does three things: writes a **WAV into your recordings
folder**, named after the project and track, places it as a **clip at the exact playhead position**
you started recording (opening a child lane if something already occupies
that span), and quantizes it if **auto-quantize** is ticked. There is no
separate "import" step — the recording *is* an asset.

**Where takes land:** the folder marked for recordings — right-click a rack
folder → **use for recordings** — or, with no explicit pick, the **top
sub-folder of the primary (first) rack folder**. The `*` marker in the rack
shows where the next take goes.

Need time to get ready? Turn on **COUNT-IN** in the top bar for 1, 2 or 4 bars
of clicks before the take starts. The metronome can also keep running while you
record; its click never lands in the take.

Made a mistake on the timeline? `Ctrl+Z` undoes it, `Ctrl+Shift+Z` redoes.

## 6. Save

`Ctrl+S` — the first save asks for a name, and from then on it saves straight
into `<projects folder>/<name>.slooper`. **Ctrl+Shift+S** always saves under a
new name. The project file references your audio; it never embeds it (see
[Projects & Export](Projects-and-Export)).

## Where things live

| Thing | Linux | Windows |
| --- | --- | --- |
| config | `~/.config/slooper/config.json` | `%APPDATA%\slooper\` |
| app data (seeds, effects, synths, presets) | `~/.local/share/slooper/` | `%LOCALAPPDATA%\slooper\` |
| projects (default) | `~/slooper-projects/` | `%USERPROFILE%\slooper-projects\` |
| your recordings | the folder marked for recordings, else the primary folder's top sub-folder | likewise |
| effect scripts | next to the install — `/usr/share/slooper/effects/` for a system install, the data folder otherwise; the chain window's **Effects folder** row shows the live path and can move it | next to `slooper.exe` |

`SLOOPER_CONFIG_DIR` / `SLOOPER_DATA_DIR` override the base folders on both
OSes, and the projects folder is a setting (☰ settings → **PROJECTS**).

## Next steps

- Fix levels, pan, routing, solo: [Mixer & Master Out](Mixer-and-Master-Out)
  — press `F9` to flip the mixer between strips and columns
- Instruments and layered child tracks: [Tracks & Synths](Tracks-and-Synths)
- Notes without a keyboard: [Piano Roll & MIDI](Piano-Roll-and-MIDI)
- Rendering audio out: [Projects & Export](Projects-and-Export)

<!-- verification notes: origin/main adfaf90, 2026-12-08. Recordings folder
     rule = src/ui.rs:8707 record_dir(): an explicit `record_target` (set by
     the rack right-click "use for recordings", src/ui.rs:30262) wins while
     it exists, else the primary folder's TOP sub-folder. Projects default
     `~/slooper-projects` = src/paths.rs:135 default_projects_dir()
     (home_dir()/"slooper-projects"); Windows home = %USERPROFILE%
     (src/paths.rs:55). Config/data dirs = src/paths.rs:110-122. 808 pack =
     24 wav one-shots (samples/808/*.wav) + the 808-Kit preset
     (src/samples808.rs:203). Effects folder next to the install =
     src/fx.rs:170 default_effects_dir() with the data-dir fallback at
     :195. Transport-starts-with-REC, ghost-clip exactness and per-device
     clips: CHANGELOG [Unreleased] fold. Rack live re-check: same fold. -->