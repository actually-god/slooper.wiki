☰ top-left. The panel is searchable and chip-filtered — type `theme`, `ports`,
`tuning`, `mcp`… or tap one of the nine category chips (**GUI**, **monitoring**,
**preview**, **projects**, **MPE**, **MIDI keys**, **ports**, **automation**,
**tuning**) and everything else hides. Sections appear in this order; the panel
ends with a version footer, not a setting.

## GUI

| Setting | What it does |
| --- | --- |
| **GUI scale** | 0.7×–1.6×, applied live |
| **tracks** | how many tracks the program shows, **1–128** (default 16 — the engine capacity). Hidden tracks keep their clips and bindings; raise the number again and they return exactly as bound |
| **visible panels** | asset rack · mixer dock · MIDI monitor · MIDI bindings — untick to hide a panel for a cleaner window. Master out and Drum machine are in the top bar's **Windows** menu |
| **mixer follows tracks** | on (default): a mixer docked left or right matches the timeline's track heights and scroll. Off: it keeps its own |
| **mixer scroll: all strips together** | on (default): the mixer scroller moves every strip or column. Off: only the one under the cursor |
| **smooth spectrum line** | MASTER OUT trace: off (default) draws equal-width bars, on draws one continuous smoothed curve through the same data |
| **intro animation** | on (default): the loading animation plays at every launch; click or press a key to skip it. Off: a plain background while loading. The first launch always plays it in full |
| **dock all windows / float all windows / reset window layout** | the same trio the Windows menu carries |
| **theme** | light / dark — the *built-in* variant |
| **ui theme** | the active custom theme (`built-in` + every `<id>.theme.jsonc` found in the themes folder), with a **reload** button. Problems with a theme file show in the status line — [Custom Themes](Custom-Themes) |

## MONITORING

- **live input monitoring** — on: the chain of every *selected* track (gain ×
  vol × effects × pan) shapes what you hear while you play in; takes always
  capture the raw input. Off: pass-through is silent, everything else keeps working.
- **live MIDI input to synths** — incoming MIDI plays the instrument of every
  selected track (the monitor panel still shows every event).
- **latency (ms)** — each fresh take discards its first N ms (interface
  round-trip); **Apply** sends the offset to the engine.

## ASSET PREVIEW

- **audition rack entries on click** — on/off for click-to-preview.
- **preview length (s)** — the audition cap (default 5): shorter entries play
  in full, longer ones are cut after this many seconds. Auditions never feed
  recording or export.

## PROJECTS

- **folder** — browse or type the projects folder. Empty means
  `~/slooper-projects` (Linux) / `%USERPROFILE%\slooper-projects` (Windows).
  Each project keeps its audio next to it in `<name> audio/`.

## MPE

- **MPE support (polyphonic expression)** — per-voice pitch bend and per-note
  pressure, off by default. Both reach hosted plugins **and** the bundled
  scripted synths.

## PLUGIN EDITOR WINDOWS *(Windows only)*

- **Dock plugin editors inside the main window** — editors open as children of
  the slooper window with slooper-drawn title bars (ALT-TAB stays clean);
  off = free top-level windows. Applies to editors opened from now on.

## MIDI + KEYBOARD BINDINGS

The global action table plus every rebindable shortcut:

- **global rows** — record selected, clear selected, play selected, play all,
  stop all, export, metronome, select next/previous track, go-to-start,
  go-to-end, and **master volume** (the one continuous global knob).
- **per-track rows** — a Track combo plus record / MIDI-record / clear /
  play-gate for the picked track.
- **editing rows** — split, duplicate, merge, select all, delete, copy, cut,
  paste, command palette, mixer layout, loop, snap, nudge left / right / up /
  down, undo, redo. `F9` always flips the mixer layout, whatever you bind
  here.
- **Reset to Defaults** — asks first (naming what it clears), then restores
  the keyboard, clears the global MIDI bindings and the knob calibrations.
  The per-project **MIDI BINDINGS** window is untouched.

Per-project knob/button → value bindings (with axis calibration) live in the
**MIDI bindings** window, not here — and track volume/gain/pan/mute bind there
too, since the old global per-track knob actions were retired. See
[Piano Roll & MIDI](Piano-Roll-and-MIDI).

### Default keys

| Key | Action |
| --- | --- |
| `Space` | play / stop all (holds position) |
| `R` | record toggle on the selected track |
| `C` | clear the selected track's clips |
| `E` | export prompt |
| `M` | metronome on / off |
| `S` | split the selection at the playhead |
| `F9` | flip the mixer between strips and columns |
| `Home` / `End` | playhead to the selection start / end (else loop / project) |
| `1`–`4` | select track 1–4 (5–128 via the action list) |
| `Ctrl+S` / `Ctrl+Shift+S` | save / save as |
| `Ctrl+A` / `Ctrl+C` / `Ctrl+X` / `Ctrl+V` / `Ctrl+D` / `Ctrl+M` | select all · copy · cut · paste · duplicate · merge |
| `Ctrl+Z` / `Ctrl+Shift+Z` | undo / redo |
| arrow keys | nudge the selection (`Shift` = a bigger step) |
| `Ctrl+F` | search the asset rack |
| `Ctrl+K` | command palette |
| `Delete` | remove the selected clips |

Keys are ignored while you type in **any** text box, and auto-repeat never
re-fires. While the **piano roll has focus**, `Ctrl+A/C/V` and `Delete` edit
notes instead and the transport keys stay quiet until focus leaves the roll.

## AUDIO PORTS

- **INPUTS** — tick the remote output ports (your mic / interface outputs) to
  record; with several ticked, each device records as its own clip.
- **OUTPUTS** — per port tick **L** / **R** / both (both = mono downmix).
- **Apply Selection** — commits; remembered and re-applied every launch and on
  graph rebuilds. **disconnect all** clears the wiring (silent until you apply
  again). The section also reports the live xrun count.
- **Routing Graph** — opens a window with your audio devices and any other
  running slooper. With JACK it also draws the connections; with WASAPI, Windows
  doesn't report them.
- **N disabled devices hidden** (Linux) — sound cards that are switched off in
  the system. Expand it and press **Enable** to turn one on.

## AUDIO BACKEND *(Windows only)*

WASAPI (default) or **JACK (native)** when a `libjack64.dll` is discoverable
(PATH, `%PROGRAMFILES%\Jack*`, or `SLOOPER_JACK_DLL`). Switching re-dispatches
the live stream without losing the session.

## MIDI INPUTS *(Windows only)*

Pick WinMM MIDI devices; hot-plug aware. On Linux, JACK MIDI auto-connects
every remote port and the monitor panel reports the sources.

## AUTOMATION (MCP)

| Setting | Notes |
| --- | --- |
| **MCP server (control this instance)** | built-in [MCP](https://modelcontextprotocol.io) server for AI agents; **off by default**, applies live, listens on `127.0.0.1` only. While running the section shows `listening on 127.0.0.1:<port> — loopback only` and the bearer token (hidden until you press *reveal*) |
| **port** | loopback port; the shipped default is `47618`, and `0` picks any free one — the port actually used is always in the endpoint file |
| **read-only (the agent may not write)** | hard latch: every writing tool is refused until unticked, reads keep working, and the agent's connection survives the flip |

Port + token live in `mcp-endpoint.json` in the data folder (mode 0600 on
Unix, removed when the server stops); stdio clients use the built-in bridge
`slooper --mcp-bridge`, which re-reads that file per request. Walkthrough and
the full 73-tool reference: [Agent Automation](Agent-Automation) and
[`docs/MCP.md`](https://github.com/actually-god/slooper/blob/main/docs/MCP.md).

## Tuning

| Setting | Notes |
| --- | --- |
| **octave divisions (EDO)** | 1–128 divisions per octave (default 12 = standard keyboard tuning, bit-identical to it by construction). The panel shows the live cents-per-step |
| **root note** | the key the ladder starts on; it sounds its exact pitch and the steps fan out from it (default C4) |
| **A4 reference** | the pitch of A4 in Hz, 440 by default; every note retunes as you change it |
| **notation font pack** | bind a glyph pack (folders or loose fonts under `<data>/edo-fonts/`) to paint the intermediate steps of a given EDO; **rescan packs** re-reads the folder. Anchor rows keep standard note names, other rows name their nearest standard note plus the signed deviation in cents (`C4+50c`) and print dimmed |

The tuning is **per project** as well as per app: loading a project
re-publishes its divisions + root, saving writes what the app currently plays.
Piano-roll key rows, the sampler-map keyboard, status lines, MIDI-monitor
echoes and the root picker all draw from one label builder.

## Version footer

The panel's last block reads **`version: v<X.Y.Z> · build <git stamp>`** — the
release version the binary was built from plus the git state of its checkout
(`nogit` when built without git metadata). Quote it in bug reports.

## Not here (but easy to look for)

- **Plugin folders** (add/remove + **Rescan Plugins**) and the **Effects
  folder** (browse / Apply / **Rescan** / **Add template**) live in the
  **FX chain window**, not in Settings. Scanned defaults: `~/.vst3`, `~/.vst`,
  `~/.clap`, the system VST/VST3/CLAP dirs, `$VST_PATH` / `$CLAP_PATH`, and on
  Linux yabridge-registered Wine prefixes. On Windows: the Steinberg/VST
  folders under `Program Files`, `Common Files\CLAP`, `%LOCALAPPDATA%\CLAP`,
  plus `VST_PATH` / `CLAP_PATH`.
- The **MIDI monitor** (bottom panel) and the engine readout (top bar) are the
  first stops for anything audio/MIDI related —
  [Troubleshooting](Troubleshooting) has the full table.
- Windows crash dumps and their text note land in `<data>/crashes/`; a crash
  message box names the folder.

<!-- 2026-12-26 (t_52d306e8), staging 5b028d32: GUI, MONITORING, editing-row
     and Tuning rows re-read from src/ui.rs settings_panel (:49174-:50215,
     SETTINGS_EDITING_ROWS :50446); dev-chain and theme-issues rows retired.
     verification notes: origin/main adfaf90, 2026-12-08; section order and
     every row read from src/ui.rs settings_panel — GUI :39028, MONITORING
     :39218, ASSET PREVIEW :39260, PROJECTS :39296, MPE :39335, PLUGIN EDITOR
     WINDOWS :39366 (cfg windows), MIDI + KEYBOARD BINDINGS :39390 (rows at
     :40090 global / :40115 editing; mixer-scroll mirror :39460), AUDIO PORTS
     :39545, AUDIO BACKEND :39613 (cfg windows), MIDI INPUTS :39666 (cfg
     windows), AUTOMATION (MCP) :39716, Tuning :39823, footer :40026-40039.
     Chips: src/ui.rs:40069 (nine). GUI scale range 0.7..=1.6 and tracks
     range(1..=MAX_LOOPS): src/ui.rs:39039/:39049. MCP default port 47618:
     src/config.rs:1181; endpoint file + read-only latch: docs/MCP.md
     "Enable it"/"Guard rails". EDO range 1..128 + default 12/root 60:
     src/tune.rs:44-49; per-project tuning: src/project.rs:192; packs dir
     src/tune.rs:495. Plugin/effects folders live in the chain window:
     src/ui.rs:38505 ("Effects folder (Rust scripts):") and :38583
     ("Plugin folders:") inside chain_win_body (:38068). Scan defaults:
     src/vsthost.rs:697-788. Default keys: docs/USAGE.md "Keyboard
     shortcuts" (cross-checked against src/midi.rs slot table). -->