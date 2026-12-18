<div align="center">

<img src="https://raw.githubusercontent.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source/main/assets/logo/logo.png" width="88" height="88" alt="Shelby746" />

# Shelby746

**Android servicing, MediaTek flashing and local-first AI coding. Native tools for phones, Windows and Linux - direct downloads, documented limits, published hashes.**

**[Shelby VibeCode V3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6)** &nbsp;·&nbsp; **[Quick Start](#quick-start)** &nbsp;·&nbsp; **[Repository Map](#repository-map)** &nbsp;·&nbsp; **[Under the Hood](#under-the-hood)** &nbsp;·&nbsp; **[Telegram](https://t.me/flashzingtoolx)**

<p>
  <a href="https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6"><img src="https://img.shields.io/badge/release-V3.6%20build%20360-0A84FF?style=flat-square" alt="Release V3.6 build 360" /></a>
  <img src="https://img.shields.io/badge/Android-8.0%2B%20arm64-3DDC84?style=flat-square&amp;logo=android&amp;logoColor=white" alt="Android 8.0+ arm64" />
  <img src="https://img.shields.io/badge/Windows-10%2F11%20x64-0078D4?style=flat-square&amp;logo=windows&amp;logoColor=white" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Linux-x64-FCC624?style=flat-square&amp;logo=linux&amp;logoColor=black" alt="Linux x64" />
  <img src="https://img.shields.io/badge/license-MIT%20%C2%B7%20AGPL--3.0%20fork-2ea44f?style=flat-square" alt="MIT, with AGPL-3.0 fork" />
</p>

<br />

<a href="https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6">
  <img src="https://raw.githubusercontent.com/Shelby746/shelby-vibecode-android/main/docs/screenshots/shelby-vibecode-3.6.png" width="600" alt="Shelby VibeCode V3.6 home screen and About / update screen" />
</a>

<br />
<sub><b>Shelby VibeCode V3.6</b> · build 360 · signed arm64 APK · 13.4 MB · <a href="https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6">release notes</a></sub>

</div>

<br />

> Android phones can act as USB hosts and run a Linux userland, yet MediaTek servicing still sends you hunting for a Windows desktop, the matching scatter file, the right Download Agent and a compatible driver package.
>
> **Shelby746 builds the toolkit around the phone.** A signed Android AI coding environment, native USB OTG ADB and Fastboot utilities, Python and Electron recovery tools for Windows and Linux, and a desktop console for the OpenCode engine - local-first, direct-download, and documented down to the SHA-256.

<br />

## Verified Release: Shelby VibeCode V3.6

<div align="center">

**107 unit tests passed · Android 8.0+ · arm64-v8a · `com.shelby.vcode` · versionName 3.6 · versionCode 360**

</div>

Build 360 was checked on a physical arm64 phone running Android 17 at 1080 × 2362. It installs over v2.6 with app data kept, and the top bar reads `Shelby VibeCode V3.6`.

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

> **Scope of the verification.** The newest v3.6 paths - Key Vault (encrypted multi-key store and 331-endpoint catalog), Studio image/video formats, Trace Detail, Fast Start and the notification panel - are documented from source for the v3.6 docs update and were not re-checked on a device in that pass. Studio video is a local on-device 640×360, 20 fps, 60-frame poster render, not remote text-to-video. Real model runs and full GitHub Copilot sign-in need real credentials and browser confirmation; they were not automated. Update checks run once a day at launch when enabled or on **Check for updates** in About.
>
> **Source status.** Releases carry the signed stable APK only. Source stays private and unlocks for everyone at **800 members** in the [Telegram community](https://t.me/flashzingtoolx).

<br />

## Quick Start

Direct downloads only - no app store and no Shelby account. Every link goes to the matching GitHub release; checksums for the primary assets are listed under [Commands](#commands).

| Platform | Requirements | Direct Download |
| :--- | :--- | :--- |
| **Android · AI coding** | Android 8.0+, arm64-v8a, about 2 GB free after first launch | [**`Shelby-Vibecode-3.6-release.apk`**](https://github.com/Shelby746/shelby-vibecode-android/releases/download/v3.6/Shelby-Vibecode-3.6-release.apk) (13.4 MB) |
| **Android · Recovery 2.0** *(trial)* | Android 7.0+, USB host / OTG, target in ADB, Fastboot or Fastbootd | [`Shelby_Recovery_Tool_v2.0.apk`](https://github.com/Shelby746/shelby-recovery-tool-android/releases/download/v2.0/Shelby_Recovery_Tool_v2.0.apk) (2.7 MB) · [`empty_partition.img`](https://github.com/Shelby746/shelby-recovery-tool-android/releases/download/v2.0/empty_partition.img) (328 KB) |
| **Android · ADB Tool 1.9** | Android 7.0+, USB host / OTG; source and signed APK | [`Shelby_ADB_Tool_v1.9-release.apk`](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code/releases/download/Source_release/Shelby_ADB_Tool_v1.9-release.apk) (6.6 MB) · [`full source + APKs ZIP`](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code/releases/download/Source_release/Shelby_ADB_Tool_v1.9_final.zip) (17.6 MB) · [debug APK](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code/releases/download/Source_release/Shelby_ADB_Tool_v1.9-debug.apk) (9.8 MB) |
| **Windows · Recovery 2.2** | Windows 10/11 x64, vendor USB driver, data cable, Python 3.11+ only for source runs | [**`Shelby_REC_Tool_v2.2_source.zip`**](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source/releases/download/v2.2.0/Shelby_REC_Tool_v2.2_source.zip) (149.1 MB - source + portable EXE) · [source + tools only](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source/releases/download/v2.2.0/Shelby_REC_Tool_source.zip) (18.8 MB) |
| **Windows · GSI Flash Tool 2.1** | Windows 10/11 x64, `cmd.exe` + PowerShell 5.1, MediaTek VCOM and Transsion drivers | [**`GSI-Flash-Tool-v2.1-windows-x64.zip`**](https://github.com/Shelby746/GSI-Flash-Tool-v2.1/releases/download/v2.1/GSI-Flash-Tool-v2.1-windows-x64.zip) (54.4 MB) |
| **Windows · VIBECODER 02** | Windows 10/11 x64, model provider configured in Settings | [**Setup 2.0.0**](https://github.com/Shelby746/Shelby-VibeCode-21/releases/download/v2.0.0/ShelbyVibecoder02-Setup-2.0.0-x64.exe) (163.1 MB) · [Portable 2.0.0](https://github.com/Shelby746/Shelby-VibeCode-21/releases/download/v2.0.0/ShelbyVibecoder02-Portable-2.0.0-x64.exe) (162.7 MB) · [secure source archive](https://github.com/Shelby746/Shelby-VibeCode-21/releases/download/v2.0.0-source/SHELBY.VIBECODER.02.SECURE.7z) (78.4 MB) |
| **Linux x64 · Recovery 1.0.0** *(trial)* | Modern 64-bit Linux desktop, x86-64 only, MediaTek USB driver, data cable | [`Shelby-Recovery-Tool-1.0.0-linux-x64.tar.xz`](https://github.com/Shelby746/shelby-recovery-tool-linux-version/releases/download/v1.0.0-trial/Shelby-Recovery-Tool-1.0.0-linux-x64.tar.xz) (80.3 MB) |
| **Windows · Recovery 1.0.0** *(initial release)* | Windows 10/11 x64; not the current build | [`Shelby-Recovery-Tool-v1.0.0.zip`](https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release/releases/download/Source_release/Shelby-Recovery-Tool-v1.0.0.zip) (403.3 MB - source, portable build, drivers and tools) |

**First run**

1. **Shelby VibeCode V3.6** - open the APK on the phone, allow installs from the browser or file manager, then connect a provider under **Settings → Intelligence → Model** (free model, hosted account, provider sign-in including GitHub Copilot, or API key). Installing over v1.6, v2.6 or an earlier 3.6 build with the same key keeps chats, sign-ins and projects.
2. **Android OTG tools** - allow installs from the browser, grant all-files access when the app asks, plug the target into the phone with an OTG adapter and accept the USB permission dialog. The host phone does not need root. For ADB, USB debugging must be enabled and authorised on the target; for Fastboot, the target must be in the bootloader or Fastbootd.
3. **Windows / Linux MediaTek tools** - install the vendor USB driver first, then load a scatter file with its preloader, select the Download Agent that matches the chipset and add an auth file only if the chipset requires one. Extract portable bundles anywhere; no installer or background service is needed.
4. **SHELBY VIBECODER 02** - run the per-user installer or the single-file portable EXE, pick a working directory in the project bar and choose the model provider in Settings. Windows SmartScreen may warn because the executables are unsigned; verify the SHA-256 first.

> **Back up first.** Flashing, erasing, GSI installation, bootloader unlock and relock modify partitions, can wipe data and can brick a device when images do not match the chipset and model. Keep stock firmware and a partition backup before writing, and do not unplug USB during a flash.

<br />

## Repository Map

All ten repositories on this profile: nine project repositories and the profile README itself.

| Repository | What it is | Platform | Stack / license | Latest release |
| :--- | :--- | :--- | :--- | :--- |
| **[shelby-vibecode-android](https://github.com/Shelby746/shelby-vibecode-android)** | Shelby VibeCode V3.6 - local AI coding environment | Android 8.0+ arm64 | Local Linux userland + agent engine · MIT | [v3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6) (build 360) |
| **[Shelby-VibeCode-21](https://github.com/Shelby746/Shelby-VibeCode-21)** | SHELBY VIBECODER 02 desktop console; v1.0.0 ships VIBECODER 01 | Windows x64 | Electron 33, React 19, TypeScript, OpenCode CLI · MIT | [v2.0.0](https://github.com/Shelby746/Shelby-VibeCode-21/releases/tag/v2.0.0) + [v2.0.0-source](https://github.com/Shelby746/Shelby-VibeCode-21/releases/tag/v2.0.0-source) |
| **[Shelby_Recovery_Tool_V2.2_Source](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source)** | Shelby Recovery Tool 2.2 desktop toolkit | Windows x64 | Python 3.11+, PySide6, PyInstaller · MIT | [v2.2.0](https://github.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source/releases/tag/v2.2.0) |
| **[GSI-Flash-Tool-v2.1](https://github.com/Shelby746/GSI-Flash-Tool-v2.1)** | GSI Flash Tool 2.1 console menu | Windows x64 | Batch, antumbra 2.0.0, platform-tools 37.0.1 · MIT for repo content | [v2.1](https://github.com/Shelby746/GSI-Flash-Tool-v2.1/releases/tag/v2.1) |
| **[shelby-recovery-tool-android](https://github.com/Shelby746/shelby-recovery-tool-android)** | Shelby Recovery Tool 2.0 for Android *(trial)* | Android 7.0+ | USB OTG, Fastboot, ADB, root, GSI · MIT | [v2.0](https://github.com/Shelby746/shelby-recovery-tool-android/releases/tag/v2.0) |
| **[Shelby Recovery ADB Tool v1.9](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code)** | Native Android ADB / Fastboot utility, full source | Android 7.0+ | Kotlin, Jetpack Compose, Android USB Host API · MIT | [Source_release](https://github.com/Shelby746/Shelby-Recovery-ADB-Tool-v1.9-Android-ADB-Fastboot-Utility-Full-Source-Code/releases/tag/Source_release) |
| **[shelby-recovery-tool-linux-version](https://github.com/Shelby746/shelby-recovery-tool-linux-version)** | Shelby Recovery Tool 1.0.0 for Linux *(trial)* | Linux x64 | Electron bundle, bundled `antumbra`, `adb`, `fastboot` · MIT | [v1.0.0-trial](https://github.com/Shelby746/shelby-recovery-tool-linux-version/releases/tag/v1.0.0-trial) |
| **[Shelby Recovery Tool v1.0.0](https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release)** | Initial Windows source and portable release | Windows x64 | Electron, JavaScript, portable build + reading copy · MIT | [Source_release](https://github.com/Shelby746/Shelby-Recovery-Tool-v1.0.0-Full-Portable-Edition-Initial-Release/releases/tag/Source_release) |
| **[penumbra-MTK](https://github.com/Shelby746/penumbra-MTK)** | Fork of [shomykohai/penumbra](https://github.com/shomykohai/penumbra) - MediaTek engine (`antumbra`) | Windows / Linux | Rust crate, CLI and TUI · AGPL-3.0-or-later | No releases in this fork · [upstream docs](https://penumbra.itssho.my/) |
| **[Shelby746/Shelby746](https://github.com/Shelby746/Shelby746)** | Profile README (this page) | GitHub | Markdown · README.md only | - |

**Release notes and scope**

- **`penumbra-MTK` is a fork, not original Shelby work.** The upstream `shomykohai/penumbra` project is an AGPL-3.0-or-later Rust crate, CLI and TUI for MediaTek devices, documented at [penumbra.itssho.my](https://penumbra.itssho.my/). Its CLI is bundled as `antumbra` 2.0.0 in the Windows and Linux recovery tools. The fork has no releases; upstream supports V5 (XFlash) and V6 (XML) devices, while older V3/Legacy chipsets remain unsupported.
- **`GSI-Flash-Tool-v2.1` licensing.** The repository README states MIT for the menu script, documentation and repository content. Bundled `antumbra` and Android platform-tools keep their own upstream terms and notices.
- **`shelby-recovery-tool-android` v2.0 is a trial build** and its repository carries the APK, screenshots, release notes and bug template; the v2.0 Android source is not published there. The v1.9 source project is in the ADB Tool repository.
- **`Shelby-Recovery-Tool-v1.0.0` is the initial release, not the current Windows build.** Its `Source/Shelby-Tool-Source.js` reading copy passes `node --check` and `tools/extract-asar.mjs` recovers the packaged module tree, but no package manifest or clean rebuild script is tracked.
- **ShellDeck and Studio facts** for Shelby VibeCode V3.6 follow the repository README: ShellDeck provides `help`, `about`, `tools`, `txt`, `pptx`, `py` when device Python is present, `clear` and `/system/bin/sh` commands; history lives in `filesDir/shelldeck/history.txt` and is never auto-erased. Studio SVG is a local poster and raster images come from Pollinations; video is a local poster render.

<br />

## Inside the Toolkit

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/Shelby746/Shelby_Recovery_Tool_V2.2_Source/main/docs/screenshots/shelby_flash_loaded.png" width="430" alt="Shelby Recovery Tool 2.2 on Windows with scatter firmware loaded, partition table and flash controls" /><br />
      <sub><b>Shelby Recovery Tool 2.2</b> · Windows x64 · scatter firmware loaded with partition table</sub>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/Shelby746/Shelby-VibeCode-21/main/assets/vibecoder-02.png" width="430" alt="SHELBY VIBECODER 02 desktop console with session rail, prompt queue and inspector" /><br />
      <sub><b>SHELBY VIBECODER 02</b> · Windows x64 · session rail, prompt queue and inspector</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/Shelby746/shelby-recovery-tool-linux-version/main/main-ui.png" width="430" alt="Shelby Recovery Tool for Linux with device information, scatter and preloader, log and partition table" /><br />
      <sub><b>Shelby Recovery Tool · Linux x64</b> · v1.0.0 trial · scatter, DA, partition table and live log</sub>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/Shelby746/shelby-recovery-tool-android/main/app-screens.png" width="185" alt="Shelby Recovery Tool 2.0 for Android: storage access, device session, menu and settings" /><br />
      <sub><b>Shelby Recovery Tool · Android</b> · v2.0 trial · storage, session, menu and settings</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/Shelby746/GSI-Flash-Tool-v2.1/main/docs/menu.png" width="430" alt="GSI Flash Tool 2.1 main menu with MediaTek and Android sections" /><br />
      <sub><b>GSI Flash Tool 2.1</b> · Windows x64 · console menu with bundled <code>antumbra</code> and platform-tools</sub>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/Shelby746/penumbra-MTK/main/docs/content/assets/antumbra-tui.png" width="430" alt="Antumbra TUI from the upstream Penumbra project" /><br />
      <sub><b>antumbra TUI</b> · upstream Penumbra project · bundled MediaTek backend</sub>
    </td>
  </tr>
</table>
</div>

<br />

## Under the Hood

<div align="center">

```mermaid
flowchart TB
  subgraph Android["Android"]
    VC["Shelby VibeCode V3.6 · local AI coding"]
    RT["Recovery Tool 2.0 trial · USB OTG"]
    ADB["Recovery ADB Tool 1.9 · native USB host"]
  end
  subgraph Windows["Windows x64"]
    REC["Recovery Tool 2.2 · Python / PySide6"]
    GSI["GSI Flash Tool 2.1 · batch menu"]
    VBC["SHELBY VIBECODER 02 · Electron / React"]
    OLD["Recovery Tool 1.0.0 · initial source + portable"]
  end
  subgraph Linux["Linux x64"]
    LNX["Recovery Tool 1.0.0-trial · Electron"]
  end
  subgraph Engines["Bundled engines and tools"]
    ANT["antumbra 2.0.0 · MediaTek DA CLI"]
    PT["platform-tools 37.0.1 · adb / fastboot"]
    OC["OpenCode CLI · agent engine"]
  end
  FORK["penumbra-MTK · upstream fork of shomykohai/penumbra"]
  REC --> ANT
  REC --> PT
  GSI --> ANT
  GSI --> PT
  LNX --> ANT
  LNX --> PT
  OLD --> ANT
  OLD --> PT
  VBC --> OC
  FORK -.->|upstream engine bundled as antumbra| ANT
```

</div>

- **Android runs it natively.** Shelby VibeCode keeps a private Linux userland and the agent engine on `127.0.0.1` under a foreground service, so chat, plan, build, terminal and browser work without root or a separate terminal app. Recovery ADB Tool 1.9 and Recovery Tool 2.0 implement ADB and Fastboot over Android's USB Host API with no desktop, no external `adb`/`fastboot` binary and no root on the host phone.
- **One MediaTek path on desktop.** Recovery Tool 2.2, GSI Flash Tool 2.1, Linux 1.0.0-trial and the initial Windows 1.0.0 all follow the same workflow: scatter + preloader, matching Download Agent, optional auth file, then partition read/write/erase or GSI, root and vbmeta flows. `antumbra` is the MediaTek CLI backend; Google's platform-tools 37.0.1 provide `adb` and `fastboot`.
- **Desktop console, local by design.** SHELBY VIBECODER 02 is Electron 33, React 19 and TypeScript around the bundled OpenCode CLI over ACP/stdio. Context isolation is on and the renderer never touches `fs` or `child_process`; sessions and settings sit under `%APPDATA%\SHELBY VIBECODER 02`. There is no Shelby account, hosted backend or analytics pipeline; the only automatic non-engine request is the egress IP lookup (three public endpoints, plus an optional configured rotation POST).
- **Encrypted release, honestly scoped.** VIBECODER v2.0.0 ships obfuscated main/preload compiled to V8 bytecode and an AES-256-GCM renderer vault with an authenticated manifest; the debug build ships readable JavaScript and no vault. That hardening protects the renderer payload at rest and raises casual-inspection cost - it is not code signing or a defence against a local attacker with debugger access, and the Windows executables are unsigned.
- **Data stays inspectable.** Every repository documents its paths: `%APPDATA%\SHELBY VIBECODER 02` for VIBECODER settings/transcripts, `%APPDATA%\ShelbyVibecoder02\engine\config\opencode` for engine config, `data\` beside the Recovery Tool 2.2 EXE (falling back to `%APPDATA%\ShelbyRecoveryTool`), `filesDir/shelldeck/history.txt` for VibeCode ShellDeck history, and `Outputs/<date>/` for Studio files.
- **Fork and credits.** `penumbra-MTK` is a fork of `shomykohai/penumbra` and stays AGPL-3.0-or-later; upstream reports V5/V6 support and ignores V3/Legacy issues until support is added. It needs MediaTek VCOM drivers on Windows (Zadig `libusb`/`WinUSB` for the `linecode` exploit) and `libudev` plus `dialout` membership on Linux. The Linux recovery tool lists BeruCrypt00 as main developer, Shelby as co-developer and Dev_Null10 / leomarleomar for Linux testing.

<br />

## Commands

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
:: Recovery Tool 2.2 - self-test (24 checks, never touches a phone)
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

## Philosophy

**Local-first, no Shelby account.** None of the tools requires a Shelby sign-in or hosted Shelby service. VIBECODER keeps settings and transcripts on the local machine, Recovery Tool 2.2 keeps its data folder beside the EXE, and VibeCode runs its engine on `127.0.0.1`.

**Label the build for what it is.** Trial builds say trial. Initial releases say initial. Unsigned executables say unsigned. Source archives are published only where redistribution allows, and every repository says whether it carries source, a bundle or docs only.

**Document the limits.** Releases carry SHA-256 values, requirements, permissions, data paths and known limits. Where a limit exists - unsigned Windows builds, sandbox flags on Linux, 32-bit unsupported, missing fastbootd physical test, unsupported V3/Legacy MediaTek chipsets in Penumbra, or features documented from source only - it is written down instead of hidden.

**Credit the stack.** The toolkit stands on open-source work: `shomykohai/penumbra` (antumbra), Google Android platform-tools (Apache-2.0), the OpenCode CLI, Magisk (topjohnwu, GPL-3.0, included with the GSI Flash Tool 2.1 folder), IBM Plex fonts (SIL OFL) and the upstream driver and tool authors listed in each repository.

<br />

## Community & Support

Release notes, builds, support and the VibeCode source counter live in the Telegram community. For a bug, open an issue on the repository that matches the tool and include the host device, Android version, target chipset, the operation attempted and the relevant log. For flashing failures attach the session log rather than a screenshot of it.

<div align="center">

[![Telegram — Join @flashzingtoolx](https://img.shields.io/badge/Telegram-Join%20%40flashzingtoolx-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/flashzingtoolx)

</div>

---

<div align="center">

<sub>
MIT for original repositories · AGPL-3.0-or-later for the <code>penumbra-MTK</code> fork · third-party components keep their own licenses<br />
Built by <a href="https://github.com/Shelby746">Shelby746</a> · <a href="https://t.me/flashzingtoolx">Telegram</a> · <a href="https://github.com/Shelby746?tab=repositories">All repositories</a>
</sub>

</div>
