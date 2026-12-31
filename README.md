# SAM 2027.1 (7.1.0)

[![MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE-MIT) [![Zlib](https://img.shields.io/badge/Upstream-Zlib-informational.svg)](LICENSE.txt) [![Windows](https://img.shields.io/badge/Platform-Windows%20net48%20x86-success.svg)](#build--test)

Portable Steam Achievement & Stats Manager by **Moduka Mondal** (fork of gibbed/SAM).

## Highlights
- Zero WCF crash; custom UTF-8 JSON & --smoke-test
- Portable .\data\ state with atomic writes & quarantine
- Safe Steam interop, validation & rollback
- Protected achievements respected & logged
- Offline SAM.Tests suite

## Layout
| Path | Role |
| :--- | :--- |
| SAM.API | Steam interop |
| SAM.Core | Config & validation (MIT) |
| SAM.Game & SAM.Picker | WinForms UI |
| SAM.Tests | Offline tests (MIT) |
| upload | Release binaries |

## Build & Test
build.cmd
	est.cmd

## License
Upstream: Zlib (Rick / gibbed) | 2027 fork: MIT (Moduka Mondal)