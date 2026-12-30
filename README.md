# CatCursor-Wayland · Universal Wayland + libinput

<p align="center">
  <img src="assets/catcursor.svg" width="96" alt="CatCursor-RS icon">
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

## Permissions Setup (`input` Group)

**CatCursor-Wayland** uses `libinput` to read global pointer events and touchpad gestures. Your user **must** belong to the `input` group so it can open input devices under `/dev/input/`.

### 1. Add your user to the `input` group

```bash
sudo usermod -aG input $USER
```

### 2. Re-login to apply changes

Group membership changes only take effect in a new session. **Log out and log back in** (or reboot your system).

### 3. Verify permissions

```bash
groups
```

Confirm that `input` appears in the output.

## CLI Usage

```bash
catcursor --coat orange --size medium --cursor wand --save
catcursor --cycle-coat     # Switch fur pattern on running instance
catcursor --toggle         # Pause / resume
catcursor --reload         # Reload ~/.config/catcursor/config.ini
catcursor --settings       # Open GTK3 dashboard
catcursor --status         # Print running PID (exit 1 if stopped)
catcursor --stop           # Stop cleanly
```

You can also search **CatCursor** or **CatCursor Settings** directly in your application launcher (Rofi/Wofi/Fuzzel).

## Credits & License

MIT License. See [`LICENSE`](LICENSE) and [`LICENSE-upstream.txt`](LICENSE-upstream.txt).

* **Universal Wayland + `libinput` fork & multi-distro packaging:** [**mantarimay/CatCursor-Wayland**](https://github.com/mantarimay/CatCursor-Wayland)

* **Linux Rust/Wayland port, GTK3 dashboard, and core `catcursor-rs`:** [**Kyyoa**](https://github.com/Kyyoa) ([**CatCursor-RS**](https://github.com/Kyyoa/CatCursor-RS))

* **Upstream vector engine, animations, yarn ball & cursor art:** [**Nemo-TuTu/CatCursor-Native**](https://github.com/Nemo-TuTu/CatCursor-Native) and [**SpaceX-Vision/CatCursor**](https://github.com/SpaceX-Vision/CatCursor)
