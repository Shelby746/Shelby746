<div align="center">

# Shelby746

**Android device servicing · MediaTek flashing · Android AI coding · desktop tooling**

Local-first utilities for repairing, reflashing and recovering Android hardware.
Protocol-level ADB and Fastboot over USB OTG, scatter-firmware flashing,
partition work, GSI installs and a desktop agent console.

<img src="https://img.shields.io/badge/Android-Kotlin%20%C2%B7%20USB%20OTG-3DDC84?style=flat-square" alt="Android: Kotlin and USB OTG" />
<img src="https://img.shields.io/badge/Windows-Electron%20%C2%B7%20Python-0078D4?style=flat-square" alt="Windows: Electron and Python" />
<img src="https://img.shields.io/badge/Linux-x64-FCC624?style=flat-square" alt="Linux x64" />
<img src="https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square" alt="MIT license" />

<a href="#featured-shelby-vibecode-v36-android">Shelby Vibecode V3.6</a> &nbsp;·&nbsp;
<a href="#projects">Projects</a> &nbsp;·&nbsp;
<a href="#platforms">Platforms</a> &nbsp;·&nbsp;
<a href="#release-standard">Release standard</a> &nbsp;·&nbsp;
<a href="https://github.com/Shelby746?tab=repositories">All repositories</a>

</div>

---

## Featured: Shelby Vibecode V3.6 (Android)

**Shelby Vibecode** is an AI coding agent that runs a complete Linux coding
environment on the phone itself. No desktop, no root, no separate terminal app:
chat, plan, build, run commands, edit files and ship work from one APK.

**Current stable release: [v3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6) — build 360**
[Download `Shelby-Vibecode-3.6-release.apk`](https://github.com/Shelby746/shelby-vibecode-android/releases/download/v3.6/Shelby-Vibecode-3.6-release.apk)
· 13.4 MB · SHA-256 `d9cd47f3e076dc713a8f43a163da8676b89b2f165ae855ae27979941f8e5f690`

### What's new in 3.6

- **GitHub Copilot sign-in fixed.** The connect sheet reads the provider's own
  sign-in methods, fills the active form fields and starts the device-code flow
  with the method ID the local engine expects — no more HTTP 500
  "OAuth method not found". The sheet polls until sign-in completes.
- **Project folder moved into the + sheet.** The composer no longer carries a
  folder chip. **+ → Project folder** opens the picker with workspace session
  counts, the current folder marked and **New project folder**. Picking another
  folder for an open chat moves that session on the engine; rejected moves show
  the error instead of failing silently.
- **ShellDeck mini terminal in every chat.** A compact **SHELLDECK mini** bar
  sits above the composer with the latest history line plus **erase**, **clear**
  and **open**; tapping the label expands the embedded console with **back**.
  History stays on disk and is never erased automatically.
- **Unrestricted mode up to 10,000 lines.** Fullscreen prompt editor with a live
  line counter.
- **Classic background by default, glass on request.** Opens on the V2.6
  background with transparent panels; the optional liquid-glass theme (backdrop
  blur, dim, motion toggle) stays off unless chosen in Settings. Original V2.6
  logo artwork kept unchanged.
- **Important-only notifications.** Only finished background runs, failed runs,
  usage limits and generated files are sent, with shared options in the
  notification panel and Notifications screen.
- **Smaller changes.** Microphone moved slightly right and send moved up in the
  composer; raised home dock; top bar always reads `Shelby VibeCode V3.6`;
  duplicate background-run notification removed; daily in-app update check.

### Version history

| Version | Highlights |
| --- | --- |
| [v3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6) | GitHub Copilot sign-in fix, Project folder in the + sheet, ShellDeck mini terminal in chats, 10,000-line unrestricted prompt, classic default background with optional glass theme, notification options, important-only notices, composer polish. |
| [v2.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v2.6) | Model sheet stops at the sheet edge, unified Settings spacing rhythm, centred top bar, rebuilt Reset IP panel, notification shade cards, four new wallpapers, 53 bundled skills, 40 interface languages, six themes, daily update check. |
| [v1.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v1.6) | First public Android release: local Linux userland, agent chat, Build mode, Skills, Memory, scheduled tasks, in-app browser and backups. |

Existing v1.6 and v2.6 installs see v3.6 on their next update check and show the
update popup, then download the APK and hand it to the Android installer. The
updater reads public release metadata once a day; **Check for updates** in About
checks immediately.

> **Release rule.** Releases carry the signed stable APK only. The full source
> stays private and unlocks for everyone when the community reaches **800
> members** on [Telegram](https://t.me/flashzingtoolx).

---

## Platforms

| Platform | Work |
| --- | --- |
| **Android** | ADB and Fastboot implemented over the USB Host API, so one phone can service another over USB OTG. Firmware flashing, GSI, root and partition workflows. Also Shelby Vibecode V3.6, a local-first AI coding agent. |
| **Windows** | MediaTek scatter flashing with Download Agent and auth handling, Fastboot, Transsion package tools and a portable build with no installer. |
| **Linux** | The MediaTek flashing backend packaged for x64 desktops as a self-contained Electron bundle. |

## Projects

| Repository | Platform | Stack | Latest release |
| --- | --- | --- | --- |
| [Shelby Vibecode — Android](https://github.com/Shelby746/shelby-vibecode-android) | Android | Kotlin, Jetpack Compose | [v3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6) |
| [Shelby-VibeCode-21](https://github.com/Shelby746/Shelby-VibeCode-21) | Windows | Electron 33, React 19, TypeScript | [v2.0.0](https://github.com/Shelby746/Shelby-VibeCode-21/releases/tag/v2.0.0) |
| [Shelby_Recovery_Tool_V2.2_Source](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source) | Windows | Python, PySide6, PyInstaller | [v2.2.0](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source/releases/tag/v2.2.0) |
| [GSI Flash Tool v2.1](https://github.com/Shelby746/GSI-Flash-Tool-v2.1) | Windows | Batch, antumbra, platform-tools | [v2.1](https://github.com/Shelby746/GSI-Flash-Tool-v2.1/releases/tag/v2.1) |
| [Shelby Recovery Tool — Android](https://github.com/Shelby746/shelby-recovery-tool-android) | Android | Kotlin, USB OTG | [v2.0](https://github.com/Shelby746/shelby-recovery-tool-android/releases/tag/v2.0) |
| [Shelby Recovery ADB Tool v1.9](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code) | Android | Kotlin, Jetpack Compose | [Source_release](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code/releases/tag/Source_release) |
| [Shelby Recovery Tool — Linux](https://github.com/Shelby746/shelby-recovery-tool-linux-version) | Linux x64 | Electron | [v1.0.0-trial](https://github.com/Shelby746/shelby-recovery-tool-linux-version/releases/tag/v1.0.0-trial) |
| [Shelby Recovery Tool v1.0.0](https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release) | Windows | Electron, JavaScript | [Source_release](https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release/releases/tag/Source_release) |

**Shelby Vibecode community:** [t.me/flashzingtoolx](https://t.me/flashzingtoolx) — full source unlocks at 800 members.

## What the projects share

- **No Shelby account layer.** The tools run without a sign-in to a Shelby
  service.
- **Documented data.** Settings, logs and history paths are listed in each README.
- **Checksums.** Published assets carry SHA-256 values in the README and release notes.
- **Stated limits.** Unsigned Windows builds, destructive flash paths, missing fastbootd and trial-build status are called out where they apply.
- **Committed material.** Source, application bundles or build tooling are committed where redistribution allows it, and each README says which is which.

## Stack

<p>
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PySide6-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PySide6" />
  <img src="https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
</p>

## Release standard

Every project release follows the same shape:

1. A versioned GitHub release with direct asset links.
2. A README that documents install, requirements, data paths and known limits.
3. SHA-256 values for each published artifact.
4. A verification command for Windows, Linux or Android.
5. Release notes that describe behaviour changes instead of marketing copy.

## Reporting a problem

Open an issue on the repository that matches the tool. Include the host device,
Android version, target chipset, the operation attempted and the relevant log.
For flashing failures, attach the session log rather than a screenshot of it.

---

<sub>Android · MediaTek · Windows · Linux · local-first tooling</sub>
