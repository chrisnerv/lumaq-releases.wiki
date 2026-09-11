# Installation

## Download

1. Open the [Releases page](https://github.com/chrisnerv/lumaq-releases/releases) and take the latest `LumaQ_<version>_x64-setup.exe`.
2. Run it. The installer is in English or French, following the language of Windows. LumaQ itself follows the language of Windows too; Settings › Interface › Language lets you choose English or Français instead.
3. Pages: Welcome, licence (the third-party notice), then installation. When a previous version is present, the installer proposes to uninstall it first; keep the default. Click Finish.

The installer installs LumaQ for your Windows account (no administrator rights needed) in `%LOCALAPPDATA%\LumaQ` (the program is `%LOCALAPPDATA%\LumaQ\lumaq.exe`; you can choose another folder on the directory page) and downloads the WebView2 runtime if Windows does not have it. It creates a Start menu entry and, if you tick the option, a desktop shortcut.

<!-- SCREENSHOT: install-welcome.png — the Welcome page of the installer, in a virtual machine -->

## The Windows warning

The installer is **not signed with a code-signing certificate**. Windows SmartScreen therefore shows "Windows protected your PC" the first time you run it. Click **More info**, then **Run anyway**. Some antivirus products quarantine or block unsigned installers; if that happens, restore the file from the quarantine and add an exception for it (see [Troubleshooting](Troubleshooting)).

Why it is unsigned: a certificate costs money every year and does not change what the program does. What LumaQ does instead: every release is signed with the project's own **minisign key**, and the automatic update refuses any download whose signature does not match the public key built into LumaQ. That protects updates, not the first download. To check the first download yourself, use the `.sig` file published next to the installer on the Releases page.

### Verifying an installer by hand

Public key (minisign, key id `4F876D5EB7D309F7`):

```
RWT3CdO3Xm2HT/Ai9MHZvzMOoI0jvQ946G6GK4h8rRxP1RDSb/jOQ3Zw
```

The `.sig` file on the Releases page is a minisign signature encoded in base64 (Tauri's format). With [minisign](https://jedisct1.github.io/minisign/) installed, in PowerShell, from the folder holding the installer and its `.sig`:

```powershell
$v = "0.6.12"
[IO.File]::WriteAllText("LumaQ_${v}_x64-setup.exe.minisig", [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String((Get-Content "LumaQ_${v}_x64-setup.exe.sig" -Raw).Trim())))
minisign -Vm "LumaQ_${v}_x64-setup.exe" -x "LumaQ_${v}_x64-setup.exe.minisig" -P RWT3CdO3Xm2HT/Ai9MHZvzMOoI0jvQ946G6GK4h8rRxP1RDSb/jOQ3Zw
```

`Signature and comment signature verified` means the installer is the one that was published. The same key, base64-encoded, is the `pubkey` built into LumaQ: `dW50cnVzdGVkIGNvbW1lbnQ6IG1pbmlzaWduIHB1YmxpYyBrZXk6IDRGODc2RDVFQjdEMzA5RjcKUldUM0NkTzNYbTJIVC9BaTlNSFp2ek1Pb0kwanZROTQ2RzZHSzRoOHJSeFAxUkRTYi9qT1EzWncK`.

## Automatic updates

- At launch, at most once a day, LumaQ reads `latest.json` on this repository. If a newer version exists, the installer is downloaded in the background, its signature is checked, and it is kept in the data folder. Nothing is installed during your session.
- At the next launch, if an installer is waiting, its signature is checked again, it runs silently, and LumaQ restarts on the new version.
- Settings › About shows the version, a **Check for updates** button, and the result: "LumaQ 0.6.12 is up to date · checked at 22:41", "0.6.13 available" with an **Install** button, or "Check failed · no network / GitHub unreachable / invalid response".
- To update by hand, run a newer installer over the current one.

## Where your data is

Everything LumaQ remembers is in `%APPDATA%\com.lumaq.player\`:

| Item | Where |
|---|---|
| Settings, resume positions, history, bookmarks and notes, shortcuts, profiles | `state.json` |
| Thumbnails of the Resume row | `thumbs\` |
| yt-dlp, the QuickJS-NG JavaScript engine, FFmpeg (downloaded on demand) | `bin\` |
| Sharpness shader written at run time | `shaders\` |
| Subtitles downloaded for online addresses | `subs\` |
| Update installer waiting for the next launch | `update\` |

Screenshots (S key) go to `Pictures\LumaQ`, as PNG, named after the title and the timecode.

Subtitles downloaded from OpenSubtitles for a local file are saved **next to the video** (`Title.en.srt`), never overwriting an existing file.

`state.json` is written atomically. If it becomes unreadable (cut short, invalid), LumaQ never rewrites it: it keeps a copy `state.json.illisible-<timestamp>`, runs the session read-only, and says so on the home screen.

## Uninstall

Windows Settings › Apps › LumaQ › Uninstall. The confirmation page of the uninstaller has a checkbox **Delete the application data**: unticked (the default), your settings, history and bookmarks in `%APPDATA%\com.lumaq.player` are kept for a later installation; ticked, that folder and `%LOCALAPPDATA%\com.lumaq.player` (the WebView2 cache) are removed.
