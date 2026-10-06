# Choose and install a TubeNow build

Use this guide to compare editions, check system requirements and install the
package for your computer. Both editions are available in
[v1.1.2](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.2).

| Build | Current version | Browser runtime |
| --- | --- | --- |
| Tauri | v1.1.2 | System webview |
| Electron | v1.1.2 | Bundled Chromium |

Choose Tauri for a smaller installation with a current system webview. Choose
Electron for its bundled engine when system webview maintenance is uncertain.
Memory use also depends on video quality and GPU decoding; these choices do
not establish a fixed RAM requirement.

## Platform requirements

| Platform | Release scope | Tauri dependency |
| --- | --- | --- |
| Windows | Windows 10/11 x64 | Current Microsoft Edge WebView2 runtime |
| macOS | Intel + Apple Silicon universal | System WebKit runtime |
| Linux | x86_64 | WebKitGTK 4.1 and required desktop libraries |

Linux builds use Ubuntu 24.04. Older distributions may lack compatible runtime
libraries. A DEB or RPM targets a package-manager family; it does not guarantee
compatibility with every distribution in that family. AppImage includes media
components but still uses operating-system libraries and may need FUSE support.

Windows and Linux ARM64 packages are outside this release's scope. The word
"universal" refers to the macOS application's two processor architectures.

## Installation

1. Download your preferred build from [v1.1.2 on GitHub Releases](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.2).
2. Match the platform and architecture in the filename.
3. Verify the ZIP against that release's checksum file, then extract it.
4. Choose one installer: Windows setup EXE or MSI; macOS DMG; Linux AppImage,
   DEB or RPM according to your system.
5. Test a watch page, fullscreen, tray behavior and sign-in on your computer.

For Linux AppImage, grant execute permission after extraction. If runtime or
media dependencies are missing, follow your distribution's package guidance.
Linux tray support depends on the desktop's status-icon/AppIndicator support.
Windows taskbar playback controls are specific to Windows.

## Playback trouble

Keep your webview and operating system current. Since Tauri v1.1.1, Shields offers
a session repair action. It clears selected YouTube session data and opens the
home page after confirmation. You may need to sign in again or restore preferences.
The Windows playback fix is platform-specific; macOS/Linux keep their existing
protection behavior.

If Tauri still has playback or webview bugs, try
[Electron v1.1.0](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.0)
and [report the Tauri issue](https://github.com/benedictusrey/TubeNow/issues/new).
Include your operating system, architecture, Tauri version, webview version,
public video link and reproduction steps. Do not attach cookies or account data.

## Optional downloads

Accept the in-app `yt-dlp` setup prompt if you want video downloads and the tool
is missing. Declining leaves downloads unavailable. Viewing works without it.
Some formats need FFmpeg, and downloads require the relevant media permissions.
