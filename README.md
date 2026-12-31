<div align="center">

# SAM 2027.1 (7.1.0)

**Portable Steam Achievement & Stats Manager — Modernized 2027 Release**

Inspired by and enhancing [`gibbed/SteamAchievementManager`](https://github.com/gibbed/SteamAchievementManager)  
Enhanced & packaged by **Moduka Mandal**

[![Release](https://img.shields.io/badge/release-v7.1.0-brightgreen)](https://github.com/ModukaMondal/SAM-2027/releases/tag/v7.1.0)
[![Platform](https://img.shields.io/badge/platform-Windows%20x86%20%28.NET%204.8%29-blue)](https://github.com/ModukaMondal/SAM-2027/releases/tag/v7.1.0)
[![Upstream License](https://img.shields.io/badge/upstream-Zlib-informational)](https://github.com/ModukaMondal/SAM-2027/blob/main/README.md)
[![Enhancements License](https://img.shields.io/badge/enhancements-MIT-yellow)](https://github.com/ModukaMondal/SAM-2027/releases/tag/v7.1.0)

[Download Portable ZIP](https://github.com/ModukaMondal/SAM-2027/releases/download/v7.1.0/SAM-2027.1-portable.zip) · [Download Source ZIP](https://github.com/ModukaMondal/SAM-2027/releases/download/v7.1.0/SAM-2027.1-source.zip) · [SHA256SUMS.txt](https://github.com/ModukaMondal/SAM-2027/releases/download/v7.1.0/SHA256SUMS.txt)

</div>

---

## Highlights & Features

- **Zero-Footprint Portability (`./data/`):** Stores config, caches, and logs locally under `./data/` with atomic writes and corrupt-config quarantine (no registry writes or background services).
- **Crash-Free Startup (2027 Fixes):** Removed legacy WCF/`DiagnosticUtility` serialization crashes and broken `<configSections>` entries in `.exe.config`.
- **High-DPI & Quiet Artwork UI:** Per-monitor DPI scaling (`OnLoad` / `OnDpiChanged`), capped `ImageList` tile placeholders (`Loading...` / `No artwork`), mirror-aware icon downloads, and non-intrusive batch status lines.
- **Safer Bulk & Commit Path:**
  - Pending Steam buffer rollback when `SetAchievement` / `SetStatValue` / `StoreStats` fails.
  - Pending non-protected checkbox edits preserved across filter changes.
  - Explicit bulk-action status/log reporting (`Lock All` / `Invert All` / `Unlock All`).
- **Protected Achievement Guard Intact:** Server/publisher-enforced achievements (e.g., *Ghost Recon Breakpoint*) are flagged as read-only (`protected: Steam-side`) and skipped cleanly without false "dead click" dialogs.
- **Clean Distribution:** No bundled Valve/Steamworks redistributables (`steamclient.dll`, `steam_api*.dll`) or PDBs in release archives; verified with **98/98 offline tests**.

---

## Downloads & Checksums (v7.1.0)

| Archive | Purpose | SHA-256 |
| --- | --- | --- |
| `SAM-2027.1-portable.zip` | Ready-to-run Windows x86 portable build | `6b8cdf271c04afc54d4650beab4b4842d8b116ab66f404ff96a742e4021571e4` |
| `SAM-2027.1-source.zip` | Full source (`SAM.API`, `SAM.Core`, `SAM.Game`, `SAM.Picker`, `SAM.Tests`) | `5dfd48de85abd7475ef0ab1992fbd6e77667330a598199e5fd045ca2aeb31d2c` |

---

## Quick Start

1. Open [**Releases → v7.1.0**](https://github.com/ModukaMondal/SAM-2027/releases/tag/v7.1.0) on the right.
2. Download `SAM-2027.1-portable.zip` and verify its SHA-256 against `SHA256SUMS.txt`.
3. Extract to a local folder, sign in to the **Steam** desktop client, and run `SAM.Picker.exe` (or `SAM.Game.exe <AppID>`).

---

## Important Notes

- **Live Steam Required:** Client-side achievement/stat edits require Steam running and logged in; server-side/protected titles cannot be bypassed locally.
- **Verification Scope:** Live mutation & rollback were verified on non-protected **Spacewar (App 480)**; stat-grid rollback, multi-monitor DPI visuals, and full CDN mirror sweeps remain manual/future checks.

---

## Credits & Licensing

- **Original Inspiration & Base Code:** [`gibbed/SteamAchievementManager`](https://github.com/gibbed/SteamAchievementManager) by Rick / gibbed — **Zlib License** (upstream notices preserved).
- **2027 Enhancements, Tooling & Release Packaging:** **Moduka Mandal** — **MIT License** (`LICENSE-MIT` included inside both release archives).