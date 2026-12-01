# HA DeskLink v5.0 — Windows · Linux · macOS

[![Build](https://img.shields.io/github/actions/workflow/status/TechFlipsi/ha-desklink/release.yml?branch=main&label=Build)](https://github.com/TechFlipsi/ha-desklink/actions)
[![Version](https://img.shields.io/github/v/release/TechFlipsi/ha-desklink?label=Version)](https://github.com/TechFlipsi/ha-desklink/releases/latest)
[![License](https://img.shields.io/github/license/TechFlipsi/ha-desklink?label=License)](https://github.com/TechFlipsi/ha-desklink/blob/main/src/windows/LICENSE)
[![Downloads](https://img.shields.io/github/downloads/TechFlipsi/ha-desklink/total?label=Downloads)](https://github.com/TechFlipsi/ha-desklink/releases)
[![Discord](https://img.shields.io/discord/1496261911677894867?label=Discord)](https://discord.com/invite/zHPhQ7EaqH)

**Home-Assistant-Desktop-Companion für Windows, Linux und macOS** – alles unter einem Dach: Sensordaten, Systemstatus und Steuerelemente live auf dem Desktop. Kein Browser, kein Umweg.

> 🌍 **One repo, all platforms:** HA DeskLink connects your PC directly with Home Assistant – sensor data, system status and controls live on your desktop. No browser, no detour.

🌐 **Landing Page:** [techflipsi.github.io/ha-desklink](https://techflipsi.github.io/ha-desklink/)

## ⬇️ Downloads

| Plattform | Download | Status |
|---|---|---|
| **Windows** 10/11 | [HA_DeskLink_Setup.exe](https://github.com/TechFlipsi/ha-desklink/releases/latest/download/HA_DeskLink_Setup.exe) — Installer mit Auto-Update | ✅ Aktiv gepflegt |
| **Linux** x64 · ARM64 | [Releases](https://github.com/TechFlipsi/ha-desklink/releases/latest) — tar.gz, systemd-Daemon, XDG-Autostart | ⚠️ Aktiv entwickelt, wenige echte Tester — Bugs wahrscheinlich, bitte melden |
| **macOS** Intel · Apple Silicon | [v4.4.2](https://github.com/TechFlipsi/ha-desklink/releases/tag/v4.4.2) | ⏸️ Entwicklung pausiert — Fortsetzung, sobald mehr macOS-Nutzer und Tester dazukommen |

Alle Versionen: [Releases](https://github.com/TechFlipsi/ha-desklink/releases)

## 📁 Plattformen & Dokumentation

| Plattform | Code | Anleitung | Changelog |
|---|---|---|---|
| Windows | [src/windows](src/windows) · [README](src/windows/README.md) · [README_EN](src/windows/README_EN.md) | [MANUAL](src/windows/MANUAL.md) · [GUIDE](src/windows/GUIDE.md) · [HASS.Agent-Vergleich](src/windows/COMPARISON.md) | [CHANGELOG](src/windows/CHANGELOG.md) |
| Linux | [src/linux](src/linux) · [README](src/linux/README.md) · [README_EN](src/linux/README_EN.md) | [MANUAL](src/linux/MANUAL.md) | [CHANGELOG](src/linux/CHANGELOG.md) |
| macOS | [src/mac](src/mac) · [README](src/mac/README.md) · [README_EN](src/mac/README_EN.md) | [MANUAL](src/mac/MANUAL.md) | [CHANGELOG](src/mac/CHANGELOG.md) |

## 🧪 Tester gesucht — Linux & macOS

Linux läuft aktiv, hat aber wenige echte Tester. macOS ist pausiert, weil Mac-Hardware und Tester fehlen.
Melde dich: [Tester-Issue #1](https://github.com/TechFlipsi/ha-desklink/issues/1) · [Discord](https://discord.com/invite/zHPhQ7EaqH) · techflipsi@kirchweger.de

<!-- SEO: home assistant desktop app, home assistant companion, home assistant windows, home assistant linux, home assistant macos, hass desktop, smart home desktop widget -->

## 🏗️ Repo-Struktur

```
ha-desklink/       Landing Page im Root (GitHub Pages: index.html, Impressum, Datenschutz)
├── src/windows/   Windows-App (C#/.NET, Inno-Setup-Installer)
├── src/linux/     Linux-App (C#/.NET, systemd + XDG)
├── src/mac/       macOS-App (C#/.NET, pausiert bei v4.4.2)
└── .github/       Release-Workflow (Windows + Linux), macOS-Build (dispatch)
```

Frühere Einzel-Repos (`ha-desklink-windows/-linux/-mac`) sind in dieses Repo konsolidiert und archiviert — komplette Commit-Historien sind mit dabei.

## 📄 Lizenz

MIT — je Plattform-Ordner ([src/windows/LICENSE](src/windows/LICENSE), [src/linux/LICENSE](src/linux/LICENSE), [src/mac/LICENSE](src/mac/LICENSE)), Credits: [CREDITS.md](src/windows/CREDITS.md).
