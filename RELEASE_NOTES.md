# TubeNow v1.0.0

TubeNow v1.0.0 provides a focused desktop window for the official YouTube
website, with separate Electron and Tauri packages for common desktop targets.
The release keeps user-facing behavior consistent while allowing the browser
runtime and installation footprint to differ between the two shells.

## Highlights

- Official YouTube playback, persistent sign-in, Shorts navigation, and live
  stream support.
- A 1080p default playback target for quicker starts, with higher quality
  levels still available when supported by the video and device.
- Local Shields with a user-visible protection summary.
- Tray controls, background playback preferences, and supported Windows
  taskbar playback controls.
- Fullscreen from the YouTube player control, video double-click, `F`, and
  `F11`; `Esc` exits fullscreen.
- Optional video downloads through `yt-dlp` after explicit user consent.
- Separate installer names that identify the shell, operating system, and
  architecture.

## Release packages

| Shell | Platform | Architecture | Package types |
| --- | --- | --- | --- |
| Electron | Windows 10/11 | x64 | NSIS `.exe`, `.msi` |
| Electron | macOS | Intel x64 | `.dmg` |
| Electron | macOS | Apple Silicon arm64 | `.dmg` |
| Electron | Linux | x64 | `.AppImage`, `.deb`, `.rpm` |
| Tauri | Windows 10/11 | x64 | NSIS `.exe`, `.msi` |
| Tauri | macOS | Intel x64 | `.dmg` |
| Tauri | macOS | Apple Silicon arm64 | `.dmg` |
| Tauri | Linux | x64 | `.AppImage`, `.deb`, `.rpm` |

There is no universal installer. The release asset name starts with a label
such as `TubeNow-Electron-windows-x64-` or
`TubeNow-Tauri-macos-arm64-`. Select the label that matches the intended shell,
operating system, and architecture.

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
