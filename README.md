<div align="center">

# Shelby746

**Android tooling · MediaTek recovery · local-first AI**

I build software that runs close to the metal — and close to you.

<sub><a href="#about">About</a> &nbsp;·&nbsp; <a href="#what-i-build">What I Build</a> &nbsp;·&nbsp; <a href="#toolbox">Toolbox</a> &nbsp;·&nbsp; <a href="#how-i-work">How I Work</a> &nbsp;·&nbsp; <a href="#connect">Connect</a></sub>

</div>

---

## About

I'm Shelby — a developer who likes problems with physical edges: Android phones, MediaTek boot ROMs, USB OTG cables, stubborn drivers and the gap between "it compiles" and "it works on the device on my desk".

My work sits at the intersection of three things:

- **Android that stands on its own** — an arm64 AI coding environment running its engine on loopback, and native ADB / Fastboot utilities that talk to USB devices straight from a phone.
- **MediaTek recovery on desktop** — Windows and Linux toolkits that turn a scatter file, a preloader, a Download Agent and a lot of patience into a device that boots again.
- **Local-first developer tools** — desktop consoles and agent front-ends that keep sessions, settings and transcripts on your machine, with no Shelby account in the middle.

I like software that says what it does, what it doesn't do yet, and what you need to bring — drivers, auth files, credentials, backups. No silent magic.

---

## What I Build

### On the phone

- **[Shelby VibeCode](https://github.com/Shelby746/shelby-vibecode-android)** — a local AI coding environment for Android 8.0+ arm64. Private Linux userland, agent engine on `127.0.0.1`, with chat, plan, build, terminal, browser, ShellDeck and Studio.
- **[Shelby Recovery ADB Tool](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code)** — native ADB and Fastboot over USB OTG, written in Kotlin and Jetpack Compose. Full source published.
- **[Shelby Recovery Tool for Android](https://github.com/Shelby746/shelby-recovery-tool-android)** — phone-hosted MediaTek recovery over USB OTG (trial build).

### On the desktop

- **[SHELBY VIBECODER 02](https://github.com/Shelby746/Shelby-VibeCode-21)** — a Windows console around the bundled OpenCode CLI over ACP/stdio. Electron 33, React 19, TypeScript.
- **[Shelby Recovery Tool 2.2](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source)** — Python / PySide6 MediaTek recovery toolkit for Windows, with a 24-check self-test that never touches a phone.
- **[GSI Flash Tool 2.1](https://github.com/Shelby746/GSI-Flash-Tool-v2.1)** — Windows console menu for GSI flashing, root and debloat.
- **[Shelby Recovery Tool for Linux](https://github.com/Shelby746/shelby-recovery-tool-linux-version)** — Electron bundle of the recovery toolkit for Linux x86-64 (trial).
- **[Shelby Recovery Tool 1.0.0](https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release)** — the original Windows portable release and source reading copy.

### Under the hood

- **[penumbra-MTK](https://github.com/Shelby746/penumbra-MTK)** — my fork of [`shomykohai/penumbra`](https://github.com/shomykohai/penumbra): a Rust crate, CLI (`antumbra`) and TUI for MediaTek recovery, covering V5 (XFlash) and V6 (XML) devices. AGPL-3.0-or-later; upstream docs at [penumbra.itssho.my](https://penumbra.itssho.my/).

---

## Toolbox

| | |
| :--- | :--- |
| **Languages** | Kotlin · Python · TypeScript / JavaScript · Rust (fork work) · Batch · PowerShell |
| **Android** | Jetpack Compose · USB Host API · ADB · Fastboot / Fastbootd · arm64 internals |
| **Desktop** | Electron 33 · React 19 · PySide6 · PyInstaller · Node.js |
| **Recovery** | MediaTek BROM / Preloader · scatter files · Download Agents · V5 (XFlash) & V6 (XML) · GSI · vbmeta · root |
| **Hands-on** | SHA-256 verification · Git LFS · unsigned-build hygiene · driver/device bring-up · release packaging |

---

## How I Work

- **Local-first by default.** No Shelby account, no hosted backend, no analytics pipeline. Sessions stay on the machine — VIBECODER under `%APPDATA%\SHELBY VIBECODER 02`, VibeCode's engine on loopback, Recovery Tool 2.2 data beside its EXE.
- **Label the build.** Trials say trial. Initial releases say initial. Unsigned executables say unsigned. Source ships only when redistribution allows.
- **Write down the limits.** Every project README states requirements, permissions, data paths and what wasn't tested. Backing up before flashing is rule one; vendor drivers are not bundled.
- **Credit the stack.** Google's Android platform-tools (Apache-2.0), Magisk (GPL-3.0, bundled with GSI Flash Tool), `shomykohai/penumbra`, the OpenCode CLI, IBM Plex fonts (SIL OFL) and every upstream tool author.

---

## Connect

- **GitHub** — [@Shelby746](https://github.com/Shelby746)
- **Repositories** — [all projects](https://github.com/Shelby746?tab=repositories)
- **Telegram** — [@flashzingtoolx](https://t.me/flashzingtoolx) for release notes, builds, help and the VibeCode source counter

Found a bug? Open an issue on the matching repository with your host OS, device, chipset, what you tried and the log. If a flash fails, attach the session log itself — a screenshot hides the lines I need.

<div align="center">

<sub>Built by <a href="https://github.com/Shelby746">Shelby746</a> · <a href="https://github.com/Shelby746?tab=repositories">Projects</a> · <a href="https://t.me/flashzingtoolx">Telegram</a></sub>

</div>
