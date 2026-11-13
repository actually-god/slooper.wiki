Building slooper from source is a stable-Rust `cargo build` away. The
same commands run on both platforms; CI runs them (plus the full test
suites) on every push.

## Prerequisites

**Common:** [Rust stable + cargo](https://rustup.rs) (2021 edition),
`git`, and `pkgconf`/`pkg-config`.

**Linux** — JACK headers + pkg-config metadata (any JACK implementation
provides them):

```sh
# Debian / Ubuntu
sudo apt install libjack-jackd2-dev pkg-config     # or libpipewire-0.3-modules + pipewire-jack dev
# Fedora
sudo dnf install jack-audio-connection-kit-devel pkgconf
# Arch / CachyOS
sudo pacman -S jack pkgconf                        # or pipewire-jack
```

Optional at runtime: `rustc` (user effect/synth scripts), `ffmpeg`
(MP3/OGG export). The GUI stack is pure Rust — no GTK/Qt/SDL.

**Windows 10/11** — install:

1. **rustup** with the MSVC toolchain (`x86_64-pc-windows-msvc`),
2. **Visual Studio Build Tools** (Desktop C++ workload — gives the
   linker and `rc.exe` for the embedded icon/version resource).

No JACK, no extra SDK: the shipping Windows build talks WASAPI straight.

## Build & run

```sh
git clone https://github.com/actively-god/slooper   # (actually-god/slooper)
cd slooper
cargo build --release
./target/release/slooper        # Windows: target\release\slooper.exe
```

The release profile enables LTO; the binary is ~15 MB and starts with
the bundled 808 pack and effect suite seeded on first launch.

## Test

```sh
cargo test -- --test-threads=1      # full suite (~640 pins + e2e)
cargo clippy --all-targets          # repo standard: zero warnings
```

Notes that match CI:

- The e2e tests drive a **live audio backend** in real time and
  self-skip when no server is running; serialize them (they share one
  lock on purpose — concurrent e2e runs starve each other).
- CI gates every push with three required checks: the Linux lib suite +
  clippy, the Windows-native suite (MSVC), and a `gnullvm`
  cross-compile check. PRs from forks run all three.
- Debug-profile lib suites on Linux have a known intermittent dlopen
  abort from a third-party interaction — `cargo test --release` is the
  clean reference if you hit it.

## Repository map

| Path | What's in it |
| --- | --- |
| `src/` | the app: engine core (`audio/`), OS shims (`backend.rs`, `audio/jack.rs`, `audio/wasapi.rs`, `paths.rs`), UI (`ui.rs`), hosting (`vsthost.rs`, `claphost.rs`, `vstedit/`) … |
| `effects/` | the 23 bundled effect scripts + template + ABI contract |
| `synths/` | bundled synths (piano, sampler, drums, pad) + synth API |
| `vendor/vst2/` | in-tree patched VST2 crate (see `VENDOR-NOTES.md`) |
| `tests/` | e2e suite + packaging regression test |
| `docs/` | the human docs, the Windows-port ledger, and `AGENT-GUIDE.md` — the machine-readable map (realtime-safety invariants included) |
| `scripts/porting/` | packaging scripts (deb/rpm/floors/smokes) |
| `packaging/` | NSIS installer script for the Windows release |

Read [`docs/AGENT-GUIDE.md`](https://github.com/actually-god/slooper/blob/main/docs/AGENT-GUIDE.md)
before touching audio-path code — it lists the invariants (RT safety,
never-dlclose, backend-seam rules) that the CI pins enforce.

## Contributing

Fork → branch → PR. `main` is protected: the three CI checks must be
green (and stay green) before anything merges. Crash reports, feature
requests, and "this tooltip is wrong" all belong in
[issues](https://github.com/actually-god/slooper/issues). MIT-licensed —
fork freely.
