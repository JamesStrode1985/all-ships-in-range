# All Ships in Range

A single-player space combat playtest for Windows x64. The prologue includes three connected missions at Earth, Pluto and Neptune.

**[Playtest website](https://jamesstrode1985.github.io/all-ships-in-range/)** · [Watch the trailer](https://jamesstrode1985.github.io/all-ships-in-range/#trailer) · [Windows releases](https://github.com/JamesStrode1985/night-ferry/releases) · [Credits and notices](NOTICES.txt)

[![Watch the All Ships in Range cinematic trailer](images/all-ships-in-range.jpg)](https://jamesstrode1985.github.io/all-ships-in-range/#trailer)

**Night Ferry is now All Ships in Range.** Version 0.49.3 brings the new title to the three-mission prologue. Your saves, settings and unlocks carry over. The trailer also shows battles from the wider campaign.

Download **[NightFerry.exe for Windows x64](https://github.com/JamesStrode1985/night-ferry/releases/download/v0.49.3/NightFerry.exe)** (249.4 MiB). It contains the complete prologue. GitHub’s source archives contain the website.

## First flight

1. Save the executable to a folder on your PC. Version 0.49.3 is unsigned.
2. Compare its SHA-256 hash with the [release checksum](https://github.com/JamesStrode1985/night-ferry/releases/download/v0.49.3/SHA256SUMS.txt). In PowerShell, from that folder, run `Get-FileHash .\NightFerry.exe -Algorithm SHA256`.
3. Run **NightFerry.exe**. Choose **New Game**, pick an empty slot and follow the highlighted switches to launch.

Use **Esc** for controls. Your campaign saves locally.

## Updating an older copy

If you have 0.49.2, restart Night Ferry while online and select **Download v0.49.3**. If you have 0.49.1 or earlier, download this release manually. Verify the file, close the game and replace the old EXE. The filename stays **NightFerry.exe** for compatibility. Launch the new file and choose **Continue** or **Load Game**. On the same Windows account, saves and settings stay under `%APPDATA%\Godot\app_userdata\Night Ferry`. Back up this folder before returning to an older version.

## Automatic update checks

The title screen checks GitHub once per launch. When a newer Windows build is available, click **Download**, press **U** or use **Y** on a controller. The browser downloads the new EXE. You still choose when to close the game and replace the old file.

You can keep playing offline. To skip the check entirely, launch with `NightFerry.exe -- --offline`.
