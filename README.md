<p align="center"><img src="icons/icon.png" alt="TubeNow" width="112" /></p>

<h1 align="center">TubeNow</h1>

<p align="center">
  A quiet, borderless desktop home for YouTube with a built-in HTTP/2 Studio Downloader,<br/>
  embedded softcoded subtitles, dual-engine local ad &amp; tracker Shields, and background playback.
</p>

<p align="center">
  <a href="https://github.com/benedictusrey/TubeNow/releases"><img src="https://img.shields.io/github/v/release/benedictusrey/TubeNow?label=release&color=c81438" alt="Release" /></a>
  <a href="https://github.com/benedictusrey/TubeNow/releases/tag/v1.5.0"><img src="https://img.shields.io/badge/Tauri-v1.5.0-24c8db" alt="Tauri v1.5.0" /></a>
  <a href="https://github.com/benedictusrey/TubeNow/releases/tag/v1.5.0"><img src="https://img.shields.io/badge/Electron-v1.5.0-47848f" alt="Electron v1.5.0" /></a>
</p>

![TubeNow v1.5.0 — Flagship Desktop Client](assets/banners/01-hero-banner.png)

## Highlights in v1.5.0

![TubeNow v1.5.0 Highlights](assets/banners/02-highlights-banner.png)

- **Dedicated 32px Borderless Titlebar:** Borderless window enabled by default with flat native window controls, instant Downloader and Settings access, smooth Custom Feed scrolling, and zero layout jitter.
- **Built-In HTTP/2 Studio Downloader:** Inspect every available video resolution (up to 4K60 HDR) and audio bitrate (M4A, Opus, MP3) directly in-app with live speed, ETA, transferred bytes, throughput sparkline, and **default-on embedded softcoded subtitles (`mov_text`)** — no external `yt-dlp` required on Tauri.
- **Broadcast / Mastering Studio UI & 4 Surface Themes:** Unified Darkroom and Daylight Studio design across the main window, 2-pane Settings workbench (`Ctrl+,`), Studio Downloader, and dual-theme About card — choose **Match YouTube**, **Light Studio**, **Deep Graphite**, or **Pure AMOLED**.
- **TubeNow Shield:** Local uBlock Origin + Brave adblock-rust filtering with persistent monthly protection totals that survive restarts and reset cleanly on the calendar month.

## Download

| Build | Latest version | Release |
| --- | --- | --- |
| Tauri | **v1.5.0** | [Tauri downloads](https://github.com/benedictusrey/TubeNow/releases/tag/v1.5.0) |
| Electron | **v1.5.0** | [Electron downloads](https://github.com/benedictusrey/TubeNow/releases/tag/v1.5.0) |

Both editions have distinct app names — **TubeNow (Tauri)** and **TubeNow (Electron)** — so you can keep both installed side by side with independent sign-in, settings, and monthly protection totals.

If Tauri has playback trouble, try Electron and [report the issue](https://github.com/benedictusrey/TubeNow/issues/new). See the [changelog](CHANGELOG.md) for version history and [release notes](RELEASE_NOTES.md) for full details.

## Installation packages

| Your system | Tauri v1.5.0 package | Installer inside |
| --- | --- | --- |
| Windows 10/11 (x64) | [TubeNow-Tauri-1.5.0-windows-x64.zip](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/TubeNow-Tauri-1.5.0-windows-x64.zip) | Setup EXE and MSI; choose one |
| macOS (Intel + Apple Silicon) | [TubeNow-Tauri-1.5.0-macos-universal.zip](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/TubeNow-Tauri-1.5.0-macos-universal.zip) | Universal DMG |
| Linux (x86_64) | [TubeNow-Tauri-1.5.0-linux-x64.zip](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/TubeNow-Tauri-1.5.0-linux-x64.zip) | AppImage, DEB and RPM; choose one |

Electron packages use the same platform targets:
[Windows x64](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/TubeNow-Electron-1.5.0-windows-x64.zip),
[macOS universal](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/TubeNow-Electron-1.5.0-macos-universal.zip),
and [Linux x64](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/TubeNow-Electron-1.5.0-linux-x64.zip).

Download the matching ZIP and [checksums.txt](https://github.com/benedictusrey/TubeNow/releases/download/v1.5.0/checksums.txt) from the same release, verify the SHA-256 hash, and extract before installing. Windows and Linux packages target x64 (ARM64 installers are not included).

## Everyday Features

![TubeNow v1.5.0 Everyday Features](assets/banners/03-features-banner.png)

- **Borderless Precision:** Clean 32px TubeNow bar above YouTube with drag-to-move, double-click maximize, and quick masthead navigation (`Back`, `Refresh`, `Shields`).
- **4 Surface Themes:** Live miniature preview swatches in Settings (`Ctrl+,`) synchronize the top bar, Settings workbench, About card, and Studio Downloader.
- **Background Audio & Tray Controls:** Keep audio playing when minimized or hidden to the system tray, toggle app-level mute, and control playback from Windows taskbar hover buttons.
- **Native Fullscreen & Playback:** Enter fullscreen via the player button, double-click, `F`, or `F11` (`Esc` exits); starts with a 1080p default playback target and includes session repair on Tauri.

## Intrinsic Engines: Studio Downloader & TubeNow Shield

![TubeNow Studio Downloader and Shield](assets/banners/04-intrinsic-features-banner.png)

### Built-In HTTP/2 Studio Downloader (Tauri)
- **All Resolutions & Audio Bitrates:** Inspects every available video tier (up to 4K60 HDR) and audio stream (M4A, Opus, MP3) directly in-app over a persistent HTTP/2 connection pool.
- **Softcoded Embedded Subtitles (Default ON):** Automatically embeds toggleable `mov_text` subtitle tracks inside `.mp4` files (`Auto (Soft)`, single language, `All`, or `Off`) so viewers can enable, disable, or switch languages in any media player.
- **Live Mastering Telemetry:** Real-time 4-stage pipeline (`Session → Transfer → Merge → Saved`), EMA speed, ETA, transferred bytes, elapsed time, and throughput sparkline. Saves to `Downloads/TubeNow` with safe non-destructive filename disambiguation.

### TubeNow Shield
- **Dual-Layer Local Protection:** Combines uBlock Origin and Brave `adblock-rust` locally on your machine with zero cloud proxies or external accounts.
- **Monthly Protection Ledger:** Tracks local monthly blocked requests and trackers per edition, surviving restarts and resetting cleanly on the calendar month.

## Choose a build

| Preference or environment | Start with |
| --- | --- |
| Smaller installer, built-in Studio Downloader, current system webview | **Tauri v1.5.0** |
| Consistent bundled Chromium engine or restricted system webview | **Electron v1.5.0** |
| Limited RAM | Try **Tauri** at 1080p and compare on your device |

See the [platform guide](docs/PLATFORM_GUIDE.md) for system dependencies and troubleshooting.

## Documentation

- [Platform guide](docs/PLATFORM_GUIDE.md): choose a build, check dependencies, install, and troubleshoot playback.
- [Release notes](RELEASE_NOTES.md) and [changelog](CHANGELOG.md): v1.5.0 changes, package choices, and version history.
- [Contributing](CONTRIBUTING.md): report a bug, suggest a feature, or improve documentation.
- [Security and privacy](SECURITY.md): verify downloads and report security issues.
- [Roadmap](IDEA.md): ideas under consideration, without release commitments.
- [Repository guide](docs/PUBLIC_REPOSITORY.md): what lives in this public repository.

## Privacy and compatibility

TubeNow stores its profile, settings, and downloaded media locally on your device. It operates no TubeNow account database or telemetry service. YouTube and external services still receive the requests required for playback, filter-list updates, and downloads.

YouTube can change its player and ad delivery at any time; filtering and download availability vary by video, account, and platform. Current packages are not publisher-signed or macOS-notarized — use the official release page and verify `checksums.txt`.

## Feedback and source availability

Report issues on [GitHub Issues](https://github.com/benedictusrey/TubeNow/issues) with your edition, version, OS, and reproduction steps (remove cookies or personal paths).

This repository holds public documentation and artwork; GitHub Releases holds the installers. Implementation source remains private. TubeNow is independent software with no affiliation with YouTube or Google.

Maintained by [@benedictusrey](https://github.com/benedictusrey).
