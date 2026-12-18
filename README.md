<p align="center">
  <img src="./assets/hero.svg" alt="NextStream — Press play. Everything else just works." width="100%">
</p>

## Download

- **macOS** · Apple silicon · `v0.3.20` — [Download](https://github.com/nextstream-admin/nextstream-release/releases/download/installers-2026-11-30/NextStream-macOS-arm64-v0.3.20.dmg)
- **Windows** · x64 · `v0.3.19` — [Download](https://github.com/nextstream-admin/nextstream-release/releases/download/installers-2026-11-30/NextStream-Windows-x64-v0.3.19.exe)
- **Samsung** · Tizen · `v0.0.10` — [Download](https://github.com/nextstream-admin/nextstream-release/releases/download/installers-2026-11-30/NextStream-Samsung-Tizen-v0.0.10.wgt)
- **LG** · webOS · `v0.0.11` — [Download](https://github.com/nextstream-admin/nextstream-release/releases/download/installers-2026-11-30/NextStream-LG-webOS-v0.0.11.ipk)
- **Android TV / Fire TV** · `v0.3.43` — [Download](https://github.com/nextstream-admin/nextstream-release/releases/download/apks-2026-12-18/NextStream-Android-v0.3.43.apk)
- **Browser** · no install — [Open in your browser](https://comingupnext.web.app)

<sub>The TV packages are shell loaders; their versions move separately from the app. macOS is unnotarized, Windows is unsigned; Windows 0.3.19 is the newest Windows build (0.3.20 has not been packaged). The Android download is the signed NextStream Android shell 0.3.43 (minSdk 21, Android 5.0 / Fire OS 5 and newer); the archived Next Kotlin shell is no longer offered.</sub>

<details>
<summary>Install notes</summary>

- **macOS** — Apple silicon only. Open the DMG and drag **NextStream** into Applications. If macOS blocks it: **System Settings → Privacy & Security → Open Anyway**.
- **Windows** — Run the installer. SmartScreen may warn because it is unsigned; choose **More info → Run anyway** only if you trust the source.
- **Samsung / LG** — Sideload the `.wgt` / `.ipk` through developer mode. The package version is the shell; the app version is shown inside NextStream.
- **Android TV / Fire TV** — Sideload `NextStream-Android-v0.3.43.apk`; enable **Install unknown apps** for your file manager or ADB first. It is the signed release shell (versionCode 51), minSdk 21, so it installs on Android 5.0+ and Fire OS 5+ (Fire TV Stick), where it lists as **Next**. It is the first build with ANDROID-NOHOP-1: the startup and stall watchdogs are loading-aware (a growing buffer is not a failed source), a sound failure heals in place (PCM output, then the next supported audio track) instead of hopping to another source, and payload calls stop after the WebView is destroyed. The audio pick is device-aware (a track this device cannot decode, such as E-AC-3 on a device without it, is skipped), a decoder-init failure retries on the default track, a shell fatal after “playing” reaches the payload, and the preferred-language lock resets on each new source. The 0.3.40 heap budget is kept: 96MB heap → 16MB target, 6s/18s, no back buffer.

</details>

---

## About

NextStream is a debrid-only streaming client for the big screen. It keeps the catalogue, Continue Watching, search and subtitles in one place, then hands playback to the platform's native player.

Create a NextStream account and connect a supported debrid service. NextStream does not host or provide media.

---

`SHA256SUMS.txt` ships with every release — verify with `shasum -a 256 -c SHA256SUMS.txt` on macOS, or `sha256sum -c SHA256SUMS.txt` on Windows/Linux.

[Home](https://comingupnext.web.app) · [Latest release](https://github.com/nextstream-admin/nextstream-release/releases/latest) · [All builds](https://github.com/nextstream-admin/nextstream-release/releases) · [Issues](https://github.com/nextstream-admin/nextstream-release/issues)

<p align="center"><img src="./assets/icon.svg" width="22" height="22" alt=""> <sub>NextStream</sub></p>
