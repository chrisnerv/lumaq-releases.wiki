# Online and network

## Web addresses (YouTube and others)

LumaQ plays http(s) addresses through **yt-dlp**, shipped with LumaQ and updatable from Settings › About.

- **Ctrl+V** with an address in the clipboard, on the home screen or during playback.
- On the home screen, when the clipboard holds an address, a line "Paste youtube.com/watch?…" appears under the help line; click it.
- Side panel › **Play online video…** (under "Open a file…"): paste the link, Enter plays, Esc cancels.

While the address loads, the LumaQ wordmark pulses on the home screen. If it cannot be played, "Cannot play this address" is shown for a moment.

- **Quality**: the best available up to the height of your screen. During playback, the audio-track menu in the bottom row becomes a **Quality** menu ("1080p", "720p"…); choosing one reloads the address at the current position.
- Subtitles offered by the platform are normal tracks. Resume, history and thumbnails work as for a file.
- **YouTube needs a JavaScript engine** so that yt-dlp can decode the stream addresses. LumaQ downloads QuickJS-NG (2 MB, MIT licence) once, at the first YouTube address, checks its size, SHA-256 fingerprint and version, and keeps it in the data folder. If the download fails, playback is tried without it and the home screen says "JavaScript engine unavailable, limited quality"; LumaQ tries again at the next launch. Settings › About: "Install the JavaScript engine (2 MB)" / "Update the JavaScript engine".
- **Update yt-dlp** (Settings › About) runs yt-dlp's own updater and shows its output. Do this when a site stops working: yt-dlp changes often.
- Certificates: yt-dlp uses the Windows certificate store, so it works behind an antivirus or a proxy that inspects TLS.
- Subtitles downloaded from OpenSubtitles for an online address are stored in the data folder (`subs\`), not next to a video.

Not available for addresses: black/silence analysis, clip export, folder navigation (N / P).

## Network shares and NAS

A file on a network share or a NAS opens like a local file (drop it, O, or a UNC path). LumaQ keeps a read-ahead cache active for it, and starts playing without waiting for the cache to fill. When data is late, a small "◌" appears after the total duration while playback waits, then disappears.

Settings › Network › **Cache**: Auto · 50 MB · 200 MB · 1 GB (default Auto: mpv's limits, about 150 MB ahead and 50 MB behind, 60 s of read-ahead). A fixed size keeps that much data ahead and a quarter of it behind for quick rewinds, and lets the size alone bound the read-ahead. Applied immediately, remembered. Raise it for a slow NAS or Wi-Fi.

## Keeping the machine awake

While a file plays, LumaQ prevents Windows from sleeping and the screen from turning off. Pausing or reaching the end releases it.
