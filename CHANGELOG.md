# Changelog

This page records user-visible changes by release. Electron and Tauri can have
different version numbers; both editions are v1.5.0 in the latest release.
Use the [release notes](RELEASE_NOTES.md) for current downloads and compatibility.

## [v1.5.0](https://github.com/benedictusrey/TubeNow/releases/tag/v1.5.0) — Electron and Tauri · 2026-12-27

### What's new

- Dedicated 32px borderless top bar enabled by default with flat window controls, instant Downloader and Settings buttons, smooth Custom Feed scrolling, and pixel-aligned Watch/Home navigation drawers.
- Built-in pure-Rust HTTP/2 Studio Downloader (Tauri) supporting all video resolutions up to 4K60 HDR, M4A/Opus/MP3 audio extraction, live speed/ETA/bytes telemetry + throughput sparkline, and default-on embedded softcoded subtitles (`mov_text`).
- Unified Broadcast / Mastering Studio UI across Downloader, 2-pane Settings (`Ctrl+,`), and dual-theme About card with 4 surface themes (Match YouTube, Light Studio, Deep Graphite, Pure AMOLED).
- New TubeNow v1.5.0 hardware-grade icon set and release banners.
- Reliability hardening: fixed Win32 audio-session handle leak, exact-length range safety, single-job concurrency guard with clean cancellation on close/quit, non-destructive filenames, strict OAuth host allowlists, and live Settings-to-Tray sync.

## [v1.1.2](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.2) — Electron and Tauri · 2026-10-06

### What's new

- Improved Windows Tauri playback compatibility and protection reporting.
- Added persistent monthly protection counters to both builds, with independent
  local totals and calendar-month resets. Existing history is not backfilled.
- Monthly resets are independent of the scheduled filter-list updates.
- Distinguished the Electron and Tauri editions for side-by-side installation,
  with separate profiles and counters.
- Improved Windows Electron connectivity.

### Downloads

- Both builds: Windows x64, macOS Intel/Apple Silicon universal and Linux x64;
  six installer ZIPs and one SHA-256 checksum file.
- Windows packages contain setup EXE/MSI, macOS packages contain a universal DMG,
  and Linux packages contain AppImage/DEB/RPM. Choose one installer for your system.

If Tauri still has playback or webview bugs, use
[Electron v1.1.0](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.0)
and [report the Tauri issue](https://github.com/benedictusrey/TubeNow/issues/new).
Include the app version, operating system, architecture and reproduction steps,
without cookies or account data. See [v1.1.2 release notes](RELEASE_NOTES.md).

### Compatibility

Filtering coverage and playback can change with YouTube updates. Counter labels
reflect each platform's filtering source, not an identical count of video ads.
Native builds and installer packages were checked for every release target.
Playback was checked on Windows; installed macOS/Linux playback and legacy
upgrade scenarios have not been independently tested for this release.

## Tauri v1.1.1

### Fixed

- Addressed the blank or black video playback condition investigated in the
  Windows Tauri build.
- Kept the established macOS and Linux filtering behavior while updating the
  Windows playback path.
- Corrected session repair compatibility across desktop platforms, including
  playback-status handling and feedback when repair fails or is unavailable.

### Added

- A playback repair action in Shields. After confirmation, it clears selected
  YouTube cookies and opens the home page. Sign-in or site preferences may need
  restoring afterward; cancelling the confirmation leaves the session unchanged.
- Windows Shields counters that report blocked requests and trackers for the
  current app session.

### Release scope

- Tauri packages for Windows x64, macOS Intel/Apple Silicon universal, and Linux x64.
- Three installer ZIPs and one SHA-256 checksum file.
- Electron stays at v1.1.0 without a rebuild in this update.

The playback fix targets the Windows issue; it does not imply that macOS or
Linux had the same defect. See the [v1.1.1 release](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.1) for
installation and session-repair guidance.

## v1.1.0

- Electron and Tauri packages for Windows x64, macOS universal and Linux x64.
- User-facing refinements to fullscreen live chat contrast and pinned comments.
- Electron fullscreen transition improvements.
- Existing playback, tray, background playback and optional download controls.

## v1.0.0

- Initial desktop release with Electron and Tauri builds, local Shields,
  persistent sign-in, fullscreen controls, tray preferences and optional downloads.
- A 1080p default playback target with higher quality choices where supported.

For historical package availability, consult the assets on each release page.
