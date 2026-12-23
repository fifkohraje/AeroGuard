# AeroGuard Antivirus & Real-Time Protection (v2.1.0)

![Version](https://img.shields.io/badge/version-v2.1.0-blue)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6)
![License](https://img.shields.io/badge/license-Proprietary-red)
![Build](https://img.shields.io/badge/build-release-brightgreen)
[![Download](https://img.shields.io/badge/download-latest%20release-brightgreen)](https://github.com/fifkohraje/AeroGuard/releases/latest)

AeroGuard is a proprietary, lightweight antivirus and real-time protection solution for Windows. This repository contains the public project page, documentation, and legacy release files. The latest installable build is published in GitHub Releases.

## Latest Release (Main)

- **Version:** v2.1.0
- **Installer:** `AeroGuard Setup.exe` (AeroGuard Setup, AeroGuard Security)
- **Download:** https://github.com/fifkohraje/AeroGuard/releases/latest
- **Direct asset (v2.1.0):** https://github.com/fifkohraje/AeroGuard/releases/download/v2.1.0/AeroGuard.Setup.exe
- **SHA256 (`AeroGuard Setup.exe`):** `2C6CAB85A4A00E01F21C4C435160D5A2D980F8F1EC614C06B086FA906CECD7B1`

## Screenshots

| | |
|---|---|
| ![Overview](screenshots/01-main-ui.png) | ![Scan](screenshots/02-scan.png) |
| **Overview** - protection dashboard and status | **Scan console** - Quick Scan, Folder Scan and Deep Scan |
| ![Vault](screenshots/03-vault.png) | ![Activity](screenshots/04-activity.png) |
| **Quarantine vault** - isolated files with actions | **Activity log** - engine events |
| ![Detection](screenshots/05-detection.png) | ![Plans](screenshots/06-plans.png) |
| **Advanced detection** - layers and diagnostics | **Plans & device** - license/device view |
| ![Settings](screenshots/07-settings.png) | |
| **Settings** - monitoring and app settings | |

## Core Features & Detection Layers

AeroGuard uses a layered security model designed for Windows environments:

- **SHA-256 Signature Matching** - Fast hash identification with Bloom pre-filter support for known malware definitions (including local DB and MalwareBazaar signature support in supported builds).
- **Advanced PE Diagnostics** - Inspection of Portable Executable (PE) headers, entry points, sections, and structural integrity.
- **Heuristic Behavior Analysis** - Detection signals for injection APIs, credential dumping markers, ransomware indicators, and suspicious behavior patterns.
- **Script & Shell Analysis** - Scoring/inspection for PowerShell, Batch, VBScript, JavaScript, and HTA content (including obfuscation/bypass indicators).
- **Deep Code Inspection** - Entropy checks for packed/obfuscated binaries and Office macro/OLE-related indicators.
- **Deep Coverage (Deep Scan mode)** - NTFS Alternate Data Streams (ADS) and archive inspection (e.g. ZIP/JAR/Office Open XML) within safe performance limits.

## Getting Started

### Prerequisites

- **Operating System:** Windows 10 / Windows 11
- **Permissions:** Administrator rights recommended for Deep Scan / full protection features

### Installation (Recommended)

1. Download the latest installer from [GitHub Releases](https://github.com/fifkohraje/AeroGuard/releases/latest).
2. Run `AeroGuard Setup.exe`.
3. Follow the installer steps.

### Legacy Portable Version (v1.10.7-A)

Older releases are kept available.

- Legacy release page: https://github.com/fifkohraje/AeroGuard/releases/tag/v1.10.7-A
- Legacy file in this repo: `legacy/AeroGuard-v1.10.7-A.exe`

Legacy launch example (v1.10.7-A):

```powershell
.\legacy\AeroGuard-v1.10.7-A.exe
```

## Security & Privacy

- **Local scanning:** File scanning/analysis is designed to run locally on the device.
- **Cloud connectivity (optional/features dependent):** Some plan/device/control features may communicate diagnostic/license metadata (for example installation ID, device name, app version, public IP reflection, last-seen time) for synchronization purposes.

## Repository Contents

- `README.md` - project overview (this file)
- `screenshots/` - UI screenshots
- `legacy/` - kept older versions
- `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE`

## Old Versions

Old versions are intentionally preserved:
- GitHub Releases: https://github.com/fifkohraje/AeroGuard/releases
- Repo legacy folder: `legacy/`

## License & Restrictions

Copyright (c) 2026 Fifko_Hraje. All rights reserved.

AeroGuard is proprietary software. No permission is granted to copy, modify, publish, redistribute, sublicense, or create derivative works except under a separate explicit written license from the copyright holder. Reverse engineering, decompilation, and disassembly are prohibited to the extent permitted by applicable law.
