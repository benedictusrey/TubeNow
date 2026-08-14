# Choosing a TubeNow build

Electron and Tauri provide the same TubeNow product experience in different
desktop shells. The choice affects the browser runtime, installation footprint,
and platform dependencies. It does not select a different YouTube service.

## Package architecture

The v1.0.0 release page uses four target labels for each shell:

| Target label | Use it on |
| --- | --- |
| `windows-x64` | Windows on Intel or AMD processors |
| `macos-universal` | Both Intel and Apple Silicon Macs |
| `linux-x64` | Linux on x86_64 processors |
| `linux-arm64` | Linux on ARM64 processors |

Windows and Linux packages are architecture-specific. The macOS package is
universal across the two supported Mac architectures. There is no one
installer that runs across all three operating systems.

## Windows ARM64 availability

The v1.0.0 public release does not include a native Windows ARM64 package for
either Electron or Tauri. The Windows x64 packages do not replace an ARM64
build. Wait for a release that explicitly lists `windows-arm64` before treating
TubeNow as supported on Windows ARM64.

## Electron

Electron is the recommended first install for most users. It includes its own
browser engine, which makes behavior less dependent on the browser components
already installed on the computer.

Electron is a good fit when the priority is:

- predictable behavior across Windows, macOS, and Linux;
- a managed computer where webview updates are restricted;
- the broadest and simplest package choice;
- fewer system-runtime dependencies during troubleshooting.

The trade-off is size. Electron ships a browser engine with the application, so
the installer and baseline memory use are generally larger than Tauri's shell.
Video memory still depends on resolution, captions, GPU decoding, extensions,
open pages, and the rest of the desktop session.

## Tauri

Tauri uses the operating system's webview instead of shipping another browser
engine. On Windows, the relevant runtime is Microsoft Edge WebView2.

Tauri is a good fit when the priority is:

- a smaller installer;
- a lighter desktop shell;
- using a current system webview that is already maintained;
- avoiding a second bundled browser engine.

The trade-off is the system dependency. An outdated, damaged, or restricted
WebView2 installation can affect startup and page behavior. Platform-native
features can also vary between Windows, macOS, and Linux. On Linux, the Tauri
package also depends on the distribution's WebKitGTK runtime and related system
libraries. Electron is usually the simpler first install on systems where those
dependencies are uncertain.

## Hardware and environment guide

These are selection guidelines, not minimum requirements or benchmark results:

| Computer or environment | Start with | Reason |
| --- | --- | --- |
| Windows 10/11, 4-8 GB RAM | Tauri if WebView2 is current | The shell is generally lighter. |
| Windows 10/11, 8-16 GB RAM | Electron | A predictable everyday default. |
| Windows 10/11, 16 GB RAM or more | Electron, unless package size matters most | The bundled engine reduces system-runtime dependencies. |
| School or company computer | Electron when WebView2 updates are restricted | The app does not depend on the system webview version. |
| macOS or Linux | Electron for the simplest first install | A consistent browser-engine package across systems. |
| Current webview and smallest practical package | Tauri | Avoids shipping another browser engine. |

If a high-resolution video uses more memory than expected, first compare the
same video at a lower resolution and close unused applications. Changing shells
does not remove the memory cost of the video itself.

## Feature comparison

| Capability | Electron | Tauri |
| --- | --- | --- |
| Official YouTube playback | Yes | Yes |
| Default playback target | 1080p for quicker starts | 1080p for quicker starts |
| Persistent sign-in | Yes | Yes |
| Local Shields | Yes | Yes |
| Tray controls | Yes | Yes |
| Fullscreen shortcuts | Yes | Yes |
| Optional `yt-dlp` hand-off | Yes | Yes |
| Windows taskbar playback controls | Supported Windows builds | Supported Windows builds |
| Bundled browser engine | Yes | No |
| Depends on the current system webview | No | Yes, on relevant platforms |
| v1.0.0 package families | Windows x64, macOS universal, Linux x86_64/ARM64 | Windows x64, macOS universal, Linux x86_64/ARM64 |

When the choice is unclear, choose Electron. Choose Tauri when a smaller shell
is more valuable and the operating system's webview is current and reliable.

## First-run checklist

1. Match the installer to the operating system, architecture, and shell in its
   filename.
2. Open TubeNow and wait for the YouTube home page to finish loading.
3. Sign in only through YouTube's own page.
4. Confirm playback, fullscreen, tray behavior, and the status surface on the
   target computer.
5. If downloads are needed, accept the `yt-dlp` prompt or install `yt-dlp`
   separately before requesting a download.
