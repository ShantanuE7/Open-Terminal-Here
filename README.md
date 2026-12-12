# open-terminal-here

Open a GNOME Terminal at the current folder shown in Nautilus (Files) using a keyboard shortcut.

---

## Description

When you press your shortcut, the script finds the folder Nautilus is showing and opens a terminal in it, so you don't have to `cd` there yourself.

Two versions are provided. Both are Nautilus scripts and are installed the same way:

| Script | Ubuntu Version | Session | Nautilus | How it runs |
|---|---|---|---|---|
| `open-terminal-here-ubuntu22` | Ubuntu 22.04 | X11 / Wayland | 42.x | Nautilus script (shortcut works inside Nautilus) |
| `open-terminal-here-ubuntu24` | Ubuntu 24.04 | Wayland / X11 | 46.x | Nautilus script (shortcut works inside Nautilus) |

---

## Requirements

- Ubuntu 22.04 or 24.04, X11 or Wayland session (both work)
- `python3` and `gnome-terminal` — both installed by default

---

## Installation

Use the script that matches your Ubuntu version (`open-terminal-here-ubuntu22` or `open-terminal-here-ubuntu24`). The steps below use Ubuntu 24.04; for 22.04, swap the file name in the `cp` line.

**1. Install it as a Nautilus script:**

```bash
mkdir -p ~/.local/share/nautilus/scripts ~/.config/nautilus
cp open-terminal-here-ubuntu24 ~/.local/share/nautilus/scripts/"Open Terminal Here"
chmod +x ~/.local/share/nautilus/scripts/"Open Terminal Here"
```

**2. Assign a keyboard shortcut inside Nautilus:**

```bash
echo '<Control><Alt>y Open Terminal Here' >> ~/.config/nautilus/scripts-accels
nautilus -q   # restart Nautilus so it picks up the script and shortcut
```

Each line of `scripts-accels` is `<accelerator> <script file name>`. This binds `Ctrl+Alt+Y`. Other examples: `F4`, `<Control><Shift>t`. Don't pick `Ctrl+Alt+T`: GNOME's own terminal shortcut takes it first.

The shortcut works while a Nautilus window is focused. The script is also available from **right-click → Scripts → Open Terminal Here**.

**Upgrading from the old Ubuntu 24 version:** it was installed as `~/.local/bin/open-terminal-here` with a GNOME custom shortcut. Remove that shortcut in **Settings → Keyboard → Keyboard Shortcuts → Custom Shortcuts**, and delete the old file: `rm ~/.local/bin/open-terminal-here`.

---

## How It Works

When Nautilus runs a script from `~/.local/share/nautilus/scripts/`, it sets the environment variable `NAUTILUS_SCRIPT_CURRENT_URI` to the location of the current window (e.g. `file:///home/you/my%20project`). Nautilus 42 (Ubuntu 22.04) and Nautilus 46 (Ubuntu 24.04) both do this.

1. The script URL-decodes that URI into a local path with Python's `urllib.parse`.
2. It opens `gnome-terminal --working-directory=<path>`.
3. If the location isn't a local folder (Trash, Recent, a network share such as `sftp://`), or the script wasn't started by Nautilus, it opens at `$HOME`.

Nautilus gives the script the exact path, so there's no guessing from window titles, and two folders with the same name can't be confused. It works the same on X11 and Wayland.

---

## Limitations

- **The shortcut is Nautilus-only.** It works only while a Nautilus window is focused, because the folder path comes from Nautilus itself.
- **Non-GNOME desktops** — these scripts are written for GNOME + `gnome-terminal`. KDE, XFCE, and other desktops are not supported.
- **Network/remote paths** — folders reached via SFTP, SMB, etc. open the terminal at `$HOME`.

---

## Troubleshooting

**Terminal opens at home instead of the current folder**

- This is expected in Trash, Recent, and network locations, because those aren't local folders.

**Shortcut does nothing**

- Check that **right-click → Scripts → Open Terminal Here** exists. If it doesn't, check the file name and that it is executable.
- The name in `~/.config/nautilus/scripts-accels` must match the script's file name exactly (`Open Terminal Here`).
- Restart Nautilus after editing: `nautilus -q`.
- Make sure Nautilus has focus when you press the key.
- On Ubuntu 24.04, if you used the old version, make sure its GNOME custom shortcut doesn't use the same key combo.

---

## Files

```
open-terminal-here-ubuntu22   # Nautilus script for Ubuntu 22.04 (X11/Wayland)
open-terminal-here-ubuntu24   # Nautilus script for Ubuntu 24.04 (Wayland/X11)
README.md                     # This file
```
