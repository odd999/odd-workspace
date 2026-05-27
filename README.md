# Odd WorkSpace

A friendly tiling window manager for Windows. Multi-monitor workspaces, drag-and-drop workspace swapper, per-monitor cycle hotkeys, and a clean control-panel GUI.

> Built on top of [komorebi](https://github.com/LGUG2Z/komorebi) (Apache 2.0). Rebranded with a custom GUI, additional IPC commands, and polished UX for everyday desktop use.

## Download

Grab the latest installer from the **[Releases page](https://github.com/odd999/odd-workspace/releases/latest)**:

- `OddWorkSpace-<version>-x64.msi` — Windows installer (perMachine, x86_64)

## Install

1. Double-click the `.msi`.
2. Windows SmartScreen will say "Unrecognized app" because the installer isn't code-signed. Click **More info** → **Run anyway**.
3. Accept the UAC prompt. The installer is silent after that — wait for it to finish.
4. Open **Odd WorkSpace** from the Start Menu.

The installer puts everything under `C:\Program Files\Odd WorkSpace\` and adds the `bin\` folder to your system PATH so `odd-ctl` works from any shell.

## Update

The app checks GitHub for new releases once an hour. When a newer version is published, a green **Update available** banner appears in the top bar. Click **Install update**:

1. Downloads the new `.msi` to `%LOCALAPPDATA%\OddWorkSpace\updates\`.
2. Closes the running app.
3. Runs the installer silently (one UAC prompt).
4. You reopen from the Start Menu — now on the new version.

## Requirements

- Windows 10 (build 1809+) or Windows 11.
- Administrator privileges (the daemon needs them to manage other apps' windows — UAC prompt on every launch).

## Features

- Drag-and-drop workspace swapper (`Ctrl+Alt+E`).
- Per-monitor workspace cycling.
- Stream Deck–ready VBS shortcuts auto-generated to match your monitor layout.
- Pin windows across workspaces.
- Per-workspace layouts (BSP, columns, rows, grid, stack).
- Light/dark themes.
- One-click factory reset.

## License

See [LICENSE.md](LICENSE.md). Source code for Odd WorkSpace is not distributed through this repository — only the installer.

## Issues

Report bugs or request features in the [issue tracker](https://github.com/odd999/odd-workspace/issues).
