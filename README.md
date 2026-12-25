# AeroGuard Antivirus & Real-Time Protection (v1.10.7-A / v2.1.1 Setup)

![Version](https://img.shields.io/badge/version-v1.10.7--A-blue)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20|%2011-0078D6)
![License](https://img.shields.io/badge/license-Proprietary-red)
![Build](https://img.shields.io/badge/build-passing-brightgreen)
![Size](https://img.shields.io/badge/package-~14%20MB-blue)
[![Download](https://img.shields.io/badge/download-latest%20release-brightgreen)](https://github.com/fifkohraje/AeroGuard/releases/latest)

AeroGuard is a proprietary, lightweight, and layered antivirus solution specifically designed for Windows environments. It combines deep static file inspection, rule-based heuristics, and asynchronous real-time file monitoring to detect and isolate malicious code before it executes.

It features deep scanning of NTFS ADS streams and ZIP archives without extraction, a quarantine vault, tray background execution, and Cloudflare Workers plan management.

## Latest Release â€” AeroGuard Setup v2.1.1

The custom AeroGuard Setup (v2.1.1) fixes the broken languages and buttons. All seven languages (English, Chinese, Hindi, Spanish, French, Ukrainian, Slovak) now render their native strings and correct glyphs. The Lite edition countdown now runs until 31.01.2027 and is blocked after that date; the Full edition remains self-contained. The embedded standalone AV registers the device (public IP report + registration) as the very first startup step.

Release asset: [AeroGuard.Setup.exe](https://github.com/fifkohraje/AeroGuard/releases/download/v2.1.1/AeroGuard.Setup.exe)

Setup screenshots (in repo): [screenshots/setup](screenshots/setup)

## Screenshots

| | |
|---|---|
| ![Overview](screenshots/01-main-ui.png) | ![Scan](screenshots/02-scan.png) |
| **Overview** â€” interactive ring gauge, protection stats & live feed | **Scan console** â€” Quick Scan, Folder Scan & administrative Deep Scan |
| ![Vault](screenshots/03-vault.png) | ![Activity](screenshots/04-activity.png) |
| **Quarantine vault** â€” isolated files with restore/delete actions | **Activity log** â€” chronological engine events |
| ![Detection](screenshots/05-detection.png) | ![Plans](screenshots/06-plans.png) |
| **Advanced detection** â€” layers, engine diagnostics & self-test | **Plans & device** â€” license tiers and device registration |
| ![Settings](screenshots/07-settings.png) | |
| **Settings** â€” real-time monitoring, startup, monitored folders | |

## Table of Contents

- [Screenshots](#screenshots)
- [Core Features & Detection Layers](#core-features--detection-layers)
- [Graphical User Interface ("Aurora")](#graphical-user-interface-aurora)
- [Getting Started](#getting-started)
- [Prerequisites](#prerequisites)
- [Installation & Launch](#installation--launch)
- [Command-Line Arguments](#command-line-arguments)
- [Technical Blueprint](#technical-blueprint)
- [Security & Privacy](#security--privacy)
- [License & Restrictions](#license--restrictions)

## Core Features & Detection Layers

AeroGuard operates on a multi-layered security model to ensure high detection accuracy while maintaining a minimal system footprint:

- **SHA-256 Signature Matching** â€” Fast on-disk cryptographic hash identification utilizing a Bloom pre-filter to instantly block known malware definitions (supporting local databases and up to 250,000 MalwareBazaar critical signatures).
- **Advanced PE Diagnostics** â€” Deep inspection of Portable Executable (PE) headers, entry points, sections, and structural integrity.
- **Heuristic Behavior Analysis** â€” Identifies active injection APIs, credential dumping markers, ransomware indicators, and hidden window manipulations.
- **Script & Shell Analysis** â€” Scans and scores PowerShell (`-EncodedCommand`, AmsiUtils, policy bypasses), Batch, VBScript, JavaScript, and HTA files.
- **Deep Code Inspection** â€” Evaluates section entropy (to flag packed or encrypted obfuscated binaries) and scans for OLE/Office macro automations.
- **Advanced Coverage (Deep Mode)** â€” Scans inside raw NTFS Alternate Data Streams (ADS) and evaluates contents inside compressed archives (`.zip`, `.jar`, Office Open XML) within strict performance and memory budgets.

## Graphical User Interface ("Aurora")

AeroGuard features a modern, fluid, hardware-accelerated user interface designed for immediate clarity and technical control:

- **Interactive Ring Gauge** â€” Visually displays the protection engine's state, scan progression, and threat severity.
- **Scan Console** â€” Easy navigation between Quick Scan (system targets, downloads, startup entries), Folder Scan, and administrative Deep Scan.
- **Quarantine Vault** â€” Safely isolates flagged binaries with full technical breakdowns detailing why the file was marked, its risk score, and origin. Allows secure deletion or granular file restoration.
- **Activity & Feed Logs** â€” Displays live event logs from the underlying security engine in chronological order.

## Getting Started

### Prerequisites

- **Operating System:** Windows 10 / Windows 11 (Architecture independent)
- **Environment:** PowerShell 5.1+ with WinForms capabilities

### Installation & Launch

1. Download the complete package or clone the repository.
2. Run the master script file (`AeroGuard.bat`).
3. (Optional) Run with administrative privileges to unlock the Deep Scan features and NTFS alternate stream inspection.

### Command-Line Arguments

```powershell
# Launch AeroGuard minimized directly to the system tray
AeroGuard.bat --background

# Force launch directly into administrative Deep Scan mode
AeroGuard.bat --deep-scan
```

## Technical Blueprint

```
â”Śâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚   AeroGuard.bat (Bootstrap)    â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                â”‚ (Compiles/Loads)
                â–Ľ
â”Śâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚   AeroGuardEngine.dll / C#     â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
                â”‚
â”Śâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”Ľâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â–Ľ               â–Ľ               â–Ľ
â”Śâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”â”Śâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”â”Śâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚   Signature   â”‚â”‚   Static PE   â”‚â”‚  Heuristic    â”‚
â”‚   Matching    â”‚â”‚   Analysis    â”‚â”‚  Scanners    â”‚
â”‚(Bloom/SHA-256)â”‚â”‚(Entropy/APIs) â”‚â”‚(Macros/Shell) â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
```

## Security & Privacy

- **100% Local Processing:** File paths, binary hashes, script contents, or document names never leave your local machine.
- **Cloud Connectivity Transparency:** The optional cloud reporting features only transmit basic diagnostic data (installation ID, generic device name, app version, public IP reflection, and last-seen time) to the Control Panel for license/plan synchronization purposes.

## License & Restrictions

Copyright (c) 2026 Fifko_Hraje. All rights reserved.

AeroGuard is proprietary software. No permission is granted to copy, modify, publish, redistribute, sublicense, or create derivative works except under a separate explicit written license from the copyright holder. Reverse engineering, decompilation, and disassembly are prohibited to the extent permitted by applicable law.
