<div align="center">

<img src="Assets/ic_launcher.png" alt="Zako-Root Logo" width="160" />

# Zako-Root

**Standalone, On-Device Rooting & Recovery Utility for Meta Quest 2, 3, 3S, and Pro**

[![Release](https://img.shields.io/badge/Release-Latest-6e40c9?style=for-the-badge)](../../releases/latest)
[![Supported Headsets](https://img.shields.io/badge/Quest-2%20%7C%203%20%7C%203S%20%7C%20Pro-0082fb?style=for-the-badge&logo=meta)](#-supported-hardware)
[![Platform](https://img.shields.io/badge/Platform-Horizon%20OS%20(Android)-3ddc84?style=for-the-badge&logo=android&logoColor=white)](#-overview)
[![Status](https://img.shields.io/badge/Status-Active-238636?style=for-the-badge)](../../releases)

**Standalone kernel root for Meta Quest 3 (`eureka`), Quest 3S (`panther`), Quest 2 (`hollywood`), and Quest Pro (`seacliff`).**

Doesn't unlock your bootloader. No Magisk. No soft reboot.

Run it directly on the headset and the process achieves `uid=0` in the **running** kernel within seconds (estimated ~2s). Nothing is written to `boot.img`, `vbmeta`, or any locked bootloader partition. From there, it installs a SukiSU Nova LKM (KernelSU fork) late-loaded into the running kernel via `ksud`, which sets up the standard `/system/bin/su` without touching the read-only system image.

The backend is 100% C—no Python anywhere.

## Target Devices

| | Quest 3S | Quest 3 | Quest 2 | Quest Pro |
|---|---|---|---|---|
| **Codename** | `panther` | `eureka` | `hollywood` | `seacliff` |
| **SoC** | Snapdragon XR2 Gen 2 | Snapdragon XR2 Gen 2 | Snapdragon XR2 | Snapdragon XR2+ |
| **Kernel** | `5.10.252-g3da587732ff5` | `5.10.252` | `4.19.325-cip132` | `4.19.325-cip132` |
| **OS** | Android 14 | Android 14 | Android 10 | Android 11 |

Per-OTA offset profiles are built in; unknown builds are safely refused rather than guessed.

## Developers

- **justarandomsaudiguy**
- **Claude**

---

*A Redux Version Of Tiramisu Built From The Ground Up By ZMC developers, with minor UI refinements assisted by AI and manually polished by the team.*
