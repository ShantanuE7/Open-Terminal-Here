# open-terminal-here

Open a GNOME Terminal at the current folder shown in Nautilus (Files) using a keyboard shortcut.

---

## Description

When you press your custom shortcut, this script detects which folder Nautilus is currently showing and opens a terminal directly at that location — no more navigating manually after opening the terminal.

Two versions are provided:

| Script | Ubuntu Version | Session | Nautilus |
|---|---|---|---|
| `open-terminal-here-ubuntu22` | Ubuntu 22.04 | X11 (Xorg) | 42.x |
| `open-terminal-here-ubuntu24` | Ubuntu 24.04 | Wayland / X11 | 46.x |

---

## Requirements

### Ubuntu 22.04
- X11 session (not Wayland — select **"Ubuntu on Xorg"** at the login screen)
- `xdotool` — install with:
  ```bash
  sudo apt install xdotool
  ```
- `xprop` — included by default, or install with:
  ```bash
  sudo apt install x11-utils
  ```

### Ubuntu 24.04
- Wayland or X11 session (both supported)
- `gio` — included by default with GNOME
- `gdbus` — included by default
- `python3` — included by default
- For X11 fallback: `xdotool` and `xprop` (optional but recommended)

---

## Installation

**1. Copy the correct script to your local bin:**

Ubuntu 22.04:
```bash
mkdir -p ~/.local/bin
cp open-terminal-here-ubuntu22 ~/.local/bin/open-terminal-here
chmod +x ~/.local/bin/open-terminal-here
```

Ubuntu 24.04:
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

### Ubuntu 22 (X11)

Uses X11 window properties to detect the active Nautilus window:

1. **`_NET_ACTIVE_WINDOW`** — reads the last focused window from the X11 root window. If it belongs to Nautilus, grabs its title (which equals the folder name).
2. **Window scan** — if Nautilus wasn't the last focused window, scans all windows with class `nautilus` and picks the one whose title is a real folder name (not the generic `org.gnome.Nautilus`).
3. **Path resolution** — maps the folder name to a full path by checking known XDG directories (Documents, Downloads, etc.) and using `find` to search `$HOME` up to 6 levels deep.
4. **Fallback** — opens at `$HOME` if nothing is found.

### Ubuntu 24 (Wayland)

X11 tools don't work on Wayland, so this version uses four methods in order:

1. **`gio info` metadata** — Nautilus 46 writes the current window location into gvfs metadata. Read instantly with `gio info`.
2. **D-Bus window scan** — queries `/org/gnome/Nautilus/window/N` objects via `gdbus` to find the current location.
3. **gvfs-metadata binary** — parses `~/.local/share/gvfs-metadata/home` directly using `strings` to extract the last visited directory URI.
4. **X11 fallback** — if the user is on an Xorg session, falls back to the same `xprop`/`xdotool` approach as the Ubuntu 22 script.

---

## Limitations

- **Duplicate folder names** — if two directories share the same name (e.g. `~/projects/bin` and `~/tools/bin`), the script may open the wrong one. This is a limitation of Nautilus not exposing the full path via accessible APIs on these versions.
- **Ubuntu 22 + Wayland** — not supported. The script will show a notification and exit. Switch to Xorg at the login screen.
- **Non-GNOME desktops** — these scripts are written for GNOME + `gnome-terminal`. KDE, XFCE, and other desktops are not supported.
- **Network/remote paths** — folders mounted via SFTP, SMB, etc. may not resolve correctly.

---

## Troubleshooting

**Terminal opens at home instead of the current folder**

- Make sure Nautilus is open and visible before pressing the shortcut.
- On Ubuntu 22, confirm you are on X11: `echo $XDG_SESSION_TYPE` should print `x11`.
- On Ubuntu 24, try navigating to a different folder and pressing the shortcut again — gvfs metadata updates on navigation.

**"xdotool is not installed" notification appears**

```bash
sudo apt install xdotool
```

**"Wayland session detected" notification appears (Ubuntu 22)**

At the login screen, click the gear icon before signing in and select **Ubuntu on Xorg**.

**Shortcut does nothing**

- Check the command path in Settings → Keyboard → Custom Shortcuts.
- Make sure the script is executable: `chmod +x ~/.local/bin/open-terminal-here`.
- Test by running the script directly in a terminal: `~/.local/bin/open-terminal-here`

---

## Files

```
open-terminal-here-ubuntu22   # Script for Ubuntu 22.04 (X11)
open-terminal-here-ubuntu24   # Script for Ubuntu 24.04 (Wayland/X11)
README.md                     # This file
```
