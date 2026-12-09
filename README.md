# NORCOM Optimize - downloads

**NORCOM Optimize** is a free game booster for Windows. It finds your games on every drive (Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net, Riot and more), boosts them automatically while you play, and keeps your RAM in good shape. It also has extras for Project Zomboid, Minecraft and Tarkov.

This repository only holds **release downloads** and the update manifest (`latest.json`). The source code is kept private.

## Download

Go to **[Releases](https://github.com/Jefftey97/norcom-optimize-releases/releases/latest)** and pick one:

| File | What it is |
| --- | --- |
| `NorcomOptimize-Setup-<version>.exe` | **Installer (recommended).** Installs for your Windows account only, so no admin rights are needed. It adds a Start menu shortcut (and a Desktop shortcut if you want one), shows up in *Settings > Apps* with a normal Uninstall, and keeps your settings when you upgrade. |
| `NorcomOptimize-Portable-<version>.zip` | Portable copy. Unzip it anywhere and run `NorcomOptimize.exe`. Settings are saved next to the exe. |
| `SHA256SUMS.txt` | SHA-256 fingerprints of the two files above. |

Requirements: Windows 10 or 11 (64-bit). .NET Framework 4.8 is already built into Windows, so there's nothing else to install.

### "Windows protected your PC"

The app isn't code-signed, so Windows SmartScreen may warn the first time. Click **More info > Run anyway**.
If you want to check the file first, run this in PowerShell and compare the result with `SHA256SUMS.txt`:

```powershell
Get-FileHash .\NorcomOptimize-Setup-2.1.0.exe -Algorithm SHA256
```

## What it does

- **Optimize**: closes the background apps you tick before you play. Java, Steam, Discord, game servers, anti-virus and the NVIDIA driver are never closed, and **Restore** reopens everything.
- **Game Mode**: one click before Zomboid, Minecraft or Tarkov. Everything goes back to normal when you end it.
- **Memory**: automatic standby-memory cleaning (like ISLC). Windows asks for admin only when you turn this on. If you already use ISLC, pick one or the other.
- **Zomboid**: sets the game's memory (-Xmx) for your PC, with a backup and Undo. It also checks ZombieBuddy, and **Bundle my logs** zips your crash logs onto the Desktop.
- **Health**: a read-only check of RAM, VRAM and what's using memory.

## Updates

The app checks this repository's `latest.json` at most **once a day**. You can turn that off on the Health tab, and the **Check for updates** button there runs a check whenever you like.
When a new version exists, the app shows you what's new. If you click to update, it downloads the file, checks its **SHA-256** fingerprint against `latest.json`, and only then:

- **installed copy**: opens the installer window, where you click Upgrade;
- **portable copy**: swaps the new exe in next to the old one (the old one is kept as `NorcomOptimize.exe.old`).

Nothing is ever installed silently. The app also never sends your data anywhere: the update check is a plain download of `latest.json`.

## Uninstall

Go to *Settings > Apps > Installed apps > NORCOM Optimize > Uninstall*. The uninstaller asks whether to delete your settings too; by default it keeps them.
