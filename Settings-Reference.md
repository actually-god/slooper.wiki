☰ top-left. The panel is searchable and chip-filtered — type `theme`,
`ports`, `bind`… or tap a category chip and everything else hides.
Everything lives here; this is the catalogue.

## Audio

| Setting | What it does |
| --- | --- |
| **INPUTS** | tick the remote output ports to record into slooper; with several ticked, each device records as its own clip |
| **OUTPUTS** | per port: **L** / **R** / both (both = mono downmix to that port) |
| **Apply Selection** | commits; remembered and auto-re-applied every launch and on graph rebuilds |
| **MIDI INPUTS** (Windows) | pick MIDI devices; hot-plug aware |
| **backend** | audio backend choice (Linux: JACK; Windows: WASAPI / native JACK where present); switching re-dispatches the live stream without losing the session |

## Track & performance

| Setting | Notes |
| --- | --- |
| **tracks** | visible track count 1–16; hidden tracks keep bindings/clips |
| **latency (ms)** | each fresh take discards its first N ms (interface round-trip) |
| **MONITORING → live input monitoring** | on: the selected track's chain shapes what you hear (takes still capture raw); off: silence pass-through, everything else keeps working |
| **preview length (s)** | audition cap for rack clicks (default 5) |
| **ASSET PREVIEW → enable** | auditioning on/off |
| **mixer follows tracks** | on (default): mixer dock strips mirror the timeline's track heights and share its scroll; off: uniform mixer-owned layout. The Windows menu carries the same toggle. |

## Grid

The metronome **is** the project clock: bpm (20–300), beats/measure
(1–16) and subdivision live in the transport bar; quantize subdivision,
snap subdivision and auto-quantize live on the grid toolbar. Details in
[Quick Start](Quick-Start) and
[USAGE.md](https://github.com/actually-god/slooper/blob/main/docs/USAGE.md#quantize--trim).

## Bindings

- **MIDI + KEYBOARD BINDINGS** — the global action table (per-track
  record / MREC / clear / gate ×16, track select, play/stop all,
  export, metronome, vol/gain/pan knobs with axis calibration) plus
  every rebindable shortcut. **Reset to Defaults** restores the
  keyboard, clears the global MIDI bindings and knob calibrations,
  and asks first — the per-project bindings window is untouched. See
  [Piano Roll & MIDI](Piano-Roll-and-MIDI).
- **MIDI bindings window** (GUI section checkbox / Windows menu) —
  per-project knob/button → value bindings; saved in the project.
- **MPE support** — per-voice bend/aftertouch routing (off by default).

## GUI

- **GUI scale**, theme bits, and the same **dock all / float all /
  reset window layout** trio the Windows menu carries.
- Status-line verbosity for plugin loading / errors.
- The panel ends with an **internal version** row (the build's
  internal revision — quote it in bug reports); the public version
  shows under the app name in the top bar.

## Projects

- **projects folder** — browse or type the path (default
  `~/.local/share/slooper-projects`).

## Plugins

- **Plugin folders** add/remove + **Rescan Plugins** (scan also runs on
  every chain-window open). Defaults: `~/.vst`, `~/.vst3`, system dirs,
  `$VST_PATH`; on Linux also yabridge-registered Wine prefixes.
- **Effects folder / Rescan effects** — script effects live in
  `<data>/effects`; rescan hot-reloads edits.

## Agent automation (MCP)

| Setting | Notes |
| --- | --- |
| **MCP server (control this instance)** | built-in [MCP](https://modelcontextprotocol.io) server for AI agents; off by default, applies live, listens on `127.0.0.1` only — port + token land in `mcp-endpoint.json` in the data folder |
| **port** | loopback port; `0` picks a free one, the one actually used is always in the endpoint file |
| **read-only** | hard latch: the agent may read everything, all writing tools are refused until unticked |

Walkthrough + full tool reference: [Agent Automation](Agent-Automation).

## Crash & diagnostics

- Windows: crash dumps land in the data dir and the report window
  points at them; a **self-test** switch verifies the handler.
- The MIDI monitor (bottom panel) and engine readout (top bar) are the
  first stops for anything audio/MIDI related —
  [Troubleshooting](Troubleshooting) has the full table.
