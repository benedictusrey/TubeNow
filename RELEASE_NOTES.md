# TubeNow Tauri v1.1.1

This release updates the Tauri build. Electron remains at v1.1.0; use the
[v1.1.0 release](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.0)
for its existing installers.

## Changes from Tauri v1.1.0

- Addresses the blank or black video playback condition investigated on Windows.
- Adds a session repair action in Shields. Read the confirmation before using it:
  repair opens the YouTube home page and may require another sign-in or restored
  preferences.
- Updates Windows Shields counters to show protection totals for the current
  app session. macOS and Linux retain their platform-specific protection path.
- Retains the 1080p default target, fullscreen controls, tray preferences, Shorts,
  live streams and optional downloads.

YouTube behavior can vary by account, video and system webview. The Windows
playback correction does not imply that macOS or Linux had the same defect.

## Downloads

| Platform | Architecture | Release asset |
| --- | --- | --- |
| Windows 10/11 | x64 | `TubeNow-Tauri-1.1.1-windows-x64.zip` |
| macOS | Universal: Intel + Apple Silicon | `TubeNow-Tauri-1.1.1-macos-universal.zip` |
| Linux | x86_64 | `TubeNow-Tauri-1.1.1-linux-x64.zip` |
| Verification | SHA-256 for the three ZIPs | `checksums.txt` |

Extract the matching ZIP and choose one installer. Windows contains a setup EXE
and MSI; macOS contains a DMG; Linux contains AppImage, DEB and RPM alternatives.
Only the macOS application is universal. Native Windows ARM64 and Linux ARM64
packages are outside this release's scope.

Verify each ZIP against the checksum file from this release. Checksums cover
these Tauri v1.1.1 packages; Electron v1.1.0 keeps its own release checksums.
The packages do not include publisher signing or macOS notarization.

## Downloads and local sessions

TubeNow requests permission to install `yt-dlp` when an optional download needs
it. Declining leaves video downloads unavailable until `yt-dlp` becomes available.
Viewing does not require it; some download formats require FFmpeg.

Keep profiles, cookies and account information private when reporting problems.
TubeNow has no affiliation with YouTube or Google. Follow the relevant terms
and media rights when downloading content.
