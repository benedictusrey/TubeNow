# TubeNow v1.5.0

A new look, a built-in downloader in both editions, and much faster videos.

## What's new

- **New window:** a slim top bar, four themes and a new icon.
- **Studio Downloader in Tauri and Electron:** choose the video quality or audio format, with subtitles you can switch on and off. No `yt-dlp` or Python needed.
- **Faster:** videos start sooner in Electron, where most waited about five seconds before. Tauri on Windows starts faster and uses less memory.
- **Better filtering:** it works from the first start, even offline, and the lists update every day.
- **Sound:** a new audio engine in Tauri. A mute you set in the Windows Volume Mixer now stays.
- **Fixed:** wrong totals after a restart, buttons hidden behind the top bar after fullscreen, and two copies of Tauri opening at once.

See the [changelog](https://github.com/benedictusrey/TubeNow/blob/main/CHANGELOG.md) for the full list.

## Downloads

Choose one edition and your system, then extract the ZIP. Not sure? Take Tauri.

| Edition | Windows x64 | macOS Intel + Apple silicon | Linux x64 |
| --- | --- | --- | --- |
| Tauri | TubeNow-Tauri-1.5.0-windows-x64.zip | TubeNow-Tauri-1.5.0-macos-universal.zip | TubeNow-Tauri-1.5.0-linux-x64.zip |
| Electron | TubeNow-Electron-1.5.0-windows-x64.zip | TubeNow-Electron-1.5.0-macos-universal.zip | TubeNow-Electron-1.5.0-linux-x64.zip |

- **Windows:** setup EXE or MSI. **Linux:** AppImage, DEB or RPM. Choose one.
- **Saving video or MP3** needs [FFmpeg](https://ffmpeg.org/download.html).
- **First start:** the apps are not signed with a paid certificate, so Windows and macOS may warn you. Check your ZIP against `checksums.txt`.
- **macOS:** these apps passed automatic checks but have not been tried on a real Mac yet.

Something wrong? [Report it](https://github.com/benedictusrey/TubeNow/issues/new) with your edition and system. TubeNow is independent and not affiliated with YouTube or Google.
