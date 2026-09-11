# Video

Open a file with O, by dropping it on the window, by clicking the home screen, or by double-clicking the file in Explorer once LumaQ is associated with it. LumaQ plays what libmpv plays: MKV, MP4, AVI, MOV, WebM, TS and the other usual containers, with hardware decoding when the GPU allows it.

## The interface

<!-- SCREENSHOT: video-controls.png — playback with the mouse moved: top row (Q, cleaned title, minimize / maximize / close) and bottom bar (progress line, play, timecode, volume, states "5.1", "EN", "1.0×", loop, fullscreen) -->

- Everything hides 2 s after the mouse stops moving, together with the cursor, and comes back at the first movement.
- Top row: the cleaned title (file name without extension, technical tags such as `1080p`, `x265`, `WEB-DL` removed; hover it to read the full file name), then minimize, maximize / restore, close.
- Bottom bar: the progress line (chapters are 1 px ticks; hover shows a preview thumbnail), play / pause, timecode, volume, then the text states on the right: audio track (only if the file has at least two), subtitles (only if the file has at least one), speed. Click a state to open its menu.
- Side panel (Tab, I, or right-click): tabs Info, Subtitles, Audio, Image, Settings. It covers the right side of the video; playback continues behind it. Esc, the "›" chevron, Tab or a click on the video closes it.
- Resume: a file stopped before its end reappears on the home screen in the **Resume** row (up to six thumbnails, most recent first). A click resumes at the saved position; the small cross removes it from the history. Nothing is saved within the first 30 s or the last 2 min.
- Info tab: file (name, size, duration), video (codec, resolution, frame rate, bit rate, colour), audio and subtitle tracks, playback (hardware decoding, dropped frames, active shaders), then the sections described below.

## Subtitles

**Local files.** A subtitle file with the same name as the video (`Film.srt`, `Film.en.srt`, `.ass`, `.vtt`) is loaded automatically. Drop another subtitle file on the video to add it as a track and select it. Subtitles inside MKV files are tracks like any other.

**Subtitles tab.**

| Line | What it does |
|---|---|
| Track | "None", then one line per track ("1 · French"); the active one is highlighted |
| Secondary | A second track shown above the first |
| Delay | −5 s to +5 s (wheel ±50 ms, double-click resets); remembered per file |
| Size | 20 to 80 (default 44) |
| Position | 0 to 100 % of the height (default 90 %) |
| Font | Any font installed in Windows (default Inter) |
| Color | White, Yellow, or Luma (the colour taken from the picture) |
| Outline | On by default |
| Respect ASS styles | On by default: styled `.ass` subtitles keep their own look |

**OpenSubtitles.** Last section of the Subtitles tab, line **Search online…**. It needs a free API key: Settings › Online subtitles › OpenSubtitles API key, with a link to get one at opensubtitles.com. The search uses the file's fingerprint first (size plus a hash of its first and last 64 KiB), then the cleaned title; for an online address, the title only. Results (20 at most) show the language, the title and the download count, the language preferred by the current profile first. One click downloads the file next to the video as `Title.en.srt` (never overwriting: `Title.en-2.srt` if needed), adds it as a track and selects it. The line then reads "Added: file · n left today" (the daily quota of a free key). Errors are shown on the same line: no key, key rejected, quota reached, network unavailable. The key is stored encrypted for your Windows account; it is never shown in full again ("••••1234").

<!-- SCREENSHOT: subtitles-online.png — Subtitles tab with a few OpenSubtitles results listed -->

## Audio tracks

Click the audio state in the bottom row (for example "5.1") or press Ctrl+A to cycle. Each menu line shows the number, the language and the channel layout ("1 · Japanese · Stereo").

**Audio tab.**

| Line | What it does |
|---|---|
| Track | As the bottom-row menu |
| Delay | −2 s to +2 s (wheel ±10 ms); remembered per file |
| Output | Any Windows audio device, default "System" |
| Equalizer | Presets Flat · Voice · Cinema · Night · Custom, an on/off switch, a six-band curve (drag a point: vertical = gain, horizontal = frequency; wheel = width; double-click = 0 dB), then Gain and Width sliders for the selected band. E toggles it. |
| Volume normalisation | Evens out loudness (dynamic normaliser with a limiter) |
| Night mode | Soft dynamic compression with dialogue reinforced in the centre |
| 5.1 downmix | Auto (follows the output device) · Always · Never |

## Image, upscaling and profiles

**Image tab.**

| Section | Lines |
|---|---|
| Corrections | Brightness, Contrast, Saturation, Gamma, Hue (−100 to +100, double-click = 0, wheel ±1, Shift ±10), Reset. Kept for all files. |
| Geometry | Rotation 0° · 90° · 180° · 270° (R rotates), Flip horizontally, Flip vertically, Aspect ratio Original · 16:9 · 4:3 · 2.39 · Fill, Zoom 50 to 200 %. Back to defaults at the next file (Ctrl+R resets now). |
| Rendering | Deinterlacing Auto · Yes · No. Upscaling Auto · Anime · Real · No. Sharpness 0 to 100 (default 35). Motion interpolation on/off (default off). Kept for all files. |

Upscaling only runs when the source is smaller than the window, and the shaders start at about 1.2× enlargement. "Real" uses FSRCNNX, "Anime" uses Anime4K, "Auto" uses FSRCNNX. Sharpness is FidelityFX CAS after the upscaler; above 50 it runs twice, above 75 three times. U compares live with upscaling off ("Upscaling: no" is shown for a moment). Info › Playback › Active shaders tells what is really running ("FSRCNNX ×1 · CAS ×2").

When the window is maximized or in fullscreen, the picture is slightly cropped to fill the window ("fill" mode) instead of showing black bands.

**Profiles** (Settings › Profile): Auto · Film · Series · Anime · Music. A profile fixes upscaling, sharpness, the equalizer preset, night mode, volume normalisation and the preferred audio and subtitle languages. Auto picks Anime for a file with a Japanese audio track and subtitles, Music for a file without video, Film otherwise; "Profile: Anime" is shown for a moment when a file opens. The values of the active profile are edited from the Image, Audio and Subtitles tabs ("This setting belongs to the Anime profile" under the section title). Defaults: Film (upscaling Auto, sharpness 35, Flat) · Series (same, equalizer Voice) · Anime (upscaling Anime, Japanese audio, French subtitles whatever the interface language; change it once from the Subtitles tab with the Anime profile active) · Music (no upscaling, sharpness 0).

## Bookmarks and notes

- **B** adds a bookmark at the current position: a short white mark on the progress line, "Bookmark at 0:32" on screen. Hover the line to see its name in the preview.
- **Shift+B** opens the **Bookmarks** section of the Info tab: one line per bookmark (timecode, name, cross). Click the name to rename it, click elsewhere on the line to jump there.
- **+ Note** adds a note tied to the current timecode; free text on one line, editable and removable.
- **Export bookmarks and notes…** writes a text file next to the video ("Film — notes.txt"), one line per item, sorted by time: "0:14:08 — text".
- Bookmarks and notes are saved per file.

## Loop

- **L** (or the ↻ icon) loops the whole file. At the end of a file without loop, the play button shows ▶ and a click, Space or a media key restarts from the beginning.
- **Ctrl+L**, three presses: "Loop start set", "Loop active" (two marks and a highlighted range on the progress line), "Loop cleared".

## Clip export

With a Ctrl+L loop on a local file, the Info tab shows a **Clip** section: **Export the loop clip…** and a switch **Precise cut (re-encode)**.

- Default: the streams are copied without re-encoding into an MP4 (`Title — 0-14-08 to 0-15-30.mp4`, proposed in the video's folder). The cut starts at the nearest keyframe before the loop start, so the clip may begin up to a few seconds early.
- Precise cut: re-encoded (H.264, AAC) exactly from start to end; slower.
- FFmpeg is not in the installer: the first export downloads it (about 110 MB, "Downloading FFmpeg… 42 %"), checks it and keeps it in the data folder. Progress and errors stay on the same line ("Exporting… 42 %", "Clip saved").

## Dark room

In fullscreen, when you have several screens, the other screens are covered by a black layer at 85 % opacity. It hides while the mouse is on that screen and comes back one second after it leaves. **D** toggles the feature ("Dark room: on / off"); it is also a switch in Settings › Window (on by default). The layers disappear when you leave fullscreen.

## Skipping black and silent passages

After a local file opens, a silent analysis runs in the background (once per file; results are remembered) looking for black passages longer than 1.5 s and silences longer than 3 s. They appear as slightly lighter zones on the progress line, with a tooltip ("Black passage · 0:08 → 0:10"). **K** jumps to the end of the current passage ("Black passage skipped → 0:10", or "Nothing to skip here"). Settings › Playback › **Skip black and silent passages** does it automatically, once per passage. No analysis on battery (a note says so if automatic skipping is on), none for online addresses, and it pauses for a few seconds whenever the main playback drops frames.

## Playlists and .m3u files

- Open several files at once (dialog, Explorer selection, drop) or a `.m3u` file: the Info tab gains a **Playlist** section, one line per file with its duration, the current one highlighted. Click to jump, drag to reorder, cross to remove.
- **Add files to the playlist…** appends files ("Added to the playlist"); dropping files with Ctrl held does the same. Dropping without Ctrl replaces the playlist.
- **Save playlist…** writes an `.m3u` with `#EXTM3U`, `#EXTINF` lines and paths relative to the `.m3u` folder.
- With a single file, N and P move to the next or previous file of the same folder. Files opened together always chain. For a single file, Settings › Playback › **Play next file in folder** (off by default) plays the next file of the folder when the current one ends; it applies to a video and to a music file from a loose folder, not to an album, which always chains without gaps.
