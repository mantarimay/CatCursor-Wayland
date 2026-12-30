# CatCursor-Wayland · Universal Wayland + libinput

<p align="center">
  <img src="assets/catcursor.svg" width="96" alt="CatCursor-Wayland icon">
</p>

---

Fork / Universal Wayland port of [**Kyyoa/CatCursor-RS**](https://github.com/Kyyoa/CatCursor-RS), which itself is a pure-Rust port of [**Nemo-TuTu/CatCursor-Native**](https://github.com/Nemo-TuTu/CatCursor-Native) (upstream [**SpaceX-Vision/CatCursor**](https://github.com/SpaceX-Vision/CatCursor), MIT). The entire analytic 2D vector canvas, 3D IK + metaball SDF cat rig, marching-squares outline, 22 animation clips, state machine, rotating golden yarn ball, and catnip/laser cursors are written in **100% safe Rust** (`crates/catcursor/src/core/`, **0.0000 RMSE** bit-for-bit parity across all 8 sprites), paired with minimal Wayland/`libinput` shims and a native GTK3 settings dashboard (`catcursor-settings`).

<p align="center">
  <img src="docs/screenshots/coats-preview.png" alt="Rendered cat coat previews: Calico, Orange, Black, Jianzhou, Yarn Ball, Catnip Wand" width="760">
</p>

<p align="center">
  <img src="docs/screenshots/dashboard-dark.png" alt="CatCursor Linux GTK3 Settings Dashboard" width="760">
</p>

## Features

* **Universal Wayland + `libinput` support**: Works natively on `wlr-layer-shell` compositors with direct `libinput` pointer/gesture tracking and `/sys/class/drm` monitor detection.
* **Ultra-lightweight pure-Rust daemon**: ~`5.8 MB` RSS RAM, `741 KB` binary, `0 MiB` VRAM (pure CPU software rasterizer via `wl_shm` double-buffering), zero `libstdc++` on Linux, adaptive FPS (`45` active, `30` transition, `15` idle/sleeping).
* **100% click-through overlay**: empty `wl_region` input mask so the cat never blocks clicks or steals keyboard focus.
* **Full mouse & touchpad gesture interaction** (via `libinput` shim):
  * **Left click**: paw swat (rapid triple-click triggers meow)
  * **Left drag (`> 14px`)**: spawns the 3D rotating golden yarn ball; releasing lets it roll & fade smoothly
  * **Right / middle click**: right paw / double-paw swat
  * **Scroll up / down & 3-finger swipe**: playful roll animation
  * **4-finger horizontal swipe**: meow reaction
* **Native GTK3 Settings Dashboard (`catcursor-settings`)**:
  * Live preview rendered straight from the real `CatRig` engine (`--preview`)
  * 4 coat patterns (`Calico`, `Orange`, `Black`, `Jianzhou`), 3 sizes, global opacity (`20%-100%`), cursor overlays (`System`, `Catnip Wand`, `Laser Dot`, `Black Dot`)
  * Follow speed (`0.5x-3.0x` + `Classic`), yarn ball toggle, pink paw pads, fun animations, FPS cap, fullscreen auto-silence, XDG autostart toggle
  * Live `Meow` / `Paw` / `Roll` / `Stretch` test buttons, Dark/Light theme toggle, English / Bahasa Indonesia UI switcher
  * `0 MB` RAM when closed (only runs when customizing; applies instantly via `SIGHUP`)
* **Zero supply-chain bloat**: zero external crates.io dependencies in `Cargo.toml`.

## Installation

Download the appropriate package for your distribution from the [Releases](https://github.com/mantarimay/CatCursor-Wayland/releases) page.

> **Note:** All packages automatically install desktop entries (`CatCursor` and `CatCursor Settings`) with the bundled SVG icon and run `update-desktop-database` so the app appears immediately in your launcher (Rofi/Wofi/Fuzzel/GNOME/KDE).

### Fedora / openSUSE / RHEL (`.rpm`)

```bash
sudo dnf install ./catcursor-rs-*.x86_64.rpm
```

*(On openSUSE, use `sudo zypper install ./catcursor-rs-*.x86_64.rpm`)*

*Runtime dependencies:* `libwayland-client`, `libinput`, `libudev`, `gtk3`.

### Debian / Ubuntu / Pop!\_OS (`.deb`)

```bash
sudo apt install ./catcursor-rs_*_amd64.deb
```

*Runtime dependencies:* `libwayland-client0`, `libinput10`, `libudev1`, `python3-gi`, `gir1.2-gtk-3.0`.

### Arch Linux / Manjaro / EndeavourOS (`.pkg.tar.zst`)

```bash
sudo pacman -U ./catcursor-rs-*-x86_64.pkg.tar.zst
```

*Runtime dependencies:* `wayland`, `libinput`, `systemd-libs`, `gtk3`, `python-gobject`.

### Portable Tarball (`.tar.gz`)

For a user-local installation into `~/.local/`:

```bash
tar -xzf catcursor-rs-*-linux-x86_64.tar.gz
cd catcursor-rs-*-linux-x86_64
./install-local.sh
```

Make sure `~/.local/bin` is in your `$PATH`.

## Permissions Setup (`udev` / `input` Group)

**CatCursor-Wayland** uses `libinput` to read global pointer events and touchpad gestures under `/dev/input/`.

### Automatic Setup (`.rpm`, `.deb`, Arch)

The `.rpm`, `.deb`, and Arch Linux packages automatically install a `udev` rule at `/usr/lib/udev/rules.d/99-catcursor-input.rules`:

```udev
KERNEL=="event*", SUBSYSTEM=="input", TAG+="uaccess"
```

During installation, `udevadm control --reload-rules` and `udevadm trigger --subsystem-match=input` are run automatically so the active logged-in desktop user gets access **without needing to join the `input` group or log out**.

*(If permission errors still occur after installation, you can trigger the rules manually or use the fallback method below.)*

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=input
```

### Manual Setup (Portable Tarball or Fallback)

If you installed the **Portable Tarball (`.tar.gz`)** (which installs to `~/.local/` without `sudo`) or prefer manual group permissions:

1. **Add your user to the `input` group**
   ```bash
   sudo usermod -aG input $USER
   ```
2. **Re-login to apply changes**
   Group membership changes only take effect in a new session. **Log out and log back in** (or reboot your system).
3. **Verify permissions**
   ```bash
   groups
   ```
   Confirm that `input` appears in the output.

## CLI Usage

```text
CatCursor-Wayland v<version> by mantarimay

Usage: catcursor [options]
--coat <calico|orange|black|jianzhou>   Cat fur pattern (default: calico)
--size <small|medium|large>             Cat size (default: medium)
--cursor <system|wand|laser|dot>        Overlay cursor style (default: system)
--speed <50..300|classic>               Follow speed % or classic (default: 100)
--opacity <20..100>                     Global opacity % (default: 100)
--no-pads / --pads                      Disable/enable pink paw pads
--no-yarn / --yarn                      Disable/enable yarn ball on drag
--fps <15..144>                         Max refresh rate (default: 45)
--no-auto-silence                       Keep showing on fullscreen windows
--save                                  Save current CLI options to config.ini
--settings                              Open graphical dashboard (catcursor-settings)
--reload                                Reload config.ini on running instance
--toggle                                Toggle pause/resume on running instance
--cycle-coat                            Cycle coat on running instance
--status                                Print running PID (exit 1 if stopped)
--stop                                  Stop running instance
--preview <cat|cursor|yarn> <val> <bgHEX> <out.ppm>  Render sprite preview
--version                               Show version
--help                                  Show this help
```

You can also search **CatCursor** or **CatCursor Settings** directly in your application launcher (Rofi/Wofi/Fuzzel).

## Credits & License

MIT License. See [`LICENSE`](LICENSE) and [`LICENSE-upstream.txt`](LICENSE-upstream.txt).

* **Universal Wayland + `libinput` fork & multi-distro packaging:** [**mantarimay/CatCursor-Wayland**](https://github.com/mantarimay/CatCursor-Wayland)
* **Linux Rust/Wayland port, GTK3 dashboard, and core `catcursor-rs`:** [**Kyyoa**](https://github.com/Kyyoa) ([**CatCursor-RS**](https://github.com/Kyyoa/CatCursor-RS))
* **Upstream vector engine, animations, yarn ball & cursor art:** [**Nemo-TuTu/CatCursor-Native**](https://github.com/Nemo-TuTu/CatCursor-Native) and [**SpaceX-Vision/CatCursor**](https://github.com/SpaceX-Vision/CatCursor)
