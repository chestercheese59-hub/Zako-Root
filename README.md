<div align="center">

<img src="Assets/ic_launcher.png" alt="Zako-Root Logo" width="160" />

# Zako-Root

**Standalone, On-Device Rooting & Recovery Utility for Meta Quest 2, 3, and 3S**

[![Latest Release](https://img.shields.io/github/v/release/justgillax/Zako-Root?style=for-the-badge&color=6e40c9&label=Release)](https://github.com/justgillax/Zako-Root/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/justgillax/Zako-Root/total?style=for-the-badge&color=238636&label=Downloads)](https://github.com/justgillax/Zako-Root/releases)
[![Supported Headsets](https://img.shields.io/badge/Quest-2%20%7C%203%20%7C%203S-0082fb?style=for-the-badge&logo=meta)](https://github.com/justgillax/Zako-Root#-supported-hardware)
[![Platform](https://img.shields.io/badge/Platform-Horizon%20OS%20(Android)-3ddc84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/justgillax/Zako-Root)
[![License](https://img.shields.io/github/license/justgillax/Zako-Root?style=for-the-badge&color=555555)](LICENSE)

<p>
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-advanced-adb-installation">ADB Setup</a> •
  <a href="#-recovery--unrooting">Recovery</a> •
  <a href="#-troubleshooting">Troubleshooting</a>
</p>

</div>

---

> [!WARNING]
> **Disclaimer & Risk Notice**
> Rooting modifies low-level system behavior on Meta Horizon OS. While **Zako-Root** is engineered with strict safety checks to prevent bricking, modifying system software carries inherent risks including voiding your warranty or triggering system instability after OTA updates. Always back up important app data before proceeding, and only download builds from the official [Releases](../../releases) page.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Capabilities](#-key-capabilities)
- [Supported Hardware](#-supported-hardware)
- [Prerequisites](#-prerequisites)
- [Quick Start (Standalone / No PC)](#-quick-start)
- [Advanced ADB Installation](#-advanced-adb-installation)
- [Architecture](#-architecture)
- [Recovery & Unrooting](#-recovery--unrooting)
- [Operational Guidelines](#-operational-guidelines)
- [Troubleshooting Matrix](#-troubleshooting)
- [FAQ](#-frequently-asked-questions)
- [Updating & Changelog](#-updating-zako-root)
- [License & Credits](#-license--credits)

---

## 📖 Overview

**Zako-Root** is a self-contained, standalone APK utility designed specifically for **Meta Quest 2, 3, and 3S** headsets running Horizon OS. 

Traditional rooting workflows require tethered PC scripts, multi-step ADB shell commands, and manual payload management. **Zako-Root** consolidates the entire execution pipeline into a lightweight, VR-optimized interface so you can manage root access directly inside your headset.

---

## ⚡ Key Capabilities

| Capability | Technical Description |
| :--- | :--- |
| **Zero-PC Standalone Execution** | Executes the entire workflow natively on-headset without requiring a desktop tether. |
| **Fail-Safe Environment Checks** | Performs pre-flight validation (battery threshold, storage availability, and OS checks) before executing modifications. |
| **Horizon OS VR-First UI** | Clean, high-contrast interface designed for comfortable raycast/controller navigation inside VR. |
| **Modular Sideload Support** | Compatible with **Mobile VR Station**, **SideQuest**, **Bugjaeger**, and standard **ADB** CLI installs. |
| **Non-Destructive Recovery** | Built-in cleanup/derootify workflows to revert modifications cleanly without forcing a full factory reset. |

---

## 🥽 Supported Hardware

| Device | Codename / SoC | Status | Notes |
| :--- | :--- | :---: | :--- |
| **Meta Quest 3** | *Eureka* (Snapdragon XR2 Gen 2) | ✅ Supported | Direct on-headset execution |
| **Meta Quest 3S** | *Panther* (Snapdragon XR2 Gen 2) | ✅ Supported | Direct on-headset execution |
| **Meta Quest 2** | *Hollywood* (Snapdragon XR2 Gen 1) | ✅ Supported | Direct on-headset execution |
| **Meta Quest Pro** | *Seacliff* (Snapdragon XR2+ Gen 1) | ⚠️ Untested | Proceed at your own risk |

---

## 📋 Prerequisites

Verify the following requirements before launching Zako-Root:

- [ ] **Compatible Headset:** Meta Quest 2, Meta Quest 3, or Meta Quest 3S.
- [ ] **Developer Mode:** Enabled via the Meta Horizon mobile app (required for sideloading).
- [ ] **Power Level:** Minimum **50% battery** (or plugged into a stable power source).
- [ ] **Sideloading Method:** **Mobile VR Station** installed on-device *or* ADB / SideQuest configured on a host device.
- [ ] **Official Artifacts:** Latest `Zako-Root.apk` and any bundled assets from [Releases](../../releases).

---

## 🚀 Quick Start

*Recommended for users who want a completely PC-free setup.*

### `01` — Download Official Release
Navigate to the [Releases](../../releases/latest) page from your Quest browser and download the latest `Zako-Root.apk` (and any accompanying files listed in the release notes).

### `02` — Sideload via Mobile VR Station
1. Launch **Mobile VR Station** on your headset.
2. Navigate to **Local Files → All Folders → Android → data** (or your **Downloads** directory).
3. Select `Zako-Root.apk` and confirm installation.

### `03` — Execute Zako-Root
1. Open your **App Library** and change the top-right filter dropdown to **Unknown Sources**.
2. Launch **Zako-Root**.
3. Wait for pre-flight checks to pass, then follow the on-screen prompts to complete the process.
4. **Do not** press the power button or put the headset to sleep while operations are running.

---

## 💻 Advanced ADB Installation

If you prefer installing and inspecting logs over a PC connection:

```bash
# Verify headset is recognized
adb devices

# Install Zako-Root (replace path with your downloaded APK)
adb install -r path/to/Zako-Root.apk

# Optional: monitor live execution logs during launch
adb logcat -s ZakoRoot:* *:E
```

---

## 🔧 Architecture

The workflow separates distribution, installation, and execution into distinct layers:

```mermaid
flowchart LR
    A[GitHub Releases<br/>Verified APKs & Assets] --> B{Sideload Method}
    B -->|On-Device| C[Mobile VR Station]
    B -->|Tethered| D[SideQuest / ADB CLI]
    C --> E[Zako-Root APK<br/>Horizon OS Unknown Sources]
    D --> E
    E --> F[Pre-Flight Checks<br/>Battery & Environment]
    F --> G[Rooting / Management<br/>Engine]
```

| Component | Role |
| :--- | :--- |
| **GitHub Releases** | Distributes signed builds, checksums, and release-specific instructions. |
| **Installer Layer** | **Mobile VR Station**, **SideQuest**, or **ADB** pushes the APK into the Quest user space. |
| **Zako-Root Core** | Performs environment validation and manages the on-device rooting workflow. |

---

## 🧹 Recovery & Unrooting

If you need to revert modifications before a firmware update or return to a stock state:

1. Open **Zako-Root** from **Unknown Sources**.
2. Select the **Derootify / Restore** option (when supported by your installed release).
3. Reboot your headset cleanly once the cleanup confirms completion.
4. *Optional:* Verify via ADB that temporary artifacts are removed:
   ```bash
   adb shell ls -la /data/local/tmp
   ```

---

## ✅ Operational Guidelines

| ✅ Recommended | ❌ Avoid |
| :--- | :--- |
| Verify downloads come strictly from official [Releases](../../releases) | Installing re-uploaded or modified APKs from third-party mirrors |
| Keep your headset awake and above **50% battery** | Allowing the headset to enter standby or power off mid-process |
| Check release notes before updating Horizon OS | Running outdated builds immediately after a major OS update |
| Back up critical save data before system changes | Interrupting active operations or force-closing the app |

---

## 🛠️ Troubleshooting

| Symptom | Probable Cause | Resolution |
| :--- | :--- | :--- |
| **App not visible after install** | Viewing default store library | Switch App Library filter to **Unknown Sources** |
| **"App not installed" error** | Signature mismatch with older version | Uninstall the previous **Zako-Root** build, then reinstall the new APK |
| **Process hangs or stops early** | Low battery or headset went to sleep | Charge above 50%, disable auto-sleep temporarily, restart **Zako-Root**, and retry |
| **Mobile VR Station access denied** | Scoped storage permission prompt missed | Re-grant storage permissions inside Mobile VR Station settings or use **SideQuest / ADB** |
| **Unexpected crash on launch** | Corrupted APK download | Re-download the APK from [Releases](../../releases) and compare file size |

---

## ❓ Frequently Asked Questions

<details>
<summary><b>Do I need a PC at any point?</b></summary>

No. When paired with **Mobile VR Station**, the entire download, sideload, and execution pipeline happens directly on your Meta Quest headset.
</details>

<details>
<summary><b>Does this require an unlocked bootloader?</b></summary>

Refer to the specific release notes for your installed Horizon OS version, as capabilities vary by firmware build.
</details>

<details>
<summary><b>Will my headset get bricked?</b></summary>

Zako-Root is specifically built to avoid destructive bootloader/partition writes that commonly cause hard bricks. Still, always keep your headset charged and avoid interrupting the process mid-execution.
</details>

<details>
<summary><b>Which headsets are officially supported?</b></summary>

**Meta Quest 2**, **Meta Quest 3**, and **Meta Quest 3S** are officially supported.
</details>

---

## 🔄 Updating Zako-Root

To upgrade to a newer build:

1. Check the [Releases](../../releases/latest) tab for breaking changes or required companion files.
2. Download the newest `Zako-Root.apk`.
3. Install it over your existing version using **Mobile VR Station**, **SideQuest**, or `adb install -r`.
4. Launch **Zako-Root** once to verify the updated version number.

---

## 📄 License & Credits

- Maintained by **justgillax** — report bugs or request features via [GitHub Issues](../../issues).
- If you redistribute or reference this tool, please link back to the official repository rather than re-hosting APKs.
