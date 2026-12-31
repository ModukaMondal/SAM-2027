# Third-party notices — SAM 2027.1 (7.1.0)

This project is **inspired by and enhances**
[gibbed/SteamAchievementManager](https://github.com/gibbed/SteamAchievementManager)
(upstream Zlib codebase), with 2027 enhancements by **Moduka Mandal** under
the **MIT License**. It combines code under those two licenses and bundles no
Valve/Steamworks binaries.

## 1. Upstream Steam Achievement Manager — Zlib

- Source: `https://github.com/gibbed/SteamAchievementManager`
- Copyright (c) 2024 Rick (rick 'at' gibbed 'dot' us)
- Relationship: this project is a fork inspired by and enhancing the upstream
  codebase; the upstream authors do not endorse it.
- License: Zlib — full text in `LICENSE.txt` (root) and in
  `SAM.API/LICENSE.txt`, `SAM.Game/LICENSE.txt`, `SAM.Picker/LICENSE.txt`.
- Applies to: the original `SAM.API`, `SAM.Game`, `SAM.Picker` sources,
  project files, and the icon/resource assets shipped with those projects.
- Modified in the 2027 fork by Moduka Mandal. Each modified file carries a
  "Modified in 2027 by Moduka Mandal for the SAM 2027.1 fork" line at the top
  and/or inline "2027 fork ..." comments describing the change. The altered
  files are not the original software and must not be represented as such.
  All upstream Zlib notices are kept intact.

## 2. Fork enhancements — MIT (Moduka Mandal)

- Copyright (c) 2026-2027 **Moduka Mandal**
- License: MIT — full text in `LICENSE-MIT`.
- This covers all 2027 enhancements, tooling, tests, build/test scripts, and
  release packaging authored by Moduka Mandal.
- Applies to: `SAM.Core/`, `SAM.Tests/`, `build.cmd`, `test.cmd`,
  `pack.cmd`, `docs/`, `THIRD_PARTY_NOTICES.md`, `RELEASE_NOTES.md`,
  `README.md`, and new files in the existing projects (marked
  "Copyright (c) 2026-2027 Moduka Mandal / SPDX-License-Identifier: MIT"
  or "New in the 2027 fork").
- New or substantially rewritten portions of `SAM.API`, `SAM.Game`,
  `SAM.Picker` are MIT; the surrounding upstream code remains Zlib.

## 3. Icons

- Most icons are from the Fugue Icons set by Yusuke Kamiyamane —
  `https://p.yusukekamiyamane.com/` — as inherited from upstream SAM.
  See the Fugue Icons license at that site.

## 4. Build-time NuGet packages (not redistributed as source)

- `Microsoft.NETFramework.ReferenceAssemblies.net48` 1.0.3 (MIT) —
  reference assemblies used to compile `net48` without a local developer
  pack. `PrivateAssets="all"`; nothing from it is copied to the output.
- `System.Resources.Extensions` 8.0.0 (MIT) — runtime support for WinForms
  `.resx` resources compiled by the .NET SDK. The build copies these runtime
  assemblies next to the executables; they are redistributed under the MIT
  license (copyright .NET Foundation and Contributors):
  `System.Resources.Extensions.dll`, `System.Buffers.dll`,
  `System.Memory.dll`, `System.Numerics.Vectors.dll`,
  `System.Runtime.CompilerServices.Unsafe.dll`.

## 5. Valve / Steamworks

No Valve or Steamworks redistributable is included in this repository or in
the release zips. SAM loads `steamclient.dll` at runtime from the operator's
own Steam installation (`Steam.GetInstallPath`). `steamclient.dll`,
`steam_api.dll`, `steam_api64.dll`, `steamclient64.dll` and any other Valve
binary must never be added to the source tree or packages.
