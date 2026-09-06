# TubeNow v1.1.0

TubeNow v1.1.0 delivers an ad-free, high-performance desktop experience for the official YouTube
website, available in both Electron and Tauri packages for Windows, macOS, and Linux.

## Highlights & Improvements in v1.1.0

- **Seamless Ad-Free Viewing**: Blocks pre-roll, mid-roll, and sidebar video ads cleanly and silently at the network layer without interrupting video playback.
- **Enhanced Fullscreen Live Chat**: Fixed chat text visibility on dark themes with bright white message text, distinct author colors, and accurate contrast across both windowed and fullscreen modes.
- **YouTube Native Pinned Comments**: Perfectly restored YouTube's native single-card pinned comment geometry, dark readable typography, clean clickable links, and eliminated the double-border and white-to-black vignette gradient.
- **Glitch-Free Fullscreen Transition**: Eliminated the momentary recommendation/filter-chip leak during the fullscreen transition in Electron, providing a smooth and instant viewing expansion.
- **Default 1080p Resolution**: Quick video start times by targeting 1080p automatically, while retaining full manual access to 4K and 8K options.
- **Full Desktop Integration**: Tray minimize, background audio playback options, and Windows taskbar thumbnail controls (previous / play-pause / next).

## Release packages (7 Files Total)

| Shell | Platform | Architecture | Release package |
| --- | --- | --- | --- |
| Tauri | Windows 10/11 | x64 | `TubeNow-Tauri-windows-x64.zip` |
| Tauri | macOS | Universal (Intel + Apple Silicon) | `TubeNow-Tauri-macos-universal.zip` |
| Tauri | Linux | x86_64 | `TubeNow-Tauri-linux-x64.zip` |
| Electron | Windows 10/11 | x64 | `TubeNow-Electron-windows-x64.zip` |
| Electron | macOS | Universal (Intel + Apple Silicon) | `TubeNow-Electron-macos-universal.zip` |
| Electron | Linux | x86_64 | `TubeNow-Electron-linux-x64.zip` |
| Verification | All | Checksums | `checksums.txt` |

Extract the ZIP matching your operating system and desired engine before running the installer. Verify package integrity against `checksums.txt`.

### Excluded from v1.0.0

Windows ARM64 packages for both Electron and Tauri are not included in this
release. The public release makes no Windows ARM64 support claim. Keep any
Windows ARM64 build artifacts out of the public asset list until a later
release has a tested native ARM64 package.

## `yt-dlp` consent

The first download request checks whether `yt-dlp` is available. If it is not,
TubeNow asks for permission before installing it. The installation is performed
by the desktop application after native confirmation. Choosing **Not now** or
rejecting that confirmation displays a notice and prevents the active video
from being downloaded. A later request may accept the installation, or a
manually installed `yt-dlp` may be used instead.

Some output formats also require FFmpeg. Use downloads only where the relevant
terms, permissions, and media rights allow saving the content.

## Platform notice

The v1.0.0 workflow does not include platform-signing credentials. Windows and
macOS may therefore display a publisher or Gatekeeper warning on first launch.
Download only from the official release page, verify `checksums.txt`, and use
the installer that matches the intended shell and architecture.

## Choosing a shell

- Choose Electron for the most predictable first install, especially on
  managed computers or systems with an outdated webview.
- Choose Tauri when a smaller shell is preferred and the operating system's
  webview is current and reliable.

See [the platform guide](docs/PLATFORM_GUIDE.md) for the full comparison.

## Important boundary

TubeNow is independent software. It is not affiliated with, sponsored by, or
endorsed by YouTube or Google LLC. The public repository contains release
documentation and installers; implementation source and private engineering
material remain in a separate private repository.
