# UNCClient
Official client and launcher for the UNC mod on Command &amp; Conquer: Red Alert 2 (ModDB). Developed by UNCStudios2021 to simplify setup, handle automatic patches, configure display and audio settings, and connect players to CnCNet skirmishes and multiplayer matches with ease. Built for commanders diving back into classic RTS battles today.
# UNCClient

**Official Client & Launcher for the UNC Mod — Command & Conquer: Red Alert 2**  
*Developed and maintained by UNCStudios2021*

---

## Overview

**UNCClient** is the dedicated desktop launcher, updater, and multiplayer hub built specifically for the **UNC** modification of *Command & Conquer: Red Alert 2* (hosted on [ModDB](https://moddb.com)). Designed from the ground up to modernize the classic real-time strategy experience, UNCClient removes the hassle of manual file replacements, broken patches, and legacy compatibility tweaks so commanders can jump straight into battle.

Whether you are playing solo skirmishes against enhanced AI, testing new units and factions, or competing online with friends, UNCClient serves as your central command center for everything related to the mod.

---

## Key Features

### Automatic Updates & Patch Management
* **Delta Patching:** Downloads only the newest files and balance updates rather than forcing full multi-gigabyte re-installations.
* **Integrity Verification:** Automatically scans your local mod directory to detect and repair missing, corrupted, or outdated `.mix`, `.ini`, and asset files.
* **Version Tracking:** View detailed changelogs and release notes directly inside the launcher before updating.

### Seamless Multiplayer & Skirmish Integration
* **CnCNet Support:** Built-in matchmaking and lobby integration allowing players to host and join online games without port-forwarding headaches.
* **Custom Skirmish Setup:** Configure starting credits, tech levels, superweapons, crate drops, map pools, and AI difficulty directly from the pre-game lobby.
* **Custom Map Manager:** Easily browse, install, and share community-made maps with teammates before starting a match.

### Modern Hardware & Display Configuration
* **Widescreen & High-DPI Scaling:** Run *Red Alert 2* smoothly on modern 1080p, 1440p, and 4K monitors without stretched aspect ratios or UI clipping.
* **Renderer Selection:** Switch effortlessly between modern graphics wrappers (such as CnC-DDraw, DxWnd, or TS-DDraw) to eliminate black screens, menu lag, and alt-tab crashes on Windows 10 and Windows 11.
* **Audio & Hotkey Customization:** Adjust in-game volume levels, toggle taunts, and customize keyboard shortcuts for faster micro-management.

### Mod & Add-on Management
* **Safe File Isolation:** Keeps mod files cleanly separated from your base *Red Alert 2* / *Yuri's Revenge* installation so your original game stays intact.
* **Optional Sub-Mods & Themes:** Toggle visual packs, custom HUD skins, and extra soundtrack modules with a single click.

---

## System Requirements

* **Operating System:** Windows 7 / 8 / 10 / 11 (64-bit recommended)
* **Base Game:** A clean installation of *Command & Conquer: Red Alert 2* (and *Yuri's Revenge*, if required by the mod) — compatible with EA App, Origin, Steam, and classic retail releases.
* **Framework:** .NET Desktop Runtime / Visual C++ Redistributables (automatically prompted if missing)
* **Storage:** At least 2–4 GB of free disk space for mod assets and future updates
* **Network:** Broadband internet connection required for automatic updates and online multiplayer

---

## Installation & Quick Start

1. **Prepare Your Base Game:** Ensure you have a clean, unmodified installation of *Command & Conquer: Red Alert 2* on your PC.
2. **Download UNCClient:** Grab the latest release installer or archive from the [Releases](https://github.com) tab or our official **ModDB** page.
3. **Extract / Install:** Place the UNCClient files into a dedicated folder (or your game directory, following the installer prompts). *Avoid installing inside `C:\Program Files` if Windows permissions block file updates.*
4. **Launch & Update:** Run `UNCClient.exe` as Administrator on first launch to allow the client to verify your base game files and download the latest UNC mod patches.
5. **Configure Settings:** Open the **Options** menu to select your preferred screen resolution and graphics renderer.
6. **Deploy:** Click **Skirmish** or **Multiplayer** and start commanding!

---

## Troubleshooting

* **Black Screen or Menu Lag:** Open **Options > Display** in UNCClient and switch the graphics renderer (e.g., try `CnC-DDraw`).
* **Updater Stuck or Failing:** Run `UNCClient.exe` as Administrator and ensure your antivirus or Windows Defender is not quarantining the launcher executable.
* **Missing Base Game Files:** Verify that `ra2.mix` and `language.mix` (plus `ra2md.mix` / `langmd.mix` if applicable) exist in your installation folder.

---

## Links & Community

* **ModDB Page:** Search for **UNC** by **UNCStudios2021** on [ModDB](https://moddb.com) for full mod lore, unit showcases, screenshots, and news articles.
* **Bug Reports & Feedback:** Found a launcher bug or balance issue? Open an issue right here on GitHub under the **Issues** tab.

---

## Disclaimer

*Command & Conquer* and *Red Alert 2* are registered trademarks of Electronic Arts Inc. **UNC** and **UNCClient** are non-commercial fan-made projects created by **UNCStudios2021** and are not affiliated with or endorsed by Electronic Arts.
