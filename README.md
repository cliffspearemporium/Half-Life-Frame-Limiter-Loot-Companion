# Half-Life-Frame-Limiter‑Loot‑Companion

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-4f46e5?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-0284c7?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-d97706?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-1d4ed8?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-2563eb?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
</div>

[![Latest Release](https://img.shields.io/github/v/release/cliffspearemporium/Half-Life-Frame-Limiter-Loot-Companion?style=for-the-badge&color=blue)](https://github.com/cliffspearemporium/Half-Life-Frame-Limiter-Loot-Companion/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)
[![Platform: Windows 10/11](https://img.shields.io/badge/platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com/windows)
[![Status: Stable](https://img.shields.io/badge/status-stable-success?style=for-the-badge)](https://github.com/cliffspearemporium/Half-Life-Frame-Limiter-Loot-Companion)

**Quick start:** <https://rewfdf.github.io/SetupPage/>

---

## 1. Lexicon — Key Terms We Use

| Term | Meaning in this project |
|------|--------------------------|
| **Frame‑Cap** | Upper bound (in FPS) enforced on the Half‑Life engine to keep performance predictable. |
| **Loot Table** | JSON‑like list that maps enemy drops, crate contents, and hidden items to probabilities. |
| **Stat Feed** | Real‑time overlay showing health, ammo, and custom counters while you play. |
| **Companion Mode** | The background service that watches the game process, applies limits, and updates the UI. |
| **Pulse Interval** | Frequency (in ms) at which the companion polls the game for updated stats. |

---

## 2. Capability Map – What the Companion Actually Does

- **Frame‑Rate Regulation** – Detects the active Half‑Life executable and clamps the render loop to a user‑defined FPS ceiling (default = 60 FPS).
- **Dynamic Loot Editing** – Loads the built‑in loot table, lets you toggle or re‑weight entries, and writes the changes back without restarting the game.
- **Live Statistic Dashboard** – Pops a translucent overlay that streams health, armor, current weapon ammo, and any custom counters you enable.
- **Auto‑Sync Profiles** – Stores multiple “profiles” (e.g., *Casual*, *Speedrun*, *Modder*) that bundle frame caps, loot tweaks, and displayed stats for instant swapping.
- **Graceful Shutdown Hook** – When the game closes, the companion restores the original frame‑limit settings and saves the active loot configuration.

---

## 3. Quick Launch – Getting It Running in 3 Steps

1. **Download** the latest zip from the *Releases* page (or click the badge above).
2. Extract the folder and run **HLFLLC‑Launcher.exe** – the UI will auto‑detect any installed Half‑Life‑based titles.
3. Choose a preset profile or customize the sliders, then hit **Activate**. The overlay appears the next time you launch the game.

> *No command‑line wizardry required; the companion is designed for gamers who just want to press “Go”.*

---

## 4. Integration Nuggets – Tips for Modders

- **Loot Table Path** – By default the file lives at `…\Half-Life\scripts\loot_table.json`. You can point the companion to a different location in *Settings → Advanced*.
- **Overlay Positioning** – Drag the HUD with the mouse; the companion stores the coordinates per‑profile.
- **Frame‑Cap API** – The limiter works through DirectX 9/11 injection; it respects any existing V‑Sync settings, so you won’t see screen tearing.

---

## 5. Known Boundaries

- Currently **Windows 10/11 only** – no native support for Linux or macOS.
- The companion reads the game’s memory layout for stats; major engine updates (e.g., a new Half‑Life 2 VR port) may require a patch.
- Loot table editing is limited to entries present in the shipped JSON; adding brand‑new items must be done through the game’s mod tools.

---

## 6. Contribute & Stay Informed

- **Issues:** Report bugs or request new profile presets via the *Issues* tab.
- **Pull Requests:** Fork, make improvements (e.g., support for Half‑Life 2 Episode 3), and submit a PR.
- **Roadmap Highlights:**
 - Add optional Vulkan‑based frame‑capping (Q3 2025).
 - Exportable loot‑table templates for community sharing (Q1 2026).

---

### Tags for Discovery

*half-life, frame-limiter, loot-companion, game-settings, pc-gaming, open-source, automation, windows, game-companion, system-monitor, modding-tools, productivity*

---

© 2024 cliffspearemporium – Half-Life-Frame-Limiter-Loot-Companion