<p align="center">
  <img src="assets/banners/01-hero-banner.png" alt="TubeNow: Desktop YouTube client with borderless UI, built-in Studio Downloader, local ad filtering, and four themes" />
</p>

<p align="center">
  <a href="https://github.com/benedictusrey/TubeNow/releases/latest"><img src="https://img.shields.io/github/v/release/benedictusrey/TubeNow?style=flat-square&label=Release&color=c81438" alt="Latest release" /></a>
  <a href="https://github.com/benedictusrey/TubeNow/releases"><img src="https://img.shields.io/github/downloads/benedictusrey/TubeNow/total?style=flat-square&label=Downloads&color=2b3140" alt="Total downloads" /></a>
  <a href="https://github.com/benedictusrey/TubeNow/releases/latest"><img src="https://img.shields.io/github/release-date/benedictusrey/TubeNow?style=flat-square&label=Updated&color=2b3140" alt="Release date" /></a>
  <a href="https://github.com/benedictusrey/TubeNow/stargazers"><img src="https://img.shields.io/github/stars/benedictusrey/TubeNow?style=flat-square&label=Stars&color=2b3140" alt="GitHub stars" /></a>
  <br />
  <img src="https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux-2b3140?style=flat-square" alt="Windows, macOS and Linux" />
  <img src="https://img.shields.io/badge/Editions-Tauri%20%7C%20Electron-2b3140?style=flat-square" alt="Tauri and Electron editions" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/benedictusrey/TubeNow?style=flat-square&label=License&color=2b3140" alt="MIT License" /></a>
  <a href="https://buymeacoffee.com/benedictusrey"><img src="https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-2b3140?style=flat-square&logo=githubsponsors&logoColor=ea4aaa" alt="Sponsor on Buy Me a Coffee" /></a>
</p>

# TubeNow

YouTube in its own desktop window, with local ad and tracker filtering, background tray playback, and a built-in downloader.

**[Download v1.5.0](https://github.com/benedictusrey/TubeNow/releases/latest)** · [Install guide](docs/PLATFORM_GUIDE.md) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md)

## Highlights

<p align="center">
  <img src="assets/banners/02-highlights-banner.png" alt="TubeNow v1.5.0 highlights: borderless window with themes, built-in Studio Downloader, and local ad filtering" />
</p>

- **Borderless window:** slim top bar, four surface themes, and quick Back, Refresh, and Stats buttons beside the YouTube logo.
- **Built-in Studio Downloader:** save video up to the highest quality YouTube offers (up to 4K) or audio-only (M4A, Opus, MP3) with toggleable subtitles, no `yt-dlp` or Python required.
- **Local ad & tracker filtering:** works from first launch (even offline), updates filter lists daily, and tracks monthly totals.
- **Background playback:** close to the system tray and keep listening, with Windows taskbar playback controls.

## Everyday Features

<p align="center">
  <img src="assets/banners/03-features-banner.png" alt="TubeNow everyday features: borderless precision, four themes, background audio and tray controls, and lightweight performance" />
</p>

- **Four themes:** switch surface themes anytime in Settings (`Ctrl + ,`).
- **1080p default quality:** starts at 1080p out of the box; adjust in Settings.
- **Tray & taskbar controls:** play, pause, and skip without reopening the window.
- **Side-by-side editions:** install Tauri and Electron together, each with its own profile and stats.

## Studio Downloader & Shield

<p align="center">
  <img src="assets/banners/04-intrinsic-features-banner.png" alt="TubeNow Studio Downloader and Shield architecture overview" />
</p>

Both editions include the native **Studio Downloader** and local **Shield** filtering. Pick your exact video resolution, audio format, and subtitle tracks directly inside the app.

<p align="center">
  <img src="assets/branding/studio-downloader.png" width="820" alt="Studio Downloader showing available video qualities, audio tracks, and subtitles for Big Buck Bunny" />
  <br /><sub>Studio Downloader. Video shown: <a href="https://peach.blender.org/">Big Buck Bunny</a>, © Blender Foundation, CC BY 3.0.</sub>
</p>

## Choose an Edition

Both editions share the same core features. Not sure? Start with **Tauri**.

| | Tauri | Electron |
| --- | --- | --- |
| **Best for** | Most users | Fallback if Tauri has playback issues |
| **Windows installer** | ~8 to 11 MB | ~111 to 126 MB |
| **Browser engine** | System WebView | Bundled Chromium |
| **Filtering** | uBlock Origin (Windows) · Brave `adblock-rust` (macOS/Linux) | Brave `adblock-rust` |

| Platform | Files inside the ZIP |
| --- | --- |
| Windows 10/11 (x64) | Setup EXE and MSI (pick one) |
| macOS (Intel + Apple silicon) | Universal DMG |
| Linux (x64) | AppImage, DEB, and RPM (pick one) |

## Shortcuts

| Keys | Action |
| --- | --- |
| `F` or `F11` | Toggle fullscreen |
| `Esc` | Exit fullscreen |
| `Alt` + `←` | Back |
| `Ctrl` + `,` | Settings |

## Good to Know

- **First launch:** installers are unsigned, so Windows or macOS may show a warning. Download only from this repository and [verify the SHA-256 checksum](SECURITY.md#check-your-download).
- **macOS:** v1.5.0 passed automated build and packaging checks, but has not been tested on a physical Mac yet. [Feedback welcome](https://github.com/benedictusrey/TubeNow/issues/new).
- **Downloads:** saving video or MP3 requires [FFmpeg](https://ffmpeg.org/download.html); other audio formats work without it. Download only content you have the right to save.
- **YouTube updates:** YouTube changes frequently, so filtering or downloads may occasionally need an update.

## Privacy & Help

No accounts, analytics, or telemetry; your sign-in, settings, and totals stay on your computer. YouTube and filter-list servers receive only the requests required to function.

Found a bug? [Open an issue](https://github.com/benedictusrey/TubeNow/issues/new) with your edition (Tauri or Electron), version, and OS. Omit account details and private links.

<sub>This repository hosts installers and guides; the source code is private. TubeNow is independent and not affiliated with YouTube or Google. Made by <a href="https://github.com/benedictusrey">@benedictusrey</a>.</sub>
