slooper's own bundled effects and synths are **plain Rust files** that
the app compiles with `rustc` on first load and hot-rescans on demand.
Your plugins use the *same* ABI, the same folder, the same toolchain —
the 23-file suite in
[`effects/`](https://github.com/actually-god/slooper/tree/main/effects)
is the working reference library.

You need **rustup/rustc installed** to author scripts (and to run them
on a machine; without rustc, everything else still works).

## Effect scripts

1. Open your effects folder (Linux `~/.local/share/slooper/effects`,
   Windows `%LOCALAPPDATA%\slooper\effects` — path shown in settings).
2. Copy `template.rs` → `myfuzz.rs`. The folder also holds
   `effect_api.rs`, the ABI contract your script `include!`s — it's
   written there for you and kept current by the app.
3. Implement the entry points and the description block:

   ```rust
   #[no_mangle] pub extern "C" fn myfuzz_create(sample_rate: f32) -> *mut c_void { … }
   #[no_mangle] pub extern "C" fn myfuzz_process(inst: *mut c_void, input: f32) -> f32 { … }
   #[no_mangle] pub extern "C" fn myfuzz_destroy(inst: *mut c_void) { … }
   // description: name (required), up to 32 parameters, optional GUI hook
   ```

4. **Rescan effects** (chain window) — it appears in **+ effect**.
   Compile errors show up in the chain window, verbatim.

### The three ABI generations

| ABI | Signature | Use it when |
| --- | --- | --- |
| **v1** | `process(in) -> out` on the summed mono sample | genuinely mono-safe processing (dynamics, static EQ…) |
| **v2** | adds a `sc: f32` sidechain **key** per sample | anything that should react to another track (ducking, vocoder…) |
| **v3** | adds `process_stereo(l, r) -> (l, r)` | time-based / modulated / spatial effects — nearly always what you want |
| **v4** | adds a **parameter-metadata table** (`ParamMetaV1`: units, integer steps, enum labels) beside a v3-style entry set | any new effect — the sliders window then shows real units, steppers and dropdown pickers automatically |

All 23 bundled effects ship v4 metadata tables — copy any of them as
the working example (units are named constants in `effect_api.rs`:
Hz / ms / dB / PERCENT / TIMES / SEMITONES / SECONDS / SAMPLES /
BEATS; declare steps only where `process()` truncates to integers,
and enum labels only where it truly quantizes).

The host **enforces** v3 honesty: your effect must ring on a one-sample
tap test into the expected lane (ping-pong or per-side), and identical
L/R input must produce bit-identical L/R output (no fake stereo, no
downmix level shift). CI runs those pins on the bundled suite; the same
rules are your test oracle — see
[EFFECT-SUITE.md § The protocol](https://github.com/actually-god/slooper/blob/main/docs/EFFECT-SUITE.md).

### Hard rules for the realtime path

- `process()` runs in the **realtime audio callback**: keep it
  allocation-free and non-blocking — no locks, no I/O, no `sleep`.
- Parameters arrive as `set_param` calls; read them, don't chase them.
- Compiled `--edition 2021 --crate-type cdylib`; std only, no crates.
- Presets are automatic: any user preset is a flat JSON
  `{plugin}-{name}.json` in `user presets/`, labels exactly matching
  your parameter labels, values in your native units.

### Custom GUIs (optional)

The description block can point at a scripted GUI entry — the bundled
Parametric EQ (draggable log-axis curve + live spectrum) and Wave Shaper
(nine-point curve editor) are v3 scripts **with** custom GUIs; read
their files as examples.

## Synth scripts

Same pattern, `synths/synth_api.rs` instead
(`~/.local/share/slooper/synths`): a description + note-on/off +
per-sample rendering, with the host's preset/param machinery.
`piano.rs` (a real multisample instrument), `sampler.rs` (with the key
map), `drums.rs` and `pad.rs` ship in the folder as references.
Your synth appears in every track's ♪ picker after a rescan (⟳).

Expression is **opt-in** through a cumulative companion table, like the
effect ladder: export `slooper_synth_info_v2` `{abi, bend}` to receive
GLIDE-lane bends (a full deflection is ±12 semitones, held notes track
the line), and `slooper_synth_info_v3` `{abi, bend, poly_at}` to also
receive per-note aftertouch per voice (raw MIDI byte 0..=127 — your
script owns the curve). Scripts that export nothing load and behave
exactly as before.

## Where to go deeper

- the contract sources (the exact files your script `include!`s, kept
  current by the app):
  [`effects/effect_api.rs`](https://github.com/actually-god/slooper/blob/main/effects/effect_api.rs),
  [`synths/synth_api.rs`](https://github.com/actually-god/slooper/blob/main/synths/synth_api.rs)
- the suite protocol essay:
  [docs/EFFECT-SUITE.md](https://github.com/actually-god/slooper/blob/main/docs/EFFECT-SUITE.md)
- synth hosting internals:
  [docs/PLUGINS.md](https://github.com/actually-god/slooper/blob/main/docs/PLUGINS.md)
- the ABI version + "never dlclosed" safety rules and more invariants:
  [docs/AGENT-GUIDE.md](https://github.com/actually-god/slooper/blob/main/docs/AGENT-GUIDE.md)
