# Steam Achievement Manager — 2027.1 fork (7.1.0)

Steam Achievement Manager (SAM) manages achievements and statistics for Steam
games. It requires the [Steam client](https://store.steampowered.com/about/),
a Steam account, and network access. Steam must be running and an account must
be signed in.

This project is **inspired by and enhances**
[gibbed/SteamAchievementManager](https://github.com/gibbed/SteamAchievementManager)
by Rick (gibbed), whose original Zlib-licensed codebase is preserved here.
The 2027 enhancements — hardening, crash fixes, the portable `.\data\` layout,
the offline test suite, build/test scripts, and release packaging — are
authored by **Moduka Mondal** and released under the **MIT License**
(`LICENSE-MIT`). Upstream portions remain under Zlib (`LICENSE.txt`); see
`THIRD_PARTY_NOTICES.md` for the exact split.

The upstream stack (C#, WinForms, `net48`, x86) is kept intact; the fork
hardens it, fixes crashes, moves all runtime state under `.\data\`, and adds
an offline test suite.

## What changed in 2027.1

- **No WCF serialization / no first-run config crash.** `data/config.json` is
  read and written by a small in-house UTF-8 JSON reader/writer in `SAM.Core`
  (no `DataContractJsonSerializer`, no `System.Runtime.Serialization`
  dependency). The earlier `System.Runtime.Serialization.DiagnosticUtility`
  `TypeInitializationException` was caused by `app.config` re-declaring the
  built-in `System.Windows.Forms.ApplicationConfigurationSection` in
  `<configSections>`; both `app.config` files are fixed and guarded by tests.
  `SAM.Picker.exe --smoke-test` and `SAM.Game.exe --smoke-test` run a
  non-interactive first-run verification (config, configuration system,
  resources, `./data/`) without dialogs.
- **Portable state.** Config, logs, and caches live under `.\data\` next to the
  executable. No registry writes, no `%APPDATA%` scatter, no background
  services. Mutable JSON/cache files are written atomically; corrupt files are
  quarantined (`.corrupt-<timestamp>` + `.reason.txt`), never silently
  overwritten. See [docs/DATA_LAYOUT.md](docs/DATA_LAYOUT.md).
- **Crash fixes and error handling.** Null/zero Steam interface pointers now
  produce structured failures instead of access violations or
  `NullReferenceException`. Steam not running, not signed in, app mismatch,
  and EResult failures show actionable messages. See
  [docs/AUDIT_FINDINGS.md](docs/AUDIT_FINDINGS.md).
- **Stat validation.** Integer/float stat edits are parsed culture-correctly
  and validated against protected, increment-only, min, max and max-change
  rules before calling Steam; invalid entries show an inline row error.
- **Offline/threading fixes.** Game-list download and icon/logo fetching run
  off the UI thread with timeouts and CDN mirror fallbacks; the picker checks
  ownership in small UI-thread chunks so it no longer freezes.
- **Protected achievements stay protected (Steam/publisher limitation).**
  Achievements marked protected in Steam's stats schema (for example Ghost
  Recon Breakpoint) are enforced server-side by Steam/publisher. SAM keeps the
  guard intact - it does not attempt any bypass. Protected rows are tinted dark
  red, show a tooltip, a "protected: Steam-side" hint next to the filter box and
  a status-bar explanation when clicked. Lock All / Invert All / Unlock All
  report toggled and skipped-protected counts in the status bar and write one
  log line per action; when every visible achievement is protected the status
  reads e.g. `Unlock All skipped: all 50 visible achievement(s) are protected
  (Steam/publisher, server-side); nothing changed.` and nothing is toggled.
  `StoreAchievements` never sends protected rows to Steam. Verified live:
  `SAM.Game.exe 480` (Spacewar, 5 non-protected achievements) unlocked and
  locked all 5 through the toolbar and Commit Changes with the state persisting
  across process restarts; `SAM.Game.exe 2231380` (Ghost Recon Breakpoint,
  50/50 protected) left all 50 rows unchanged and reported the skip in the
  status bar and log. This is a Steam/publisher limitation, not a crash.
- **Commit rollback and pending edits.** Commit Changes records what Steam
  accepted per achievement and per stat and restores Steam's pending client
  buffer to the pre-commit values if `SetAchievement`, `SetStatValue` or
  `StoreStats` fails, so an aborted commit cannot be flushed by a later store.
  The filter box and locked/unlocked toggles keep unsaved checkbox edits
  instead of reloading rows from Steam's stored state (an explicit Refresh
  still discards them).
- **Quiet artwork loading.** Achievement icons report aggregate progress in the
  status bar (`Icons: done/total`) and one summary log line per batch instead of
  a warning per failed icon; a short status summary clears itself. Picker tiles
  use subtle "Loading..." / "No artwork" placeholders (no raw blank tiles),
  deprioritize CDN hosts that keep failing, cap tile requests at 10 s, and log
  one summary line per tile batch.
- **Methods and compatibility.** Existing `SAM.API` interfaces, callbacks and
  vtable layouts are unchanged. New enum members are appended only.
- **Tests.** A dependency-free test exe (`SAM.Tests`) exercises parsers,
  validation, config/cache atomicity, URL building, error messages and
  resource loading.

Full details and limitations: [RELEASE_NOTES.md](RELEASE_NOTES.md).

## Layout

| Path | Contents |
| --- | --- |
| `SAM.API/` | Steam client interop (`steamclient.dll`, ISteam* wrappers) |
| `SAM.Core/` | New in 2027: config, data layout, parsing, validation, diagnostics (MIT) |
| `SAM.Game/` | Achievement/stat manager UI |
| `SAM.Picker/` | Game picker UI |
| `SAM.Tests/` | New in 2027: offline test runner (MIT) |
| `docs/` | Building, testing, data layout, audit findings |
| `build.cmd`, `test.cmd` | One-line build/test entry points |

Release outputs land in `upload\` (`SAM.Game.exe`, `SAM.Picker.exe`,
`SAM.API.dll`, `SAM.Core.dll` and the `System.Resources.Extensions` runtime
dependencies).

## Build and test

Requires a .NET SDK (tested with 10.0.405; any SDK that can target `net48` with
the `Microsoft.NETFramework.ReferenceAssemblies.net48` package works) and
Windows for running the WinForms apps.

```bat
build.cmd
test.cmd
```

Exact commands and prerequisites: [docs/BUILDING.md](docs/BUILDING.md) and
[docs/TESTING.md](docs/TESTING.md).

## Releases and licensing

- **Inspired by and enhancing** `gibbed/SteamAchievementManager` (Rick / gibbed)
- Upstream SAM code: Zlib — `LICENSE.txt` (Copyright (c) 2024 Rick / gibbed)
- 2027 fork enhancements, tooling, scripts, packaging: MIT — `LICENSE-MIT`
  (Copyright (c) 2026-2027 **Moduka Mondal**)
- Combined mapping, icons and build-time packages: `THIRD_PARTY_NOTICES.md`

No Valve or Steamworks binaries (`steamclient.dll`, `steam_api*.dll`, ...) are
included in this source tree or in the release zips. SAM loads
`steamclient.dll` at runtime from the local Steam installation.

## Attribution

Most icons are from the [Fugue Icons](https://p.yusukekamiyamane.com/) set.
Upstream project: [gibbed/SteamAchievementManager](https://github.com/gibbed/SteamAchievementManager).
