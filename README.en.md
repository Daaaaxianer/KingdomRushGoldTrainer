# KingdomRushGoldTrainer

[简体中文](README.md) | English

A portable Windows trainer for **Kingdom Rush 6.4.46 on Steam**. Adjust gold income from **1× to 10×** while playing the original game.

![Screenshot](docs/screenshot.png)

## Quick start

1. Download `KingdomRushGoldTrainer.exe` from this repository's **Releases**.
2. Open the trainer and click **连接游戏** (Connect). The game and trainer can be opened in either order.
3. Launch the game through Steam and enter a level. The trainer waits until the level is ready and applies the selected multiplier. Use the slider, plus/minus buttons, or arrow keys to adjust it.

**恢复 1 倍** resets income while keeping the connection. **断开连接** or closing the trainer restores future income to 1×. Earned gold and saved progress remain. If the trainer stops unexpectedly, the heartbeat timeout restores 1× after approximately 2.5 seconds.

## Features

- One EXE: move or rename it freely; the game installation path is detected automatically.
- Multiplies enemy kill rewards and early-wave bonuses. Starting gold, tower costs, sell refunds, gems, and lives remain unchanged.
- Works with the original Steam game and saves without overwriting installation files.
- Minimal Chinese interface with mouse dragging, +/− buttons, and arrow-key control.

## Compatibility and files

Requires Windows x64 and .NET Framework 4.8. Only the supported **6.4.46** executable/runtime hashes are accepted; game updates may require adaptation. Use a legally installed game and run both applications under the same user privileges.

The embedded module is extracted automatically to `%TEMP%\KRGoldTrainer`. Existing local saves are backed up to `%LOCALAPPDATA%\KRGoldTrainer\存档备份`. Only the EXE needs to travel with the trainer; copy the backup folder separately if needed.

The trainer loads its own module into the game process and installs an in-memory gold event handler. The module remains until the game exits. Security software may flag this behavior; review the source and release checksums. The tool does not change security settings.

## Build

Requires Windows x64, Python 3.9+, the .NET Framework 4.x `csc.exe`, and MinGW-w64 x64 `gcc` on PATH.

```powershell
python scripts/build.py --test
```

Pass `--gcc "path\gcc.exe"` to select a compiler. Output: `dist/KingdomRushGoldTrainer.exe`. No game files are needed to build.

Tests cover controls, simulated scaling, responsive background connection, and simulated sessions. They do not establish long-term stability across every level. A user confirmed the original connection version in-game; subsequent UI revisions primarily received automated checks.

## License

Original project code is available under the [MIT License](LICENSE). No game executables, game scripts, third-party game runtimes, saves, or backups are distributed. Kingdom Rush and its trademarks belong to their respective owners. This is an unofficial tool.
