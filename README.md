<p align="center">
  <img src="icons/icon.png" alt="TubeNow" width="120" height="120" />
</p>

<h1 align="center">TubeNow</h1>

<p align="center">
  <strong>A focused desktop home for YouTube with non-intrusive ad blocking</strong><br />
  Stream YouTube cleanly without pre-rolls, mid-rolls, or intrusive banner distractions. Features local Shields, native dark mode live chat, a calm window, and practical desktop controls.
</p>

<p align="center">
  <a href="https://github.com/benedictusrey/TubeNow/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/benedictusrey/TubeNow?display_name=tag&sort=semver&label=release" /></a>
  <a href="https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.0"><img alt="Version v1.1.0" src="https://img.shields.io/github/v/tag/benedictusrey/TubeNow?sort=semver&label=version" /></a>
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/license-MIT-2ea44f" /></a>
</p>

<p align="center">
  <img alt="Windows" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-4285f4?style=flat-square&logo=windows&logoColor=white" />
  <img alt="macOS" src="https://img.shields.io/badge/platform-macOS-111111?style=flat-square&logo=apple&logoColor=white" />
  <img alt="Linux" src="https://img.shields.io/badge/platform-Linux-fcc624?style=flat-square&logo=linux&logoColor=black" />
  <img alt="Electron and Tauri" src="https://img.shields.io/badge/runtime-Electron%20%2B%20Tauri-47848f?style=flat-square&logo=electron&logoColor=white" />
</p>

<p align="center">
  <img src="assets/banner/tubenow_hero_banner_hd_1786308019150.jpg" alt="TubeNow focused YouTube desktop player" width="100%" />
</p>

<p align="center"><em>A calmer YouTube window for focused viewing and everyday multitasking.</em></p>

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="assets/banner/tubenow_player_experience_1786307759406.jpg" alt="TubeNow player experience with a 1080p default playback target" width="100%" /></td>
    <td width="50%"><img src="assets/banner/tubenow_shields_showcase_1786307746288.jpg" alt="TubeNow local Shields status illustration" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Quick playback profile with a 1080p default target.</sub></td>
    <td align="center"><sub>Illustrative Shields status view; counts vary with page activity and loaded rules.</sub></td>
  </tr>
</table>

## Release and version

| Release | Version |
| --- | --- |
| [TubeNow v1.1.0](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.0) | `v1.1.0` |

The v1.1.0 release contains six primary native packages plus `checksums.txt` (7 files total):
Electron and Tauri builds for Windows x64, macOS universal (Intel + Apple Silicon), and Linux x86_64.
Every package name identifies its shell, operating system, and architecture. Extract the ZIP that matches
the intended shell and operating system before installing it.

## Overview

TubeNow is an ad-free, high-performance desktop client for YouTube. It preserves the full, authentic
YouTube experience (account login, subscriptions, playlists, live streams, watch history, and Shorts) while
completely neutralizing intrusive video ads, sponsored cards, and banner noise at the native layer.

### What Makes TubeNow Distinct?

1. **Intrusive Ad-Free Experience**: Enjoy videos without annoying interruptions. Pre-rolls, mid-rolls, and sponsored banners are intercepted cleanly before they can render or break your immersion.
2. **Crystal-Clear Dark Mode Live Chat**: Live stream comments and pinned messages are rendered with high contrast (pure white text for messages, readable author chips, and YouTube's native single card for creator-pinned messages with no double-border or vignette artifacts).
3. **Optimized 1080p Default Playback**: Instant start times without unnecessary 4K bandwidth waste on standard screens (higher resolutions remain fully available on demand).
4. **Seamless Fullscreen Multitasking**: Switch between windowed and fullscreen with no glitches, layout flash, or video distortion. Includes full shortcut support (`F`, `F11`, `Esc`, video double-click).
5. **Native Desktop Controls**: Tray support, background audio playback options, and Windows taskbar media controls.
6. **Dual-Engine Flexibility**: Available as both a lightweight **Tauri** build and a standalone **Electron** build.

TubeNow is independent software. It is not affiliated with, sponsored by, or
endorsed by YouTube or Google LLC. Use YouTube and any download feature
according to applicable terms, law, and media rights.

## Which build should you choose?

Electron is the best starting point when predictable behavior matters more than
installation size. It includes its own browser engine, so the package does not
depend on the version of a system webview. It is the safer choice for managed
computers where WebView2 or other webview components are outdated or restricted.

Tauri is the better fit when a smaller installation and lighter desktop shell
matter more, especially on Windows systems with a current Microsoft Edge
WebView2 runtime. Tauri uses the operating system's webview, so startup and
page behavior depend on that component being installed, current, and healthy.

These are practical selection guidelines, not benchmark results:

| Computer or preference | Recommended build | Why |
| --- | --- | --- |
| Windows 10/11 with 4-8 GB RAM | Tauri, when WebView2 is current | Usually the lighter shell. |
| Windows 10/11 with 8-16 GB RAM | Electron | A predictable default for everyday use. |
| Windows 10/11 with 16 GB RAM or more | Electron, unless size is the priority | The bundled engine reduces system-runtime dependencies. |
| A managed computer with restricted WebView2 updates | Electron | The app does not rely on the system webview version. |
| macOS or Linux | Electron for the simplest first install | A consistent browser-engine package across systems. |
| A current webview and the smallest practical package | Tauri | Avoids shipping a second browser engine. |

Actual memory use also depends on video resolution, captions, GPU decoding,
extensions, open tabs, and the rest of the desktop session. If the choice is
unclear, start with Electron. Switch to Tauri when the smaller shell is more
valuable and the system webview is well maintained.

For a side-by-side summary, see [Choosing a TubeNow build](docs/PLATFORM_GUIDE.md).

## What TubeNow provides

- Official YouTube playback, account controls, watch pages, Shorts, and live
  streams in a dedicated window.
- A 1080p default playback target for quicker starts; higher YouTube quality
  levels remain available when the video and device support them.
- Local Shields with a visible protection summary and user-controlled status.
- A persistent local sign-in session, subject to YouTube's own account and
  session rules.
- Fullscreen through the YouTube player control, video double-click, `F`, and
  `F11`; `Esc` exits fullscreen.
- Tray controls for showing or hiding the window, mute, background playback,
  application information, and quit.
- Windows taskbar playback controls on supported Windows builds.
- External-link handling that keeps YouTube navigation in TubeNow and sends
  unrelated links to the default browser.
- Optional video downloads through `yt-dlp` after the user requests them.

## Installing and downloading

1. Open the [GitHub Releases](https://github.com/benedictusrey/TubeNow/releases)
   page.
2. Choose an installer whose name starts with the required shell, operating
   system, and architecture:
   - Windows on Intel or AMD: `...-windows-x64-`.
   - macOS on Intel or Apple Silicon: `...-macos-universal-`.
   - Linux x86_64: `...-linux-x64-`.
   - Linux ARM64: `...-linux-arm64-`.
   Replace the `...` with `TubeNow-Electron` or `TubeNow-Tauri`.
   Windows ARM64 is not supported by the v1.0.0 public release. Do not treat
   the Windows x64 package as an ARM64-native package.
3. Install the package and open TubeNow. Sign in through YouTube's own page if
   a signed-in session is needed.
4. On a video watch page, use the optional download action when the media may
   be saved under applicable terms and rights.

The v1.0.0 release may display a Windows publisher or macOS Gatekeeper warning
because platform-signing credentials are not included. Verify `checksums.txt`
before installing.

TubeNow asks for permission before installing `yt-dlp` when a download needs
it. The installation is handled by the desktop application after a native
confirmation. Choosing **Not now** or rejecting the confirmation displays a
notice and disables the active video's download. Downloads remain unavailable
until `yt-dlp` is later accepted and installed successfully. A manually
installed `yt-dlp` can be used instead when it is available to TubeNow.

Downloaded files are placed in a `TubeNow` folder inside the normal Downloads
directory. Some formats also require a working FFmpeg installation.

## Privacy and limits

TubeNow does not operate a TubeNow account database, advertising SDK, or
TubeNow analytics service. YouTube traffic still goes to YouTube, and services
used for protection updates remain external upstream services. The local
profile, cookies, and downloaded media remain on the computer unless moved or
shared by the user.

No desktop filter can guarantee that every advertisement or tracker will be
removed. YouTube changes its page, player, delivery services, and account
experiments independently of TubeNow. Behavior can therefore vary by account,
video, platform, and release. See [SECURITY.md](SECURITY.md) for local-data
guidance and security reporting.

## Public repository boundary

The public repository is the visitor and release surface: documentation,
artwork, checksums, and installers are published there. The implementation
source and private engineering material remain in a separate private source
repository. This keeps the product contract clear without publishing the
private machinery behind TubeNow's distinctive desktop behavior.

See [the public repository policy](docs/PUBLIC_REPOSITORY.md) for the boundary,
and [CONTRIBUTING.md](CONTRIBUTING.md) for user-facing issues and documentation
contributions.

## Credits

TubeNow uses Electron, Tauri, Rust, `yt-dlp`, FFmpeg, and other open-source
projects. Each dependency remains subject to its own license. See
[LICENSE](LICENSE) and the release notes for the public product boundary.

## Feedback

Use the issue tracker for focused bug reports and product suggestions. Include
the TubeNow version, shell, operating system, architecture, and the YouTube
route where the issue appears. Remove account names, cookies, watch history,
tokens, and private paths from screenshots or logs.

TubeNow is maintained by [@benedictusrey](https://github.com/benedictusrey).
