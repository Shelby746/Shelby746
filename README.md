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

**Shelby Vibecode** is a complete AI coding environment on your phone. No desktop,
no root, no separate terminal app: chat, plan, build, run commands, edit files and
ship work from one signed APK.

**Stable release: [v3.6 — build 360](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6)**
· [Download `Shelby-Vibecode-3.6-release.apk`](https://github.com/Shelby746/shelby-vibecode-android/releases/download/v3.6/Shelby-Vibecode-3.6-release.apk)
· 13.4 MB · SHA-256 `d9cd47f3e076dc713a8f43a163da8676b89b2f165ae855ae27979941f8e5f690`

![Shelby Vibecode V3.6: home screen and About / update screen](https://raw.githubusercontent.com/Shelby746/shelby-vibecode-android/main/docs/screenshots/shelby-vibecode-3.6.png)

### What's new in 3.6

- **Key Vault for multi-country API keys.** Many keys per provider, encrypted at rest
  with AES-256-GCM under a key derived from the app signing certificate. Pick Failover
  (first healthy key; skips a key that failed in the last five minutes) or Round-robin
  (advances on each turn, per provider). Per-key Test (8-second GET budget; status,
  latency and model count), Copy, enable switch and Remove, plus Test all and
  Remove all. With two or more enabled keys, a key-related provider error marks the
  current key failed, switches to the next healthy key and retries.
- **331-endpoint Key Vault Catalog.** Search and region filters: Europe (84), Asia
  (81), North America (76), Global (28), Local (20), Middle East (15), Oceania (13),
  South America (9), Africa (5). Sixteen provider presets prefill base URL, auth type
  and test path; the catalog is reference data only and template rows need their
  placeholders filled.
- **Trace Detail levels.** Quiet, Standard (default), Detailed, Debug or Raw stored
  across restarts. The screen notes that nothing there changes what the model
  receives; no chat-filtering effect is claimed here.
- **Studio image and video formats.** Images as PNG, JPG, WEBP, GIF or SVG at four
  size presets: raster images come from Pollinations (Flux) and are re-encoded on
  device; SVG is a local poster. Video as MP4, WEBM, MOV or GIF is a local on-device
  frame render at 640×360, 20 fps, 60 frames, labelled "Shelby VibeCode V3.6 · local
  render" in the picture - not remote text-to-video. Files save under `Outputs/<date>/`.
- **Full ShellDeck terminal plus mini bar.** help, about, tools, txt, pptx, py when
  device Python is present, clear and anything else in /system/bin/sh. The mini bar
  above every chat composer offers erase, clear, open and back, and history stays on
  disk in `filesDir/shelldeck/history.txt`, never auto-erased.
- **Reasoning effort and Prompt Forge strength.** Models that expose reasoning
  variants get an effort control (labelled Effort or Reasoning level, depending on
  the layout) with Default plus model variants such as low, medium, high and max; high
  and max are marked "Thinks longer, answers slower" in the Reasoning level sheet.
  Prompt Forge keeps four built-in plus custom slots (up to 1,000,000 characters each)
  and a strength dial: Off, Standard, Deep or Maximum. These are options, not measured
  speed or accuracy claims.
- **Fast Start tour.** A skippable six-second V3.6 onboarding replay (Brand, Prompt
  Forge, Key Vault, ShellDeck, Outputs, Ready), replayable from the drawer, About or
  Login; not an install-speed benchmark.
- **Notification panel.** The Home bell (unread badge, 99+ cap) opens a glass panel
  below the top bar with All / Runs / System / Downloads filters, Mark all read,
  per-item action and dismiss, Clear all and Notification options. Only failed runs,
  finished background runs, usage limits and generated files are kept, capped at 40
  entries. Options include Shelby notifications (Android permission requested only
  from that switch), Live activity, notification settings, Sound on completion,
  Token progress bar, Answer when finished and Chimes.
- **10,000-line Unrestricted mode prompt.** Fullscreen native editor with live line
  counter, clamping past 10,000 lines ("Limited to 10,000 lines - extra lines were
  left out."), Restore default and blank-save fallback to the built-in prompt.
- **Classic background by default, glass on request.** V2.6 wallpaper and transparent
  panels open by default; the optional liquid-glass theme stays off until chosen.
  Original V2.6 logos kept; the top bar always reads `Shelby VibeCode V3.6`.
- **Top bar, navigation and composer fixes.** Brand line above page titles, title
  centred on the bar, back cluster left, search icon first in the action cluster,
  grouped drawer with icons, raised home dock, microphone slightly right and send
  higher; Project folder moved into the + sheet.
- **GitHub Copilot sign-in fixed.** The connect sheet reads the provider's own
  sign-in methods, fills the expected fields and starts the device-code flow with the
  right method ID (no more HTTP 500 "OAuth method not found"). Duplicate background
  run notices are removed, and session move errors are reported instead of silent.

### Version history

| Version | Highlights |
| --- | --- |
| [v3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6) | Multi-country Key Vault with encrypted multi-key store and 331-endpoint catalog, Trace Detail levels, Studio image/video formats, full ShellDeck terminal and mini bar, notification panel, 10,000-line prompt editor, six-second Fast Start tour, reasoning effort and Forge strength, top bar and composer fixes, Copilot sign-in fix, V2.6 background by default with optional glass. |
| [v2.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v2.6) | Edge-to-edge model sheet, unified Settings spacing, centred top bar, rebuilt Reset IP panel, notification shade cards, four wallpapers, 53 skills, 40 languages, six themes, daily update check. |
| [v1.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v1.6) | First public Android release: local Linux userland, agent chat, Build mode, Skills, Memory, scheduled tasks, in-app browser and backups. |

Installed v1.6 and v2.6 builds see v3.6 on their next update check and show the
update prompt, then download the APK and hand it to the Android installer.

> **Release rule.** Releases carry the signed stable APK only. Source stays private
> and unlocks for everyone at **800 members** in the
> [Telegram community](https://t.me/flashzingtoolx).

---

## Platforms

| Platform | Work |
| --- | --- |
| **Android** | ADB and Fastboot over USB OTG for firmware flashing, GSI, root and partition workflows. Also Shelby Vibecode V3.6, a local-first AI coding agent. |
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

**Shelby Vibecode community:** [t.me/flashzingtoolx](https://t.me/flashzingtoolx) — source unlocks at 800 members.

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
