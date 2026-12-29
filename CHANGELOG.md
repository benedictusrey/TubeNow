# Changelog

What changed for you in each version. Installers are on the [releases page](https://github.com/benedictusrey/TubeNow/releases).

## v1.5.0 (in preparation)

**New**

- A slim top bar with Downloader and Settings, four themes and a new icon.
- Studio Downloader in both editions: every quality YouTube offers up to 4K, audio as M4A, Opus or MP3, and subtitles you can switch on and off. It replaces `yt-dlp` and Python in Electron. Video and MP3 need FFmpeg.
- New audio engine in Tauri. A mute you set in the Windows Volume Mixer stays.
- Tauri shows the running window when you start it again.

**Faster**

- Electron: videos start sooner, and the app and its Downloader open at once.
- Tauri on Windows: faster start and lower memory use.
- Tauri on macOS and Linux: the same YouTube filter rules that made Electron faster.

**Fixed**

- Filtering works from the first start, even offline, and the lists update every day.
- TubeNow Stats no longer counts old requests again after a restart. Tauri on Windows starts its monthly count again once.
- The Back, Refresh and Stats buttons keep their place after fullscreen.
- YouTube's "Experiencing interruptions?" message is removed (English only).
- Electron on Windows no longer crashes when you quit.
- Tauri on macOS and Linux no longer opens stray browser tabs.

## [v1.1.2](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.2) (2026-10-06)

- Better playback in Tauri on Windows, and a better connection in Electron on Windows.
- Monthly filtering totals in both editions. They reset each calendar month.
- Tauri and Electron install side by side, each with its own profile and totals.

## [v1.1.1](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.1) (Tauri only)

- Fixed blank or black videos on Windows.
- New session repair: it clears some YouTube cookies after you confirm. You may need to sign in again.
- Counters for blocked requests and trackers on Windows.

## [v1.1.0](https://github.com/benedictusrey/TubeNow/releases/tag/v1.1.0)

- Clearer live chat and pinned comments in fullscreen.
- Smoother fullscreen in Electron.

## [v1.0.0](https://github.com/benedictusrey/TubeNow/releases/tag/v1.0.0)

- First version: Tauri and Electron, local filtering, sign-in that stays, tray controls, fullscreen and 1080p by default.
