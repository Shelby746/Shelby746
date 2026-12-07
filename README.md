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

<a href="#projects">Projects</a> &nbsp;·&nbsp;
<a href="#platforms">Platforms</a> &nbsp;·&nbsp;
<a href="#release-standard">Release standard</a> &nbsp;·&nbsp;
<a href="https://github.com/Shelby746?tab=repositories">All repositories</a>

</div>

---

## Platforms

| Platform | Work |
| --- | --- |
| **Android** | ADB and Fastboot implemented over the USB Host API, so one phone can service another over USB OTG. Firmware flashing, GSI, root and partition workflows. |
| **Windows** | MediaTek scatter flashing with Download Agent and auth handling, Fastboot, Transsion package tools and a portable build with no installer. |
| **Linux** | The MediaTek flashing backend packaged for x64 desktops as a self-contained Electron bundle. |

## Projects

| Repository | Platform | Stack | Latest release |
| --- | --- | --- | --- |
| [Shelby Vibecode — Android](https://github.com/Shelby746/shelby-vibecode-android) | Android | Kotlin, Jetpack Compose | [v1.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v1.6) |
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
