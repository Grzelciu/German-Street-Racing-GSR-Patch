# GSR Patch for German Street Racing

Unofficial patch for **German Street Racing** (Team6 Game Studios, 2006) that fixes some problems on newer versions of Windows.
It is a single `d3d9.dll` proxy placed next to `GSR.exe`. **No original game files are modified**.

### NOTE
The patch was developed for the **Polish version** of the game (`1.0`) and was also tested on that version. 
There is **no guarantee** that it will work on other versions of the game.

Playing over the internet is **not** covered: the game's master server (`team6-games.com`)
no longer provides the lobby service. LAN or a virtual LAN (Radmin VPN, ZeroTier, ...) works.

### Fixed

- **Crash when creating a multiplayer game.** The session reset deleted two network
  objects that had already been freed by a failed host start (use-after-free / double
  free). The two stale-pointer deletes are skipped. (`0x5123F3`, `0x51243D`)
  
- **"Create local game" / "Create internet game" did nothing.** The listen-socket helper
  treated `inet_addr("")` == `INADDR_NONE` as an error, so the server never started.
  The value is now treated as `INADDR_ANY`. (`0x578ED0`)
  
- **Crashes during multiplayer races** (access violation at `GSR.exe+0x3B7A`, host and
  client). The trail/skid-mark renderer wrote vertices through a pointer returned by a
  `Lock()` wrapper that ignores failures. A guard now skips building the mesh when the
  vertex or index pointer is NULL. (`0x40502E`, `0x40505A`, code caves at `0x543100`/`0x543140`)

## Installation

1. Download the latest release from **[Releases](../../releases)**.
2. Use the **original, unmodified** `GSR.exe`.
3. Copy `d3d9.dll` and `GSR_NoTrails.txt` into the game folder (next to `GSR.exe`).
4. Start the game. To uninstall, delete `d3d9.dll`

Optional file `GSR_NoTrails.txt` in the game folder: disables trail mesh building completely.
The fix for the trail crash is a safety guard.

## Building

Requirements: Linux (or WSL), GNU binutils (`as`, `ld`, `objcopy`, `nm`), Python 3.
No Windows toolchain is needed: the PE32 file is written by `tools/build_dll.py`.

```
make          # build/d3d9.dll
make test     # native tests, no game files needed (needs gcc with -m32 support)
```

## Credits

- Patch: **Grzelciu**
- Multiplayer testing: **Ace480**, thanks for testing the multiplayer over Radmin VPN!

Not affiliated with Team6 Game Studios or the owners of *German Street Racing*/Engine Six.
This repository contains no game code or assets: only addresses and short byte sequences
for patching a copy of the game you legally own. Provided as is, without warranty.
Antivirus software may flag any DLL that patches another process's memory; the source
is here so you can review and build it yourself.
