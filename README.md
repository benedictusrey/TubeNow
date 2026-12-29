<p align="center">
  <img src="assets/banners/readme-banner.png" alt="TubeNow: YouTube in its own desktop window, for Windows, macOS and Linux" />
</p>

<p align="center">
  <a href="https://github.com/benedictusrey/TubeNow/releases/latest"><img src="https://img.shields.io/github/v/release/benedictusrey/TubeNow?style=flat-square&label=Release&color=c81438" alt="Latest release" /></a>
  <a href="https://github.com/benedictusrey/TubeNow/releases"><img src="https://img.shields.io/github/downloads/benedictusrey/TubeNow/total?style=flat-square&label=Downloads&color=2b3140" alt="Total downloads" /></a>
  <img src="https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20Linux-2b3140?style=flat-square" alt="Windows, macOS and Linux" />
</p>

# TubeNow

TubeNow puts YouTube in its own desktop window. It filters ads and trackers on your computer, keeps playing in the background, and saves videos with a built-in downloader.

**[Download TubeNow](https://github.com/benedictusrey/TubeNow/releases/latest)** · [Installation guide](docs/PLATFORM_GUIDE.md) · [What's new](CHANGELOG.md)

> [!NOTE]
> This page describes **v1.5.0**, which is being prepared. Until it is published, the download link gives you the previous version.

## What it does

- **Its own window.** A slim top bar, four themes, and Back, Refresh and Stats buttons beside the YouTube logo.
- **Ad and tracker filtering.** It runs on your computer, with monthly totals you can check.
- **Background playback.** Close the window to the tray and keep listening. On Windows, the taskbar has playback buttons.
- **Studio Downloader.** Save video up to the highest quality YouTube offers, or only the audio, with subtitles you can switch on and off.
- **Your default quality.** 1080p at first; change it in Settings.

<p align="center">
  <img src="assets/branding/studio-downloader.png" width="820" alt="The Studio Downloader showing the available video qualities, audio tracks and subtitles for Big Buck Bunny" />
  <br /><sub>Studio Downloader. Video shown: <a href="https://peach.blender.org/">Big Buck Bunny</a>, © Blender Foundation, CC BY 3.0.</sub>
</p>

## Which one should I choose?

Both editions have the same main features. You can install them side by side.

| | Tauri | Electron |
| --- | --- | --- |
| **Best for** | Most people | When Tauri has playback problems |
| **Windows installer** | about 8–11 MB | about 111–126 MB |
| **Browser engine** | The one in your system | Its own Chromium |
| **Filtering** | uBlock Origin on Windows; Brave's `adblock-rust` elsewhere | Brave's `adblock-rust` |

| Your computer | Files in the ZIP |
| --- | --- |
| Windows 10 or 11, x64 | Setup EXE and MSI (choose one) |
| macOS, Intel or Apple silicon | DMG |
| Linux, x64 | AppImage, DEB and RPM (choose one) |

## Good to know

- **First start:** the apps are not signed with a paid certificate, so Windows and macOS may warn you. Download only from this page and [check the file](SECURITY.md#check-your-download).
- **macOS:** the v1.5.0 apps have not been tried on a real Mac yet. [Tell us](https://github.com/benedictusrey/TubeNow/issues/new) how it goes.
- **Downloads:** saving video or MP3 needs [FFmpeg](https://ffmpeg.org/download.html). Other audio formats do not. Save only what you have the right to save.
- **YouTube changes often:** filtering or downloads can stop working until an update.

## Shortcuts

| Keys | Action |
| --- | --- |
| `F` or `F11` | Fullscreen |
| `Esc` | Leave fullscreen |
| `Alt` + `←` | Back |
| `Ctrl` + `,` | Settings |

## Privacy

TubeNow has no accounts, analytics or telemetry. Your settings, sign-in and totals stay on your computer. YouTube and the filter-list servers still receive the requests they need to work.

## Help

[Report a problem](https://github.com/benedictusrey/TubeNow/issues/new) with your edition (Tauri or Electron), version and system. Leave out account details and private links.

<sub>This repository holds the installers and guides; the source code is private. TubeNow is independent and not affiliated with YouTube or Google. Made by <a href="https://github.com/benedictusrey">@benedictusrey</a>.</sub>
