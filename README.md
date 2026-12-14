# CUROOT Desktop Releases

Official release distribution repository for **CUROOT Desktop** (Windows, macOS, and Linux installers and signed auto-updater manifests).

> **Note:** This repository hosts compiled release artifacts only. No source code is stored here.

## Official Downloads

- Website download page: https://curoot.crediblecreate.com/download
- Latest desktop installers: [GitHub Releases](https://github.com/Anshuman-Ai/Curoot-CRM/releases/latest)

## Supported Platforms

| Platform | Package | Target |
| :--- | :--- | :--- |
| Windows | `.exe` (NSIS) | Windows 10 / 11 (64-bit) |
| macOS | `.dmg` | Apple Silicon (`aarch64`) & Intel (`x86_64`) |
| Linux | `.AppImage` | x64 (`ubuntu-22.04`+) |

## Security & Verification

- In-app auto-updates are cryptographically signed with Tauri Ed25519 keys (`latest.json` + `.sig` files) and verified before installation.
- Official release checksums (SHA-256) are published per asset on each release and surfaced on https://curoot.crediblecreate.com/download.
