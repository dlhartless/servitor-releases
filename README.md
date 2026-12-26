<h1 align="center">
  <img src="images/banner.png" alt="Tacticus Codex: Servitor (beta). Your Tacticus plans, on top of the game.">
</h1>

<p align="center">
  A free Windows companion for <b>Warhammer 40,000: Tacticus</b>, made by <a href="https://tacticuscodex.com">Tacticus Codex</a>.
</p>

<p align="center">
  <a href="https://github.com/dlhartless/servitor-releases/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/dlhartless/servitor-releases?include_prereleases&label=version&color=b98d55&labelColor=1b1b1d"></a>
  <a href="#download"><img alt="Windows 10 and 11, 64-bit" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-1f5fb8?labelColor=1b1b1d"></a>
  <a href="#check-your-download"><img alt="Installer: code-signed" src="https://img.shields.io/badge/installer-code--signed-2e8b57?labelColor=1b1b1d"></a>
  <a href="#what-servitor-does-not-do"><img alt="Game automation: none" src="https://img.shields.io/badge/game%20automation-none-2e8b57?labelColor=1b1b1d"></a>
  <a href="#your-data"><img alt="Reading game files: opt-in" src="https://img.shields.io/badge/reading%20game%20files-opt--in-2e8b57?labelColor=1b1b1d"></a>
  <!-- VirusTotal: add once the first signed installer has a clean report, and point it at the new report every release.
  <a href="https://www.virustotal.com/gui/file/<sha256>"><img alt="VirusTotal scan report" src="https://img.shields.io/badge/VirusTotal-scan%20report-1f5fb8?labelColor=1b1b1d"></a>
  -->
  <!-- Discord: add once the channel exists.
  <a href="<invite>"><img alt="Discord" src="https://img.shields.io/badge/Discord-join-5865F2?labelColor=1b1b1d"></a>
  -->
</p>

<p align="center">
  <a href="https://github.com/dlhartless/servitor-releases/releases/latest"><img alt="Download for Windows" height="40" src="https://img.shields.io/badge/Download%20for%20Windows-b98d55?style=for-the-badge"></a>
</p>

![The Servitor overlay beside a Tacticus battle: today's farming and events on the left, token timers and the Record button on the right](images/overlay.jpg)

> [!NOTE]
> **Servitor is in beta.** Expect some rough edges, and please [report what you find](https://github.com/dlhartless/servitor-releases/issues/new/choose).

## What it does

- **Overlay:** your planning, raid, event and roster tools sit on top of the game, so you don't
  have to alt-tab.
- **Battle recording:** record your battles as you play and keep them in one library.
- **Replay archive:** Tacticus keeps only your last 10 replay files. With your consent, Servitor
  saves the types you choose before they're gone, on your PC and in your Codex account.

| Raid assignments | Crusade | Legendary events |
|:---:|:---:|:---:|
| <img src="images/panel-raids.jpg" width="260" alt="Overlay panel with raid assignments and raid progress"> | <img src="images/panel-crusade.jpg" width="260" alt="Overlay panel with the planets of a crusade sector"> | <img src="images/panel-lre.jpg" width="260" alt="Overlay panel with legendary events and progress"> |

<details>
<summary><b>More screenshots: Home and Replays</b></summary>
<br>

![Servitor's Home page: overlay and recording controls, token timers, today's farming and the raid season](images/home.jpg)

![Servitor's Replays page: recordings and replays as cards with boss, map, damage and team](images/replays.jpg)

</details>

<sub>Screenshots use demo data.</sub>

## Download

**[Download the latest version](https://github.com/dlhartless/servitor-releases/releases/latest)**,
or get it from [tacticuscodex.com/servitor](https://tacticuscodex.com/servitor).

Run `Servitor-<version>-Setup.exe`. Once installed, Servitor updates itself from this repository.

**You need:**
- Windows 10 or 11, 64-bit.
- A free [Tacticus Codex](https://tacticuscodex.com) account.
- Tacticus on PC, for recording and replays.

> [!TIP]
> Windows SmartScreen may warn you about a new release, because few people have downloaded it yet.
> [Check the signature](#check-your-download) first. If it's valid, choose **More info > Run anyway**.

### Check your download

These checks are optional. Each release page lists the values to compare.

- **Signature:** right-click the installer, then choose Properties > Digital Signatures. The signer
  is Servitor's developer, by name, so it won't say "Tacticus Codex".
- **SHA-256:** run this in PowerShell and compare the result with the release page:

  ```powershell
  Get-FileHash .\Servitor-<version>-Setup.exe
  ```

- **Unchanged since release:** GitHub locks each release when it's published and signs a record of
  its files. With the [GitHub CLI](https://cli.github.com), you can check your copy against it:

  ```powershell
  gh release verify-asset v<version> .\Servitor-<version>-Setup.exe -R dlhartless/servitor-releases
  ```

## What Servitor does not do

Servitor is built to stay within Snowprint's Terms of Service:

- **No automation.** It never plays for you, never clicks in the game, and never spends your
  tokens, energy or money.
- **No game modification.** It doesn't read the game's memory, intercept its network traffic or
  inject anything into it.
- **No writing to the game's files.** With your permission, it reads files that Tacticus saves on
  your PC. It never changes them.

## Your data

Everything Servitor reads from the game's files is **off until you turn it on**.

| What | Starts | Where it goes |
|---|:---:|---|
| **Replay files** | Off | Saved on your PC and backed up to your Codex storage. Guild Raid, Guild War, Arena and Campaign replays also go to your battle archive on Codex. |
| **Guild war and crusade**, from the game's save file | Off | War maps, defence rosters and the attack log go to your guild's pages on Codex. Your opponent's rosters are sent without names or ids. Crusade data is shown to any signed-in Codex user. |
| **My account data**, from the same file | Off | Resources, tokens, Operations, PvP standing and event progress go to your own Codex account. Guild project donations are shown only to your guild. |
| **Your recordings** | On | Uploaded to your Codex storage. To keep them only on your PC, turn off "Auto-upload recordings to cloud". |
| **Crash reports and a version ping** | On | Crash details, with names and file paths removed, and a ping with a random install id, the app version and your Windows version. Neither includes your account or game data. |

You can change any of these in Settings. See also the Tacticus Codex
[privacy policy](https://tacticuscodex.com/privacy-policy).

## Help and feedback

- **Found a bug?** [Open a bug report](https://github.com/dlhartless/servitor-releases/issues/new/choose).
- **Found a security problem?** Please [report it privately](SECURITY.md).

This repository holds only the installers and the update feed. Servitor's source code isn't
published here.

## Licence

Servitor is free to download and use, under the terms in [LICENSE](LICENSE).

<details>
<summary><b>Third-party software</b></summary>
<br>

The installer includes third-party software under its own licences. Electron's and Chromium's
licence notices are installed with the app.

The installer also includes **FFmpeg 6.1.1**, the 64-bit "essentials" Windows build from
[gyan.dev](https://www.gyan.dev/ffmpeg/builds/). It is licensed under the
[GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html), and its licence text is installed next
to `ffmpeg.exe`. Servitor runs it as a separate program. Source for that FFmpeg version:
[FFmpeg commit e38092ef93](https://github.com/FFmpeg/FFmpeg/commit/e38092ef93).
gyan.dev lists the other libraries in the build and links their sources.

</details>

---

<sub>Servitor is an unofficial companion app. It isn't affiliated with, endorsed by or sponsored by
Snowprint Studios or Games Workshop. Warhammer 40,000 and Tacticus are trademarks of their
respective owners.</sub>
