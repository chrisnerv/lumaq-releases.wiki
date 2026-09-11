# Music

LumaQ switches to music mode when the file has no video stream (or only an attached cover picture): FLAC, MP3, AAC, Opus, OGG and the other formats libmpv reads. Same player, same keys, same panel; what changes is described here.

<!-- SCREENSHOT: music-cover.png — an album track with its cover, halo, title and "Artist · Track 3 of 12 · 2019" line, bottom row with previous / play / next, format state "FLAC · 24/96", "Lyrics", shuffle -->

## What you see

- The cover (from the tag, else `cover.jpg` / `folder.jpg` in the folder, else the LumaQ Q), with a soft halo in the colour taken from the cover.
- Under it: the title, then "Artist · Track n of N · year".
- Bottom row: previous, play / pause, next, timecode, volume, then the states: format ("FLAC · 24/96", "MP3 · 320", "AAC · 256", "Opus · 128"), **Lyrics** when lyrics exist, loop ↻, **shuffle**, fullscreen. The interface stays visible in music mode; in fullscreen the cover grows and the interface hides after 2 s like in video.
- The window keeps its size (no aspect-ratio lock). Click-drag on the cover or the background moves the window; a click pauses; a double-click goes fullscreen; a right-click opens the panel.

## Album or loose folder

- Opening an audio file loads its **folder as an album** only if the folder looks like one: at least two audio files sharing the same album tag, or files with track numbers. The whole folder then becomes the playlist, sorted by track number then by name, and the Info tab shows it under **Playlist** ("n · Title · duration"). Tracks chain without gaps.
- Otherwise (a loose folder), the file opens alone, without a playlist; N and P move to the next or previous audio file of the folder.
- Several files opened together, or files added to the playlist, form a playlist that is never replaced by the folder's album.
- **Shuffle** (bottom row) applies to the current playlist ("Shuffle: on / off").
- There is no library, no disk scan, no artist or album views. LumaQ plays the folder you give it.

## Lyrics

- Source: a `.lrc` file with the same name as the track (first), otherwise the lyrics tag in the file (LYRICS / USLT). The binary SYLT tag is not read.
- Synchronised lyrics (lines with `[mm:ss.xx]` timestamps): two lines drawn at the bottom of the cover, the current line in full and the next at 50 %, with the style of the Subtitles tab (font, colour, size ÷ 2). The **Lyrics** state is highlighted when they are shown; click it to hide or show them (remembered).
- Plain lyrics (no timestamps): the **Lyrics** state opens a **Lyrics** section in the Info tab with the full text.

## Visualizer

**V** switches between the cover and the visualizer (audioMotion-analyzer). It listens to the sound Windows is actually playing, so it follows the equalizer and normalisation.

Settings › Music:

| Line | Choices |
|---|---|
| Visualizer | Wave (smoothed area spectrum, default) · Radial (the same in a circle) · Bars (ten octave bands as LEDs with peaks) |
| Gradient | rainbow (default) · logo (the colours of the Q) · Luma (the colour of the cover) |
| Frame rate | 30 (default) · 60 |

The visualizer stops while playback is paused and restarts when it resumes.

<!-- SCREENSHOT: music-visualizer.png — the Wave visualizer on a track, window about 1280×720 -->

## Mini bar

**M** in music mode shrinks LumaQ to a **400 × 56 bar**, always on top, anchored in the bottom-right corner of the screen: cover (or the Q), title and artist on two lines, previous / play / next. Click the cover or press M again to come back to the normal window. The bottom row and the panel are not available in the bar.

<!-- SCREENSHOT: music-minibar.png — the mini bar over a desktop, actual size -->

## Profile

The **Music** profile (Settings › Profile, chosen automatically by Auto for a file without video) sets the equalizer to Flat, turns volume normalisation off and sharpness to 0; upscaling does not apply.
