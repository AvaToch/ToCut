<div align="center">

**English** | [Русский](./README.ru.md)

<img src="./assets/hero.svg" width="900" alt="ToCut - Instant Replay and Screen Capture for Windows 11">

<br>

[**Download portable ZIP**](https://github.com/AvaToch/ToCut/releases/latest/download/ToCut-Portable-x64.zip) · [**Latest release**](https://github.com/AvaToch/ToCut/releases/latest) · [**Report a bug**](https://github.com/AvaToch/ToCut/issues)

`Windows 11 x64` `C#` `WPF` `NVENC` `FFmpeg` `WASAPI`

</div>

---

# ToCut

Save the last few seconds of a game after the moment happens. ToCut also records full sessions, takes PNG screenshots and plays clips in a floating overlay.

## 01 / Download & Releases

This repository publishes documentation and ready-to-use builds. ToCut source code is private and is not published here.

| File | When to use it |
|---|---|
| [**ToCut-Portable-x64.zip**](https://github.com/AvaToch/ToCut/releases/latest/download/ToCut-Portable-x64.zip) | Start here. Includes the launcher, app libraries and FFmpeg tools. |
| [ToCut.exe](https://github.com/AvaToch/ToCut/releases/latest/download/ToCut.exe) | Launcher only. Requires the matching DLLs, JSON files and tools from the ZIP. |
| [SHA256SUMS.txt](https://github.com/AvaToch/ToCut/releases/latest/download/SHA256SUMS.txt) | SHA-256 hashes for both downloads. |

### Verify your download

Download the ZIP and checksum file from the same release. Open PowerShell in the download folder and run the following command.

```powershell
Get-FileHash .\ToCut-Portable-x64.zip -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Compare all 64 characters with the ZIP entry, ignoring letter case. After extraction, run `Get-FileHash .\ToCut.exe -Algorithm SHA256` in the extracted folder and compare with the EXE entry. If either differs, stop and download again.

## 02 / Requirements & installation

1. Use Windows 11 x64 and an NVIDIA GPU with NVENC. Install an up-to-date NVIDIA driver and [.NET 10 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10).
2. Extract the entire ZIP into a writable folder. Keep the files together.
3. Run `ToCut.exe`. The first run starts a 30-second replay buffer with desktop and system audio capture. The microphone is off.
4. By default, clips are saved to `%USERPROFILE%\Videos\ToCut`. To choose another folder, open **Settings > Replay** (`Настройки > Откат`) and save. The interface is in Russian, so the original labels are shown in brackets.

## 03 / Quick Start & User Guide

| Shortcut | Action |
|---|---|
| `Ctrl+Shift+F8` | Show or hide the overlay |
| `Ctrl+Shift+F9` | Start or finish recording |
| `Ctrl+Shift+F10` | Save a replay. If disabled, the first press enables buffering. |
| `Ctrl+Shift+F11` | Capture a PNG |

### Choose a video preset

1. Open **Settings > Video** (`Настройки > Видео`). Select **For replays** (`Для откатов`) for 1080p AV1 at 60 FPS with automatic bitrate. Use H.264 if your GPU lacks AV1 encoding.
2. For 1440p HEVC, choose **Gaming** (`Игровой`). Click it again to switch between 60 and 120 FPS. For editing, **For editing** (`Для монтажа`) uses H.264 at source resolution and 60 FPS.
3. Select system and microphone devices under **Audio** (`Аудио`) and remap shortcuts under **Hotkeys** (`Клавиши`). Click **Save** (`Сохранить`). Saving restarts the buffer.
4. Wait for the pulsing green indicator and **Replay active** (`Откат активен`). Play for a few seconds, then press `Ctrl+Shift+F10`.

### Find and play your clip

1. ToCut adds up foreground time per application over the saved interval. If you played for 25 seconds and switched to chat for 5, the game gets the clip. Screenshots use the current application.
2. Open **Gallery** (`Галерея`) and click a thumbnail. Drag the timeline, press Space to pause or resume and adjust volume with the slider. Left and Right skip five seconds.
3. Click **Show in folder** (`Показать в папке`) to locate the file or press Esc to return.

## 04 / Capture & privacy

Hiding the panel keeps capture running. Quit through the tray with **Exit** (`Выход`). With desktop capture disabled, switching windows resets the replay buffer. System audio can still include other apps. Use borderless mode if a game blocks overlays.

[License](./LICENSE) · [FFmpeg](https://www.gyan.dev/ffmpeg/builds/) · [NAudio](https://github.com/naudio/NAudio)