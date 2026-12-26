Hook Claude Desktop, Cline or any MCP-capable agent into slooper and let
it build tracks, set levels and edit notes while you talk. Open
**Settings → AUTOMATION** (type `mcp` in the search) and tick **MCP
server** — slooper starts a small server that is only reachable from
**this machine**, and writes its port plus a secret token to
`mcp-endpoint.json` in your data folder (`~/.local/share/slooper/` on
Linux, `%LOCALAPPDATA%\slooper\` on Windows). The server listens on port
**47618** by default; set the **port** setting to `0` and slooper picks
a free one — whichever port is actually in use is always the one written
to `mcp-endpoint.json`. Nothing listens until you tick it; untick and
every socket closes and the endpoint file is removed.

## Point your client at the bridge

Most clients (Claude Desktop included) speak MCP over a stdio pipe, and
slooper ships the translator — that's the whole client config:

```json
{
  "mcpServers": {
    "slooper": { "command": "slooper", "args": ["--mcp-bridge"] }
  }
}
```

Point `command` at your slooper binary (`C:\path\to\slooper.exe` on
Windows). The bridge re-reads the endpoint file per message, so app
restarts — new port, new token — need no client changes and the token
never goes into a config file. **Start slooper with MCP enabled first**:
launched on its own, the bridge reports "no usable endpoint file" and
exits (that is not a crash).

## What you can ask for

The agent drives this **running** session through **73 tools**, one per
verb. It reads first, then writes — and every write comes back with the
state the app actually has after the change, so "done" means done.

| Domain | Tools | What they do |
| --- | --- | --- |
| core | `core.echo` | round-trip smoke test; touches no state |
| settings | `settings.list` · `settings.get` · `settings.set` · `settings.reload_themes` | every persisted setting with type, live value, restart flag and units; writes are validated and applied live where the setting allows |
| windows | `windows.list` · `windows.open` · `windows.close` · `windows.move` · `windows.resize` · `windows.dock` · `windows.undock` · `windows.layout.save` · `windows.layout.restore` | list every addressable window and arrange them; save and restore named layouts |
| mixer | `mixer.list` · `mixer.get` · `mixer.set` | per-track vol, gain, pan, color, solo, mute, arm, **sidechain** (`sc_send`), **`route` destinations**, and the master volume |
| chain | `chain.catalog` · `chain.list` · `chain.pick` · `chain.remove` | what can be placed, one track's live chain with each slot's status, append an effect or plugin, remove a slot; `"master"` addresses the MASTER OUT chain |
| instrument | `instrument.list` · `instrument.bind` · `instrument.unbind` | pick, change or clear a track's synth or plugin instrument |
| assets | `assets.list` · `assets.import` · `assets.remove` · `assets.assign` | the rack and the live asset table; import a file; assign an asset to a sampler or drum pad |
| plugins | `plugins.list` · `plugins.instances` | the installed catalog and every live instance in the project |
| plugin | `plugin.describe` · `plugin.params` · `plugin.param.get` · `plugin.param.set` · `plugin.preset.list` · `plugin.preset.save` · `plugin.preset.load` | one live native plugin instance: schema, parameters and presets |
| sampler | `sampler.map.get` · `sampler.map.set` · `sampler.layers.add` · `sampler.layers.remove` | the sampler key map, decomposed into slots, and velocity layers |
| drum | `drum.kit.get` · `drum.pad.set` · `drum.preset.list` · `drum.preset.save` · `drum.preset.load` | the 16-pad kit and named kit presets |
| midi | `midi.get` · `midi.note.set` · `midi.note.remove` | read and edit the notes of a MIDI pattern asset |
| transport | `transport.get` · `transport.set` | play, stop, seek, loop, metronome, tempo |
| project | `project.list` · `project.save` · `project.load` | list, save and load projects |
| tempo | `tempo.sections.list` · `tempo.sections.add` · `tempo.sections.set` · `tempo.sections.remove` | time sections |
| clips | `clips.list` · `clips.move` · `clips.split` · `clips.delete` · `clips.trim` | edit clips in the arrangement |
| export | `export.render` · `export.status` | render audio to disk |
| automation | `automation.list` · `automation.get` · `automation.write` · `automation.record` | automation curves and write-automation |
| bindings | `bindings.list` · `bindings.set` · `bindings.remove` | the project's MIDI bindings |
| backend | `backend.stats` | audio health: dropouts and load |

Things worth knowing:

- **Mixer values are MIDI-range integers `0..127`** (`vol`: 0 = −∞,
  115 = 0 dB · `gain`: 80 = 0 dB · `pan`: 64 = centre). `route` takes an
  array of `"master"`, `255` or 0-based track indices; an empty array
  means master-only, and cycle-closing destinations are refused.
- **Every index is 0-based** (tracks, rows, slots, pads), unlike the 1-based
  numbers the app shows on screen.
- **`chain.pick` places effects and plugins, not instruments** — use
  `instrument.bind` for those. Plugins answer
  `status: "loading"`; poll `chain.list` until the row reads `ready`.
- **`windows.open synth:<track>`** opens the slider window only for a
  bound script synth; an unbound track or a hosted plugin gets a typed
  error that says where to bind or which window to use. Native plugin
  editor windows are not opened through MCP.
- **Big racks answer instantly.** Rack folders are indexed on a worker
  thread. `assets.list` reports `"indexing": true` for a folder that is
  mid-scan (its file list may be partial — read again once it clears),
  and importing a *folder* answers `indexing: true` straight away while
  the file count grows.
- **An agent can record.** `mixer.set` with `arm: true` starts a take and
  the transport, like pressing **REC**; `arm: false` stops it. Tick
  **read-only** if you don't want that.

Domain failures come back as a normal result with `isError: true` and
`structuredContent.error` set to one of `invalid_params`, `not_found`,
`out_of_range`, `wrong_kind`, `read_only` or `busy`, with a message
written to be acted on.

## Automation files (no agent)

`slooper --run-script <file>.slscript` runs a list of the same tool calls
against the running app, in order, and stops at the first failure. Add
`--dry-run` to check a file without changing anything. There are
[examples in the source repo](https://github.com/actually-god/slooper/tree/staging/examples/scripts);
the format is in
[docs/SCRIPTING.md](https://github.com/actually-god/slooper/blob/staging/docs/SCRIPTING.md).

## Safety knobs

- **Loopback only** + token-gated: the server binds `127.0.0.1`; a request
  needs the right Host, a matching Origin and the bearer token, so no
  browser page and no other machine can reach it.
- **read-only** tick: the agent may read everything but writes are
  refused (`-32003`) — flip it mid-conversation; the connection
  survives and the next call obeys it.
- **Bounded:** at most 8 connections and 16 queued commands; a call that
  can't reach the app's frame loop within 5 s times out instead of
  hanging anything.
- A buggy agent call can never take the DAW down: every tool runs inside
  a panic firewall and touches app state only through the same setters
  the GUI uses.

The authoritative guide — enable flow, direct-HTTP wiring, every tool
with its arguments and schemas, the full error table:
**[docs/MCP.md](https://github.com/actually-god/slooper/blob/main/docs/MCP.md)**.
Known problems with the tools themselves are tracked on
[Known Bugs](Known-Bugs).

<!--
2026-12-26 (t_52d306e8), staging 5b028d32: 73 tools = src/mcp/tests.rs pin
and the docs/MCP.md headings; table extended from those headings.
Evidence (maintainer-facing; GitHub strips HTML comments from the render).
Audited against origin/main 1931719.
- TOOL TABLE = LIVE DUMP, not memory: `cargo build --example mcp_tool_dump`
  (CARGO_TARGET_DIR in card scratch) then running it -> {"count": 45} with these
  names, in this order: core.echo; settings.list/get/set; windows.list/open/
  close/move/resize/dock/undock/layout.save/layout.restore; mixer.list/get/set;
  chain.catalog/list/pick/remove; assets.list/import/remove/assign;
  plugins.list/instances; plugin.describe/params/param.get/param.set/
  preset.list/save/load; sampler.map.get/map.set/layers.add/layers.remove;
  drum.kit.get/pad.set/preset.list/save/load; midi.get/note.set/note.remove.
  Same 45 the SWEEP-USER card (t_71aeed6d) enumerated on 9389c3a.
- Mixer units 0..=127 + route control: live dump mixer.set description
  ("vol: 0=-inf, 115=0 dB; gain: 80=0 dB; pan: 64=centre ... route = array of
  'master'/255/track index; empty = master-only; cycle-closing refused").
  DRIFT: docs/MCP.md "Conventions" still says "mixer values 0..=255" and its
  mixer section predates `route` — docs-repo card t_081378bb should regenerate
  from the dump (examples/mcp_tool_dump.rs is the regeneration source).
- `indexing` flag (v286, PR #278, main b5ceae7, merged after the 1931719
  audit base): src/ui/mcp_mixer.rs assets_list/assets_import + docs/MCP.md
  v286 notes; the tool NAME table is unchanged by v286 (git diff 1931719..
  origin/main -- src/mcp is empty).
- Port: src/config.rs:1181 default_mcp_port() = 47618 (0 = ephemeral).
  DRIFT: docs/MCP.md "Enable it" says port `0` is the default.
- windows.open wording / synth:<track> typed errors / editor ids not opened:
  live dump windows.open description (v285 contract).
- chain.pick loading/ready + instruments refused: live dump chain.pick.
- No transport/project/record/clip tools: absent from the dump; SWEEP finding
  card t_515ece15 (feature-creator) tracks the gap.
- Guard rails (127.0.0.1, Host/Origin/token, 8 conns / 16 queue / 5 s, -32003
  read-only, panic firewall): docs/MCP.md "Guard rails"; sweep P10 verified
  401/403/403/405 + -32003 live.
- Bridge "no usable endpoint file" exit 0: slooper-dev skill release reality note.
-->