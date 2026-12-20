<div align="center">

<img src="assets/banner.gif" alt="Shelby746 developer toolkit banner — Android, Windows and Linux builds, animated topic rail and documented SHA-256 releases" width="100%" />

# Shelby746

**Android servicing · MediaTek flashing · local-first AI coding**

Native tools for phones, Windows and Linux. Direct downloads, documented limits and a SHA-256 you can check yourself.

<sub><kbd>Android 8.0+ arm64</kbd> &nbsp; <kbd>Windows 10/11 x64</kbd> &nbsp; <kbd>Linux x86-64</kbd> &nbsp; <kbd>AGPL-3.0-or-later fork</kbd></sub>

<p>
<a href="#verified-release"><kbd>Verified Release</kbd></a>
<a href="#quick-start"><kbd>Quick Start</kbd></a>
<a href="#how-it-compares"><kbd>Compare</kbd></a>
<a href="#repository-map"><kbd>Repositories</kbd></a>
<a href="#under-the-hood"><kbd>Under the Hood</kbd></a>
<a href="#cli--commands"><kbd>Commands</kbd></a>
<a href="#philosophy"><kbd>Philosophy</kbd></a>
<a href="#star-list"><kbd>★ Star List</kbd></a>
<a href="#support"><kbd>Support</kbd></a>
</p>

<p>
<a href="https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6"><kbd>Download VibeCode V3.6</kbd></a>
<a href="https://github.com/Shelby746/Shelby-VibeCode-21/releases/tag/v2.0.0"><kbd>Download VIBECODER 02</kbd></a>
<a href="https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source/releases/tag/v2.2.0"><kbd>Download Recovery Tool 2.2</kbd></a>
<a href="#star-list"><kbd>★ Star List</kbd></a>
<a href="https://github.com/Shelby746?tab=repositories"><kbd>All 10 repositories</kbd></a>
</p>

</div>

> A modern Android phone can host USB devices and run a Linux userland. MediaTek servicing still sends you hunting for a Windows desktop, the matching scatter file, the right Download Agent and a compatible driver package.
>
> **Shelby746 builds the toolkit around the phone.** A signed Android AI coding environment, native USB OTG ADB and Fastboot utilities, Python and Electron recovery tools for Windows and Linux, and a desktop console for the OpenCode engine — local-first, direct downloads, checked down to the SHA-256.

<br />

> ### Verified Release
>
> <kbd>Build 360 · signed arm64 APK · physical Android 17 check · 107 tests</kbd>

<div align="center">

**Shelby VibeCode V3.6 · build 360 · signed arm64 APK · 13.4 MB**

**107 unit tests passed · Android 8.0+ · arm64-v8a · `com.shelby.vcode` · versionName 3.6 · versionCode 360**

</div>

Build 360 was tested on a physical arm64 phone running Android 17 at 1080 × 2362. It installs over v2.6 with app data kept, and the top bar reads `Shelby VibeCode V3.6`.

| Check | Result |
| :--- | :--- |
| **Unit tests** | 107 tests, 0 failures, 0 errors, 0 skipped |
| **Install** | `adb install -r` over v2.6 printed `Success`; 0 crash-buffer entries |
| **Home and composer** | V2.6 background with transparent panels, top bar `Shelby VibeCode V3.6`, raised dock, no folder chip on the composer bar |
| **+ sheet** | Project folder picker opens inside the sheet; moving the session updated the label on the engine |
| **ShellDeck** | Mini bar above the composer expands to the embedded console and collapses with `back`; `echo` returned `exit 0` |
| **GitHub Copilot** | Connect sheet lists provider sign-in methods; the device-code request returned HTTP 200 with a user code and verification URL |
| **Update path** | About shows "You're on the newest version"; the public release feed selects v3.6; earlier builds see the update |
| **Release APK** | `Shelby-Vibecode-3.6-release.apk` · 14,023,776 bytes · SHA-256 `d9cd47f3e076dc713a8f43a163da8676b89b2f165ae855ae27979941f8e5f690` |
| **Signing certificate SHA-256** | `cbdd477ecc328dd96b85b892efee3f25062d134522d75c3d91807dd4d89d44e6` — same key as v2.6 |

> **Scope of the verification.** The newest v3.6 paths — Key Vault (encrypted multi-key store and 331-endpoint catalog), Studio image/video formats, Trace Detail, Fast Start and the notification panel — are documented from source for the v3.6 docs update and were not re-checked on a device in that pass. Studio video is a local on-device 640×360, 20 fps, 60-frame poster render, not remote text-to-video. Real model runs and full GitHub Copilot sign-in need real credentials and browser confirmation; they were not automated. Update checks run once a day at launch when enabled or on **Check for updates** in About.
>
> **Source status.** Releases carry the signed stable APK only. Source stays private and unlocks for everyone at **800 members** in the [Telegram community](https://t.me/flashzingtoolx).

<br />

> ### Quick Start
>
> <kbd>Android · Windows · Linux · direct downloads, no app store</kbd>

Links go straight to GitHub releases — no app store, no Shelby account. SHA-256 values for every primary asset are under [Commands](#cli--commands).

| Platform | Requirements | Direct Download |
| :--- | :--- | :--- |
| **Android · AI coding** | Android 8.0+, arm64-v8a, about 2 GB free after first launch | [**`Shelby-Vibecode-3.6-release.apk`**](https://github.com/Shelby746/shelby-vibecode-android/releases/download/v3.6/Shelby-Vibecode-3.6-release.apk) (13.4 MB) |
| **Android · Recovery 2.0** *(trial)* | Android 7.0+, USB host / OTG, target in ADB, Fastboot or Fastbootd | [`Shelby_Recovery_Tool_v2.0.apk`](https://github.com/Shelby746/shelby-recovery-tool-android/releases/download/v2.0/Shelby_Recovery_Tool_v2.0.apk) (2.7 MB) · [`empty_partition.img`](https://github.com/Shelby746/shelby-recovery-tool-android/releases/download/v2.0/empty_partition.img) (328 KB) |
| **Android · ADB Tool 1.9** | Android 7.0+, USB host / OTG; source and signed APK | [`Shelby_ADB_Tool_v1.9-release.apk`](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code/releases/download/Source_release/Shelby_ADB_Tool_v1.9-release.apk) (6.6 MB) · [`full source + APKs ZIP`](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code/releases/download/Source_release/Shelby_ADB_Tool_v1.9_final.zip) (17.6 MB) · [debug APK](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code/releases/download/Source_release/Shelby_ADB_Tool_v1.9-debug.apk) (9.8 MB) |
| **Windows · Recovery 2.2** | Windows 10/11 x64, vendor USB driver, data cable, Python 3.11+ only for source runs | [**`Shelby_REC_Tool_v2.2_source.zip`**](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source/releases/download/v2.2.0/Shelby_REC_Tool_v2.2_source.zip) (149.1 MB — source + portable EXE) · [source + tools only](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source/releases/download/v2.2.0/Shelby_REC_Tool_source.zip) (18.8 MB) |
| **Windows · GSI Flash Tool 2.1** | Windows 10/11 x64, `cmd.exe` + PowerShell 5.1, MediaTek VCOM and Transsion drivers | [**`GSI-Flash-Tool-v2.1-windows-x64.zip`**](https://github.com/Shelby746/GSI-Flash-Tool-v2.1/releases/download/v2.1/GSI-Flash-Tool-v2.1-windows-x64.zip) (54.4 MB) |
| **Windows · VIBECODER 02** | Windows 10/11 x64, model provider configured in Settings | [**Setup 2.0.0**](https://github.com/Shelby746/Shelby-VibeCode-21/releases/download/v2.0.0/ShelbyVibecoder02-Setup-2.0.0-x64.exe) (163.1 MB) · [Portable 2.0.0](https://github.com/Shelby746/Shelby-VibeCode-21/releases/download/v2.0.0/ShelbyVibecoder02-Portable-2.0.0-x64.exe) (162.7 MB) · [secure source archive](https://github.com/Shelby746/Shelby-VibeCode-21/releases/download/v2.0.0-source/SHELBY.VIBECODER.02.SECURE.7z) (78.4 MB) |
| **Linux x64 · Recovery 1.0.0** *(trial)* | Modern 64-bit Linux desktop, x86-64 only, MediaTek USB driver, data cable | [`Shelby-Recovery-Tool-1.0.0-linux-x64.tar.xz`](https://github.com/Shelby746/shelby-recovery-tool-linux-version/releases/download/v1.0.0-trial/Shelby-Recovery-Tool-1.0.0-linux-x64.tar.xz) (80.3 MB) |
| **Windows · Recovery 1.0.0** *(initial release)* | Windows 10/11 x64; not the current build | [`Shelby-Recovery-Tool-1.0.0.zip`](https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release/releases/download/Source_release/Shelby-Recovery-Tool-v1.0.0.zip) (403.3 MB — source, portable build, drivers and tools) |

**First run**

1. **Shelby VibeCode V3.6** — open the APK on the phone, allow installs from the browser or file manager, then connect a provider under **Settings → Intelligence → Model** (free model, hosted account, provider sign-in including GitHub Copilot, or API key). Installing over v1.6, v2.6 or an earlier 3.6 build with the same key keeps chats, sign-ins and projects.
2. **Android OTG tools** — allow installs from the browser, grant all-files access when the app asks, plug the target into the phone with an OTG adapter and accept the USB permission dialog. The host phone does not need root. For ADB, USB debugging must be enabled and authorised on the target; for Fastboot, the target must be in the bootloader or Fastbootd.
3. **Windows / Linux MediaTek tools** — install the vendor USB driver first, then load a scatter file with its preloader, select the Download Agent that matches the chipset and add an auth file only if the chipset requires one. Extract portable bundles anywhere; no installer or background service is needed.
4. **SHELBY VIBECODER 02** — run the per-user installer or the single-file portable EXE, pick a working directory in the project bar and choose the model provider in Settings. Windows SmartScreen may warn because the executables are unsigned; verify the SHA-256 first.

> **Back up first.** Flashing, erasing, GSI installation, bootloader unlock and relock touch partitions. Mismatched images can wipe data or brick the device. Keep stock firmware and a partition backup before writing, and leave USB plugged in during a flash.

<br />

> ### How It Compares
>
> <kbd>Nine builds · three host platforms · one toolkit</kbd>

Nine builds across three host platforms. Each does one job for one host and target — and says whether it ships source, a bundle or binaries only.

| Job | Build | Host → target | Distribution |
| :--- | :--- | :--- | :--- |
| **AI coding on the phone** | Shelby VibeCode V3.6 | Android 8.0+ arm64 → local userland and agent engine on `127.0.0.1` | Signed APK + docs; source private, unlocked at 800 Telegram members |
| **AI coding on the desktop** | SHELBY VIBECODER 02 | Windows x64 → bundled OpenCode CLI over ACP/stdio | Setup EXE, portable EXE and encrypted source archive; executables unsigned |
| **MediaTek recovery on Windows** | Shelby Recovery Tool 2.2 | Windows x64 → MediaTek device in BROM or Preloader | Full source + tools ZIP or source + tools-only ZIP; portable EXE unsigned |
| **GSI, root and debloat console** | GSI Flash Tool 2.1 | Windows x64 → MediaTek / Transsion device | Portable ZIP; bundles `antumbra` 2.0.0 and platform-tools 37.0.1 |
| **Recovery from an Android phone** *(trial)* | Shelby Recovery Tool 2.0 | Android 7.0+ USB OTG host → target in ADB, Fastboot or Fastbootd | APK + `empty_partition.img`; v2.0 Android source is not published |
| **Native ADB / Fastboot with source** | Shelby Recovery ADB Tool 1.9 | Android 7.0+ USB OTG host → target | Signed release APK, debug APK and full source ZIP; Kotlin + Jetpack Compose |
| **MediaTek recovery on Linux** *(trial)* | Shelby Recovery Tool 1.0.0 | Linux x86-64 → MediaTek device | `.tar.xz` Electron bundle; application bundle only, no unpacked source |
| **Initial Windows portable release** | Shelby Recovery Tool 1.0.0 | Windows x64 → MediaTek device | ZIP with source reading copy, portable build, drivers and tools; not the current build |
| **Upstream MediaTek engine** | penumbra-MTK fork | Windows / Linux CLI and TUI → V5 (XFlash) and V6 (XML) devices | AGPL-3.0-or-later fork; no releases here; use upstream docs |

<br />

> ### Repository Map
>
> <kbd>Ten repositories · nine projects + this profile</kbd>

Ten repositories in one table: nine project repositories, plus the README you are reading.

| Repository | Role | Platform | Stack / license | Latest release |
| :--- | :--- | :--- | :--- | :--- |
| **[shelby-vibecode-android](https://github.com/Shelby746/shelby-vibecode-android)** | Shelby VibeCode V3.6 — local AI coding environment | Android 8.0+ arm64 | Local Linux userland + agent engine · MIT | [v3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6) (build 360) |
| **[Shelby-VibeCode-21](https://github.com/Shelby746/Shelby-VibeCode-21)** | SHELBY VIBECODER 02 desktop console; v1.0.0 ships VIBECODER 01 | Windows x64 | Electron 33, React 19, TypeScript, OpenCode CLI · MIT | [v2.0.0](https://github.com/Shelby746/Shelby-VibeCode-21/releases/tag/v2.0.0) + [v2.0.0-source](https://github.com/Shelby746/Shelby-VibeCode-21/releases/tag/v2.0.0-source) |
| **[Shelby_Recovery_Tool_V2.2_Source](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source)** | Shelby Recovery Tool 2.2 desktop toolkit | Windows x64 | Python 3.11+, PySide6, PyInstaller · MIT | [v2.2.0](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source/releases/tag/v2.2.0) |
| **[GSI-Flash-Tool-v2.1](https://github.com/Shelby746/GSI-Flash-Tool-v2.1)** | GSI Flash Tool 2.1 console menu | Windows x64 | Batch, antumbra 2.0.0, platform-tools 37.0.1 · MIT for repo content | [v2.1](https://github.com/Shelby746/GSI-Flash-Tool-v2.1/releases/tag/v2.1) |
| **[shelby-recovery-tool-android](https://github.com/Shelby746/shelby-recovery-tool-android)** | Shelby Recovery Tool 2.0 for Android *(trial)* | Android 7.0+ | USB OTG, Fastboot, ADB, root, GSI · MIT | [v2.0](https://github.com/Shelby746/shelby-recovery-tool-android/releases/tag/v2.0) |
| **[Shelby Recovery ADB Tool v1.9](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code)** | Native Android ADB / Fastboot utility, full source | Android 7.0+ | Kotlin, Jetpack Compose, Android USB Host API · MIT | [Source_release](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code/releases/tag/Source_release) |
| **[shelby-recovery-tool-linux-version](https://github.com/Shelby746/shelby-recovery-tool-linux-version)** | Shelby Recovery Tool 1.0.0 for Linux *(trial)* | Linux x64 | Electron bundle, bundled `antumbra`, `adb`, `fastboot` · MIT | [v1.0.0-trial](https://github.com/Shelby746/shelby-recovery-tool-linux-version/releases/tag/v1.0.0-trial) |
| **[Shelby Recovery Tool v1.0.0](https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release)** | Initial Windows source and portable release | Windows x64 | Electron, JavaScript, portable build + reading copy · MIT | [Source_release](https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release/releases/tag/Source_release) |
| **[penumbra-MTK](https://github.com/Shelby746/penumbra-MTK)** | Fork of [shomykohai/penumbra](https://github.com/shomykohai/penumbra) — MediaTek engine (`antumbra`) | Windows / Linux | Rust crate, CLI and TUI · AGPL-3.0-or-later | No releases in this fork · [upstream docs](https://penumbra.itssho.my/) |
| **[Shelby746/Shelby746](https://github.com/Shelby746/Shelby746)** | Profile README (this page) | GitHub | Markdown · README.md + banner asset | — |

**Release notes and scope**

- **`penumbra-MTK` is a fork, not original Shelby work.** Upstream `shomykohai/penumbra` is an AGPL-3.0-or-later Rust crate, CLI and TUI for MediaTek devices, documented at [penumbra.itssho.my](https://penumbra.itssho.my/). Its CLI ships as `antumbra` 2.0.0 in the Windows and Linux recovery tools. This fork has no releases; upstream supports V5 (XFlash) and V6 (XML) devices, while older V3/Legacy chipsets stay unsupported.
- **`GSI-Flash-Tool-v2.1` licensing.** The repository README states MIT for the menu script, docs and repository content. Bundled `antumbra` and Android platform-tools keep their upstream terms and notices.
- **`shelby-recovery-tool-android` v2.0 is a trial build.** Its repository carries the APK, screenshots, release notes and bug template; v2.0 Android source is not published there. The v1.9 source project lives in the ADB Tool repository.
- **`Shelby-Recovery-Tool-v1.0.0` is the initial release — not the current Windows build.** Its `Source/Shelby-Tool-Source.js` reading copy passes `node --check`, and `tools/extract-asar.mjs` recovers the packaged module tree; no package manifest or clean rebuild script is tracked.
- **ShellDeck and Studio facts** come from the VibeCode V3.6 repository README. ShellDeck provides `help`, `about`, `tools`, `txt`, `pptx`, `py` when device Python is present, `clear` and `/system/bin/sh` commands; history lives in `filesDir/shelldeck/history.txt` and is never auto-erased. Studio SVG is a local poster, raster images come from Pollinations and video is a local poster render.

<br />

> ### Under the Hood
>
> <kbd>Native Android · MediaTek engine · local-first desktop</kbd>

```text
Android arm64
  Shelby VibeCode V3.6              local userland + agent engine on 127.0.0.1
  Shelby Recovery Tool 2.0 (trial)  USB OTG → target in ADB / Fastboot / Fastbootd
  Shelby Recovery ADB Tool 1.9      USB OTG → target; Kotlin + Jetpack Compose

Windows x64
  Shelby Recovery Tool 2.2          Python / PySide6; antumbra 2.0.0 + platform-tools 37.0.1
  GSI Flash Tool 2.1                Batch menu; antumbra 2.0.0 + platform-tools 37.0.1
  SHELBY VIBECODER 02               Electron 33 + React 19; OpenCode CLI over ACP / stdio
  Shelby Recovery Tool 1.0.0        initial portable bundle; antumbra + platform-tools

Linux x86-64
  Shelby Recovery Tool 1.0.0-trial  Electron bundle; antumbra 2.0.0 + platform-tools 37.0.1

Upstream engine in the desktop recovery tools: penumbra → antumbra (penumbra-MTK fork)
```

- **Android runs it natively.** Shelby VibeCode keeps a private Linux userland and the agent engine on `127.0.0.1` under a foreground service, so chat, plan, build, terminal and browser work without root or a separate terminal app. Recovery ADB Tool 1.9 and Recovery Tool 2.0 implement ADB and Fastboot over Android's USB Host API with no desktop, no external `adb`/`fastboot` binary and no root on the host phone.
- **One MediaTek path on desktop.** Recovery Tool 2.2, GSI Flash Tool 2.1, Linux 1.0.0-trial and initial Windows 1.0.0 share one workflow: scatter + preloader, matching Download Agent, optional auth file, then partition read/write/erase or GSI, root and vbmeta. `antumbra` is the MediaTek CLI backend; Google's platform-tools 37.0.1 provide `adb` and `fastboot`.
- **Desktop console, local by design.** SHELBY VIBECODER 02 is Electron 33, React 19 and TypeScript around the bundled OpenCode CLI over ACP/stdio. Context isolation is on and the renderer never touches `fs` or `child_process`; sessions and settings sit under `%APPDATA%\SHELBY VIBECODER 02`. There is no Shelby account, hosted backend or analytics pipeline; the only automatic non-engine request is the egress IP lookup (three public endpoints, plus an optional configured rotation POST).
- **Encrypted release, honestly scoped.** VIBECODER v2.0.0 ships obfuscated main/preload compiled to V8 bytecode and an AES-256-GCM renderer vault with an authenticated manifest; the debug build ships readable JavaScript and no vault. That hardening protects the renderer payload at rest and raises casual-inspection cost — it is not code signing or a defence against a local attacker with debugger access, and the Windows executables are unsigned.
- **Data stays inspectable.** Every repository documents its paths: `%APPDATA%\SHELBY VIBECODER 02` for VIBECODER settings/transcripts, `%APPDATA%\ShelbyVibecoder02\engine\config\opencode` for engine config, `data\` beside the Recovery Tool 2.2 EXE (falling back to `%APPDATA%\ShelbyRecoveryTool`), `filesDir/shelldeck/history.txt` for VibeCode ShellDeck history, and `Outputs/<date>/` for Studio files.
- **Fork and credits.** `penumbra-MTK` is a fork of `shomykohai/penumbra` and stays AGPL-3.0-or-later; upstream reports V5/V6 support and ignores V3/Legacy issues until support is added. It needs MediaTek VCOM drivers on Windows (Zadig `libusb`/`WinUSB` for the `linecode` exploit) and `libudev` plus `dialout` membership on Linux. The Linux recovery tool lists BeruCrypt00 as main developer, Shelby as co-developer and Dev_Null10 / leomarleomar for Linux testing.

<br />

> ### CLI & Commands
>
> <kbd>Download checks · build notes · full SHA-256 list</kbd>

Verify a download, pair a desktop engine, run the Recovery Tool 2.2 self-test or start the Linux bundle from a terminal. SHA-256 values and build notes sit in the collapsed section below.

```powershell
Get-FileHash .\Shelby-Vibecode-3.6-release.apk -Algorithm SHA256
# expected: d9cd47f3e076dc713a8f43a163da8676b89b2f165ae855ae27979941f8e5f690
```

```sh
# Verify on Linux or macOS
sha256sum Shelby-Vibecode-3.6-release.apk

# Pair a desktop engine with Shelby VibeCode (optional, same network)
curl -fsSL https://github.com/Shelby746/shelby-vibecode-android/releases/download/v1.6/connect-qr.sh | sh
PORT=4500 NAME=Laptop sh connect-qr.sh
```

```bat
:: Recovery Tool 2.2 — self-test (24 checks, never touches a phone)
python main.py --selftest

:: Build the portable EXE, then run it
build.bat
dist\Shelby_Recovery_Tool_v2.2.exe
```

```bash
# Recovery Tool for Linux 1.0.0-trial
tar -xf Shelby-Recovery-Tool-1.0.0-linux-x64.tar.xz
cd Shelby-Recovery-Tool-1.0.0-linux-x64
chmod +x shelby-recovery-tool
./shelby-recovery-tool
# If Electron reports a sandbox error: ./shelby-recovery-tool --no-sandbox
```

<details>
<summary><b>Checksums &amp; build notes</b></summary>

<br />

**SHA-256 for primary release assets** (verified against the GitHub release digests):

```text
d9cd47f3e076dc713a8f43a163da8676b89b2f165ae855ae27979941f8e5f690  Shelby-Vibecode-3.6-release.apk
46e82b4b3852a7280bd70d8d918cba40221dbbaf4d677c28bbc377b6094c2185  Shelby_Recovery_Tool_v2.0.apk
d872995e3adbfbf649a3930bffa7800a3f10e9aa227e6401ee3e8e7363a8ba12  empty_partition.img
0318cd2e813f8a736cc9fb5dbedfeb0c414f5a335330e21374ee6f149356d9e7  Shelby_ADB_Tool_v1.9-release.apk
597ec2d27d659d3ddbc584bd3f95ac879be39e912b9492bf90971e78f4f9dabe  Shelby_ADB_Tool_v1.9-debug.apk
5cf073ceff7139516e7e0dae3b2890783287ad50eb75c8f2ab70c29b5f15575d  Shelby_ADB_Tool_v1.9_final.zip
2fe1823656670802a85b4452212a0c1b2d64e7b43ef22590348a2bdeeeb06524  Shelby_REC_Tool_v2.2_source.zip
33565bcddac313c4487287517a87b7d45d0caffa6f8f53f80b3794795357f7c8  Shelby_REC_Tool_source.zip
adce323c3ce45c7e933938dd1d66727934fe2a46904a76000ed8fbc199dcd57d  GSI-Flash-Tool-v2.1-windows-x64.zip
6835bed04bf5e46716cfab5852e79cafaad85cc901c4c28edb3ec342576de99b  ShelbyVibecoder02-Setup-2.0.0-x64.exe
863084ee95abf10b2f42b3915cf17286c1990e46ec2a9118b3a504391d6d9744  ShelbyVibecoder02-Portable-2.0.0-x64.exe
f2b1bef28e98449d31d1f3fd10720143d03d1a82ea8fcfb2c586ca248803a647  SHELBY.VIBECODER.02.SECURE.7z
7dfffa5eff1c2b5398f65f93035d22ab70eec9560e264f16b1c5d69c73868096  ShelbyVibecoder01-Setup-1.0.0-x64.exe
cd0d4d9dffe9564447f7fafeee1812e044bb5f84da410e59a12756d194c36148  ShelbyVibecoder01-Portable-1.0.0-x64.exe
1526bf661988feed0293a7600123a517cb24e9ef5ccc0f4989e379ee41edd84f  Shelby-Recovery-Tool-1.0.0-linux-x64.tar.xz
c697d4c445ada895a82ad63d6226c6be222a1698eef5210f0d2e79f82b4e6f9c  Shelby-Recovery-Tool-v1.0.0.zip
```

**Build and source notes**

- **Shelby VibeCode V3.6** is tested on an arm64 physical device; the repository publishes the signed APK and docs only. `connect-qr.sh` is the optional desktop pairing helper, unchanged from v1.6.
- **SHELBY VIBECODER 02** builds with Node.js 20+, `npm.cmd install`, `npm.cmd run typecheck`, `npm.cmd run build`, `npm.cmd run secure`. The OpenCode engine binary (`resources/engine/opencode-cli.exe`, 252.5 MB) is not tracked in git; extract it from the secure source archive (AES-256, password in the release notes; extract with 7-Zip). Without the engine the packaged app has nothing to start.
- **Recovery ADB Tool 1.9** builds with JDK 17, Android SDK compileSdk 35 and build-tools 35.0.0: `cd Source\Shelby_v1.9_Android` then `gradlew.bat assembleDebug` or `assembleRelease`. Release signing material is not published; a debug-signed release build is not the published APK. Fastbootd hop was verified on the previous build of the same 1.9 tree, not exercised on a physical target during packaging.
- **Recovery Tool 2.2** built and tested on Windows 11 with Python 3.13.17, PySide6 6.12.0, PyInstaller 6.22.3 and Pillow 13.0.0; source and frozen self-tests pass all 24 checks. The portable EXE is unsigned, and vendor USB drivers are not bundled.
- **Recovery Tool for Linux 1.0.0-trial** ships the application bundle, not unpacked source. The committed bundle stores its launcher in Git LFS (177.7 MB), so a clone needs `git lfs install && git lfs pull`; the release tarball includes the bundle directly. x86-64 only.
- **Initial Windows 1.0.0 release** stores executables in Git LFS (run `git lfs pull` after cloning; `Tool\Shelby Recovery Tool.exe` is 249,904,640 bytes when materialised). `Source/Shelby-Tool-Source.js` is a merged reading copy (623 KB, 38 sections) and `node tools/extract-asar.mjs Tool\resources\app.asar .build\asar` recovers the authoritative module tree; clean rebuild from source alone is not documented.
- **`penumbra-MTK`** carries no releases; use upstream docs and installation guide at [penumbra.itssho.my](https://penumbra.itssho.my/). Debug logs: `antumbra -v -l debug` writes `antumbra.log`; `--usb-log` writes `da.log`.

</details>

<br />

> ### Philosophy
>
> <kbd>Local-first · labelled builds · documented limits</kbd>

**Local-first, no Shelby account.** No tool needs a Shelby sign-in or hosted Shelby service. VIBECODER keeps settings and transcripts on the local machine, Recovery Tool 2.2 keeps its data folder beside the EXE, and VibeCode runs its engine on `127.0.0.1`.

**Label the build for what it is.** Trial builds say trial. Initial releases say initial. Unsigned executables say unsigned. Source archives ship only where redistribution allows; every repository says whether it carries source, a bundle or docs only.

**Document the limits.** Releases list SHA-256 values, requirements, permissions, data paths and known limits. Every limit — unsigned Windows builds, sandbox flags on Linux, 32-bit unsupported, fastbootd not exercised on a physical target during packaging, V3/Legacy MediaTek chipsets unsupported in Penumbra, or features documented from source only — is written down, not hidden.

**Credit the stack.** The toolkit stands on open-source work: `shomykohai/penumbra` (antumbra), Google Android platform-tools (Apache-2.0), the OpenCode CLI, Magisk (topjohnwu, GPL-3.0, included with the GSI Flash Tool 2.1 folder), IBM Plex fonts (SIL OFL) and the upstream driver and tool authors listed in each repository.

**Bottom line:** tools that say what they are, let you verify the hash and stay yours.

<br />

> ### Star List
>
> <kbd>9 project repositories · ranked by GitHub stars · checked Dec 19, 2026</kbd>

Nine project repositories ranked by GitHub stars, ties alphabetical — **8 stars total** as of Dec 19, 2026. Pick one, open it and hit **Star**.

| # | Repository | What it does | Stars |
| :---: | :--- | :--- | :---: |
| **1** | **[Shelby Recovery ADB Tool v1.9](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code)** | Native Android ADB / Fastboot over USB OTG, full source | **2** |
| **2** | **[Shelby Recovery Tool v1.0.0](https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release)** | Initial Windows portable bundle and source | **2** |
| **3** | **[Shelby Recovery Tool V2.2](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source)** | Windows PySide6 MediaTek recovery toolkit | **2** |
| **4** | **[Shelby Recovery Tool for Android](https://github.com/Shelby746/shelby-recovery-tool-android)** | Phone-hosted MediaTek recovery over USB OTG *(trial)* | **1** |
| **5** | **[Shelby Recovery Tool for Linux](https://github.com/Shelby746/shelby-recovery-tool-linux-version)** | Linux x64 Electron MediaTek recovery bundle *(trial)* | **1** |
| **6** | **[GSI Flash Tool 2.1](https://github.com/Shelby746/GSI-Flash-Tool-v2.1)** | Windows GSI, root and debloat console | **0** |
| **7** | **[penumbra-MTK](https://github.com/Shelby746/penumbra-MTK)** | Fork of `shomykohai/penumbra`; AGPL-3.0-or-later, no releases | **0** |
| **8** | **[Shelby-VibeCode-21](https://github.com/Shelby746/Shelby-VibeCode-21)** | SHELBY VIBECODER 02 desktop console for Windows | **0** |
| **9** | **[shelby-vibecode-android](https://github.com/Shelby746/shelby-vibecode-android)** | Shelby VibeCode V3.6 for Android | **0** |

**★ Star this repo:** [github.com/Shelby746/Shelby746](https://github.com/Shelby746/Shelby746) — stars keep the releases visible.

<br />

> ### Support
>
> <kbd>Telegram community · issue tracker · release notes</kbd>

Release notes, builds, help and the VibeCode source counter live in the Telegram community. Found a bug? Open an issue on the matching repository with the host device, Android version, target chipset, what you tried and the log. If a flash fails, attach the session log itself — a screenshot hides the lines we need.

<div align="center">

<a href="https://t.me/flashzingtoolx"><kbd>Join @flashzingtoolx on Telegram →</kbd></a>

</div>

---

<div align="center">

<sub>
MIT for original repositories · AGPL-3.0-or-later for the <code>penumbra-MTK</code> fork · third-party components keep their own licenses<br />
Built by <a href="https://github.com/Shelby746">Shelby746</a> · <a href="https://t.me/flashzingtoolx">Telegram</a> · <a href="https://github.com/Shelby746?tab=repositories">All repositories</a> · <a href="#star-list">Star List</a>
</sub>

</div>
