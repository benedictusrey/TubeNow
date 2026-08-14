# Changelog

This public changelog records user-visible changes without publishing the
private implementation behind them. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [1.0.0] - 2026-08-14

### Added

- The first public TubeNow release for focused YouTube playback.
- Electron and Tauri installers for Windows x64, macOS Intel x64, macOS Apple
  Silicon arm64, and Linux x64.
- Persistent local sign-in, tray behavior, fullscreen controls, Shorts
  navigation, local Shields, protection status, and optional downloads.
- A 1080p default playback target for quicker starts, while higher quality
  levels remain available when supported.
- Separate platform and architecture labels in every release asset name.
- A user consent flow for installing `yt-dlp` when a download requires it.

### Removed from the public product

- The experimental audio-focused mode remains outside the public release until
  its media lifecycle meets the reliability bar for a separate release.

### Known limits

- YouTube can change its page, player, account, delivery, and experiment
  behavior without notice.
- Tauri depends on the operating system's webview. Electron is the safer first
  choice when that runtime is outdated or restricted.
- Some downloaded formats require FFmpeg, and download availability depends on
  `yt-dlp` being accepted and available.

TubeNow is independent software and is not affiliated with YouTube or Google.
