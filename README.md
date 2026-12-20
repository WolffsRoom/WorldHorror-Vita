<div align="center">
  <a href="assets/VitaScreen.png"><img src="assets/VitaScreen.png" alt="WORLD OF HORROR on PlayStation Vita" width="900"></a>

[**Wolff's Store**](https://wolffsroom.github.io/WolffsRoomSite/) · [**Releases**](https://github.com/WolffsRoom/WorldHorror-Vita/releases) · [**Report a bug**](https://github.com/WolffsRoom/WorldHorror-Vita/issues) · [**Original game on Steam**](https://store.steampowered.com/app/913740/WORLD_OF_HORROR/)

<div align="center">
  <a href="WoH-logo"><img src="https://github.com/user-attachments/assets/2c02496a-6f91-46ca-8d8e-866b61cedd6e" alt="WORLD OF HORROR on PlayStation Vita" width="400"></a>


*SOMETHING TRULY EVIL KNOWS WHERE YOU LIVE* <br>
*An unofficial native PlayStation Vita port by **Wolff's Room**.*

<a href="https://github.com/WolffsRoom/WorldHorror-Vita/releases/latest"><img src="https://img.shields.io/github/v/release/WolffsRoom/WorldHorror-Vita?style=for-the-badge&color=brightgreen&logo=github" alt="Latest public release"></a>
<a href="https://github.com/WolffsRoom/WorldHorror-Vita/releases"><img src="https://img.shields.io/github/downloads/WolffsRoom/WorldHorror-Vita/total?style=for-the-badge&color=blue&logo=github" alt="Downloads"></a>
<br>
<a href="https://manuals.playstation.net/document/pb/psvita/index.html"><img src="https://img.shields.io/badge/PLATFORM-PS%20VITA-003791?style=for-the-badge&logo=playstation&logoColor=white" alt="Platform: PS Vita"></a>
<img src="https://img.shields.io/badge/STATE-PLAYABLE-brightgreen?style=for-the-badge" alt="State: Playable">
<br>
</div>
</div>

---

## Contents

[About](#about-the-project) · [Status](#current-status) · [Screenshots](#screenshots) · [Controls](#controls) · [Vita Features and Options](#vita-features-and-options) · [Technical Adaptations](#port-specific-adaptations) · [Installation](#installation) · [Tools and Workflow](#tools-and-development-workflow) · [Structure](#folder-structure) · [Credits](#credits) · [AI Notice](#ai-notice) · [Disclaimer](#disclaimer)

## About the project

**WORLD OF HORROR Vita** is an unofficial native PlayStation Vita port of the 1-bit cosmic horror RPG **WORLD OF HORROR**.

Instead of emulating or streaming another platform, the port runs the original GameMaker Studio 2 (WAD 17) bytecode natively on PlayStation Vita hardware through **Butterscotch**, **VitaGL**, and **OpenAL**. The goal is to preserve the game's stark 1-bit and 2-bit pixel art, all 74 color palettes, chiptune soundtrack, turn-based combat, and eldritch investigations while adapting its rendering, controls, memory footprint, and readability to the Vita's 5-inch `960 × 544` display.

## Current status

| Item | Status |
| --- | --- |
| Build | `v0.11-test` — Beta test build playable on physical PS Vita hardware, with ongoing testing and optimization |
| Title ID | `WOHVITA01` |
| Resolution | `960 × 544` native output (from the `670 × 370` game canvas with 4 selectable screen sizing modes) |
| Clock profile | `444 / 222 / 222 / 166 MHz` |
| Glyphs and saves | Native PlayStation glyphs (`OS_PS4` mode) with local saves in `ux0:data/woh/save/` |
| Languages | All original languages plus integrated **Brazilian Portuguese (`PORTUGUÊS (BR)`)** option |

Full multi-mystery runs, all endings, and further `main_room` draw optimizations remain under active hardware testing.

## Screenshots

<table align="center">
  <tr>
    <td align="center"><a href="assets/Prints/Main%20Menu.png"><img src="assets/Prints/Main%20Menu.png" alt="Main Menu on PlayStation Vita" width="300"></a><br><sub>Main menu</sub></td>
    <td align="center"><a href="assets/Prints/Bem-vindo.png"><img src="assets/Prints/Bem-vindo.png" alt="Welcome screen" width="300"></a><br><sub>Welcome</sub></td>
    <td align="center"><a href="assets/Prints/Start%20Game.png"><img src="assets/Prints/Start%20Game.png" alt="New playthrough setup" width="300"></a><br><sub>New run setup</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/Prints/Selecionar%20Misterio.png"><img src="assets/Prints/Selecionar%20Misterio.png" alt="Mystery selection board" width="300"></a><br><sub>Mystery selection</sub></td>
    <td align="center"><a href="assets/Prints/Horror.png"><img src="assets/Prints/Horror.png" alt="Investigation and horror event" width="300"></a><br><sub>Investigation and events</sub></td>
    <td align="center"><a href="assets/Prints/Fight.png"><img src="assets/Prints/Fight.png" alt="Turn-based combat encounter" width="300"></a><br><sub>Combat</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/Prints/Talking.png"><img src="assets/Prints/Talking.png" alt="Dialogue and character encounter" width="300"></a><br><sub>Dialogue</sub></td>
    <td align="center"><a href="assets/Prints/Car.png"><img src="assets/Prints/Car.png" alt="Exploration scene" width="300"></a><br><sub>Exploration</sub></td>
    <td align="center"><a href="assets/Prints/Controll.png"><img src="assets/Prints/Controll.png" alt="Controls overview" width="300"></a><br><sub>Controls</sub></td>
  </tr>
</table>

<sub>Captures taken on PlayStation Vita hardware (`960 × 544`). Visual details and UI options continue to evolve between test builds.</sub>

## Controls

<div align="center">
  <a href="assets/controls.png"><img src="assets/controls.png" alt="PS Vita in-game control layout" width="900"></a>
</div>

<br>

| Input | Action |
| --- | --- |
| **Left Stick / D-Pad** | Move the cursor and navigate menus / UI anchors |
| **Cross (`✕`)** | Confirm, click, and interact |
| **Circle (`○`)** | Cancel / go back |
| **Square (`□`) / Triangle (`△`)** | Context-sensitive UI and combat shortcuts |
| **L / R Triggers** | Switch tabs and context-sensitive navigation |
| **START** | Open in-game manual (hold to abandon the current run) |
| **SELECT** | Cycle between the 4 screen sizing modes (CRT bezel, Far, Near, Fullscreen Zoom) |
| **Right Stick** *(Lupa ON)* | **Up / Down**: smooth Zoom In / Zoom Out (up to 2.4×) · **Left / Right**: pan camera horizontally |
| **Right Stick** *(Lupa OFF)* | Secondary precision cursor movement (original console behavior) |
| **Front Touchscreen** | Direct cursor positioning and tap-to-click. Tapping the sticky note on the left CRT bezel also cycles display modes |

## Vita features and options

### Native `PS VITA` settings panel

A Vita-specific settings panel is integrated directly into the game's native **Options** screen, rendered with the active 1-bit/2-bit palette, Silver pixel font, and native cursor/touch interaction. Both settings are saved automatically to `ux0:data/woh/vita_settings.cfg`.

| Option | Behavior |
| --- | --- |
| **Cursor Speed** (`5–35`) | Adjusts analog cursor speed beyond the default console cap and persists across restarts. |
| **Lupa / Magnifier** (`ON` / `OFF`) | Enables Right-Stick zoom and horizontal pan independently of the `SELECT` screen modes. When zoomed in, moving the cursor near any edge of the screen smoothly pans the camera so the entire `670 × 370` canvas stays reachable. |

### Screen sizing modes (`SELECT`)

Press **SELECT** at any time to cycle through four display presets (persisted to `ux0:data/woh/display.cfg`):

1. **CRT Bezel (Far — 83%)**: Custom 1-bit CRT monitor bezel framing the full `670 × 370` canvas with zero pixel clipping.
2. **Far (90%)**: Clean borderless view at 90% scale.
3. **Near (100%)**: Aspect-preserving `960 × 530` view.
4. **Zoom (Fullscreen)**: Edge-to-edge `960 × 544` output with zero black bars.

### Legibility and localization

- **Brazilian Portuguese (`PORTUGUÊS (BR)`)** is integrated natively in the Language tab.
- In Latin languages, tiny `silver_small` / `silver_vsmall` fonts are automatically promoted to `silver_big` for sharper readability and full accented character support on the Vita's 5-inch screen.
- Custom 1-bit **PS Vita controls diagram** replaces the original PS4 DualShock 4 diagram in the in-game manual (`START`).

## Port-specific adaptations

| Area | Vita adaptation |
| --- | --- |
| **Audio** | 38 large embedded PCM WAV tracks transcoded to OGG Vorbis (160 kbps) and streamed directly from `AUDO` on a dedicated CPU core via OpenAL and `stb_vorbis` (`woh_data.pak`: ~330 MiB → `57.87 MiB`). |
| **Textures and Palettes** | 41 `2048 × 2048` atlas pages pre-compressed to BC3 (DXT5) `.pvr` (`woh_tex.pak`: `164.02 MiB`) with a `144 MiB` VRAM LRU budget. Palette page `page_003` (all 74 1-bit/2-bit palettes) stays permanently pinned in lossless RGBA8888 for exact palette lookup. |
| **Shaders** | All 4 original shaders (`shd_pal_swapper`, `shd_composite`, `shd_composite_two`, `shd_dynadither`) natively reimplemented for VitaGL (GLES2 / Cg). |
| **Native C Fast-Paths** | Hot per-frame GML scripts (`draw_wavy`, `draw_sprite_tiled_area`) accelerated natively in C inside `woh_native_builtins.c`. |
| **Upstream Bugfixes** | Fixed `obj_cursortrail` invisible-instance leak (which previously accumulated 5,800+ instances and dragged FPS down to ~12 FPS) and fixed the end-screen `ConsolesCheckContinuePressed` input bleed-through that caused an immediate restart before showing the end screen. |
| **Packaging** | Game data packed into two 64-byte-aligned BPAK v1 archives (`woh_data.pak` and `woh_tex.pak`) with custom LiveArea assets, loading screen, PS Vita controls diagram, and Wolff's Room startup intro. |

## Installation

> [!IMPORTANT]
> This port requires the game's data files (`woh_data.pak` and `woh_tex.pak`), which are **not** distributed in GitHub Releases and are available exclusively through [**Wolff's Store**](https://wolffsroom.github.io/WolffsRoomSite/).

1. Download the latest VPK from [GitHub Releases](https://github.com/WolffsRoom/WorldHorror-Vita/releases) and install it via **VitaShell**.
2. Obtain the required data files exclusively through [**Wolff's Store**](https://wolffsroom.github.io/WolffsRoomSite/) and place them in `ux0:data/woh/`:
   - `ux0:data/woh/woh_data.pak`
   - `ux0:data/woh/woh_tex.pak`
3. Launch **WORLD OF HORROR** from the LiveArea.

### Reporting issues

When [reporting a bug](https://github.com/WolffsRoom/WorldHorror-Vita/issues), please include the build version, steps to reproduce, and the diagnostic log from:

```text
ux0:data/woh/woh.log
```

## Tools and development workflow

| Tool / Technology | Role |
| --- | --- |
| **Butterscotch** | Native C GameMaker (WAD 17) runtime and VM adapted for PlayStation Vita |
| **VitaGL and VitaSDK** | OpenGL ES 2.0 / Cg shader backend and ARM softfp cross-compilation toolchain |
| **OpenAL and `stb_vorbis`** | Dedicated-thread OGG Vorbis streaming and SFX playback |
| **Python and PowerShell** | Texture BC3 conversion, OGG audio transcoding, BPAK v1 packing, and Docker VPK builds |
| **Physical PS Vita** | Hardware profiling, touch/stick validation, and crash-dump analysis |

### Building from source

```powershell
# 1. Generate optimized BPAK v1 archives (requires your own game data in data/)
python scripts/build-woh-paks.py

# 2. Cross-compile the VPK via Docker VitaSDK
powershell -ExecutionPolicy Bypass -File scripts/build-woh-vpk.ps1
```

## Folder structure

### Public project page

```text
WorldHorror-Vita/
├── README.md
└── assets/
    ├── VitaScreen.png
    ├── controls.png
    └── Prints/
        ├── Main Menu.png
        ├── Bem-vindo.png
        ├── Start Game.png
        ├── Selecionar Misterio.png
        ├── Horror.png
        ├── Fight.png
        ├── Talking.png
        ├── Car.png
        └── Controll.png
```

### Local development workspace

| Folder | Contents |
| --- | --- |
| `src/` | Vita runner entry point (`playable_main.c`), native GML overrides (`woh_native_builtins.c`), frame pacer, quad renderer, and `CMakeLists.txt` |
| `assets/` | LiveArea artwork, CRT bezel overlay, PS Vita controls diagram, loading screen assets, startup intro, and README screenshots |
| `scripts/` | `build-woh-paks.py` (audio/texture/BPAK pipeline) and `build-woh-vpk.ps1` (Docker VitaSDK VPK builder) |
| `mods/` | Integrated localization assets (Brazilian Portuguese) |
| `artifacts/` | Compiled VPK outputs and release staging |
| `logs/` | Hardware performance logs and `.psp2dmp` crash diagnostics |

## Credits

- **Original game**: Created by **panstasz (Paweł Koźmiński)** and published by **Ysbryd Games**. Please support the creator by purchasing the [official release on Steam](https://store.steampowered.com/app/913740/WORLD_OF_HORROR/) or consoles.
- **PS Vita port**: [Wolff's Room](https://github.com/WolffsRoom) — runtime integration, shaders, VitaGL/OpenAL pipeline, native Vita settings and Lupa magnifier, CRT bezel, LiveArea assets, and hardware testing.
- **Open-source ecosystem**: The **Butterscotch**, **VitaGL**, **VitaSDK**, **OpenAL**, and **PS Vita homebrew** communities for the tools, libraries, and documentation that make native ports possible.

## AI Notice

AI tools assisted with bytecode analysis, compatibility fixes, C fast-path implementation, crash-dump debugging, build scripting, and documentation. **Wolff's Room** oversees all architectural decisions, integration, physical PS Vita testing, and releases.

## Disclaimer

**WORLD OF HORROR** and all of its original artwork, characters, writing, music, and game content belong to **panstasz** and **Ysbryd Games**.

This repository is an independent, unofficial fan project and does **not** distribute commercial game assets or copyrighted data files. It is not affiliated with or endorsed by panstasz, Ysbryd Games, GameMaker / Opera, or Sony Interactive Entertainment.

---

<div align="center" style="background-color: #000000; border: 2px solid #ffffff; border-radius: 12px; padding: 20px; color: #ffffff;">

  <a href="https://wolffsroom.github.io/WolffsRoomSite/">
    <img src="https://github.com/user-attachments/assets/57c4ecdc-c759-41d9-9105-6c10487aad6b" alt="Wolff's Room" width="140">
  </a>

  <p>
    <b>Wolff's Room</b>
  </p>

</div>
