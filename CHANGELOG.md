# Changelog

User-facing changes for each release. Installers are on the [releases page](https://github.com/benedictusrey/TubeNow/releases).

## [v1.5.0](https://github.com/benedictusrey/TubeNow/releases/tag/v1.5.0) (2026-12-29)

**New**

- Slim top bar with quick Downloader and Settings access, four themes, and a new icon.
- Built-in Studio Downloader in both editions: video up to 4K, audio as M4A, Opus, or MP3, and toggleable subtitles. Replaces `yt-dlp` and Python in Electron (video and MP3 require FFmpeg).
- New Tauri audio engine; mutes set in the Windows Volume Mixer now persist.
- Single-instance Tauri launch: starting TubeNow again focuses the running window.

**Faster**

- **Electron:** videos start immediately (no 5-second wait), and the app and Downloader open without delay.
- **Tauri (Windows):** faster startup and lower memory usage.
- **Tauri (macOS & Linux):** added uBlock YouTube page rules for faster video starts.

**Fixed**

- Filtering works from first launch, even offline, with daily filter-list updates.
- Stats no longer double-count blocked requests after a restart (Windows Tauri resets its monthly total once).
- Back, Refresh, and Stats buttons stay properly positioned after fullscreen.
- Removed YouTube's "Experiencing interruptions?" snackbar (English).
- Fixed Electron quit crashes on Windows.
- Fixed stray external browser tabs opening in Tauri on macOS and Linux.

## [v1.1.2](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.2) (2026-10-06)

- Improved playback in Tauri on Windows and networking in Electron on Windows.
- Persistent monthly filtering totals in both editions, resetting each calendar month.
- Side-by-side Tauri and Electron installs with separate profiles and totals.

## [v1.1.1](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.1) (Tauri only)

- Fixed blank or black video playback on Windows.
- Added session repair (clears YouTube cookies after confirmation).
- Added blocked request and tracker counters on Windows.

## [v1.1.0](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.0)

- Clearer live chat and pinned comments in fullscreen.
- Smoother fullscreen transitions in Electron.

## [v1.0.0](https://github.com/benedictusrey/TubeNow/releases/tag/v1.0.0)

- Initial release: Tauri and Electron editions, local filtering, persistent sign-in, tray controls, fullscreen, and 1080p default quality.
