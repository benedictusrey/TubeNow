<p align="center">
  <img src="icons/icon.png" alt="TubeNow" width="108" />
</p>

<h1 align="center">TubeNow</h1>

<p align="center">
  <strong>A calm, borderless desktop home for YouTube.</strong><br/>
  Built-in HTTP/2 Studio Downloader · Softcoded Subtitles · Local Dual-Engine Shields · Synchronized Audio
</p>

<p align="center">
  <a href="https://github.com/benedictusrey/TubeNow/releases"><img src="https://img.shields.io/github/v/release/benedictusrey/TubeNow?style=flat-square&label=Release&color=c81438" alt="Latest Release" /></a>
  <a href="https://github.com/benedictusrey/TubeNow/releases/tag/v1.5.0"><img src="https://img.shields.io/badge/Tauri%20v2-v1.5.0-24c8db?style=flat-square&logo=tauri&logoColor=white" alt="Tauri v1.5.0" /></a>
  <a href="https://github.com/benedictusrey/TubeNow/releases/tag/v1.5.0"><img src="https://img.shields.io/badge/Electron-v1.5.0-47848f?style=flat-square&logo=electron&logoColor=white" alt="Electron v1.5.0" /></a>
  <a href="https://github.com/benedictusrey/TubeNow/releases"><img src="https://img.shields.io/github/downloads/benedictusrey/TubeNow/total?style=flat-square&label=Downloads&color=138a52" alt="Total Downloads" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/benedictusrey/TubeNow?style=flat-square&color=2b3140" alt="License" /></a>
</p>

<p align="center">
  <a href="https://github.com/benedictusrey/TubeNow/releases/tag/v1.5.0"><img src="https://img.shields.io/badge/Windows-x64%20EXE%20%7C%20MSI-0078d4?style=flat-square&logo=windows&logoColor=white" alt="Windows x64 EXE and MSI" /></a>
  <a href="https://github.com/benedictusrey/TubeNow/releases/tag/v1.5.0"><img src="https://img.shields.io/badge/macOS-Universal%20DMG-1f2430?style=flat-square&logo=apple&logoColor=white" alt="macOS Universal DMG" /></a>
  <a href="https://github.com/benedictusrey/TubeNow/releases/tag/v1.5.0"><img src="https://img.shields.io/badge/Linux-AppImage%20%7C%20DEB%20%7C%20RPM-e95420?style=flat-square&logo=linux&logoColor=white" alt="Linux x64 AppImage DEB RPM" /></a>
  <a href="#intrinsic-engines"><img src="https://img.shields.io/badge/Downloader-HTTP%2F2%20%2B%20Soft%20Subs-c81438?style=flat-square" alt="Built-in HTTP/2 Downloader with Softcoded Subtitles" /></a>
  <a href="#intrinsic-engines"><img src="https://img.shields.io/badge/Shield-uBO%20%2B%20adblock--rust-27c97d?style=flat-square" alt="TubeNow Shield uBO and adblock-rust" /></a>
</p>

![TubeNow v1.5.0 — Flagship Desktop Client](assets/banners/01-hero-banner.png)

## About TubeNow

Most desktop wrappers just frame a browser tab and stop there. **TubeNow** is engineered from the ground up to fix the real friction of watching YouTube on desktop — ad clutter, browser tab bloat, audio interference, white startup flashes, and external command-line download tools — in one cohesive, quiet application.

**What TubeNow gets right:**

- **Distraction-free borderless frame:** A dedicated 32px native top bar sits cleanly above YouTube with flat window controls, instant Downloader and Settings triggers, smooth Custom Feed scrolling, and zero layout jitter.
- **Built-in Studio Downloader (no `yt-dlp` needed on Tauri):** Inspects every available video tier up to **4K60 HDR** and every audio bitrate (**M4A, Opus, MP3**) over a persistent HTTP/2 pool, with live speed/ETA/sparkline telemetry and **default-on embedded softcoded subtitles (`mov_text`)**.
- **Local dual-engine Shields:** Runs **uBlock Origin** and **Brave `adblock-rust`** directly on your machine with persistent monthly protection totals — zero proxy servers, zero telemetry, zero TubeNow accounts.
- **Standalone synchronized Audio Engine:** Keeps playback strictly in sync across hide, minimize, tray restore, manual mute, and background play while opting out of OS communications auto-ducking across headsets, speakers, Bluetooth, and USB DACs.
- **Two first-class editions, side by side:** Ships both **TubeNow (Tauri)** and **TubeNow (Electron)** with distinct app names, isolated profiles, and identical shortcuts so you can pick the lightest footprint or bundled Chromium consistency.

---

## Downloads (v1.5.0)

| Platform | Formats inside ZIP | Tauri v1.5.0 *(recommended)* | Electron v1.5.0 |
| --- | --- | --- | --- |
| **Windows 10/11 (x64)** | Setup EXE + MSI | [Tauri Windows x64](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/TubeNow-Tauri-1.5.0-windows-x64.zip) | [Electron Windows x64](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/TubeNow-Electron-1.5.0-windows-x64.zip) |
| **macOS (Intel + Apple Silicon)** | Universal DMG | [Tauri macOS Universal](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/TubeNow-Tauri-1.5.0-macos-universal.zip) | [Electron macOS Universal](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/TubeNow-Electron-1.5.0-macos-universal.zip) |
| **Linux (x86_64)** | AppImage + DEB + RPM | [Tauri Linux x64](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/TubeNow-Tauri-1.5.0-linux-x64.zip) | [Electron Linux x64](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/TubeNow-Electron-1.5.0-linux-x64.zip) |

Verify every archive against [checksums.txt](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/checksums.txt) before installing. See the [release notes](RELEASE_NOTES.md) and [changelog](CHANGELOG.md) for full details.

### Which edition should I choose?

| If you want… | Pick |
| --- | --- |
| Smallest installer (~16 MB on Windows/macOS), lowest RAM, and the built-in **HTTP/2 Studio Downloader** | **TubeNow (Tauri)** |
| Bundled Chromium runtime (independent of system WebView) or troubleshooting a Tauri playback issue | **TubeNow (Electron)** |

Both editions install cleanly side by side without sharing profiles, settings, or monthly Shield counters.

---

## Highlights in v1.5.0

![TubeNow v1.5.0 Highlights](assets/banners/02-highlights-banner.png)

- **32px Borderless Top Bar:** Enabled by default with drag-to-move, double-click maximize, and one-click Downloader & Settings access.
- **4 Synchronized Surface Themes:** **Match YouTube**, **Light Studio**, **Deep Graphite**, and **Pure AMOLED** — previewed live in Settings (`Ctrl+,`) and synced across the top bar, Settings workbench, About card, and Downloader window.
- **Standalone Synchronized Audio:** Instant mute on hide, optional background tray playback, anti-ducking across all Windows audio endpoints, and cross-platform manual mute parity.
- **Default-On Embedded Softcoded Subtitles:** Downloads automatically embed toggleable `mov_text` subtitle tracks inside `.mp4` files.

---

## Everyday Features

![TubeNow v1.5.0 Everyday Features](assets/banners/03-features-banner.png)

- **Masthead Quick Controls:** Instant `Back`, `Refresh`, and `Shields` buttons aligned beside the YouTube logo (toggleable in Settings).
- **Tray & Background Playback:** Close-to-tray by default, toggle **Play in background** when you want audio-only listening, and control playback from Windows taskbar hover buttons.
- **Smart Playback Defaults:** Configurable default quality cap (`1080p` default, `1440p`, `2160p`, or `Auto`), native fullscreen via player button / double-click / `F` / `F11` (`Esc` exits), and one-click session repair on Tauri.
- **Keyboard-First Workflow:** `Ctrl+,` Settings · `F` / `F11` Fullscreen · `Esc` Exit · `Alt+←` Back · Right-click video for quick download and link tools.

---

<a id="intrinsic-engines"></a>
## Intrinsic Engines: Studio Downloader & TubeNow Shield

![TubeNow Studio Downloader and Shield](assets/banners/04-intrinsic-features-banner.png)

### Built-In HTTP/2 Studio Downloader (Tauri)
- **Full Resolution & Audio Ledger:** Inspects every available video stream (up to 4K60 HDR) and audio bitrate (M4A, Opus, MP3) in one clean mastering deck.
- **Softcoded Subtitles (`mov_text`):** Enabled by default (`Auto (Soft)`, single language, `All`, or `Off`) so tracks live inside the `.mp4` and can be toggled in any player.
- **Real-Time Telemetry:** 4-stage pipeline (`Session → Transfer → Merge → Saved`) with live speed, ETA, transferred bytes, elapsed timer, throughput sparkline, and safe non-destructive saves in `Downloads/TubeNow`.

### TubeNow Shield
- **Dual-Layer Local Filtering:** Combines **uBlock Origin** and **Brave `adblock-rust`** locally with no external proxy or tracking.
- **Monthly Protection Ledger:** Tracks blocked requests and trackers per calendar month, surviving restarts and resetting cleanly each month.

---

## Documentation

- [Platform Guide](docs/PLATFORM_GUIDE.md) — system requirements, installation steps, and playback troubleshooting
- [Release Notes](RELEASE_NOTES.md) & [Changelog](CHANGELOG.md) — v1.5.0 highlights and complete release history
- [Security & Privacy](SECURITY.md) — SHA-256 verification and responsible disclosure
- [Contributing](CONTRIBUTING.md) · [Roadmap](IDEA.md) · [Public Repository Guide](docs/PUBLIC_REPOSITORY.md)

## Privacy & Compatibility

All profiles, preferences, monthly Shield counters, and downloaded media stay strictly local on your device. TubeNow runs no account servers and collects no analytics or telemetry.

YouTube can adjust its player or stream delivery at any time; filtering and download availability depend on video, account, and platform. Current installers are unsigned and not macOS-notarized — always download from [GitHub Releases](https://github.com/benedictusrey/TubeNow/releases) and verify `checksums.txt`.

Report bugs or request features on [GitHub Issues](https://github.com/benedictusrey/TubeNow/issues) (include your edition, version, OS, and steps to reproduce).

*Public documentation and release artwork live here; implementation source remains private. TubeNow is independent software with no affiliation with YouTube or Google. Maintained by [@benedictusrey](https://github.com/benedictusrey).*
