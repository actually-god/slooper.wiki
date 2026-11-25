slooper runs on **Linux** (x86_64) and **Windows 10/11** (x86_64). Pick your
platform below; every path installs the same app with the same bundled
samples and effects.

---

## Windows

Grab **`slooper-<version>-win64-setup.exe`** from
[the releases page](https://github.com/actually-god/slooper/releases) and
run it. The installer:

- installs for all users under `C:\Program Files\slooper` (elevation
  prompt once),
- adds a Start-menu group and an optional desktop shortcut,
- registers a normal **Apps & features** uninstall entry.

No drivers, no runtimes, no Wine — the app is fully native (WASAPI audio,
native plugin hosting). Uninstalling removes the program but **keeps your
projects and recordings**, same as on Linux.

Prefer a portable copy? `slooper-win64.zip` is the same exe plus README —
unzip anywhere and run it. Your data still lives in
`%APPDATA%\slooper` (config) and `%LOCALAPPDATA%\slooper` (data).

### Optional: scripting your own effects

To compile *custom* effect/synth scripts inside the app you need Rust on
the machine (install **rustup**). Without it, everything except
user-written scripts works — the 23 bundled effects are shipped precompiled
and kept updated automatically.

---

## Linux

### Arch / CachyOS / Manjaro — AUR (pending publication)

The AUR package is **not published yet**. Until it lands, use the
tarball below — it installs identically on Arch (`pipewire-jack` is in
the official repos). Once published:

```sh
yay -S slooper        # or: paru -S slooper
```

### Debian / Ubuntu — .deb

```sh
sudo apt install ./slooper-<version>_amd64.deb
```

### Fedora / openSUSE — .rpm

```sh
sudo rpm -Uvh slooper-<version>-1.fc40.x86_64.rpm  # or: sudo dnf install ./…rpm
```

### Any x86_64 distro — tarball

The tarball unpacks to a folder holding an `usr/` tree plus its
README and license files:

```sh
tar --zstd -xf slooper-<version>-linux-x86_64.tar.zst
sudo cp -a slooper-<version>-linux-x86_64/usr /   # binary + desktop entry + icon
# uninstall:
sudo rm /usr/bin/slooper /usr/share/applications/slooper.desktop \
        /usr/share/pixmaps/slooper.png
```

The packages install an FHS tree (`/usr/bin/slooper` + desktop entry +
icon); the binary **runs directly on Ubuntu 22.04+, Debian 12+, Fedora
38+** and anything newer — release binaries are built against that
glibc floor.

### The audio server (Linux)

slooper talks to a **JACK** server and *never starts one for you*. The
easy path on a modern desktop:

```sh
# Debian 12 / Ubuntu 24.04+
sudo apt install pipewire pipewire-jack
# Ubuntu 22.04 has no pipewire-jack package — jackd2 provides libjack:
sudo apt install jackd2
# Fedora
sudo dnf install pipewire pipewire-jack-audio-connection-kit-libs
# Arch
sudo pacman -S pipewire pipewire-pulse wireplumber   # pipewire-jack optional
```

PipeWire exposes the JACK API automatically. Classic `jackd` works too.
If no server is running, slooper shows an error and stays idle — start
your server and it connects on the next launch.

---

## What every package contains

- the `slooper` binary (icon + version info embedded),
- a desktop/menu entry,
- the bundled **TR-808 sample pack** and **23 effect scripts** — these
  seed themselves into the app data folder on first launch, so you can
  delete or edit them afterwards; deletions self-heal, edits are yours.

## First launch checklist

1. Linux: make sure PipeWire/jackd is running. Windows: nothing to do.
2. Start slooper — the top bar shows the audio engine readout.
3. Open **☰ settings** → tick your input and output ports →
   **Apply Selection** (remembered across launches).
4. The asset rack opens on the bundled 808 pack. Drag something onto a
   track and press `Space`.

Continue with the [Quick Start](Quick-Start).
