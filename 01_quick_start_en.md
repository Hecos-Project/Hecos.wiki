[[ 🇬🇧 English | 01_quick_start_en ]] | [[ 🇮🇹 Italiano | 01_quick_start_it ]] | [[ 🇪🇸 Español | 01_quick_start_es ]]

---

# ⚡ 1. Quick Start Guide

Welcome to Hecos! Follow these steps to install and configure the system on your PC in minutes — **even if you don't have Python installed**.

## 1. Installation

### Recommended Method — Official Graphical Installer (1-Click)

> [!TIP]
> **The easiest way for all users!** No manual Python installation or terminal commands required. Download a single file from the GitHub Releases page and follow the guided window:

- **Windows:** download and double-click **`INSTALL_HECOS_WINDOWS.bat`**
- **Linux / macOS:** download and run **`bash INSTALL_HECOS_LINUX.sh`** (or one-liner from terminal: `curl -fsSL https://raw.githubusercontent.com/Hecos-Project/Hecos/main/INSTALL_HECOS_LINUX.sh | bash`)

The installer automatically checks your environment (if Python is missing, it downloads a self-contained **Portable Python 3.11** verified via SHA256 checksum) and opens a **5-step desktop Setup Wizard**:
1. **Welcome & Language** — Pick your language (English, Italian, Spanish, French, German) and inspect what is already detected on your PC.
2. **Choose Components** — Select what you want to install:
   - **Hecos Complete (Core + Tray — Recommended):** downloads and links both the Core engine and the Tray Dashboard automatically.
   - **Hecos Core Only:** AI engine, WebUI, and CLI tools without the system tray app (ideal for servers or standalone usage).
   - **Hecos Tray Only:** System Tray & Dashboard linked to an existing Core installation.
3. **Location & Options** — Choose any drive or folder (with a native **Browse…** button), toggle autostart at login, local **Piper TTS** voice engine, and a Desktop shortcut.
4. **Live Installation** — Real-time progress bar and collapsible live log. Dependencies are installed against tested versions in `constraints.txt`, preventing unexpected upstream breakage.
5. **Ready!** — Automatic final **Doctor** verification and a direct **"Launch Hecos Now"** button.

> [!IMPORTANT]
> **Installation Path**: You can install Hecos on **any drive or folder** (e.g. `C:\Hecos`, `D:\Apps\Hecos` on Windows, or `~/Hecos` on Linux): Core and Tray automatically locate each other via the shared `install.toml` registry. Avoid paths containing **spaces, non-ASCII accents, or special shell characters** (`! & ( )`), and avoid cloud-synced (`OneDrive`) or protected system (`Program Files`) folders.

> [!WARNING]
> **External System Dependencies**: Hecos includes an automatic **External Dependency Manager (EDM)**. If optional system tools (such as `VC_redist`, `Tesseract OCR`, or `Node.js`) are missing, the WebUI notifies you and lets you install them in one click.

---

### Alternative Methods (CLI, Headless Servers & Modular Installs)

If you prefer the command line, run a headless Linux server, or already downloaded the packages manually:

| Method | Script | Best For |
|---|---|---|
| **CLI Setup Wizard** | `scripts/windows/setup/HECOS_SETUP_WIZARD.bat`<br>`scripts/linux/setup/HECOS_SETUP_WIZARD.sh` | Headless Linux/SSH servers, unattended automation (`--unattended`), quick diagnostics (`--doctor`), or repair (`Quick Repair`). |
| **Terminal Global Launcher** | `HECOS GLOBAL LAUNCHER.bat`<br>`HECOS GLOBAL LAUNCHER.sh` | Launching WebUI, Console, Coding Studio CLI, and Doctor without the Tray (also includes an *Install / Setup* shortcut). |
| **Standalone Tray Setup** | `HECOS_TRAY_SETUP.bat`<br>`HECOS_TRAY_SETUP.sh` | Alternative flow if you download `Hecos-Tray` first: auto-provisions its own Portable Python with `tkinter` and lets you download Core from there. |

> [!NOTE]
> On an already-configured machine, reopening setup performs an instant smart check (`< 1 second`) and **skips `pip`** when all required packages are already satisfied — existing working libraries are never unexpectedly upgraded.

---

## 2. First Configuration in the WebUI

Once setup finishes and Hecos launches, open the WebUI to:
- Pick your AI backend (local via Ollama / llama.cpp or cloud APIs).
- Configure API keys and AI voices (Piper, Kokoro, Fish Speech, etc.).
- Enable plugins and install packages from the **Hecos Store**.

## 3. Daily Workflow

After initial setup, the fastest daily workflow is:
- Launch **Hecos Tray** from your Desktop shortcut (or let it start automatically at OS login).
- **Double-click** the system tray icon to open the **Tray Dashboard**.
- Click **Start Hecos** to bring the system online — the **WebUI** opens automatically (or press **F11** anytime).
- If you installed **Hecos Core Only**, use **`HECOS GLOBAL LAUNCHER.bat`** (or `.sh`) in your Hecos folder.

## 4. Control Panel (F7)

To adjust parameters, add API keys, or toggle plugins:
- Press **F7** on your keyboard or click the gear/logo icon in the WebUI to open the **Hecos Hub**.
- Changes are saved immediately.

## 5. Tray — Your Universal Remote Control

Hecos Tray is the quick control center for the entire system:
- The icon sits near your system clock, always accessible without taking up desktop space.
- **Double-click** to open the **Tray Dashboard** (start/stop Hecos, live logs, process manager, one-click updates).
- **Right-click** for a quick context menu with the most common actions.

---
*You're all set! Start exploring the potential of your new sovereign local AI operating layer.*
