# Changelog

Electron and Tauri have separate build versions. Entries describe user-visible
changes; the implementation remains private.

## Tauri v1.1.1

### Fixed

- Addressed a blank or black video condition investigated on Windows.
- Preserved macOS/Linux protection behavior while updating the Windows playback path.
- Corrected the session repair action's desktop compatibility and error feedback.

### Added

- Session repair in Shields, with confirmation before clearing selected YouTube
  session data. Sign-in or site preferences may need restoring afterward.
- Current-session protection counters for the Windows Tauri build.

### Release scope

- Tauri packages for Windows x64, macOS Intel/Apple Silicon universal, and Linux x64.
- Three installer ZIPs and one SHA-256 checksum file.
- Electron stays at v1.1.0 without a rebuild in this update.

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
