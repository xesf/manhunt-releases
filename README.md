# Manhunt reimplementation: releases

Builds of an unofficial, from-scratch reimplementation of the engine of **Manhunt** (2003) for
macOS and the PS Vita. Manhunt 2 support is in progress.

This repository holds release builds only. The source is developed in a separate repository.

## You need your own copy of the game

These builds contain **no game data**: no levels, models, textures, sounds, movies or text from
the original game. The program reads them from a copy of the game that you own.

- **Buy it:** Manhunt is sold on Steam: <https://store.steampowered.com/app/12130/Manhunt/>.
  Install it, then point this program at the install folder.
- **Or use your original disc:** the PC DVD/CD release works. Copy the installed game folder
  (the one that contains `levels/`, `audio/`, `pictures/` and `manhunt.exe`).

This project is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive.
Manhunt is their trademark.

## Download

See the [Releases](https://github.com/xesf/manhunt-releases/releases) page. Each release has:

| File | Platform |
|---|---|
| `manhunt-macos-<arch>.tar.gz` | macOS (`manhunt` and the `mhtool` utility) |
| `manhunt.vpk` | PS Vita (homebrew, installed with VitaShell) |

The notes of each release list what changed.

## macOS

1. Unpack the archive.
2. Run it with the path of your game folder:
   ```
   ./manhunt --data "/path/to/Manhunt" --boot
   ```
   Use the folder of your PC install (from Steam or the disc), copied to the Mac.
3. The build is not signed or notarised. If macOS blocks it, allow it in
   System Settings > Privacy & Security, or run `xattr -d com.apple.quarantine manhunt mhtool`.

Saves and settings go to `~/Library/Application Support/Manhunt Reimpl/`.

## PS Vita

1. Install `manhunt.vpk` with VitaShell.
2. Copy your game folder to `ux0:data/manhunt/mh1/` (the folder that holds `levels/`).
3. The first start compiles nothing if the shipped shaders match; otherwise it needs
   `libshacccg.suprx` in `ur0:data/` (the same file other homebrew ports use).

Saves go to `ux0:data/manhunt/save/`. A log is written to `ux0:data/manhunt/log.txt`.

## Controls

Keyboard and mouse, gamepad (DualShock 2 layout) and the Vita's own buttons. The current
mapping is in the release notes.

## License and source

The code is licensed under the GNU GPL version 3 ([LICENSE](LICENSE)). The video decoder is
derived from FFmpeg and used under the LGPL 2.1 or later; see [THIRD_PARTY.md](THIRD_PARTY.md) and
[COPYING.LGPLv2.1](COPYING.LGPLv2.1). Each release has its complete corresponding source as
`manhunt-<version>-source.tar.gz`, with build instructions in `BUILDING.md`. The Vita LiveArea art
is fan art by Either-Version-9577.

## Status

Work in progress: the first levels play with hunters, stealth, melee, executions and guns, but
not everything of the original is in yet. Report problems with the release number and, on the
Vita, the log file.
