# ArrowShot

Flameshot-style screenshot capture and annotation for GNOME Shell, on Wayland and Xorg.

[![Latest release](https://img.shields.io/github/v/release/etiennasse/ArrowShot)](https://github.com/etiennasse/ArrowShot/releases/latest)
[![License: MIT](https://img.shields.io/github/license/etiennasse/ArrowShot)](LICENSE)
![GNOME Shell 45 to 50](https://img.shields.io/badge/GNOME%20Shell-45--50-4a86cf?logo=gnome&logoColor=white)

![ArrowShot demo: select a region, annotate it, copy or save](docs/demo.gif)

ArrowShot is a GNOME Shell extension. Press a shortcut, drag out a region of the
screen, annotate it with arrows, shapes, text, number stamps, blur or pixelate,
then copy it or save it. It runs natively on GNOME Wayland, where Flameshot's
interactive mode no longer works.

## Features

- **Capture**: freezes and dims the screen. Drag out a region, then resize it
  with the edge and corner handles or drag its body to move it.
- **Tools**: select and move, arrow, line, rectangle, ellipse, pen, highlighter,
  text, auto-incrementing number stamps, blur, and pixelate (mosaic).
- **Editing**: select, move or delete any shape, undo and redo, a color palette,
  and adjustable thickness (buttons or scroll wheel). Blur and pixelate preview
  live while dragging.
- **Output**: `Ctrl+C` copies to the clipboard. `Enter` or the ✓ button saves to
  `~/Pictures/Screenshots` and copies.
- **Preferences**: shortcut, default color, default thickness, and save folder.

## Install

**From a release (easiest):** download `arrowshot@etiennasse.com.shell-extension.zip`
from the [Releases](https://github.com/etiennasse/ArrowShot/releases) page, then:

```sh
gnome-extensions install --force arrowshot@etiennasse.com.shell-extension.zip
# log out and back in (Wayland loads extensions at session start), then:
gnome-extensions enable arrowshot@etiennasse.com
```

**From a clone:** run the installer. It packs and installs the extension, then
enables it or tells you to log in again:

```sh
git clone https://github.com/etiennasse/ArrowShot.git
cd ArrowShot
./install.sh
```

Open preferences with `gnome-extensions prefs arrowshot@etiennasse.com`.

To uninstall: `gnome-extensions uninstall arrowshot@etiennasse.com`.

## Keys

| Key | Action |
|-----|--------|
| `Ctrl+Print` (default) | Start a capture |
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo / redo |
| `Ctrl+C` | Copy and close |
| `Enter` | Save, copy and close |
| `Delete` | Delete the selected shape |
| `Esc` | Deselect, or cancel the capture |

Each tool has a key:

| Key | Tool |
|-----|------|
| `V` | Select and move |
| `A` | Arrow |
| `L` | Line |
| `R` | Rectangle |
| `E` | Ellipse |
| `P` | Pen |
| `H` | Highlighter |
| `T` | Text |
| `N` | Number stamp |
| `B` | Blur |
| `M` | Pixelate |

## Compatibility

What matters is your **GNOME Shell version**, not the distribution or the session
type. ArrowShot runs on both **Wayland and Xorg**, since it lives inside the
shell. Development and testing are on Wayland.

| GNOME Shell | Example releases | Status |
|-------------|------------------|--------|
| 50 | Ubuntu 26.04 LTS · Fedora 44 | Tested (headless smoke run) |
| 49 | Ubuntu 25.10 · Fedora 43 | Declared, untested |
| 48 | Ubuntu 25.04 · Fedora 42 | Declared, untested |
| 47 | Ubuntu 24.10 · Fedora 41 | Declared, untested |
| 46 | Ubuntu 24.04 LTS · Fedora 40 | Tested |
| 45 | Ubuntu 23.10 | Declared, untested |
| 44 and older | Ubuntu ≤ 23.04 (incl. 22.04 LTS = GNOME 42) | Unsupported |

GNOME 44 and older predate the ESM extension API (introduced in GNOME 45), so
ArrowShot won't load there without a port to the legacy extension format.

## Why an extension?

On Wayland, ordinary apps can't grab the screen or paint a fullscreen overlay:
mutter implements neither `wlr-screencopy` nor `wlr-layer-shell`, which is why
Flameshot's interactive mode broke on GNOME Wayland. A shell extension runs
inside the compositor, so it is allowed to do both, and ArrowShot uses that to
run the whole flow natively. For the same reason it also works on Xorg sessions.

## Feedback

Found a bug or missing a tool? Open an
[issue](https://github.com/etiennasse/ArrowShot/issues). What is planned next is
in the [Roadmap](https://github.com/etiennasse/ArrowShot/issues/1).

## Development

Wayland caches extension code, so iterate in a **nested** shell rather than
re-logging in each time. Because the outer compositor grabs global shortcuts,
give the nested session its own config and a distinct shortcut:

```sh
export TC=/tmp/arrowshot-nested
mkdir -p "$TC"
SCHEMA=~/.local/share/gnome-shell/extensions/arrowshot@etiennasse.com/schemas
XDG_CONFIG_HOME="$TC" dbus-run-session -- bash -c "
  gsettings set org.gnome.shell disable-user-extensions false
  gsettings set org.gnome.shell enabled-extensions \"['arrowshot@etiennasse.com']\"
  GSETTINGS_SCHEMA_DIR='$SCHEMA' gsettings set org.gnome.shell.extensions.arrowshot capture-shortcut \"['<Control><Alt>s']\""
XDG_CONFIG_HOME="$TC" dbus-run-session -- gnome-shell --nested --wayland
# inside the nested window, press Ctrl+Alt+S
```

Watch for errors: `journalctl --user -f -o cat /usr/bin/gnome-shell | grep -iE 'arrowshot|JS ERROR'`

A functional smoke test runs the working tree in an isolated headless shell,
without touching your session:

```sh
bash tools/run-bench.sh smoke '[{"label":"smoke","w":900,"h":600,"elements":5,"seconds":1,"smoke":true}]' 1920x1080
```

### Layout

- `extension.js`: the capture session, tools, rendering, toolbar.
- `prefs.js`: libadwaita preferences.
- `schemas/`: GSettings schema (`glib-compile-schemas` after edits).
- `icons/`: toolbar SVGs.
- `install.sh`: packs and installs the extension from a clone.
- `tools/`: headless benchmark and smoke-test harness.
- `docs/`: README demo and the repo's social preview image.
- `packaging/aur/`: Arch Linux `PKGBUILD`.

## License

MIT. See [`LICENSE`](LICENSE).
