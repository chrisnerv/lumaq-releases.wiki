# Settings

Everything is in the side panel: Tab, I, or a right-click on the video. Tabs: **Info**, **Subtitles**, **Audio**, **Image**, **Settings**. One line per setting below. Sliders: double-click resets to the default; the wheel moves by small steps. Switches show "●" when on and "○" when off. A row of choices (for example Automatic (Windows) · English · Français) stays on the line of its label when it fits; otherwise the label keeps its line and the whole group moves to the next line, right-aligned, never split. Everything is saved immediately in `state.json` (see [Installation](Installation)).

<!-- SCREENSHOT: settings-tab.png — the Settings tab scrolled to the top (Profile, Playback, Music, Window, Network, Online subtitles) -->

## Info

| Line | Meaning |
|---|---|
| File: Name, Size, Duration | The file (for a web address: the video title, no size) |
| Video: Codec, Resolution, Frame rate, Bit rate, Color | Stream properties (colour: SDR or HDR information) |
| Audio, Subtitles | The tracks |
| Playback: Hardware decoding, Dropped frames, Active shaders | What is really running (decoder name or "Software", frames dropped since the file opened, "None" or "FSRCNNX ×1 · CAS ×2") |
| Bookmarks | Bookmarks and notes of this file, "+ Note", "Export bookmarks and notes…" |
| Playlist | When several files are open: the list, "Add files to the playlist…", "Save playlist…" |
| Clip | With a Ctrl+L loop on a local file: "Export the loop clip…", "Precise cut (re-encode)" |
| Lyrics | Music: plain (non-synchronised) lyrics |
| Open a file… / Play online video… | At the bottom of the panel |

## Subtitles

| Line | Meaning |
|---|---|
| Track | Subtitle track, "None" first |
| Secondary | Second track shown above the first |
| Delay | −5 s to +5 s, per file |
| Size | 20–80, default 44 |
| Position | 0–100 %, default 90 % |
| Font | An installed font, default Inter |
| Color | White · Yellow · Luma |
| Outline | Text outline, on by default |
| Respect ASS styles | Keep the styling of `.ass` files, on by default |
| Online › Search online… | OpenSubtitles search and results |

## Audio

| Line | Meaning |
|---|---|
| Track | Audio track |
| Delay | −2 s to +2 s, per file |
| Output | Windows audio device, default System |
| Equalizer | Flat · Voice · Cinema · Night · Custom, on/off switch, six-band curve, Gain and Width of the selected band |
| Volume normalisation | Even loudness (off by default) |
| Night mode | Compression and centred dialogue (off by default) |
| 5.1 downmix | Auto · Always · Never |

## Image

| Line | Meaning |
|---|---|
| Brightness, Contrast, Saturation, Gamma, Hue | −100 to +100, Reset line; kept for all files |
| Rotation | 0° · 90° · 180° · 270° |
| Flip horizontally / vertically | Mirror the picture |
| Aspect ratio | Original · 16:9 · 4:3 · 2.39 · Fill |
| Zoom | 50–200 % |
| Deinterlacing | Auto · Yes · No |
| Upscaling | Auto · Anime · Real · No (part of the profile) |
| Sharpness | 0–100, default 35 (part of the profile) |
| Motion interpolation | Smoother motion by frame interpolation, off by default |

Geometry (rotation, flip, ratio, zoom) goes back to the defaults when the next file opens; the rest is kept.

## Settings

| Line | Meaning |
|---|---|
| Profile | Auto · Film · Series · Anime · Music (see [Video](Video)) |
| Playback › Single click on the video | Play/pause · Nothing (double-click stays fullscreen) |
| Playback › Play next file in folder | At the end of a single file (video, or music from a loose folder), play the next file of the folder; off by default. Files opened together always chain; an album always chains without gaps |
| Playback › Skip black and silent passages | Automatic skipping, off by default; K skips by hand |
| Music › Visualizer | Wave · Radial · Bars |
| Music › Gradient | rainbow · logo · Luma |
| Music › Frame rate | 30 · 60 |
| Window › Dark room | Dim the other screens in fullscreen (D key), on by default |
| Interface › Language | Automatic (Windows) · English · Français. Automatic follows the language of Windows at every launch; English or Français is kept whatever Windows says. The change applies at once, without stopping playback |
| Network › Cache | Auto · 50 MB · 200 MB · 1 GB |
| Online subtitles › OpenSubtitles API key | Shown masked ("••••1234" or "None"); click to enter a new one, "Clear the key" to remove it; link to get a free key |
| Shortcuts | One line per action, grouped by section; click, press a key; "Restore default shortcuts" |
| Restore all default settings | Second click within 3 s confirms; history, bookmarks, notes and the API key are kept |
| About | Version, **Check for updates** and its result; libmpv build; the components with their licences; "Update yt-dlp", "Install / Update the JavaScript engine", "Install / Update FFmpeg"; "Licences and notices" unfolds every licence text |

## Language

Settings › Interface › **Language**: Automatic (Windows) by default, which follows the language of Windows at every launch (French if Windows is in French, English otherwise); or English or Français, kept whatever Windows says. Each choice is written in its own language, so the line is readable whichever language is active. The change applies immediately: the interface reloads while playback continues. If you used LumaQ before this setting existed, your current language is kept as an explicit choice until you touch the setting. Subtitle language codes ("FR", "EN") and technical states ("5.1", "1.0×") are not translated.
