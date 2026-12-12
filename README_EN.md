<div align="center">

  ![CELL UPDATER-S3 Logo](https://raw.githubusercontent.com/SNTKida/CELL-UPDATER-S3/master/assets/icon_main.png)

  <h1>CELL UPDATER-S3</h1>

  <h2>Update RPCS3. Know exactly what changed.</h2>

  <p>
    <strong>🇺🇸 English</strong> · <a href="/SNTKida/CELL-UPDATER-S3/blob/master/README.md">🇪🇸 Español</a>
  </p>

  <hr />

  <p>
    <strong>Autonomous update manager for the RPCS3 emulator, powered by the AI agent AMAZONA.</strong><br/>
    Atomic backups guarantee zero data loss. The Multi-AI Brain translates technical changes into natural language summaries.
  </p>

  <p>
    <img src="https://img.shields.io/badge/version-v0.2.3-orange?style=flat-square" alt="Version"/>
    <img src="https://img.shields.io/badge/status-Experimental-yellow?style=flat-square" alt="Status"/>
    <img src="https://img.shields.io/badge/Python-3.14-blue?style=flat-square&logo=python&logoColor=white" alt="Python"/>
    <img src="https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows"/>
    <img src="https://img.shields.io/badge/license-GPLv3-green?style=flat-square" alt="License"/>
  </p>

  <p>
    <a href="https://github.com/SNTKida/CELL-UPDATER-S3/releases/latest">
      <img src="https://img.shields.io/badge/⬇%20Download%20Latest%20Release-181717?style=for-the-badge&logo=github&logoColor=white" alt="Download"/>
    </a>
  </p>

</div>

---

## What is it?

**CELL UPDATER-S3** is an autonomous management system for the RPCS3 emulator. It doesn't just download updates: **AMAZONA**, the integrated AI agent, orchestrates the entire lifecycle.

It monitors your hardware, runs atomic backups so you never lose a save, and translates the technical changes of each build into smart summaries you can read in seconds.

---

## Project Status

| Module | Status |
|--------|--------|
| Atomic Backup | ✅ Operational |
| Multi-AI Brain | ✅ Operational |
| Hardware Telemetry | ✅ Operational |
| Multi-language Support (EN/ES) | ✅ Operational |
| Cell Updater Auto-update | ✅ Operational |
| Windows Auto-start | ✅ Operational |
| Resilient Downloads (retries) | ✅ Operational |
| Cross-platform Support (Linux/macOS) | 📋 Planned |

---

## Features

- **Zero Data Loss:** Atomic backup of `dev_hdd0`, `config`, `config.yml`, `GuiConfigs`, `input_configs`, `dev_flash`, and `cache` before every update.
- **Multi-AI Brain:** Cascading fallback → DeepSeek ☁️ → Ollama 🦙 → Raw Text 📄.
- **Multi-language:** Full English and Spanish interface, with persistent preference.
- **Update Badge:** Red visual indicator (!) when a new version of CELL Updater is available.
- **Background Mode:** Automatic check every 2 hours.
- **Real Telemetry:** CPU, RAM, GPU, and OS on the dashboard, in your language.
- **Dynamic Greeting:** The dashboard greets you by name and adapts to the time of day.
- **Windows Auto-start:** Option to launch minimized to the system tray.
- **Resilient Downloads:** Automatic retries on unstable connections.
- **Privacy:** Credentials never bundled. Configuration decoupled.

---

## Requirements

### 1. RPCS3 Installed
You must have RPCS3 installed and **have run it at least once** so it generates its folder structure.
- **Official download:** [rpcs3.net](https://rpcs3.net/download)
- **Recommended location:** `C:\Emulators\RPCS3\` (no special characters or spaces).

### 2. Ollama 
For local AI summaries, with no API costs:
- Install [Ollama](https://ollama.com).
- Run in terminal: `ollama pull phi3`
- Make sure the service is running.

---

## Installation

1. Go to [Releases](https://github.com/SNTKida/CELL-UPDATER-S3/releases).
2. Download the latest `.exe` from **Assets**.
3. Place it in a permanent folder (e.g., `C:\Tools\CELL-Updater\`).
4. Run the `.exe`. On first launch, it will ask for your name and language.
5. (Optional) Enable "Start CELL Updater automatically with Windows" in Settings.

---

## File Locations

All user information is stored in `%APPDATA%\Cell Updater-S3\User\`:

| File | Description |
|------|-------------|
| `user.json` | Your configuration: name, language, theme. |
| `historial_actualizaciones.json` | Update history with dates and summaries. |
| `TempUpdate7z\` | Temporary atomic backups (auto-deleted). |
| `TempUpdate7zApp\` | Folder used for internal app updates (also auto-deleted). |

> **Note:** `%APPDATA%` is hidden by default on Windows. Access it with `Win + R` → `%APPDATA%\Cell Updater-S3\User\`.

---

## AI Ecosystem

- **AMAZONA** 🤖 — Main agent. Generates changelog summaries, manages updates, recognizes the user, and monitors the system.
- **CELL Updater** ⚙️ — Graphical interface. Validates configurations, manages backups, and oversees the binary lifecycle.

---

## Support & Donations

This project is **free and open-source**. If you find it useful, consider supporting its development:

- 💳 **PayPal:** [paypal.me/SNTKida](https://paypal.me/SNTKida)
- 💰 **USDT (TRC-20):** `TSArnmgzJjPC94G6WqcPVmdvnao9jp5Lwn`
- ⭐ **Star the repo** — It helps with visibility.
- 🐛 **Report bugs** — Open an issue on GitHub.

---

## Contact

- **GitHub:** [SNTKida](https://github.com/SNTKida)
- **Patreon:** [patreon.com/c/SNTKida](https://www.patreon.com/c/SNTKida)
- **LinkedIn:** [Pedro Alejandro Rengel Torres](https://www.linkedin.com/in/pedro-alejandro-rengel-torres-50240936b/)

---

## License

© 2026 SNT Kida. All rights reserved.

This project is developed as part of an academic thesis at the Universidad de Oriente, Venezuela. CELL UPDATER-S3 is not affiliated with the RPCS3 team.
