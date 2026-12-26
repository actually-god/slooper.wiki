slooper runs on **Linux** (x86_64) and **Windows 10/11** (x86_64). Pick your
platform below; every path installs the same app with the same bundled
samples and effect scripts.

Grab assets from
[the releases page](https://github.com/actually-god/slooper/releases). The
names below are the ones a release actually ships (re-checked 2026-12-08
against `gh release view`):

| Asset | What it is |
| --- | --- |
| `slooper-<version>-win64-setup.exe` | Windows installer (all users) |
| `slooper-win64.zip` | Windows portable: `slooper.exe` + README + licenses |
| `slooper-win64-pdb.zip` | Windows debug symbols (for crash reports) |
| `slooper-<version>_amd64.deb` | Debian / Ubuntu |
| `slooper-<version>-1.fc40.x86_64.rpm` | Fedora / openSUSE |
| `slooper-<version>-linux-x86_64.tar.zst` | any x86_64 distro |

---

## Windows

Run **`slooper-<version>-win64-setup.exe`**. The installer:

- installs for all users under `C:\Program Files\slooper` (one elevation
  prompt),
- adds a Start-menu group and an optional desktop shortcut,
- registers an **Apps & features** uninstall entry.

No drivers, no runtimes, no Wine — the app is fully native (WASAPI audio,
native plugin hosting). Uninstalling removes the program, its shortcuts and
its uninstaller, but **keeps your projects, recordings and data folder**,
same as on Linux.

Prefer a portable copy? `slooper-win64.zip` is the same exe plus README and
license files — unzip anywhere and run it, no admin rights. Your data still
lives in `%APPDATA%\slooper` (config) and `%LOCALAPPDATA%\slooper` (data).

### Audio on Windows

WASAPI shared-mode device audio: pick the output (and any inputs) in the
**AUDIO PORTS** settings section. slooper never steals a device and never
spams errors when none is present — no selection means silence.

Already running JACK for Windows (a jackbuilds installer)? At startup slooper
looks for `libjack64.dll` (PATH, then `%PROGRAMFILES%\Jack*`; the full path in
`SLOOPER_JACK_DLL` overrides). When found, Settings ▸ **AUDIO BACKEND** grows
a `JACK (native)` option, and switching re-dispatches the live stream without
losing your session. Without the DLL, WASAPI stays exactly as above.

### Scripted effects and synths need a Rust toolchain

Every effect and synth in slooper — **including the 23 bundled ones** — is a
plain Rust script the app compiles with `rustc` when it loads. To have *any*
scripted effect or synth, install **rustup**; on Windows also the MSVC
**Build Tools** (`rustc` needs the MSVC linker to build a cdylib). Without a
toolchain the app still starts, plays audio, records and hosts binary
VST2/VST3/CLAP plugins — the script rows simply list the compiler error and
the hint to install Rust. The first cold launch compiles the bundled scripts
in parallel and takes a second or two; later launches reuse the cache.

---

## Linux

### Arch / CachyOS / Manjaro — AUR (pending publication)

The AUR package is **not published yet** (checked live 2026-12-08: the AUR
search API returns no `slooper` and no `slooper-bin`). Until it lands, use
the tarball below — it installs identically on Arch, and its only runtime
need (`libjack.so`) is in the official repos (`pipewire-jack`, or `jack2`,
which provides `jack`). Once published:

```sh
yay -S slooper        # or: paru -S slooper
```

### Debian / Ubuntu — .deb

```sh
sudo apt install ./slooper-<version>_amd64.deb
```

### Fedora / openSUSE — .rpm

```sh
sudo dnf install ./slooper-<version>-1.fc40.x86_64.rpm   # or: sudo rpm -Uvh …rpm
```

### Any x86_64 distro — tarball

The tarball unpacks to a top-level `slooper-<version>-linux-x86_64/` folder
holding an FHS `usr/` tree (binary + desktop entry + icon) plus README and
license files. Copy that `usr/` tree into `/`:

```sh
tar --zstd -xf slooper-<version>-linux-x86_64.tar.zst
sudo cp -a slooper-<version>-linux-x86_64/usr /   # binary + desktop entry + icon
# uninstall:
sudo rm /usr/bin/slooper /usr/share/applications/slooper.desktop \
        /usr/share/pixmaps/slooper.png \
        /usr/share/icons/hicolor/*/apps/slooper.png
```

> Older instructions elsewhere printed `sudo tar -C / -xf …`. With this
> layout that lands the tree in the wrong place — extract first, then
> `cp -a` the `usr/` folder. The `.deb` and `.rpm` installers do it
> correctly.

The packages install an FHS tree (`/usr/bin/slooper` + desktop entry + icon);
the binary **runs directly on Ubuntu 22.04+, Debian 12+, Fedora 38+** and
anything newer — release binaries are built on the oldest supported runner
(that glibc floor) and smoke-tested in Arch, Debian 12, Ubuntu 22.04 and
Fedora containers before publish.

### The audio server (Linux)

slooper talks to a **JACK** server and *never starts one for you*. Install
whatever provides `libjack.so` on your distro:

```sh
# Debian 12 / Ubuntu 24.04+
sudo apt install pipewire pipewire-jack
# Ubuntu 22.04 has no pipewire-jack package — jackd2 provides libjack:
sudo apt install jackd2
# Fedora
sudo dnf install pipewire pipewire-jack-audio-connection-kit-libs
# Arch / CachyOS — either implementation
sudo pacman -S pipewire pipewire-pulse wireplumber pipewire-jack   # or: jack2
```

PipeWire exposes the JACK API automatically; classic `jackd` works too. If no
server is running, slooper shows an error and stays idle — start your server
and it connects on the next launch. If the server dies later (USB-DAC unplug,
device-profile switch, PipeWire crash) the status line reads
**JACK server lost — reconnecting…** and slooper rebuilds its client by
itself, re-wiring your saved ports.

### Optional runtime packages

- **rustc** — compiles the effect/synth scripts, bundled and yours. Without
  it everything non-scripted keeps working.
- **ffmpeg** — MP3/OGG export. WAV and FLAC need nothing.

---

## What every package contains

- the `slooper` binary (icon + version info embedded on Windows),
- a desktop/menu entry,
- the bundled **TR-808 sample pack** (24 one-shots sampled from a real
  Roland TR-808) and the **808-Kit** drum-kit preset — these seed themselves
  into your data folder on first launch, so a drum track makes sound
  immediately. Deleted seed copies self-heal; files you renamed or wrote
  yourself are never touched.

## First launch checklist

1. Linux: make sure PipeWire/jackd is running. Windows: nothing to do.
2. Start slooper — the top bar shows the audio engine readout
   (`48000 Hz · ready`).
3. Open **☰ settings** → tick your input and output ports →
   **Apply Selection** (remembered across launches).
4. The asset rack opens on the bundled 808 pack. Drag something onto a track
   and press `Space`.

If the chain window or the synth picker lists your bundled effects as
*rejected*, read the reason it prints — almost always "rustc not found",
which is the toolchain note above, not a broken install.

Continue with the [Quick Start](Quick-Start).

<!-- verification notes: asset names from `gh release view v0.24.0`
     (six assets, 2026-12-08). AUR status from the AUR RPC API
     (resultcount 0 for slooper + slooper-bin) and the unset AUR_URL repo
     variable. JACK provider names: pipewire-jack on Arch / Debian 12 /
     Ubuntu 24.04+, jackd2 on Ubuntu 22.04,
     pipewire-jack-audio-connection-kit-libs on Fedora — verified with
     apt-cache policy (debian:12 container), dnf repoquery (fedora:40
     container) and pacman -Si jack2 (this host; note the Arch package is
     `jack2`, which `Provides: jack`). Tarball layout: the shipped archive
     contains only slooper-<ver>-linux-x86_64/{README,INSTALL,LICENSE*,
     THIRD-PARTY-NOTICES,usr/{bin/slooper,share/{applications,pixmaps}}} —
     no precompiled effect libraries. Uninstaller keeps user data:
     packaging/slooper.nsi:105-127 deletes $INSTDIR files and .lnk
     shortcuts only. Windows native JACK discovery + SLOOPER_JACK_DLL:
     src/ui.rs:39656. rustc requirement for bundled scripts: src/fx.rs:1549
     and the synth rescan path — live-verified both ways (PATH=/nonexistent
     → 0 effects / 0 synths; with rustc → 24 effects / 9 synths). Parallel
     cold-boot compiles: src/scriptbuild.rs (bounded pool, cap 8). -->