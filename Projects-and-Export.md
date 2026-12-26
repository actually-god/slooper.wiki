For anyone who wants their work safe and out the door: the `.slooper` project
format, what travels when you load a project, every export scope and format,
and where each file lives on Linux and Windows.

## Projects: save, load, import-slices

- **`Ctrl+S`** saves. The first save of a session asks for a **name**; after
  that it writes straight to `<projects folder>/<name>.slooper`.
  **`Ctrl+Shift+S`** always re-asks (save-as). The top-bar **Save / Save as /
  Load** mirror the keys.
- The **projects folder** is a setting (☰ settings → **PROJECTS**); the
  default is **`~/slooper-projects`** on Linux and `%USERPROFILE%\slooper-
  projects` on Windows (an empty setting means exactly that). The **Load**
  list shows every project newest-first. Picking one asks **Load project?**
  first: *Load* proceeds, *Cancel* / `Esc` keeps your session, and a named
  session gets a one-step **Save current & load**. Saving under a name that
  is already a *different* project file asks before overwriting, with a
  remembered *Never warn again*; saving over your own loaded project never
  asks.
- A `.slooper` file is a small versioned JSON document: grid, tempo and time
  sections, quantize/snap, track names and per-track mixer state (**including solo**), routing
  (destinations, the master route, sidechain sends and receive levels), chain
  + synth bindings with their parameters and MIDI bindings, the crossfade
  curve choice, the tuning (EDO divisions + root), the whole
  track/lane/clip arrangement, and the asset table. **Audio is never
  embedded** — assets reference files by name. At save time, edited/derived
  assets are written into `<projects folder>/<name> audio/`, keeping such
  takes pristine with the edit recorded on top, so a reopen re-derives exactly
  what you heard; a moved or renamed file is re-found by name inside the
  project's audio folder or your rack folders when loading.

### Load: choose what travels

Pick a project and a checkbox sheet opens. The **arrangement** (tracks, clips,
assets) always travels; tick the **setup** slices you want from the file —
main instruments, synth setup (patches + slider values), MIDI bindings, mixer
levels, effects setup, drum machine, tempo/meter — and unticked slices keep
what your current session has. Bindings only import when they can actually
land (an FX-param binding needs that chain slot; the status line tells you how
many were skipped). Great for "same rig, new song" or "same song, new rig".

## Export

**Export** (top bar or `E`) renders one of four scopes:

| Scope | What you get |
| --- | --- |
| **Track *N* (selected)** | that track's clips mixed, then ×vol ×gain ×chain ×pan baked in |
| **Every track (one file per track)** | pick a destination **folder**; each track that has clips renders on its own — `track-1.wav`, `track-3.wav`, … — full project length, effects and tails included. Empty tracks are skipped and the status line counts what was written |
| **Whole project** | every sounding track summed through its chain, **then through the master channel's chain** — the exact signal the speakers get |
| **Current selection** | just the selected clips, bounced **time-aligned** (first clip at sample 0) |

Per-track and selection exports stay master-free by design: the master chain
is a property of the full mix, so only **Whole project** runs it.

Formats: **WAV** (16-bit PCM) and **FLAC** built in; **MP3/OGG** via `ffmpeg`
(an optional dependency — nothing else needs it). The dialog suggests the
project name and fixes the extension when you switch format; for the batch
scope it asks for a folder instead of a file.

Clips stay in time in exports when a plugin reports latency.

Export is not a second engine: it walks the live signal path, with each chain
running **once across the whole span** — tails ring through gaps, sidechains
duck, poly tracks render as their lane-sum, and same-lane crossfades blend
exactly as they do live. If it sounded like that during playback, it renders
like that.

## Files & folders, one table

| What | Linux | Windows |
| --- | --- | --- |
| config | `~/.config/slooper/config.json` | `%APPDATA%\slooper\` |
| app data (rack seeds, effects, synths, impulses, presets) | `~/.local/share/slooper/` | `%LOCALAPPDATA%\slooper\` |
| projects (default) | `~/slooper-projects/` | `%USERPROFILE%\slooper-projects\` |
| your recordings | the folder marked **use for recordings**, else the primary rack folder's top sub-folder | likewise |
| effect scripts + their presets | next to the install (`/usr/share/slooper/effects/` for a system install, the data folder otherwise); user presets in `<effects>/user presets/` | next to `slooper.exe` |
| synth scripts + compiled cache | `<data>/synths/`, cache `~/.cache/slooper-synth/` | `%LOCALAPPDATA%\slooper\synths\`, cache under `%LOCALAPPDATA%` |
| drum kits / track templates | `<data>/drum-kits/`, `<data>/track-templates/` | likewise |
| sampler maps / synth presets / automation presets | `<data>/sampler-presets/`, `<data>/synth-presets/`, `<data>/automation presets/` | likewise |
| EDO notation font packs | `<data>/edo-fonts/` | likewise |
| convolver impulses | `<data>/impulses/` | likewise |
| Windows crash dumps + notes | n/a (Linux uses `coredumpctl`) | `<data>/crashes/` |

`SLOOPER_CONFIG_DIR` / `SLOOPER_DATA_DIR` override the base folders on both
OSes (`SLOOPER_EFFECTS_DIR` / `SLOOPER_SYNTHS_DIR` move the script folders;
`SLOOPER_CRASH_DIR` moves the Windows crash folder). Projects are portable
between platforms: a project saved on Windows opens unchanged on Linux (paths
are re-resolved by name).

## Versioning discipline (for hackers)

Project files and the config are JSON with a version field; older files
migrate forward automatically on load, and a field the app doesn't know never
breaks a load. If you script against them (agents welcome — see
[`docs/AGENT-GUIDE.md`](https://github.com/actually-god/slooper/blob/main/docs/AGENT-GUIDE.md)),
never hand-write new fields the app doesn't know, and prefer round-tripping
through slooper itself.

<!-- 2026-12-26 (t_52d306e8), staging 5b028d32: time sections, track names,
     latency-aligned exports (v710) added.
     verification notes: origin/main adfaf90, 2026-12-08. Projects default
     `~/slooper-projects` = src/paths.rs:135 default_projects_dir() +
     src/config.rs:1384 projects_dir() + the hover text at src/ui.rs:39325
     ("empty means ~/slooper-projects"); Windows home = %USERPROFILE%
     (src/paths.rs:55). Export scopes: src/ui.rs:37847-37935 (four radio
     buttons, folder picker for the batch scope, weak explainer lines) and
     the writer at src/ui.rs:23055-23075 (`track-<N>.<ext>`, empty tracks
     skipped). Master chain in whole-project export only: CHANGELOG
     [Unreleased] + docs/USAGE.md "Export". Project fields (solo, routes,
     master_chain, edo): src/project.rs:90, :222, :231, :192. Recordings
     folder rule: src/ui.rs:8707 record_dir(). Script/preset folders:
     src/fx.rs:170/:246, src/synth.rs:63/:70, src/ui.rs:18023-18607,
     src/automation.rs:454, src/tune.rs:495, src/paths.rs:130/:211. Env
     overrides: src/paths.rs:40-42/:200, src/fx.rs:206, src/synth.rs:64. -->