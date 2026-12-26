slooper's own bundled effects and synths are **plain Rust files** that
the app compiles with `rustc` on first load and hot-rescans on demand.
Your plugins use the *same* ABI, the same folder, the same toolchain —
the 23-file suite in
[`effects/`](https://github.com/actually-god/slooper/tree/main/effects)
and the nine synths in
[`synths/`](https://github.com/actually-god/slooper/tree/main/synths) are
the working reference library.

You need **rustc installed** to run *any* script — the bundled ones
included — so a machine without Rust has no scripted effects or synths
(hosted VST/CLAP plugins still work). On Windows, `rustc` also needs the
MSVC Build Tools to link; see [Install](Install).

## Effect scripts

1. Open your effects folder (Linux `~/.local/share/slooper/effects`,
   Windows `%LOCALAPPDATA%\slooper\effects` — path shown in settings).
2. Copy `template.rs` → `myfuzz.rs`. The folder also holds
   `effect_api.rs`, the ABI contract your script `include!`s — it's
   written there for you and kept current by the app. `template.rs` is a
   small v1 tremolo: a starting point, not the finished shape (see the
   ladder below).
3. Implement the entry points and the description block:

   ```rust
   include!("effect_api.rs");
   extern "C" fn create(sample_rate: f64) -> *mut c_void { … }
   extern "C" fn process(state: *mut c_void, input: f32, params: *const f32) -> f32 { … }
   extern "C" fn destroy(state: *mut c_void) { … }
   // a static DESC: name, author, description, up to 32 params, the three fns
   #[no_mangle] pub extern "C" fn slooper_effect_info() -> *const EffectInfoV1 { &DESC }
   ```

4. **Rescan** (in the chain window's effects-folder row) — it appears in
   **+ effect**.
   Compile errors show up in the chain window, verbatim. You can also
   dry-run in the folder: `rustc --edition 2021 --crate-type cdylib
   myfuzz.rs`.

Your file is scanned as a *different name* from the bundled ones.
Bundled copies are re-seeded in place when they drift from the shipped
version (the previous copy is kept as `<name>.rs.bak`), so edit a copy
under your own name, never the stock file.

### The effect ABI ladder

An effect exports one entry point per generation; the host tries the
newest first and falls back, so **older scripts keep working untouched**.
Each generation is a strict superset of the one before.

| Export | Adds | Use it when |
| --- | --- | --- |
| `slooper_effect_info` (**v1**) | `process(in) -> out` on the summed mono sample | genuinely mono-safe processing (static EQ, simple dynamics) |
| `…_v2` | a per-sample **sidechain key** argument, `process_sc` | the effect should react to another track (ducking, vocoder) — the key is the slot's listen row |
| `…_v3` | a **stereo** step, `process_st(l, r) -> (l, r)` | time-based / modulated / spatial effects — nearly always what you want |
| `…_v4` | **transport sync** (`set_sync` once per audio block with bpm, bar length and song position) and a **parameter-metadata table** (`ParamMetaV1`: unit, integer step, enum labels) | any new effect — the sliders window then shows real units, steppers and dropdown pickers, and tempo-synced scripts stay sample-exact |

All 23 bundled effects ship v4 — copy any of them as the working example.
Units are named constants in `effect_api.rs` (Hz, ms, dB, percent,
times, semitones, beats, samples, seconds). Declare a step only where
`process()` quantizes to integers, and enum labels only where it truly
quantizes — the metadata changes how the auto window *looks*, it does not
create the quantization. In v4, `process_sc`/`process_st` may be null
(the documented mono fallback) but must never be a stub that fakes the
capability.

The host **enforces** stereo honesty on v3+ effects: yours must ring on a
one-sample tap test into the expected lane (ping-pong or per-side), and
identical L/R input must produce bit-identical L/R output (no fake
stereo, no downmix level shift). CI runs those pins on the bundled suite;
the same rules are your test oracle — see
[EFFECT-SUITE.md § The protocol](https://github.com/actually-god/slooper/blob/main/docs/EFFECT-SUITE.md).

### Hard rules for the realtime path

- `process()` runs in the **realtime audio callback**: keep it
  allocation-free and non-blocking — no locks, no I/O, no `sleep`.
- Parameters arrive as a `params` array every call (up to **32**,
  pre-clamped to your declared ranges); read them, don't chase them.
- Anything computed from *knobs* or the sample rate is a **coefficient**:
  cache it and recompute only when the knob moves (or once in `create`) —
  don't run an `exp`/`sin`/divide per sample. Signal-derived values stay
  per-sample.
- Compiled `--edition 2021 --crate-type cdylib`; std only, no crates.
- Presets are automatic: any user preset is a flat JSON
  `{plugin}-{name}.json` in `user presets/`, labels exactly matching
  your parameter labels, values in your native units.

### A display above the automatic sliders

To keep the automatic controls and add a plot, export
`slooper_effect_viz` instead of a full GUI. It uses the same table and
callbacks, and slooper draws it between the preset row and the sliders.
Sixteen bundled effects do this; **Compressor** and **Delay** are good
examples. The `level_history` module in `effect_api.rs` keeps three seconds
of input, output, key and gain-reduction levels for you. If a script exports
both symbols, only `slooper_effect_gui` is used.

This export, and everything marked *new* below, needs v0.25.0.

### Custom GUIs (effects only)

To provide a custom editor, export the optional `slooper_effect_gui`
symbol. If the export is absent or its `create` callback returns null,
slooper uses the automatic parameter editor. The scripted GUI is
**immediate mode**: the host calls your `draw` once per frame with a small
vocabulary of drawing and interaction calls; when the user changes
something you push values with `set_param(k, v)` — the same params
`process` reads — and the audio follows. Allocation is fine in GUI code,
but the audio state belongs to the audio thread: read it only through
atomics you placed in it. *New:* `gui_wheel` reads the mouse wheel over your
canvas; call `gui_use_wheel` when you act on it so the window doesn't scroll.

Six bundled effects are examples of working scripted editors: **Parametric
EQ** (draggable log-axis curve with a live spectrum), **Wave Shaper**
(curve editor), **Auto Pan**, **pitch shifter**, **Echo + Reverb**, and
**stereo spread**. The other effects use the automatic editor.
Script **synths** have no custom GUI hook: their parameters get the
automatic sliders window.

## Synth scripts

Same pattern with `synths/synth_api.rs` (Linux
`~/.local/share/slooper/synths`, Windows `%LOCALAPPDATA%\slooper\synths`):
a description (up to **16** parameters), `create(sample_rate, host)` /
`destroy`, `note_on` / `note_off` / `all_off`, `cc`, `press`, and a
`process(out, n, params)` that appends `n` mono samples. Notes arrive
sample-accurately batched immediately before the `process` call covering
them, so you can start a voice directly in `note_on`. The nine bundled
scripts (`piano`, `drums`, `pad`, `tri_osc`, `fm`, `pluck`, `granular`,
`additive`, `sampler`) are the references; your synth appears in every
track's ♪ picker after a rescan (⟳). A file whose line 2 carries
`slooper-synth-version: N` is marked as one of ours and kept current by
the app; give your own files a different name and no stamp.

Expression is **opt-in** through a cumulative companion table, like the
effect ladder:

| Export | Adds |
| --- | --- |
| *(none)* | v1: notes, cc, channel pressure |
| `slooper_synth_info_v2` `{abi, bend}` | `bend(s, ch, st)` — channel **pitch bend in semitones** (a full deflection is ±12). This is how drawn pitch curves and the wheel reach your voices: multiply a live voice's pitch by 2^(st/12). Delay-loop models (plucked strings) may apply the bend at note start instead. (Drawn **glides** are per-note curves on the [piano roll](Piano-Roll-and-MIDI) now; they arrive here as `bend`.) |
| `slooper_synth_info_v3` `{abi, bend, poly_at}` | `poly_at(s, ch, note, val)` — **per-note aftertouch** per voice (raw MIDI byte 0..=127 — your script owns the curve; `0` means *pressure released*, not silence) |

A v3 script exports only the v3 table. Scripts that export nothing load
and behave exactly as before.

The **host table** passed to `create` lets a synth ask the app for things
only it knows: `load_asset` (a rack sample, for samplers), the sampler's
key map, loop, trim and crossfade data, and **`tune_key`** — the exact
pitch of a key in the current [EDO tuning](Tuning-and-Pitch). Call
`slooper_vnote(note)` (it wraps `tune_key`) instead of assuming 12-tone
equal temperament and your synth plays microtonal for free. *New:*
`load_env` returns a recording's envelope, and `slooper_a4_hz()` gives the
A4 reference to use in place of a fixed 440. The table
only ever grows at the tail, so older scripts keep working.

## Where to go deeper

- the contract sources (the exact files your script `include!`s, kept
  current by the app):
  [`effects/effect_api.rs`](https://github.com/actually-god/slooper/blob/staging/effects/effect_api.rs),
  [`synths/synth_api.rs`](https://github.com/actually-god/slooper/blob/staging/synths/synth_api.rs)
- the suite protocol essay:
  [docs/EFFECT-SUITE.md](https://github.com/actually-god/slooper/blob/main/docs/EFFECT-SUITE.md)
- hosted-plugin and synth-hosting internals:
  [docs/PLUGINS.md](https://github.com/actually-god/slooper/blob/main/docs/PLUGINS.md)
- the ABI version + "never dlclosed" safety rules and more invariants:
  [docs/AGENT-GUIDE.md](https://github.com/actually-god/slooper/blob/main/docs/AGENT-GUIDE.md)

<!--
Evidence (maintainer-facing; GitHub strips HTML comments from the render).
2026-12-26 (t_52d306e8), staging 5b028d32: 16 slooper_effect_viz exports, 6
slooper_effect_gui exports, gui_wheel/gui_use_wheel effect_api.rs:510-522,
level_history :848, load_env/a4_hz synth_api.rs:220-233; none are on
origin/main (v0.24.0). Rescan button src/ui.rs:48550.
Audited against origin/main 1931719.
- Effect ladder v1..v4 + exports + prefix-compatible structs:
  effects/effect_api.rs:87 SLOOPER_EFFECT_ABI=1, :167 V2 (process_sc), V3
  (process_st), :256-345 V4 (set_sync/SyncInfoV1, param_meta/ParamMetaV1 with
  unit/flags/step/labels/n_labels, process_sc/process_st Option<> nullable,
  "MUST NOT hand in a stub"); loader order v4->v3->v2->v1: effect_api.rs v4
  comment + src/fx.rs ENTRY..ENTRY_V4 (:~140-150). 32 params: effect_api.rs:93
  SLOOPER_MAX_PARAMS. Unit constants SLOOPER_UNIT_* :313-322.
- All 23 bundled effects export v4: comment-stripped grep of
  `fn slooper_effect_info_v4` over effects/*.rs = 23 files; template.rs and
  effect_api.rs excluded. template.rs = v1 "Template Tremolo" (slooper_effect_info
  only).
- Scripted GUI roster audited separately against staging
  8acf8a68a9afbfaa23de07b3ab30032e318d8a19 (pre-v998, PR #664).
  Seven bundled scripts export `slooper_effect_gui` on this revision:
  autopan, convolver, parametric_eq, pitchshft, space_echo, spread, waveshaper.
  Verified in Linux ELF and Windows PE builds. Only six create a scripted
  editor: Convolver's `gui_create` returns null (verified with all seven
  constructors on Linux), so `src/fxgui.rs::FxEditor::new` uses the automatic
  parameter editor. The other six constructors return non-null.
- GUI contract (immediate mode, set_param, atomics): effect_api.rs:403-444;
  SLOOPER_EFFECT_GUI_ABI = 1 :444. Synths have NO gui hook: synths/synth_api.rs
  contains no 'gui' (grep -c = 0); synth sliders window = src/ui.rs:19750.
- Synth entry points + 16 params: synths/synth_api.rs:70-71
  SLOOPER_MAX_SYNTH_PARAMS = 16, header comment lines 12-35; bend v2 :265-298
  (+-12 st, Karplus-Strong applies at trigger), poly_at v3 :303-334;
  version-stamp line 2 marker: synths/pad.rs:2 + slooper-dev seeding rules
  (stamp marks ours; staleness = content diff).
- Host table: synths/synth_api.rs: load_asset, load_map :126, tune_key :134,
  load_loop :151, load_trim :169, load_loop_xf :188, load_xf :203;
  slooper_vnote = slooper_tune_key + 69 (:~215-235). "append-only" :95-100.
- rustc rule: src/fx.rs rejects every effect when rustc is absent
  (slooper-dev release-build.md "Is it precompiled?"); Windows MSVC Build Tools
  need: wiki/Install.md:54-56.
- Compile flags: effects `rustc --edition 2021 --crate-type cdylib`
  (effect_api.rs:78-79); synths add `-C opt-level=2` (synth_api.rs:16).
- The old page's "GLIDE-lane bends" wording removed: the glide lane is retired
  (docs/SAMPLER-PITCH.md "Retire"); `bend` is the ABI name.
-->