<div align="center">

# SHELBY DEVELOPER

**Android tooling · MediaTek recovery · local-first AI**

I build practical software for Android and the desktop — tools that run close to the metal and keep your data close to you.

[About](#about) &nbsp;·&nbsp; [What I Build](#what-i-build) &nbsp;·&nbsp; [Toolbox](#toolbox) &nbsp;·&nbsp; [How I Work](#how-i-work) &nbsp;·&nbsp; [Connect](#connect)

</div>

---

## ABOUT

I'm Shelby, a developer working where Android internals, MediaTek recovery and AI-assisted development meet. I like problems with physical edges: phones that need to be brought back, drivers that refuse to cooperate, and tools that keep working when the network does not.

My work is built around a simple principle: **your device and your data stay yours.** That means local engines on loopback, no Shelby accounts or hosted backends, and documentation that states what is required and what has not been tested yet.

| Focus | What I build |
| :--- | :--- |
| **Android** | An arm64 AI coding environment, native USB OTG ADB/Fastboot tools and phone-hosted MediaTek recovery |
| **Desktop** | Windows and Linux recovery toolkits, and a Windows console around the OpenCode CLI |
| **Foundations** | Local-first storage, SHA-256 verification and clear labeling of trial, initial and unsigned builds |

---

## WHAT I BUILD

### ON THE PHONE

- **[Shelby VibeCode](https://github.com/Shelby746/shelby-vibecode-android)** — a local AI coding environment for Android 8.0+ arm64. Private Linux userland, agent engine on `127.0.0.1`, with chat, plan, build, terminal, browser, ShellDeck and Studio.
- **[Shelby Recovery ADB Tool](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code)** — native ADB and Fastboot over USB OTG, built with Kotlin and Jetpack Compose. Full source published.
- **[Shelby Recovery Tool for Android](https://github.com/Shelby746/shelby-recovery-tool-android)** — phone-hosted MediaTek recovery over USB OTG *(trial)*.

### ON THE DESKTOP

- **[SHELBY VIBECODER 02](https://github.com/Shelby746/Shelby-VibeCode-21)** — Windows console around a bundled OpenCode CLI over ACP/stdio, built with Electron 33, React 19 and TypeScript.
- **[Shelby Recovery Tool 2.2](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source)** — Python and PySide6 MediaTek recovery toolkit for Windows, with a 24-check self-test that runs without a phone attached.
- **[GSI Flash Tool 2.1](https://github.com/Shelby746/GSI-Flash-Tool-v2.1)** — Windows console for GSI flashing, root and debloat workflows.
- **[Shelby Recovery Tool for Linux](https://github.com/Shelby746/shelby-recovery-tool-linux-version)** — Electron bundle of the recovery toolkit for Linux x86-64 *(trial)*.
- **[Shelby Recovery Tool 1.0.0](https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release)** — the original Windows portable release with its source reading copy *(initial release)*.

### UNDER THE HOOD

- **[penumbra-MTK](https://github.com/Shelby746/penumbra-MTK)** — fork of [`shomykohai/penumbra`](https://github.com/shomykohai/penumbra): a Rust crate, CLI (`antumbra`) and TUI for MediaTek recovery, covering V5 (XFlash) and V6 (XML) devices. Licensed AGPL-3.0-or-later; upstream documentation at [penumbra.itssho.my](https://penumbra.itssho.my/).

---

## TOOLBOX

| Category | Tools and technologies |
| :--- | :--- |
| **Languages** | Kotlin · Python · TypeScript / JavaScript · Rust *(fork work)* · Batch · PowerShell |
| **Android** | Jetpack Compose · USB Host API · ADB · Fastboot / Fastbootd · arm64 internals |
| **Desktop** | Electron 33 · React 19 · PySide6 · PyInstaller · Node.js |
| **Recovery** | MediaTek BROM / Preloader · scatter files · Download Agents · V5 (XFlash) and V6 (XML) · GSI · vbmeta · root |
| **Practice** | SHA-256 verification · Git LFS · unsigned-build hygiene · driver and device bring-up · release packaging |

---

## HOW I WORK

1. **Local-first by default.** No Shelby account, no hosted backend, no analytics pipeline. Sessions stay on the machine: VIBECODER under `%APPDATA%\SHELBY VIBECODER 02`, VibeCode's engine on loopback, Recovery Tool 2.2 data beside its executable.
2. **Label every build.** Trials say trial. Initial releases say initial. Unsigned executables say unsigned. Source ships only where redistribution allows.
3. **Document the limits.** Each project README states requirements, permissions, data paths and untested paths. Back up before flashing; vendor drivers are not bundled.
4. **Credit the stack.** Google's Android platform-tools (Apache-2.0), Magisk (GPL-3.0, bundled with GSI Flash Tool), `shomykohai/penumbra`, the OpenCode CLI, IBM Plex fonts (SIL OFL) and every upstream author.

---

## CONNECT

| Channel | Use it for |
| :--- | :--- |
| **[GitHub · @Shelby746](https://github.com/Shelby746)** | Source, issues and release notes across all repositories |
| **[Telegram · @flashzingtoolx](https://t.me/flashzingtoolx)** | Release updates, community help and the VibeCode source counter |
| **[All repositories](https://github.com/Shelby746?tab=repositories)** | Every project in one place |

Found a bug or a device that won't cooperate? Open an issue on the matching repository with your host OS, device, chipset, what you tried and the log. If a flash fails, attach the session log itself — a screenshot hides the lines needed to help.

<div align="center">

<sub><b>SHELBY DEVELOPER</b> &nbsp;·&nbsp; <a href="https://github.com/Shelby746">GitHub</a> &nbsp;·&nbsp; <a href="https://github.com/Shelby746?tab=repositories">Repositories</a> &nbsp;·&nbsp; <a href="https://t.me/flashzingtoolx">Telegram</a></sub>

</div>
