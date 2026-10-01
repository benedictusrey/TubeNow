# Changelog

Electron and Tauri have separate build versions. Entries describe user-visible
changes; the implementation remains private.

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
Linux had the same defect. See the [v1.1.1 release notes](RELEASE_NOTES.md) for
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
