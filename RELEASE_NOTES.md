# TubeNow v1.5.0

A quieter, borderless desktop home for YouTube with a built-in HTTP/2 Studio Downloader, embedded softcoded subtitles, Broadcast Studio UI, and local ad & tracker Shields — available in Tauri and Electron builds.

## What's new

- **Dedicated 32px Borderless Window (Default ON):** Native borderless chrome with flat minimize/maximize/close controls, instant Downloader and Settings access, pixel-aligned Watch/Home navigation drawers, and smooth Custom Feed scrolling.
- **Built-In HTTP/2 Studio Downloader (Tauri):** Pure-Rust multi-stream downloader with 4 MB parallel HTTP/2 transfers, concurrent video+audio SABR fallback, live EMA speed, ETA, transferred bytes, throughput sparkline, and **default-on embedded softcoded subtitles (`mov_text`)** inside `.mp4` files (`Auto (Soft)`, per-language, `All`, or `Off`).
- **Broadcast / Mastering Studio UI & 4 Surface Themes:** Unified redesign of the Downloader Mastering Deck, 2-pane Settings workbench (`Ctrl+,`), and dual-theme About card with Match YouTube, Light Studio, Deep Graphite, and Pure AMOLED themes.
- **Hardened Reliability & Stability:** Fixed Win32 audio-session handle leak, exact vs estimated range safety, single-download concurrency guard with clean window-close/tray-quit cancellation, non-destructive Windows filenames (` (2)`), strict OAuth host allowlists, and live Settings-to-Tray synchronization.
- **Persistent Monthly Protection Totals:** Local uBlock Origin + Brave `adblock-rust` protection counters persist across restarts and reset on the calendar month.

## Downloads

Choose one build and the ZIP for your operating system, then extract it.

| Build | Windows x64 | macOS Intel + Apple Silicon | Linux x64 |
| --- | --- | --- | --- |
| Tauri | TubeNow-Tauri-1.5.0-windows-x64.zip | TubeNow-Tauri-1.5.0-macos-universal.zip | TubeNow-Tauri-1.5.0-linux-x64.zip |
| Electron | TubeNow-Electron-1.5.0-windows-x64.zip | TubeNow-Electron-1.5.0-macos-universal.zip | TubeNow-Electron-1.5.0-linux-x64.zip |

Windows ZIPs contain setup EXE and MSI; choose one. macOS ZIPs contain a universal DMG. Linux ZIPs contain AppImage, DEB, and RPM; choose the format for your system. Windows/Linux ARM64 are not included. Verify your ZIP against `checksums.txt` from this release. Packages are not publisher-signed or macOS-notarized.

If Tauri has playback problems, try Electron and [report the issue](https://github.com/benedictusrey/TubeNow/issues/new), including the build, OS, and reproduction steps without private account data.

YouTube changes can affect compatibility and filtering. TubeNow is independent software, not affiliated with YouTube or Google.
