# Install TubeNow

## 1. Choose an edition

Take **Tauri** if you are not sure: it is much smaller. Take **Electron** if Tauri has playback problems. You can install both.

## 2. Check your system

| System | You need |
| --- | --- |
| Windows | Windows 10 or 11, x64. Tauri also needs Microsoft Edge WebView2, which most PCs already have. |
| macOS | An Intel or Apple silicon Mac |
| Linux | x64, Ubuntu 24.04 or similarly recent. Tauri also needs WebKitGTK 4.1. |

There are no ARM64 packages for Windows or Linux.

## 3. Install

1. Download the ZIP for your edition and system from the [latest release](https://github.com/benedictusrey/TubeNow/releases/latest).
2. [Check the file](../SECURITY.md#check-your-download), then extract it.
3. Open **one** installer:
   - **Windows:** the setup EXE or the MSI. If you update, use the same type as before, and quit TubeNow from its tray icon first.
   - **macOS:** the DMG. If macOS blocks the first start, open System Settings → Privacy & Security and choose **Open Anyway**.
   - **Linux:** the DEB or RPM for your system, or the AppImage. Make the AppImage executable first; it may need FUSE.

The first start can take longer than later ones.

## 4. Set up downloads (optional)

Install [FFmpeg](https://ffmpeg.org/download.html) to save video or MP3. Other audio formats work without it. The Studio Downloader needs nothing else. Tauri can also use `yt-dlp` as a second way and asks before installing it.

If a long video stops early, sign in to YouTube inside TubeNow and try again. Save only what you have the right to save.

## If something goes wrong

| Problem | Try this |
| --- | --- |
| A video does not start | Reload the page. If it keeps happening in Tauri, try the other edition. |
| Tauri on Windows still has playback trouble | Open the Stats button beside the YouTube logo and use the session repair. You may need to sign in again. |
| The window is empty | Quit from the tray icon and start again. |
| No tray icon on Linux | Your desktop needs AppIndicator support. |

Still stuck? [Report it](https://github.com/benedictusrey/TubeNow/issues/new) with your edition, version, system and the steps. Leave out cookies and account details.
