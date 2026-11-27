One window, resizeable down to a laptop screen, everything dockable.
This page names every region and the tricks that make the layout fast.

## The regions

| Region | What's in it |
| --- | --- |
| **Top bar** | ☰ settings · app name + public **version** · status/echo strip · **PLAY/STOP** · **REC GROUP** master (greyed, with its reason on hover, until you join a [record group](Recording#record-groups)) · `bar.beat` position · **METRO** + bpm + beats/measure · **Windows** menu · **Load / Save as / Save / Export** — as the window narrows, the grid and view controls fold into a **More…** popup; nothing ever clips |
| **Left panel** | the [asset rack](#the-asset-rack); ☰ also docks the settings panel beside it |
| **Grid toolbar** | **loop** toggle + mode · **auto-quantize** · quantize subdivision · **snap** checkbox + subdivision · **✎ Automation** (curve editor) · **♫ Piano roll** · **MIX** (toggles the MIX page, also `F9`) · zoom slider |
| **Timeline** | pinned ruler with bar numbers (click/drag scrubs, loop handles live here) + one block per track; lanes, clips, one red playhead line across everything |
| **Mixer dock** (right) | one strip per track, pixel-aligned to its timeline block — see [Mixer & Master Out](Mixer-and-Master-Out) |
| **Bottom** | MIDI monitor — every event arriving on the MIDI input |

## Tracks and lanes in the timeline

- Tracks sit flush — a **hairline separator** between blocks is the only
  gap, and dragging that separator resizes just that track. Lanes inside
  a track always share its height.
- Each track has a **base lane** plus any number of **child lanes**
  (`+` / `−` on the strip). Clips anywhere on a track **sum together** —
  across lanes and overlaps — so stacking is additive by construction.
- Clips are **references** to rack assets. Drag to move (snapped), drag
  across lane lines to change lanes, select and grab an **edge** to trim.
  **`S`** splits the selection at the playhead; the right half keeps
  the selection, so a further **S** chops on.
- **Shift-click** a track header (grid or mixer strip) to add it to the
  multi-track **selection**; a plain click replaces the selection.
- Right-click a track's lane area for the **Track color** submenu or
  to clear the track's clips (assets stay in the rack). Right-click a
  clip for **Copy**, **Duplicate**, **Color**, and **Edit sample**
  (opens the waveform editor on that clip's asset).
- Named **colors** mark lanes and mixer headers with a small chip; a
  track's color is the default its clips inherit. Dragging a
  multi-clip **selection** moves the whole group — sideways **and**
  vertically across lanes.

## Docking, floating, tab groups

Every window — the four panels and every tool (piano roll, master out,
chain, synth, FX editor, plugin editor) — is either **docked** to a
screen edge or **floating**:

- **Drag a title bar** to carry a window; over an edge, one blue ghost
  slot shows exactly where it lands. Drop **on another window's header**
  to **tab-group** them — tap tabs to swap, drag a tab out to detach.
- Docked headers carry a **float** button; floating titles carry a
  **dock** button. **Double-click a title** toggles. **Right-click a
  title** gives the full slot menu.
- Windows shrink smaller than their content would normally allow —
  panels fold instead of fighting you.
- The top bar's **Windows** menu toggles every window (including open
  plugin editors) and offers **dock all / float all / reset layout**.

## Layout templates + the command palette

- **Layout templates** (Windows menu): name a view, **capture** it, and
  one click restores the whole arrangement — docks, sizes, tab groups,
  what was floating, what was open. A "tracking" view and a "mixing"
  view, one key apart.
- **`Ctrl+K`** opens the **command palette**: type `mixer`, `ports`,
  `reset`, `spectrum`… every window and every settings category is one
  Enter away.

## The asset rack

- Folders on top; **+ folder** adds one, `x` removes, **scan** re-reads
  after external changes. **The first folder is the primary folder** —
  every recording is written there, so it can hold both your samples and
  your takes.
- Rows are audio (amber badge) or MIDI (blue badge). Drag any of them
  onto the grid; `.mid` files drop as playable, editable MIDI clips.
- Buttons on the selected asset: **Quantize** (snaps its content
  start/end to the grid with click-free seams), **Trim** (silence off
  both ends), **Remove** (asset + its clips, file untouched), plus
  right-click **merge** with another asset of the same kind.
- **Edit sample** opens the sample editor: reverse, ping-pong, fades,
  pitch, bend, time-stretch — live, per-clip, and never destructive to
  the source file.
- Auditioning (click a row → plays at the master out) never feeds
  recording or export.
- The rack and its browsers are honest: scan progress shows in place,
  plugins that failed to load are listed with the reason (and disabled
  in the picker), and any truncated name reveals the full path on
  hover. Actions echo to the status line. The same honesty holds
  beyond the rack: shortened names in chain rows, the +effect / +VST
  browsers, the synth picker and the preset dropdowns reveal the full
  name on hover.
- The status/echo strip carries the **latest verdict** about 6 seconds,
  then fades and hands the bar back to the engine summary — hover it to
  read the last message in full. One law applies across every surface:
  a control that can't run is greyed with the reason in its hover, never
  silently inert.

## Zooming & scrolling

- **Ctrl + mouse wheel** zooms the timeline; **Shift + wheel** pans
  horizontally; plain wheel scrolls tracks vertically.
- The zoom slider is logarithmic: far left shows ~100 bars at full
  width, far right edits at sample level.

## Settings panel

☰ opens Settings — searchable, with category chips (`theme`, `ports`,
`bindings`…). Everything configurable is catalogued in
[Settings Reference](Settings-Reference).
