For anyone who wants their work safe and out the door: the `.slooper`
project format, what travels when you load a project, every export
scope and format, and where each file lives on Linux and Windows.

## Projects: save, load, import-slices

- **`Ctrl+S`** saves. First save of a session asks for a **name**; after
  that it writes straight to `<projects folder>/<name>.slooper`.
  **`Ctrl+Shift+S`** always re-asks (save-as). The top-bar **Save /
  Save as / Load** mirror the keys.
- The **projects folder** is a setting (default
  `~/.local/share/slooper-projects`); the **Load** list shows every
  project newest-first. Picking one asks **Load project?** first:
  *Load* proceeds, *Cancel* / `Esc` keeps your session, and a named
  session gets a one-step **Save current & load**. Saving under a name
  that is already a *different* project file asks before overwriting,
  with a remembered *Never warn again*; saving over your own loaded
  project never asks.
- A `.slooper` file is a small versioned JSON document: grid,
  quantize/snap, per-track mixer + chain + synth binding (with
  parameters and MIDI bindings), the whole track/lane/clip arrangement,
  and the asset table. **Audio is never embedded** — assets reference
  files by name. At save time, edited/derived assets are written into
  `<projects folder>/<name> audio/`; a moved or renamed file is
  re-found by name inside the project's audio folder or your rack
  folders when loading.

### Load: choose what travels

Pick a project and a checkbox sheet opens. The **arrangement** (tracks,
clips, assets) always travels; tick the **setup** slices you want from
the file — main instruments, synth setup (patches + slider values),
MIDI bindings, mixer levels, effects setup, drum machine, tempo/meter —
and unticked slices keep what your current session has. Bindings only
import when they can actually land (an FX-param binding needs that
chain slot; the status line tells you how many were skipped). Great for
"same rig, new song" or "same song, new rig".

## Export

**Export** (top bar or `E`) renders one of:

| Scope | What you get |
| --- | --- |
| **track** | its clips mixed, then ×vol ×gain ×chain ×pan baked in |
| **project** | every track summed through its chain |
| **selection** | just the selected clips, bounced **time-aligned** (first clip at sample 0) |

Formats: **WAV** (16-bit PCM) and **FLAC** built in; **MP3/OGG** via
`ffmpeg` (optional dependency — nothing else needs it). The save dialog
suggests the project name and fixes the extension when you switch
format.

Export is not a second engine: it walks the live signal path, with the
chain running **once across the whole span** — tails ring through gaps,
sidechains duck, poly tracks render as their lane-sum. If it sounded
like that during playback, it renders like that.

## Files & folders, one table

| What | Linux | Windows |
| --- | --- | --- |
| config | `~/.config/slooper/config.json` | `%APPDATA%\slooper\` |
| app data (rack seeds, effects, synths, impulses) | `~/.local/share/slooper/` | `%LOCALAPPDATA%\slooper\` |
| projects (default) | `~/.local/share/slooper-projects/` | same path shape under your profile |
| your recordings | your **primary rack folder** (first in the rack) | likewise |
| effect scripts / presets | `<data>/effects/` (presets in `user presets/`) | likewise |
| synth scripts / cache | `<data>/synths/`, `~/.cache/slooper-synth` | likewise |
| track templates / drum kits | `<data>/track-templates/`, `<data>/drum-kits/` | likewise |
| sampler maps / synth presets | `<data>/sampler-presets/`, `<data>/synth-presets/` | likewise |

`SLOOPER_CONFIG_DIR` / `SLOOPER_DATA_DIR` override the base dirs on
both OSes. Projects are portable between platforms: a project saved on
Windows opens unchanged on Linux (paths are re-resolved by name).

## Versioning discipline (for hackers)

Project files and the config are JSON with a version field; older files
migrate forward automatically on load. If you script against them
(agents welcome — see
[`docs/AGENT-GUIDE.md`](https://github.com/actually-god/slooper/blob/main/docs/AGENT-GUIDE.md)),
never hand-write new fields the app doesn't know, and prefer
round-tripping through slooper itself.
