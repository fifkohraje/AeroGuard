# AeroGuard Antivirus & Real-Time Protection (v2.1.0)

![Version](https://img.shields.io/badge/version-v2.1.0-blue)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6)
![License](https://img.shields.io/badge/license-Proprietary-red)
![Build](https://img.shields.io/badge/build-release-brightgreen)
[![Download](https://img.shields.io/badge/download-latest%20release-brightgreen)](https://github.com/fifkohraje/AeroGuard/releases/latest)

AeroGuard is a proprietary, lightweight antivirus and real-time protection solution for Windows. This repository contains the public project page, documentation, screenshots, and preserved legacy release files. The latest installable build is published in GitHub Releases.

## Latest Release (Main)

- **Version:** v2.1.0
- **Installer:** `AeroGuard Setup.exe` (AeroGuard Setup, AeroGuard Security)
- **Download:** https://github.com/fifkohraje/AeroGuard/releases/latest
- **Direct asset (v2.1.0):** https://github.com/fifkohraje/AeroGuard/releases/download/v2.1.0/AeroGuard.Setup.exe
- **SHA256 (`AeroGuard Setup.exe`):** `2C6CAB85A4A00E01F21C4C435160D5A2D980F8F1EC614C06B086FA906CECD7B1`
- **Authenticode:** Not signed (verify SHA256 after download)

## Setup (Installer)

| Setup preview (v2.1.0 installer package) |
|---|
| ![AeroGuard Setup Preview](screenshots/setup/setup-preview.png) |

> Note: The image above is a README preview graphic for the v2.1.0 setup package. The real installer is `AeroGuard Setup.exe` from the GitHub Release.

### Installation (Recommended)

1. Download the latest installer from [GitHub Releases](https://github.com/fifkohraje/AeroGuard/releases/latest).
2. Verify the SHA256 checksum (optional but recommended).
3. Run `AeroGuard Setup.exe`.
4. Follow the installer steps.

## App Screenshots (AeroGuard UI)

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

## Engine Details

AeroGuard is built around a layered detection approach (local-first scanning) with a clear UI for visibility and control.

### Detection / Engine Layers

| Layer | What it does | Purpose |
|---|---|---|
| **Signature matching (SHA-256)** | Hash-based identification using known signatures (with Bloom pre-filter support). | Fast detection of known malware samples. |
| **PE diagnostics** | Inspects Portable Executable structure (headers, sections, entry point, anomalies). | Detects suspicious/tampered binaries. |
| **Heuristic behavior analysis** | Looks for risky API/behavior indicators (e.g. injection, credential dumping, ransomware-like patterns). | Catches unknown threats based on behavior signals. |
| **Script/shell analysis** | Analyzes PowerShell/Batch/JS/VBS/HTA patterns and obfuscation/bypass indicators. | Detects malicious scripts and loaders. |
| **Deep code inspection** | Entropy/packing signals and macro/OLE-related indicators. | Flags obfuscated or weaponized documents/binaries. |
| **Deep scan coverage** | Scans NTFS ADS and archive contents (ZIP/JAR/OOXML) within safe limits. | Finds hidden payloads outside plain files. |

### Runtime / Product Components

- **Scan console:** Quick Scan, Folder Scan, Deep Scan (admin-capable scenarios)
- **Real-time protection:** File monitoring and response workflow (feature-dependent by build/config)
- **Quarantine vault:** Isolate suspicious files with restore/delete actions
- **Activity feed/logs:** Visibility into engine decisions and events
- **Plans/device management:** License/device synchronization features (cloud features depend on configuration)

## Before / After (Legacy vs Main Release)

The table below compares the preserved legacy release (**v1.10.7-A**) with the current main release (**v2.1.0**).

| Area | Before (v1.10.7-A, legacy) | After (v2.1.0, main) |
|---|---|---|
| Release type | Portable executable (`AeroGuard.exe`) | Windows installer (`AeroGuard Setup.exe`) |
| Version | v1.10.7-A | v2.1.0 (2.1.0.0) |
| Distribution | Single EXE asset | Setup installer asset on GitHub Releases |
| Install flow | Manual run/copy | Guided setup installation |
| Release verification | Basic release page | SHA256 published in README + release notes |
| Repo structure | Main EXE in repo root | Legacy EXE preserved in `legacy/`, latest release linked from README |
| Documentation | Basic README | Updated README + setup section + engine details + before/after comparison |
| Legacy availability | Current at the time | Still preserved (release + `legacy/` file) |

### Engine-focused Before / After (visibility & packaging)

| Engine/UX aspect | Before (legacy) | After (main) |
|---|---|---|
| User entry point | Run portable EXE | Install via setup, then launch app |
| Release confidence | Version label only | Version + SHA256 checksum + scan/metadata verification notes |
| Documentation depth | Basic feature list | Feature layers + engine details + screenshots + comparison |
| Upgrade path | Replace EXE manually | Download latest setup from Releases |

## Legacy Portable Version (v1.10.7-A)

Older versions are intentionally kept available.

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
- `screenshots/` - app and setup images used in documentation
- `legacy/` - preserved older versions
- `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE`

## Old Versions

Old versions are intentionally preserved:
- GitHub Releases: https://github.com/fifkohraje/AeroGuard/releases
- Repo legacy folder: `legacy/`

## License & Restrictions

Copyright (c) 2026 Fifko_Hraje. All rights reserved.

AeroGuard is proprietary software. No permission is granted to copy, modify, publish, redistribute, sublicense, or create derivative works except under a separate explicit written license from the copyright holder. Reverse engineering, decompilation, and disassembly are prohibited to the extent permitted by applicable law.
