# LumaQ

LumaQ is a video and music player for Windows. It plays local files, folders and network shares, and online addresses through yt-dlp. It loads subtitles from disk or from OpenSubtitles, remembers where you stopped, and switches to a music mode for audio files. The interface disappears while you watch: only the picture is on screen until you move the mouse. Playback is done by libmpv (the engine of mpv); the window and interface are built with Tauri.

**Download:** [latest release](https://github.com/chrisnerv/lumaq-releases/releases/latest) (`LumaQ_<version>_x64-setup.exe`). Reference version of this wiki: **0.6.10**.

<!-- SCREENSHOT: home-playback.png — playback with the controls visible (top row with the title, bottom bar with progress and states), on a real film frame, window about 1280×720 -->

## Pages

- [Installation](Installation) — download, the Windows warning, automatic updates, where your data is
- [Keyboard shortcuts](Keyboard-shortcuts) — the full table, mouse gestures, how to change keys
- [Video](Video) — subtitles, audio tracks, image and upscaling, profiles, bookmarks, loops, clip export, dark room, skipping black and silent passages, playlists
- [Music](Music) — albums and loose folders, lyrics, visualizer, mini bar
- [Online and network](Online-and-network) — web addresses, YouTube, network shares and NAS
- [Settings](Settings) — every setting in one line
- [Troubleshooting](Troubleshooting) — antivirus, GPU, files that do not open, updates, logs
- [Licenses](Licenses) — LumaQ and the components it ships

## Requirements

- Requires Windows 10 (1803 or later) or Windows 11, 64-bit. Tested on Windows 11 25H2 on an Acer ConceptD 7 (i7-10875H, RTX 2080 Super, dual display at 200 % / 150 %).
- WebView2 runtime (present on Windows 11; the installer downloads it if it is missing).
- A GPU with working video drivers. Hardware decoding is used when available.

LumaQ is Windows-only. There is no macOS or Linux version.
