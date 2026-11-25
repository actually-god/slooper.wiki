Hook Claude Desktop, Cline or any MCP-capable agent into slooper and let
it build tracks, set levels and edit notes while you talk. Open
**Settings → AUTOMATION** (type `mcp` in the search) and tick **MCP
server** — slooper starts a small server that is only reachable from
**this machine**, and writes its port plus a secret token to
`mcp-endpoint.json` in your data folder (`~/.local/share/slooper/` on
Linux, `%LOCALAPPDATA%\slooper\` on Windows). The server listens on port
**47618** by default; set the **port** setting to `0` and slooper picks
a free one — whichever port is actually in use is always the one written
to `mcp-endpoint.json`. Nothing listens until you
tick it; untick and every socket closes.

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
never goes into a config file. Start slooper with MCP enabled first.

## What you can ask for

The agent drives this **running** session through one tool per verb,
grouped by domain: settings, subwindow arrangement, mixer levels and
gates, FX chains, importing/assigning rack assets, plugin params, the
sampler key map, drum kits, and piano-roll notes. It reads first, then
writes — and every write comes back with the state the app actually has
after the change, so "done" means done.

## Safety knobs

- **Loopback only** + token-gated: no browser page and no other machine
  can reach it.
- **read-only** tick: the agent may read everything but writes are
  refused — flip it mid-conversation; the connection survives.
- A buggy agent call can never take the DAW down: calls run inside a
  firewall with hard bounds and time-outs.

The authoritative guide — enable flow details, direct-HTTP wiring, every
tool with its arguments and schemas, the full error table:
**[docs/MCP.md](https://github.com/actually-god/slooper/blob/main/docs/MCP.md)**.
