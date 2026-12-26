One window, resizeable down to a laptop screen, everything dockable. This
page names every region and every window that exists today, plus the tricks
that make the layout fast.

## The regions

| Region | What's in it |
| --- | --- |
| **Top bar** | ☰ settings · app name + public **version** · status/echo strip · **PLAY/STOP** · **REC GROUP** master (greyed, with its reason on hover, until you join a [record group](Recording#record-groups)) · **LOOP REC** · **COUNT-IN** · **FOLLOW** (keeps the playhead in view) · `bar.beat` position · **METRO** (lit while the click is on) + bpm + beats/measure · **+ time** ([time sections](#time-sections)) · **Windows** menu · **Load / Save as / Save / Export** — as the window narrows the grid and view controls fold into a **More…** popup; nothing ever clips |
| **Left panel** | the [asset rack](#the-asset-rack); ☰ also docks the settings panel beside it |
| **Grid toolbar** | **loop** toggle + mode · **auto-quantize** · quantize subdivision · **snap** checkbox + subdivision · **✎ Automation** (curve editor) · **♫ Piano roll** · **MIX** (flips the mixer between strips and columns, also `F9`) · zoom slider · icon tools (right-click the toolbar to choose which ones show) |
| **Timeline** | pinned ruler with bar numbers (click/drag scrubs; loop handles live here) + one block per track: lanes, clips, a **high-contrast divider at every child-lane boundary**, hairline separators between tracks, one red playhead line across everything |
| **Mixer dock** (right) | one strip per track plus the panel's own scrollbar and its **link** switch — see [Mixer & Master Out](Mixer-and-Master-Out) |
| **Bottom** | MIDI monitor — every event arriving on the MIDI input, with a **Clear** that says what it cleared |

## Every window

Four **panels** (asset rack, mixer dock, MIDI bindings, MIDI monitor) plus
**MASTER OUT** and the **drum machine** are toggled from the **Windows** menu
(or the same checkboxes in ☰ settings ▸ GUI). Everything else is a **dynamic
window** that opens on demand and is listed there too, with a live
checkmark:

| Window | Opens from | What's in it |
| --- | --- | --- |
| **MASTER OUT** | Windows menu, `Ctrl+K` → *master* | the master channel: **FX · N** (its own effect chain), master volume, peak L/R + clip LED, LUFS/LRA readouts, the spectrum with inspect + peak hold |
| **FX chain** (per track, and for MASTER) | the strip's **FX** chip / **FX · N** | ordered slots: script effects and hosted plugins, move/mute/remove, the effects-folder and plugin-folder controls |
| **Synth / synth sliders** (per track) | the strip's **♪** picker | the bound instrument's parameters |
| **Plugin parameters / editor** | a chain slot | the plugin's own window (VST3/CLAP editors, or the automatic parameter window as the honest fallback) |
| **Drum machine** | Windows menu | pad grid + velocity grid, kit bar, per-pad sound import |
| **Sampler key map** | inside the track's **synth** window (the map is part of the sampler's own GUI) | spread up to 64 rack samples across the keyboard, root keys, chromatic or split modes, crossfade curves, per-sample loop controls |
| **Piano roll** | grid toolbar **♫** | note editor + velocity lane + per-note pitch curves |
| **Automation** | grid toolbar **✎** | curve editor and the per-project value-bindings rack |
| **Edit sample** | rack / clip right-click → **Edit sample** | reverse, ping-pong, fades, pitch, bend, time stretch, loop + attack skip + tail cut + seam curve |
| **MIDI bindings** | Windows menu / settings | per-project knob and button → value bindings |
| **Settings** | ☰ | the searchable catalogue in [Settings Reference](Settings-Reference) |

## Docking, floating, tab groups

- **Drag a title bar** to carry a window. Over a dock edge ONE blue ghost
  slot shows where it lands *and how big* — the preview runs the same math as
  the real dock, so the outline you release inside is the slot you get. Drop
  **on another window's header** to **tab-group** them: tap tabs to swap, drag
  a tab out to detach (drag a non-active tab and *that* one comes with you).
- **Carrying a docked window keeps it docked**: the grabbed window rides your
  cursor on a blue title chip while its slot keeps its outline, and it only
  lifts out if you let go away from every edge. Let go over an edge and it
  docks, stacking where you dropped it. A plain header press never rewrites
  your saved window sizes.
- Docked headers carry a **float** button, floating titles a **dock** button;
  **double-click a title** toggles; **right-click a title** gives the full
  slot menu (dock to any edge, float, tab with…, detach, close).
- Titles truncate with `…` before the button band instead of colliding with
  it, at any width, docked or floating.
- Windows shrink smaller than their content allows — panels fold instead of
  fighting you (the monitor drops its hex tail then its log, MASTER OUT folds
  its meter column).
- **Windows** menu: every window with a live checkmark (including open plugin
  editors), **dock all / float all / reset window layout**, and **layout
  templates** — name a view, **capture** it, one click restores docks, sizes,
  tab groups, floats and what was open.
- **`Ctrl+K`** opens the **command palette**: type `mixer`, `ports`, `reset`,
  `spectrum`… every window and every settings category is one Enter away.

- **Dock corners** — right-click the top bar to choose which dock strip owns
  each corner.

## Time sections

Tempo and time signature can change at any bar. Put the playhead there and
click **+ time**, then click the new marker on the ruler to set the tempo and
meter or remove the section. The grid, metronome and hosted plugins follow.

Right-click a clip and click **Follow tempo** to switch it between **Time**
(plays at its own speed) and **Rhythm** (stretches to stay on the grid).

## Automation curves

Open **✎ Automation** and pick what the curve drives with **Select value…**.
Click to add a point and drag to move it, or hold **Z** and drag to draw a
curve. Select a point after the first to choose its **curve type**. With the
pointer over the canvas, `Ctrl+C` / `Ctrl+X` / `Ctrl+V` copy, cut and paste the
selected point.

## Tracks and lanes in the timeline

- Tracks sit flush: a hairline separator between blocks is the only gap, and
  dragging it resizes just that track. **Lanes divide the fixed row** — adding
  a child lane makes every lane thinner, removing one makes the rest thicker;
  the row height only changes when you drag its separator.
- Each track has a **base lane** plus any number of **child lanes**
  (`+` / `−` on the strip). Child-lane boundaries wear a high-contrast
  divider. Clips anywhere on a track sum together — across lanes and overlaps
  — so stacking is additive by construction. Removing a child lane that still
  holds clips **asks first** (what is lost, what is kept, Cancel by default,
  and a remembered *Never warn again*).
- Clips are **references** to rack assets: drag to move (snapped), drag across
  lane lines to change lanes, grab an **edge** to trim. **`S`** splits the
  selection at the playhead and keeps the right half selected, so repeated
  **S** chops on.
- **Overlapping clips on the same lane crossfade** instead of hard-summing —
  pick the curve per track from the track head's **Clip crossfade** submenu
  (linear, sine, cosine S-curve, exp in, exp out, log, or one of your own
  saved presets). Child lanes keep stacking additively.
- **Select**: click a clip; **Ctrl+click** adds/removes; **Ctrl+A** takes
  everything; a **rubber-band drag selects across tracks**. A group drags
  sideways *and* vertically as one unit.
- **Paint**: select a rack asset, hold **Shift** and drag along a lane to lay
  copies end to end. **Shift + right-drag** deletes every clip you cross.
  Each stroke is one undo step.
- **Nudge**: `←` / `→` move the selected clips one snap step (one sample with
  snap off); add **Shift** for a whole bar.
- **Snap to any fraction**: at the bottom of the **snap** or **quantize** list,
  type a number after **1 /** and press Enter. Saved fractions appear in every
  snap and quantize list.
- **Undo**: `Ctrl+Z` / `Ctrl+Shift+Z` cover clip, lane, tempo, track-name and
  binding edits, up to 100 steps. Loading a project clears the history.
- **Select tracks** by clicking their headers (grid or mixer strip).
  **Ctrl+click** adds or removes one, **Shift+click** selects a run. Live
  input, MIDI keyboards, previews and REC act on every selected track.
- **Name a track**: double-click its name on a strip, or **Rename…** in the
  track menu. That menu also has **REC group (selection)**, **Leave group**,
  **Track templates…**, **Track color** and **Clip crossfade**.
- **Right-click an empty part of a lane** for **Paste here**, **Track color**,
  **Select all clips** and **Clear this track's clips** (assets stay in the
  rack).
  Right-click a clip for its own menu: copy, cut, duplicate, color, merge,
  delete, move to track, and **Edit sample** on audio.

## The mixer strip

One strip per track, dense enough that six rows fill any height:

- **identity row** — name with its colour chip (click to select), **REC**,
  the four source toggles `a` `p` `m` `x` (audio, preview, MIDI,
  automation), **mute**, **solo**;
- **vol / trim / pan** rows with dB readouts and editable text;
- **FX** chip (a `+N` cap lists the rest on hover and opens the chain),
  **♪ synth** picker, **Route** (multi-destination popup, including
  **None** — a track routed nowhere is silent everywhere routing decides
  while its sidechain sends keep keying; the badge beside it reads `None`), and
  **SC** (which tracks key this chain, with a per-source receive level);
- lane **`+` / `−`** with the clips·lanes counter.

The panel carries a real **scrollbar** on its right edge (invisible until the
strip stack overflows) and a **link** switch in its header beside the
float/dock buttons: `link: main GUI` (default — strips mirror the timeline's
heights and scroll, and the scrollbar drives both views) or `link: own
layout` (uniform strips, its own clamped scroll). Settings ▸ GUI carries the
same switch as a live mirror.

## MASTER OUT — the master section

Opened from the **Windows** menu or `Ctrl+K` → *master*. It is the one place
for the master bus (the mixer dock deliberately has no master controls):

- **FX · N** — the master channel's own chain: every track routed to MASTER
  contributes its post-fader output and that sum passes through these
  effects *before* the master fader. Script effects; an empty chain is
  bit-identical to no chain. The **whole-project export runs it**; per-track
  and selection exports stay master-free.
- **master volume** (−∞…+6 dB) with **reset I** (restarts the integrated
  loudness pass), **peak L/R** meters with sample-peak hold and a red clip
  LED, and **BS.1770-4** momentary / short-term / integrated **LUFS** + LRA.
- **spectrum** — log-frequency, equal-width bars, post-master-gain, with a
  **points / line** toggle right above the panel (and a *smooth spectrum
  line* setting in ☰ settings ▸ GUI). **Inspect**: hold left click anywhere
  to read the frequency at the cursor and the level (dBFS) there, with the
  frame's dominant frequency in the corner; **keep peaks** arms **peak hold** — an
  amber trace of the loudest reading at every frequency until you toggle it
  off.
- The heavy loudness/spectrum math runs **only while this panel is on
  screen** (the peak holds and clip LED stay live with it closed), so
  integrated loudness and the trace start fresh when you reopen it.

## The asset rack

- **Ctrl+F** searches the rack by name or sub-folder. The **audio**, **MIDI**,
  **automation** and **project** ticks above it choose which rows show.
- Folders on top; **+ folder** adds one, `x` removes it from the rack (files
  stay on disk), **scan** re-reads after external changes — and the rack also
  re-checks each folder about every two seconds on its own, so files copied in
  or deleted outside slooper appear and vanish by themselves (rows never
  rearrange mid-drag or mid-rename).
- **The first folder is the primary folder.** Takes go to the folder marked
  for recordings (right-click → **use for recordings**) or, with no explicit
  pick, the primary folder's **top sub-folder** — the `*` marker shows where
  the next take lands.
- Rows are audio (amber badge) or MIDI (blue badge); drag any of them onto
  the grid, and while you drag, only the row under the pointer wears the
  destination frame with an arrow **here** label.
- Below the folders, a violet **project assets** section is pinned at the top
  of the rack: the audio that belongs to this project (recordings, edited
  samples, files whose library folder left the rack). It is counted, keeps
  its own scroll, and is never removed behind your back — deleting a file
  asks first with the standard confirmation.
- A row whose sample carries a project-side edit wears a violet **edit**
  chip; those edits ride the project file and the source file is never
  written by a save.
- Buttons on the selected asset: **Quantize** (snaps its content start/end to
  the grid with click-free seams), **Trim** (silence off both ends), **Remove**
  (asset + its clips; the file on disk always stays, and it confirms first),
  plus right-click **merge** with another asset of the same kind.
- **Edit sample** opens the sample editor (see the window table above).
- Auditioning (click a row → plays at the master out) never feeds recording
  or export; the length cap is *preview length* in settings.
- Everything here is honest: scan progress shows in place, plugins that failed
  to load are listed with the reason and disabled in the picker, and any
  truncated name reveals the full path on hover — the same law holds in chain
  rows, the +effect / +VST browsers, the synth picker and the preset
  dropdowns.

## Status line, zoom, scrolling

- The status/echo strip carries the **latest verdict**, fades after ~6 s and
  hands the bar back to the engine summary at ~12 s; hover it to read the
  last message in full. One law applies across every surface: a control that
  can't run is **disabled with the reason in its hover**, never silently
  inert.
- **Ctrl + wheel** zooms the timeline, **Shift + wheel** pans horizontally,
  plain wheel scrolls tracks vertically. The zoom slider is logarithmic: far
  left shows ~100 bars at full width, far right edits at sample level.
- The mixer's wheel gestures work in every placement; while linked they drive
  the same shared scroll as its scrollbar.

## Settings panel

☰ opens Settings — searchable, with nine category chips (**GUI**,
**monitoring**, **preview**, **projects**, **MPE**, **MIDI keys**, **ports**,
**automation**, **tuning**). Everything configurable is catalogued in
[Settings Reference](Settings-Reference).

<!-- 2026-12-26 (t_52d306e8), staging 5b028d32: top bar, F9 layouts, lane
     and clip menus (src/ui.rs clip/lane context menu), track selection
     (select_track_click), Shift paint/sweep, undo, time sections, rack
     filters re-checked. Lines below are the older 12-08 audit.
     verification notes: origin/main adfaf90, 2026-12-08; surfaces cross-
     checked against the TS-018..TS-030 sweep inventory and a live instance
     (windows.list returned rack / binds / monitor / mixer / master as
     primary windows). Panel checkboxes + Windows-menu roster:
     src/ui.rs:25205-25345. Strip anatomy: src/ui.rs:33194 mixer_strip +
     :11470-11494 (vol/trim/pan rows) + :32883 Route button + :32794 None
     entry + :33403 REC-source echo. Link switch labels: src/ui.rs:31771
     mixer_link_label. Master chain: src/ui.rs:1977 FX_MASTER,
     src/project.rs:222-231 (track_routes, master_chain), CHANGELOG
     [Unreleased] "The master channel has an effect chain of its own".
     Spectrum inspect + pk: same fold; math-only-while-visible: same fold.
     Solo + Unsolo all: src/ui.rs:1387, :32055, :33450. Crossfade menu arms:
     src/ui.rs:1416-1446. Record-group menu entries: src/ui.rs:1478-1500.
     Project-assets section + edit chip: CHANGELOG [Unreleased]; rack live
     re-check: same fold. Status fade constants: src/ui.rs:24939-24940
     (6 s / 12 s). Settings chips: src/ui.rs:40069 (nine). -->