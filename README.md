# open-terminal-here

Open a GNOME Terminal at the current folder shown in Nautilus (Files) using a keyboard shortcut.

---

## Description

When you press your shortcut, the script finds the folder Nautilus is showing and opens a terminal in it, so you don't have to `cd` there yourself.

Two versions are provided:

| Script | Ubuntu Version | Session | Nautilus | How it runs |
|---|---|---|---|---|
| `open-terminal-here-ubuntu22` | Ubuntu 22.04 | X11 / Wayland | 42.x | Nautilus script (shortcut works inside Nautilus) |
| `open-terminal-here-ubuntu24` | Ubuntu 24.04 | Wayland / X11 | 46.x | GNOME custom shortcut (global) |

---

## Requirements

### Ubuntu 22.04
- X11 or Wayland session (both work)
- `python3` and `gnome-terminal` — both installed by default

### Ubuntu 24.04
- Wayland or X11 session (both supported)
- `gio` — included by default with GNOME
- `gdbus` — included by default
- `python3` — included by default
- For X11 fallback: `xdotool` and `xprop` (optional but recommended)

---

## Installation

### Ubuntu 22.04

**1. Install it as a Nautilus script:**

```bash
mkdir -p ~/.local/share/nautilus/scripts ~/.config/nautilus
cp open-terminal-here-ubuntu22 ~/.local/share/nautilus/scripts/"Open Terminal Here"
chmod +x ~/.local/share/nautilus/scripts/"Open Terminal Here"
```

**2. Assign a keyboard shortcut inside Nautilus:**

```bash
echo '<Control><Alt>y Open Terminal Here' >> ~/.config/nautilus/scripts-accels
nautilus -q   # restart Nautilus so it picks up the script and shortcut
```

Each line of `scripts-accels` is `<accelerator> <script file name>`. This binds `Ctrl+Alt+Y`. Other examples: `F4`, `<Control><Shift>t`. Don't pick `Ctrl+Alt+T`: GNOME's own terminal shortcut takes it first.

The shortcut works while a Nautilus window is focused. The script is also available from **right-click → Scripts → Open Terminal Here**.

### Ubuntu 24.04

**1. Copy the script to your local bin:**

```bash
mkdir -p ~/.local/bin
cp open-terminal-here-ubuntu24 ~/.local/bin/open-terminal-here
chmod +x ~/.local/bin/open-terminal-here
```

**2. Add a GNOME custom keyboard shortcut:**

- Open **Settings → Keyboard → Keyboard Shortcuts → View and Customize Shortcuts → Custom Shortcuts**
- Click the **+** button
- Fill in:

  | Field | Value |
  |---|---|
  | Name | Open Terminal Here |
  | Command | `/home/YOUR_USERNAME/.local/bin/open-terminal-here` |
  | Shortcut | Your preferred key combo (e.g. `Ctrl+Alt+T`) |

> Replace `YOUR_USERNAME` with your actual username. Run `whoami` in a terminal if unsure.

---

## How It Works

### Ubuntu 22 (Nautilus script)

When Nautilus runs a script from `~/.local/share/nautilus/scripts/`, it sets the environment variable `NAUTILUS_SCRIPT_CURRENT_URI` to the location of the current window (e.g. `file:///home/you/my%20project`).

1. The script URL-decodes that URI into a local path with Python's `urllib.parse`.
2. It opens `gnome-terminal --working-directory=<path>`.
3. If the location isn't a local folder (Trash, Recent, a network share such as `sftp://`), or the script wasn't started by Nautilus, it opens at `$HOME`.

Nautilus gives the script the exact path, so there's no guessing from window titles, and two folders with the same name can't be confused.

### Ubuntu 24 (Wayland)

X11 tools don't work on Wayland, so this version uses four methods in order:

1. **`gio info` metadata** — Nautilus 46 writes the current window location into gvfs metadata. Read instantly with `gio info`.
2. **D-Bus window scan** — queries `/org/gnome/Nautilus/window/N` objects via `gdbus` to find the current location.
3. **gvfs-metadata binary** — parses `~/.local/share/gvfs-metadata/home` directly using `strings` to extract the last visited directory URI.
4. **X11 fallback** — if the user is on an Xorg session, falls back to the same `xprop`/`xdotool` approach as the Ubuntu 22 script.

---

## Limitations

- **Ubuntu 22 shortcut is Nautilus-only.** It works only while a Nautilus window is focused, because the folder path comes from Nautilus itself.
- **Duplicate folder names (Ubuntu 24, X11 fallback):** if two folders share a name (e.g. `~/projects/bin` and `~/tools/bin`), the script may open the wrong one.
- **Non-GNOME desktops** — these scripts are written for GNOME + `gnome-terminal`. KDE, XFCE, and other desktops are not supported.
- **Network/remote paths** — folders mounted via SFTP, SMB, etc. may not resolve correctly.

---

## Troubleshooting

**Terminal opens at home instead of the current folder**

- On Ubuntu 22, this is expected in Trash, Recent, and network locations, because those aren't local folders.
- On Ubuntu 24, make sure Nautilus is open, move to a different folder, and press the shortcut again. The gvfs metadata only changes when you change folders.

**Shortcut does nothing (Ubuntu 22)**

- Check that **right-click → Scripts → Open Terminal Here** exists. If it doesn't, check the file name and that it is executable.
- The name in `~/.config/nautilus/scripts-accels` must match the script's file name exactly (`Open Terminal Here`).
- Restart Nautilus after editing: `nautilus -q`.
- Make sure Nautilus has focus when you press the key.

**Shortcut does nothing (Ubuntu 24)**

- Check the command path in Settings → Keyboard → Custom Shortcuts.
- Make sure the script is executable: `chmod +x ~/.local/bin/open-terminal-here`.
- Test by running the script directly in a terminal: `~/.local/bin/open-terminal-here`

---

## Files

```
open-terminal-here-ubuntu22   # Nautilus script for Ubuntu 22.04 (X11/Wayland)
open-terminal-here-ubuntu24   # Script for Ubuntu 24.04 (Wayland/X11)
README.md                     # This file
```
