# Tacticus Codex: Servitor

Servitor is a free Windows desktop companion for **Warhammer 40,000: Tacticus**, made by
[Tacticus Codex](https://tacticuscodex.com).

- **Overlay:** your planning, raid, event and roster tools sit on top of the game, so you don't
  have to alt-tab.
- **Battle recording:** record your battles as you play and keep them in one library.
- **Replay archive:** Tacticus keeps only your last 10 replay files. With your consent, Servitor
  keeps every one, on your PC and in your Codex account.

This repository holds only the installers and the update feed. Servitor's source code isn't
published here.

## Download

**[Download the latest version](https://github.com/dlhartless/servitor-releases/releases/latest)**,
or get it from [tacticuscodex.com/servitor](https://tacticuscodex.com/servitor).

Run `Servitor-<version>-Setup.exe`. Once installed, Servitor updates itself from this repository.

**You need:**
- Windows 10 or 11, 64-bit.
- A free [Tacticus Codex](https://tacticuscodex.com) account.
- Tacticus on PC, for recording and replays.

**Checking your download (optional):**
- The installer is code-signed. To see the signature, right-click it, then choose
  Properties > Digital Signatures.
- To compare the SHA-256 with the one on the release page, run this in PowerShell:
  `Get-FileHash .\Servitor-<version>-Setup.exe`

## What Servitor does not do

Servitor is built to stay within Snowprint's Terms of Service:

- **No automation.** It never plays for you, never clicks in the game, and never spends your
  tokens, energy or money.
- **No game modification.** It doesn't read the game's memory, intercept its network traffic or
  inject anything into it.
- **It reads only what's yours:** the replay files Tacticus already writes to your own disk, and
  the data your Codex account can already see.

## Diagnostics

Servitor sends anonymous crash reports and a version ping when it starts. The ping holds a random
install id, the app version and your Windows version. Neither includes your account or game data.
You can turn both off in Settings > About.

<!-- Feedback: add the Discord invite here once the channel exists. -->

## Licence

Servitor is free to download and use, under the terms in [LICENSE](LICENSE).

## Third-party software

The installer includes third-party software under its own licences. Electron's and Chromium's
licence notices are installed with the app.

The installer also includes **FFmpeg 6.1.1**, the 64-bit "essentials" Windows build from
[gyan.dev](https://www.gyan.dev/ffmpeg/builds/). It is licensed under the
[GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html), and its licence text is installed next
to `ffmpeg.exe`. Servitor runs it as a separate program. Source for that FFmpeg version:
[FFmpeg commit e38092ef93](https://github.com/FFmpeg/FFmpeg/commit/e38092ef93).
gyan.dev lists the other libraries in the build and links their sources.

---

Servitor is an unofficial companion app. It isn't affiliated with, endorsed by or sponsored by
Snowprint Studios or Games Workshop. Warhammer 40,000 and Tacticus are trademarks of their
respective owners.
