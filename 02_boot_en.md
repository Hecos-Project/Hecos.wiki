[[ 🇬🇧 English | 02_boot_en ]] | [[ 🇮🇹 Italiano | 02_boot_it ]] | [[ 🇪🇸 Español | 02_boot_es ]]

---

# 🚀 2. Boot & Initial Checks

When Hecos starts, it runs its **Synchronized Boot** sequence.

### Pre-Boot Diagnostics
By default, the system checks:
- Integrity of vital folders (`core/`, `plugins/`, `memory/`, etc.).
- Hardware status (CPU and RAM within limits).
- Audio and Voice module status.
- AI server (Backend) response.
- Scan of active/inactive Plugins.

### ⚡ Unified Installer & Setup

> [!TIP]
> **Recommended Method — Official Graphical Installer:** Download and run **`INSTALL_HECOS_WINDOWS.bat`** (Windows) or **`INSTALL_HECOS_LINUX.sh`** (Linux/macOS). No pre-installed Python is needed: it opens a 5-step desktop wizard to install **Hecos Complete (Core + Tray)**, **Core Only**, or **Tray Only** with live progress and a final **Doctor** check.

> [!IMPORTANT]
> **Installation Path**: You can install Hecos on any drive or folder (defaults: `C:\Hecos` + `C:\Hecos-Tray` on Windows, `~/Hecos` + `~/Hecos-Tray` on Linux). Simply avoid paths with **spaces, non-ASCII accents, or special shell characters** (`! & ( )`) and ideally avoid cloud-synced folders like `OneDrive`. Core and Tray discover each other automatically via the shared `install.toml` registry.

> [!WARNING]
> **System Dependencies**: The built-in External Dependency Manager (EDM) in the WebUI automatically helps install missing OS components (`VC_redist`, `Tesseract OCR`, `Node.js`). Python packages are pinned to tested versions via `constraints.txt`.

**Command-Line Installer (CLI / Headless Linux):**
- **Windows:** `scripts\windows\setup\HECOS_SETUP_WIZARD.bat` (supports `--unattended`, `--doctor`, `--gui`)
- **Linux / macOS:** `bash scripts/linux/setup/HECOS_SETUP_WIZARD.sh` (or `bash INSTALL_HECOS_LINUX.sh --cli`)

**Alternative flow starting from Hecos Tray:**
- **Windows:** `HECOS_TRAY_SETUP.bat` inside `Hecos-Tray`
- **Linux:** `bash HECOS_TRAY_SETUP.sh` inside `Hecos-Tray`

> [!TIP]
> **Subsequent Boots**: After initial setup, the fastest way to use Hecos every day is via **Hecos Tray** (which can auto-start at login) — double-click its system tray icon to open the **Tray Dashboard**.

### 🧩 Launcher & Individual Component Launch
For terminal users or starting individual components without the Tray:
- **Global Launcher (Terminal Menu):** `HECOS GLOBAL LAUNCHER.bat` (Win) / `HECOS GLOBAL LAUNCHER.sh` (Linux) — launches WebUI, Console, Coding Studio CLI, Setup, and Diagnostics (`Doctor`).
- **Web Interface (Watchdog):** `HECOS_WEBUI_RUN_WIN.bat` (Win) / `HECOS_WEBUI_RUN_LINUX.sh` (Linux)
- **Terminal Console:** `scripts\windows\run\HECOS_CONSOLE_RUN_WIN.bat` (Win) / `scripts/linux/run/HECOS_CONSOLE_RUN.sh` (Linux)
- **Hecos Tray:** `START_HECOS_TRAY_WIN.bat` (Win) / `START_HECOS_TRAY_LINUX.sh` (Linux) inside `Hecos-Tray`

### 🏎️ Fast Boot
You can enable **Fast Boot** in the Control Panel (**F7**) under `SYSTEM` to skip the initial check and reduce load time to **~0.5 seconds**.
