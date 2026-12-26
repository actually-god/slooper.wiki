Building slooper from source is a stable-Rust `cargo build` away. The same
commands run on both platforms; CI runs them (plus the full test suites) on
every push to `main` or `staging` and every PR.

## Prerequisites

**Common:** [Rust stable + cargo](https://rustup.rs) (2021 edition), `git`,
and `pkgconf`/`pkg-config`.

**Linux** — JACK headers + their pkg-config file (any JACK implementation
provides them):

```sh
# Debian / Ubuntu
sudo apt install libjack-jackd2-dev pkg-config
#   … or the PipeWire-provided JACK API (Provides: libjack-dev):
sudo apt install libpipewire-0.3-dev pkg-config
# Fedora
sudo dnf install jack-audio-connection-kit-devel pkgconf
#   … or: dnf install pipewire-jack-audio-connection-kit-devel pkgconf
# Arch / CachyOS — the package is `jack2` (it `Provides: jack`); there is
# no plain `jack` package. pipewire-jack also ships jack.h + jack.pc.
sudo pacman -S jack2 pkgconf
```

Optional at runtime: `rustc` — needed for **every** effect/synth script, the
bundled suite included (they are compiled on your machine, not shipped
precompiled); `ffmpeg` for MP3/OGG export. The GUI stack is pure Rust
(egui/eframe over glow/winit) — no GTK/Qt/SDL, and GL/X11/Wayland are dlopen'd
at runtime, so a headless box still builds.

**Windows 10/11** — install:

1. **rustup** with the MSVC toolchain (`x86_64-pc-windows-msvc`),
2. **Visual Studio Build Tools** (Desktop C++ workload — gives the linker and
   `rc.exe` for the embedded icon/version resource).

No JACK, no extra SDK: the shipping Windows build talks WASAPI straight. A
native-JACK Windows build only needs `libjack64.dll` discoverable at runtime.

## Build & run

```sh
git clone https://github.com/actually-god/slooper
cd slooper
cargo build --release
./target/release/slooper        # Windows: target\release\slooper.exe
```

The release profile enables LTO and strips symbols; the binary is **~26 MB**
(the unwind tables are load-bearing — `panic = "unwind"` since v42, never
`abort`, because the plugin firewall catches C++ throws through Rust frames).
First launch seeds the bundled 808 pack, effect scripts and synth scripts and
compiles the scripts with `rustc`.

To get the menu entry and icon too (system-wide install):

```sh
sudo install -Dm755 target/release/slooper /usr/bin/slooper
sudo install -Dm644 slooper.desktop /usr/share/applications/slooper.desktop
sudo cp -r assets/icons/hicolor /usr/share/icons/
```

## Test

Use the two tiered gates rather than a raw `cargo test`:

```sh
scripts/test-quick.sh     # dev loop, several minutes: fast lib tests + clippy for both OSes
scripts/test-full.sh      # release gate: fast + the slow tier in an isolated process
                          # + live-JACK e2e + doctests + clippy-zero
```

`cargo clippy --all-targets` must print **zero** warnings (lib, bin, examples,
tests) — that is the repo standard, and a grep of only `^error` will lie to
you. The suite is ~4,000 test functions; `.cargo/config.toml` pins
`RUST_TEST_THREADS=1` because the tests swap process environment, so never
pass `--test-threads>1` to a direct test-binary run.

Notes that match CI:

- The e2e tests drive a **live audio backend** in real time and self-skip when
  no server is running; they share one lock on purpose — concurrent e2e runs
  starve each other.
- Debug-profile lib suites on Linux have a known intermittent dlopen abort
  from a third-party interaction; the tiered scripts build a `citest` profile
  (release codegen, no LTO) for exactly this reason. If you hit it, use the
  scripts or `--profile citest` / `--release` rather than debugging it.
- The repo is deliberately **not** rustfmt-formatted: never run `cargo fmt`.
- CI gates every push with three required checks — `Linux (lib suite +
  clippy)`, `Cross-check (x86_64-pc-windows-gnullvm)` and `Windows (MSVC build
  + port pins)`. The Windows-native run is the parity arbiter: code that only
  ever compiled on Linux fails there, so keep every change correct on both
  OSes (paths through `crate::paths`, no Unix-only env/dialog assumptions).

## Repository map

| Path | What's in it |
| --- | --- |
| `src/` | the app: engine core (`audio/`), OS shims (`backend.rs`, `audio/jack.rs`, `audio/wasapi.rs`, `paths.rs`), UI (`ui.rs`, `ui/`), plugin hosting (`vsthost.rs`, `claphost.rs`, `vstedit/`), scripts (`fx.rs`, `synth.rs`, `scriptbuild.rs`, `effects`/`synths` seeds), tuning (`tune.rs`), crossfade curves (`xfcurve.rs`), MCP server (`mcp/`), crash story (`crash.rs`) |
| `effects/` | the 23 bundled effect scripts + `template.rs` + the ABI contract (`effect_api.rs`) |
| `synths/` | the nine bundled synth scripts (piano, sampler, drums, pad, fm, additive, pluck, granular, tri-osc) + `synth_api.rs` |
| `samples/` | the bundled TR-808 pack + its `CREDITS.md` provenance |
| `vendor/` | in-tree patched/extra crates: `vst2/` (see `VENDOR-NOTES.md`), `vst3-host/`, `clap-headers/`, `winit/` |
| `tests/` | e2e suite + packaging regression test |
| `examples/` | probe/audit binaries — `mcp_tool_dump` prints the live MCP tool table |
| `scripts/` | `test-quick.sh`, `test-full.sh`, `porting/` (deb/rpm packaging, distro smoke tests, test fixtures) |
| `themes/` | the bundled themes (`minimal`, `analog`, `hello`) and `theme_schema.jsonc` |
| `assets/` | icons, the loading animation and the 24-EDO notation font |
| `packaging/` | `slooper.nsi` — the NSIS installer script for the Windows release |
| `docs/` | the human docs (`USAGE`, `INSTALL`, `PLUGINS`, `EFFECT-SUITE`, `MIXER-ROUTING`, `SIDECHAIN`, `SAMPLER-PITCH`, `SAMPLER-XFADE`, `MCP`, `LATENCY`), the Windows-port ledger, and `AGENT-GUIDE.md` — the machine-readable map (realtime-safety invariants included) |

Read [`docs/AGENT-GUIDE.md`](https://github.com/actually-god/slooper/blob/main/docs/AGENT-GUIDE.md)
before touching audio-path code — it lists the invariants (RT safety,
never-dlclose, backend-seam rules) that the CI pins enforce.

## Contributing

Fork → branch from `staging` → PR into `staging` (the default branch; `main`
holds the latest release). Both are protected: the three CI checks must be green
(and stay green) before anything merges. Docs-only PRs run the same CI (they
just carry no pins). Crash reports, feature requests, and "this tooltip is
wrong" all belong in [issues](https://github.com/actually-god/slooper/issues).
MIT-licensed — fork freely.

<!-- 2026-12-26 (t_52d306e8), staging 5b028d32: branches ci.yml:35; default
     branch staging; release build 26,112,576 B; 4,048 #[test]; icon path =
     docs/INSTALL.md:144; scripts/ and themes/ from the tree.
     verification notes: origin/main adfaf90, 2026-12-08. Package names
     verified live: `pacman -Si jack` -> not found, `pacman -Si jack2` ->
     `Provides: jack libjack.so=0-64 …`, `pacman -Ql pipewire-jack` ->
     /usr/include/jack/jack.h + /usr/lib/pkgconfig/jack.pc; debian:12
     container apt-cache -> libjack-jackd2-dev, libpipewire-0.3-dev
     (`Provides: libjack-dev, libjack-dev-session, libjack0.100.0-dev`),
     pkg-config; fedora:40 container dnf repoquery ->
     jack-audio-connection-kit-devel,
     pipewire-jack-audio-connection-kit-devel. Binary size: v0.24.0 release
     asset's usr/bin/slooper = 22,335,152 B; a main-build release = 23,166,432
     B. Test-function count: 2044 `#[test]` in src+tests on origin/main.
     RUST_TEST_THREADS=1: .cargo/config.toml. CI check names:
     .github/workflows/ci.yml (`Linux (lib suite + clippy)`, `Cross-check
     (x86_64-pc-windows-gnullvm)`, `Windows (MSVC build + port pins)`).
     Tiered gates: scripts/test-quick.sh + scripts/test-full.sh headers.
     panic=unwind rationale: Cargo.toml [profile.release] comment (v42).
     Repo map: directory listing of origin/main; nine bundled synths =
     src/synth.rs:35 BUNDLED; 23 effects = src/fx.rs:114 EXAMPLES. -->