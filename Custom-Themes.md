slooper's look is **built in** — the compiled-in UI is the default and stays
byte-identical unless you pick a theme. A **theme** is one data file,
`<id>.theme.jsonc`, in your themes folder. It restyles the app (chrome colors,
egui surfaces, spacing, rounding, text scale) and **folds** secondary chrome
away — it never deletes a control and never runs code.

The full author guide lives in the repo:
**[docs/THEMING.md](https://github.com/actually-god/slooper/blob/staging/docs/THEMING.md)**
(token/surface reference, the expression language, the error catalogue, a
cookbook). This page is the short version: where themes live, how to pick one,
and the five-minute loop.

## Where themes live

| OS | themes folder |
| --- | --- |
| Linux | `~/.local/share/slooper/themes` (honours `$XDG_DATA_HOME`) |
| Windows | `%LOCALAPPDATA%\slooper\themes` |

First run creates it, seeded with three files:

- `theme_schema.jsonc` — **the contract**: every token and surface with its
  built-in default, range, contrast-floor pair and an `// example:` line. The
  app rewrites it whenever it goes stale, so it is always current.
- `hello.theme.jsonc` — the worked example to copy.
- `minimal.theme.jsonc` — a **reference copy** of the bundled `minimal` theme.
  `minimal` always loads from the copy embedded in the binary; editing the disk
  copy changes nothing (copy it to your own id to build on it).

`SLOOPER_THEMES_DIR=<dir>` overrides the folder; `SLOOPER_DATA_DIR=<dir>` moves
the whole app-data folder with it.

## Picking a theme

- **Settings ▸ GUI** (type `theme` in the settings filter): the **ui theme**
  combo lists `built-in` plus every discovered id, beside a **reload** button
  that rescans the folder. If a theme file has a problem, the status line shows
  `file:line:col: message`.
- **Ctrl+K**: `ui theme: <id>`, `ui theme: built-in`, `reload themes`.
- **MCP**: `settings.set {"name":"ui_theme","value":"<id>"}` — live, no
  restart; `settings.list` shows the current `choices`. `builtin` restores the
  compiled-in look.

The legacy **theme** row (light / dark) still means the *built-in variant* and
is never overwritten by a theme: while a theme is active its `base` fixes the
variant (the combo shows it disabled), and deselecting the theme gives you your
own choice back.

## The five-minute loop

1. Copy `hello.theme.jsonc` to `<your-id>.theme.jsonc` — the id is
   `[a-z0-9_-]`, 1–32 chars; `builtin`, `dark`, `light`, `default`,
   `minimal` and `analog` are reserved.
2. Change a few lines. Everything is optional except `"slooper-theme": 1`;
   whatever you omit inherits the built-in value, so a valid theme can be one
   line.
3. **reload** (Settings ▸ GUI, or `Ctrl+K` → `reload themes`) — a *new* file is
   never picked up on its own.
4. Pick it in the **ui theme** combo.

The status line answers `reload themes` with one line: `themes: 3 found`, or
`themes: 2 valid, 1 rejected — <first error>`.

```jsonc
{
  "slooper-theme": 1,          // REQUIRED — the ABI major
  "name": "My theme",          // picker label
  "base": "dark",              // "dark" | "light"
  "vars": { "bg": "#14161a", "fg": "#e4e6eb", "hi": "#ffb86b" },
  "chrome": { "accent": "$hi", "text": "$fg" },
  "visuals": { "panel_fill": "$bg", "window_fill": "$bg" },
  "surfaces": { "hints.inline": false },
  "suggest": { "windows": { "show_binds": false } }
}
```

Values are hex colors, numbers, booleans, `[x, y]` pairs, listed strings, or
expressions: `"$name"` (a `vars` entry) or `"=expr"` — `mix`, `lighten`,
`darken`, `alpha`, `rgb`, `rgba`, `min`, `max`, `clamp`, `contrast`,
`ensure_contrast`.

## What a theme may NOT do

- **Hide a control's only path.** `surfaces` folds secondary chrome (version
  line, I/O suffix, inline hints, the mixer strip counter, the piano roll's
  zoom buttons, the plugin editor's preset caption, the top-bar fold tier);
  every fold keeps an alternate path, named in the contract. The transport,
  status, xrun counter, auto-miss indicator and mixer rows/master are
  **protected** — a theme asking for them gets `… is protected`.
- **Move your windows.** `suggest.windows` is a starting point only: Settings
  ▸ GUI shows an **apply theme windows** button and nothing moves until you
  click it.
- **Recolor your material.** Clip, note and lane colors, the grid and the
  script canvas keep their fixed studio palette (they encode meaning). The
  master spectrum and meters can be recolored through the `data` tokens. Fonts are scale-only (0.9×–1.05×).
- **Run code, or read anything else.** No includes, no `extends`, no layout
  takeover — the resolver reads the one file it was handed, size-capped, under
  a panic guard, with work budgets (256 KiB, 512 vars, 4096 expression nodes,
  depth 16).

## When a theme goes wrong

Every message has one shape — `theme "<id>": <file>:<line>:<col>: <message>` —
and only two severities:

- **Error** → the whole theme is rejected, the built-in look stays active
  (syntax, missing/bad `"slooper-theme"`, bad `base`, a var cycle, an exceeded
  budget, a reserved/duplicate/invalid id, a file that is too large or not
  UTF-8).
- **Warning** → that one token is rejected and inherits the built-in value;
  the theme still loads (unknown key, wrong type, out-of-range value, a text
  tone below the **3:1 contrast floor**, a protected surface).

A theme that breaks while active never bricks the app: the built-in look takes
over, the status line says `theme "<id>" unavailable — using built-in — <error>`,
and your selection is kept, so fixing the file recovers on the next reload.
The **active** theme's own file hot-reloads (checked at most once a second —
save in your editor, alt-tab back, it changed). Last resort when the UI is
unreadable: start slooper with `SLOOPER_NO_THEME=1` to force the built-in look.

## The bundled `minimal` theme

`minimal` is the shipped example: flat buttons, one accent, calm neutrals,
hairline separators, a 4/8/16-px rhythm, and the secondary chrome folded. Its
declutter ledger — every folded surface and the path that still reaches it —
is [`docs/themes/minimal.md`](https://github.com/actually-god/slooper/blob/staging/docs/themes/minimal.md).
Select it with **ui theme ▸ minimal**; choose **built-in** to go back.

## The bundled `analog` theme

`analog` is the hardware-console look: warm panels, amber lights, knobs and
faders, and patch cables in the mixer. Drag from one track's jack to another
to route audio or add a sidechain. Details:
[`docs/themes/analog.md`](https://github.com/actually-god/slooper/blob/staging/docs/themes/analog.md).

<!-- 2026-12-26 (t_52d306e8), staging 5b028d32: analog added; the Settings
"theme issues" list is retired (v0.24.0+), diagnostics go to the status line.
docs/THEMING.md and docs/themes/ are not on main until v0.25.0, so links use
staging. Evidence: written against origin/staging (theme engine v302/v304/v307,
guide card t_f71d844f). Paths, seed files, Settings rows, echo strings and the
error catalogue were verified by running the release binary in a sandboxed
SLOOPER_CONFIG_DIR/SLOOPER_DATA_DIR (themes seeded by the app itself) and
driving it over MCP: settings.set ui_theme hello/mytheme/builtin, an unknown
id refused, the active file edited live and a broken file falling back with
the "unavailable — using built-in" echo. Error strings were produced by
running the engine's own resolver over deliberately broken files, not typed
from memory. -->