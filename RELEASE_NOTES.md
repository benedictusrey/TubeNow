# TubeNow v1.5.0

Refreshed borderless UI, built-in Studio Downloader in both editions, and faster playback.

## What's New

- **Refreshed UI:** slim top bar, four surface themes, and a new icon.
- **Studio Downloader (Tauri & Electron):** pick video quality up to 4K, audio-only (M4A, Opus, MP3), and toggleable subtitles, no `yt-dlp` or Python needed.
- **Faster startup & playback:** eliminated the ~5-second video start delay in Electron; faster startup and lower memory use in Tauri on Windows.
- **Stronger filtering:** active from first launch (even offline), with daily filter-list updates and uBlock YouTube rules on macOS/Linux.
- **Audio improvements (Tauri):** new audio engine; mutes set in the Windows Volume Mixer now persist.
- **Bug fixes:** accurate monthly totals across restarts, floating buttons stay aligned after fullscreen, single-instance Tauri launch, and removal of Electron quit crashes on Windows.

Full list in [CHANGELOG.md](https://github.com/benedictusrey/TubeNow/blob/main/CHANGELOG.md).

## Downloads

Pick your edition and OS, then extract the ZIP. Not sure? Choose **Tauri**.

| Edition | Windows x64 | macOS (Intel + Apple silicon) | Linux x64 |
| --- | --- | --- | --- |
| **Tauri** | `TubeNow-Tauri-1.5.0-windows-x64.zip` | `TubeNow-Tauri-1.5.0-macos-universal.zip` | `TubeNow-Tauri-1.5.0-linux-x64.zip` |
| **Electron** | `TubeNow-Electron-1.5.0-windows-x64.zip` | `TubeNow-Electron-1.5.0-macos-universal.zip` | `TubeNow-Electron-1.5.0-linux-x64.zip` |

- **Installers:** Windows includes EXE and MSI; Linux includes AppImage, DEB, and RPM (choose one).
- **FFmpeg:** required for video and MP3 downloads ([download FFmpeg](https://ffmpeg.org/download.html)); other audio formats need nothing extra.
- **Unsigned binaries:** Windows/macOS may warn on first run. Verify your ZIP against `checksums.txt`.
- **macOS:** passed automated checks; not yet tested on a physical Mac.

Questions or bugs? [Open an issue](https://github.com/benedictusrey/TubeNow/issues/new) with your edition and OS. TubeNow is independent and not affiliated with YouTube or Google.
