# Troubleshooting

## The installer is blocked or deleted

- **SmartScreen** ("Windows protected your PC"): click **More info**, then **Run anyway**. The installer is not signed with a code-signing certificate; see [Installation](Installation).
- **Antivirus quarantine**: restore `LumaQ_<version>_x64-setup.exe` from the quarantine and add it to the exclusions, then run it again. The same can happen to `lumaq.exe` after installation or to the update installer in `%APPDATA%\com.lumaq.player\update\`; exclude the installation folder and the data folder if your antivirus keeps removing them.
- **Antivirus that inspects TLS** (Norton and similar replace web certificates with their own): LumaQ, its updater and yt-dlp all use the Windows certificate store, so downloads and online playback work through such an antivirus. If an online address still fails, update yt-dlp (Settings › About).

## The picture stutters or the fans spin up (laptops with two GPUs)

On laptops with an integrated Intel GPU and a discrete NVIDIA or AMD GPU (Optimus / PowerXpress), LumaQ asks Windows for the high-performance GPU by itself. To check which one is used and how it goes: Info tab › Playback › **Hardware decoding** (decoder name, or "Software") and **Dropped frames**.

If frames are dropped:

- Set Upscaling to **No** and Sharpness to 0 (Image tab, Rendering), or press U to compare: the shaders are the most expensive part.
- Turn off **Motion interpolation**.
- `lumaq.exe` exports the `NvOptimusEnablement` and `AmdPowerXpressRequestHighPerformance` symbols, which is how a program tells the NVIDIA and AMD drivers to run it on the discrete GPU. You normally have nothing to set. The Windows Graphics setting (Settings › System › Display › Graphics, `%LOCALAPPDATA%\LumaQ\lumaq.exe`) only matters if it was set to **Power saving** for LumaQ, which overrides the driver: set it back to **Let Windows decide** or **High performance**.
- On battery, Windows and the GPU driver throttle; plug the laptop in.

## A file does not open

| Message | Meaning |
|---|---|
| "File not found" | The path no longer exists (moved, renamed, unmounted drive, network share offline). The file is removed from the Resume row. |
| "Unreadable format" | libmpv could not read the file: damaged file, unsupported codec, or a file that is not media. |
| "Cannot play this address" | The web address could not be played: private or removed video, unsupported site, or yt-dlp too old (Settings › About › Update yt-dlp). |
| "Video player unavailable: …" | libmpv could not start. Reinstall LumaQ. |
| "JavaScript engine unavailable, limited quality" | QuickJS-NG could not be downloaded; YouTube may play in low quality. Settings › About › Install the JavaScript engine, or try again at the next launch. |
| "Settings unreadable: nothing will be saved this session" | `state.json` is damaged. A copy was kept (`state.json.illisible-<timestamp>`). Close LumaQ, delete or repair `state.json`, and restart. Your history and bookmarks are in that file. |

## No sound, or the wrong device

Audio tab › **Output**: choose the device (default "System" follows Windows). Check the audio track state in the bottom row (a file can have several tracks) and the mute state (Ctrl+M). "5.1 downmix" set to Never on a stereo device gives quiet dialogue: leave it on Auto.

## Subtitles do not show

- The bottom row shows the subtitle state only when the file has at least one track. Press J to cycle, or choose the track in the Subtitles tab ("None" is the first entry).
- A file next to the video is loaded only if it has the same name (`Film.srt`, `Film.en.srt`). Otherwise drop it on the video.
- OpenSubtitles: "No API key" → Settings › Online subtitles; "API key rejected" → the key is wrong or revoked; "quota reached" → the free daily limit; "Network unavailable" → no connection.

## The update does not install

- Settings › About › **Check for updates** shows the state: "up to date", "x.y.z available · Install", or "Check failed" with the cause (no network, GitHub unreachable, invalid response). Each request gives up after 20 s.
- "updates not configured" appears only on a build made without the update key (a development build).
- If an update is downloaded but never applied, delete `%APPDATA%\com.lumaq.player\update\` and check again, or run the latest installer by hand from the Releases page. An installer whose signature does not match is refused and removed.
- The antivirus may block the silent installer at launch; see the first section.

## Window problems

- The window did not come back on a screen that no longer exists: it is centred at launch when its saved position is off-screen. **Ctrl+0** gives a default size (60 % of the screen, centred) at any time.
- Fullscreen keeps the taskbar visible: fixed in 0.6.10. Update.
- The mini bar or the mini window stays on top of everything: that is by design; press M or click the cover to come back.

## Where to find logs

LumaQ writes no log by default. For a bug report, start it from a terminal with an environment variable set:

| Variable | What it records |
|---|---|
| `LUMAQ_MPV_LOG=<file>` | The player's own log (decoding, errors from libmpv) |
| `LUMAQ_STATS_LOG=<file>` | One line per second: position, dropped frames, start and end of background analyses |
| `LUMAQ_ANALYSIS_LOG=<file>` | The log of the black/silence analysis player |

Example in PowerShell:

```powershell
$env:LUMAQ_MPV_LOG = "$env:TEMP\lumaq-mpv.log"; & "$env:LOCALAPPDATA\LumaQ\lumaq.exe" "C:\path\to\video.mkv"
```

Other variables: `LUMAQ_DATA_DIR=<folder>` uses another data folder (a clean profile for testing), `LUMAQ_NO_UPDATE=1` skips the pending update at launch.

## Reporting a problem

Open an issue on [chrisnerv/lumaq-releases](https://github.com/chrisnerv/lumaq-releases/issues) with the LumaQ version (Settings › About), the Windows version, the GPU, what you did, what happened, and the log above if you have one.
