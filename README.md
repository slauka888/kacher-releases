# Kacher — Video, Audio & Live Stream Downloader for Windows

**English** · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [中文](README.zh.md)

**Kacher** is a Windows 10/11 app for saving video, audio and live streams, collecting links from pages, and processing media locally. One clear queue, visible quality settings, and a verified result instead of silent substitutions.

[Download installer](https://github.com/slauka888/kacher-releases/releases/latest) · [Chrome extension](https://github.com/slauka888/kacher-releases/releases/latest/download/KacherExtension.zip) · [Website](https://kacher.vercel.app) · [Checksums](https://github.com/slauka888/kacher-releases/releases/latest/download/SHA256SUMS.txt)

![Kacher — video and audio downloader for Windows](https://kacher.vercel.app/static/brand/kacher-app-icon.png)

## New in 2.7.3

- P2P chat: links in messages are clickable and open in your browser, and files can be published straight from the chat with automatic link sending.
- Files: shared links with title, description, expiry and visibility; clearer download status; file data, catalog and voice stay off the server relay.
- Chat groups and friends: group members appear next to the conversation, friend rows are more compact.
- Website access: the Kacher website and download page are now reachable from Russia at kacher.dpdns.org.
- Editor and Movies: zoom-adaptive timeline, V1 clip dragging and right-click actions, direct episode picker and fixed download dialog.
- Games catalog, reconnection stability and interface polish.


## At a glance

- Download video, audio and live streams on Windows.
- Music section: open catalog, internet radio, local library and favorites — listening only.
- Batch downloads: many links in one queue.
- Collect page links with the Chrome extension.
- Batch transcoding, audio extraction and subtitle work.
- Local processing: your files stay on your computer.
- A free plan and three paid tiers without a daily download cap.

## Who it is for

Kacher is for people who regularly save and process media on a PC: creators, editors, researchers, archivists and everyday users who want a predictable result instead of a dozen tabs and randomly named files.

Kacher is not designed to bypass DRM, paid access or technical restrictions of services. Save only content you are allowed to use, and follow the terms of the sites you visit.

## Core features

### One link, a predictable result

Paste a link, review the available variants, and choose quality, format and output folder. Kacher shows what will be saved before the job starts and verifies the real file afterwards. If a selected variant is unavailable, you see the reason instead of a silent fallback.

### Batch downloads and link collection

Add many links at once, put them in a queue and control every task: pause, retry, cancel, resume. The Chrome extension collects media links from a page and sends the selected ones to the app — useful when there are dozens of links.

### Batch transcoding

Kacher does more than download. Batch transcoding lets you choose container, codec, resolution, bitrate and output folder up front, then verifies the actual file after export. You can extract audio, work with tracks, subtitles and loudness normalization.

### Formats and quality

MP4, MKV, MOV, WebM, MP3 and other common containers; resolution and codec selection; a separate folder for each result. HDR and professional codecs are available for advanced workflows, and special camera formats such as RAW/BRAW are supported too. These are optional extras, not a requirement for everyday downloads.

### Live streams

Kacher records supported live streams and shows duration, progress and plan limits up front, so you do not discover a limit after the fact.

### Browser extension

The optional Chrome extension collects video, audio and stream links from a page and passes them to Kacher. The extension itself does not download files — decisions and processing stay in the desktop app.

### Local processing and privacy

Links and files are processed on your computer. Kacher does not upload downloaded file content to the licensing server. Crash reports are stored locally and are not sent anywhere automatically. An account and a plan need only minimal data.

## Professional cameras and formats

This is the part for editing, color and archival workflows. It is optional and does not affect simple downloads.

**Blackmagic RAW (BRAW)** — native decoder with CUDA, OpenCL and CPU modes and automatic fallback. Resolution scale: full, 1/2, 1/4, 1/8. Bundled Blackmagic Film-to-Rec.709 LUTs for Gen 5, Gen 4, Gen 4 6K, Gen 3 and Gen 2, plus automatic, manual or camera-specific LUT selection. Audio is preserved.

**RED R3D** — decoding through REDline (installed with REDCINE-X PRO). GPU platform can be chosen automatically or forced to CUDA, OpenCL or CPU. If REDline is not installed, Kacher reports a clear error instead of silently failing.

**MXF sources** — MXF files are accepted as input and decoded through the local pipeline; ProRes, DNxHD and DNxHR sources are supported as well.

**Professional output** — Apple ProRes (Proxy, LT, 422, HQ), Avid DNxHD and DNxHR, and FFV1 lossless, typically in MOV or MKV. Remux / stream copy is available when you only need to change the container without re-encoding.

**HDR** — HDR10 (PQ / SMPTE ST 2084) and HLG (ARIB STD-B67) metadata are passed through with BT.2020 color primaries when the source provides them. SDR sources keep standard BT.709 output.

**LUTs** — `.cube` LUTs can be imported from DaVinci Resolve or added manually. Camera profiles include ARRI LogC3, Sony S-Log3, Canon C-Log2, RED Log3G10, Panasonic V-Log, DJI D-Log and Olympus OM-Log400.

**Hardware encoding** — NVIDIA NVENC, AMD AMF, Intel Quick Sync and Media Foundation where available; CPU encoding with H.264, H.265 and AV1. Actual speed depends on the GPU, drivers and codec.

**Audio** — AAC, Opus, FLAC, PCM and MP3 output depending on the container; multichannel preservation is available on Pro and Max plans.

## Also inside

These features exist but are not required for ordinary downloads:

- built-in editor: trimming, effects, image overlay, crop;
- silence cutting with preview and EDL export;
- speech recognition and subtitle generation;
- experimental P2P chat with file transfer and voice;
- proxy collection and health checks for unstable networks.

## How it works

1. **Install Kacher.** The installer for Windows 10/11 (64-bit) is in Releases.
2. **Add links.** Paste one or many links. The Chrome extension can collect them from a page.
3. **Choose the result.** Quality, format, codec and folder are visible before the job starts.
4. **Keep the file.** Follow the queue and open the verified output.

## Getting started

![Setup Wizard on first launch](screenshots/first-launch.jpg)

![Kacher main window](screenshots/main-window.jpg)

First launch runs a Setup Wizard: Kacher checks required components (FFmpeg, yt-dlp and related helpers) and offers to download them from official sources with checksum verification. You can decline — features that need a missing component will explain what's unavailable instead of failing silently.

- **Windows Firewall prompt:** on first launch Windows may ask for network access for `yggstack.exe` (the P2P transport helper). Allow it, at least for private networks, so P2P chat and file transfer work; if you decline, local features keep working but peers may be unreachable.
- **Browser extension:** download `KacherExtension.zip` from this release, unzip it, open `chrome://extensions`, enable Developer mode and choose "Load unpacked". The extension only collects links from a page and sends them to the app; it downloads nothing by itself. After installing Kacher, the same extension also lives in the app folder (`extension\` next to Kacher.exe).
- **Music:** listening only — nothing is downloaded from the Music section. Choose your local library folder in Music → My Music settings; favorites are marked with a star. Radio and the open catalog need an internet connection.
- **Games:** Kacher does not ship games and does not include an emulator. Press "Download emulator" once (Mesen, ~34 MB, checksum verified) or point Kacher to your own emulator, then add your own ROM files with "Add game" — use only files you have the right to use. Some ROMs and regions may not run; PS2 emulation additionally requires your own BIOS file, which Kacher never downloads.
- **Cinema:** the section can run a media server on your own PC. Kacher offers to download the server (Lampac, AGPL-3.0) from its official source only after your confirmation (checksum verified), or connect your existing server by address in settings. The built-in server listens on your computer only, and adult modules are off by default.
- **Android TV receiver:** the APK is in this release (`kacher-receiver.apk`) and, after installing Kacher, in `<install folder>\resources\android-receiver\`. Copy it to your TV or phone (USB flash drive or network share), allow installs from unknown sources, install it and open it once. Both devices must then be on the same home network: choose your TV in Kacher (Cast/TV section) and confirm the pairing prompt on the TV screen. Later updates can be pushed from Kacher itself — no cables needed.
- **Editor and Batch:** need FFmpeg (the wizard offers the official build). GPU acceleration is optional — without a supported GPU and driver, encoding falls back to the CPU.

## Plans

| Plan | Downloads | Quality | Live streams | Parallel |
|---|---|---|---|---|
| Free | 20 per day | up to 480p | 10 min per day | 1 download |
| Starter | no daily cap* | up to 720p | 2 h per day | 2 downloads |
| Pro | no daily cap* | up to 1080p | 8 h per day | 3 downloads |
| Max | no daily cap* | no quality cap | 24 h per day | 5 downloads |

\* Fair use: plans are intended for personal use without abuse.

Current terms and checkout are on the [Kacher website](https://kacher.vercel.app/#pricing).

## System requirements

- Windows 10 or Windows 11, 64-bit.
- Free disk space for output files and temporary processing.
- Internet connection for downloads and the first launch.
- Hardware acceleration depends on the GPU and drivers.

## Installation

1. Download `KacherSetup-<version>.exe` from the [latest release](https://github.com/slauka888/kacher-releases/releases/latest).
2. Run the installer and follow the wizard.
3. On first launch Kacher checks and prepares the required components automatically.
4. Sign in to your account or start on the Free plan.

The installer is not code-signed yet, so Windows may show a SmartScreen warning. That is expected; verify the SHA256 checksum if you want to confirm file integrity.

<details>
<summary>How to verify SHA256</summary>

1. Download `SHA256SUMS.txt` from the same release.
2. In PowerShell run:

```powershell
Get-FileHash .\KacherSetup-<version>.exe -Algorithm SHA256
```

3. Compare the value with the line for this file in `SHA256SUMS.txt`.

</details>

## Updates

Kacher notifies you about a new version and offers the installer. It never installs an update silently. Release notes are published with every release.

## FAQ

**Is Kacher free?**
Yes, there is a free plan with a daily download limit. Paid plans remove the daily cap and add higher quality, longer streams and more parallel jobs.

**Which sites are supported?**
Publicly accessible pages and direct media links, when you are allowed to save that content and it does not violate the site's terms. Kacher does not bypass DRM, paid access or service restrictions. Site support changes over time, so check a specific link in the app.

**Where are files saved?**
In the folder you choose. Kacher shows the path before starting and verifies the real file afterwards.

**Can I add many links at once?**
Yes. The queue is built for batch downloads, and the Chrome extension helps collect links from a page.

**Does it convert video?**
Yes, batch transcoding and audio extraction are available. Parameters are chosen before the job and verified after export.

**Can it record live streams?**
Yes, for supported live streams. Duration and plan limits are shown up front.

**Why does Windows show SmartScreen?**
The installer is not signed yet. Verify SHA256 and continue if the checksum matches.

**How do I move my license to another PC?**
Use the account page on the website: find the device and request a transfer.

## Rights and terms

Save and process only content you own or are authorized to use. Follow the terms of the sites you visit and applicable law. Kacher is not intended to bypass DRM, paid access or service restrictions. You are responsible for how you use the app.

The license agreement is shown by the installer before installation.

## Support

Installation, billing, licensing and device transfer questions go through the [account and support pages](https://kacher.vercel.app). Rights-holder claims are also accepted there.
