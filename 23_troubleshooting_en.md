[[ 🇬🇧 English | 23_troubleshooting_en ]] | [[ 🇮🇹 Italiano | 23_troubleshooting_it ]] | [[ 🇪🇸 Español | 23_troubleshooting_es ]]

---

# 🛠️ 24. Troubleshooting & System Diagnostics

If you encounter startup, path, or dependency issues, follow these quick steps to restore Hecos.

### 🩺 Automatic Diagnostics (`Doctor`) & Quick Repair
Hecos includes a built-in diagnostic tool that checks Core files, install path safety, Python/tkinter, the shared `install.toml` registry, Tray detection, essential/optional packages, Piper TTS, and autostart:
- **From the Graphical Installer:** open `INSTALL_HECOS_WINDOWS.bat` (or `INSTALL_HECOS_LINUX.sh`) and click **System Diagnostics** in the bottom-left sidebar.
- **From the Global Launcher:** open `HECOS GLOBAL LAUNCHER.bat` (or `.sh`) and select **System Diagnostics (Doctor)**.
- **From the Command Line:** run `scripts\windows\setup\HECOS_SETUP_WIZARD.bat --doctor` (Linux: `bash scripts/linux/setup/HECOS_SETUP_WIZARD.sh --doctor`).
- **Quick Repair:** open `HECOS_SETUP_WIZARD` → option **4 (Quick Repair)**, or check *Force full dependency verification / repair* in the Graphical Installer to reinstall missing packages, fix Piper paths, and rebuild autostart.

### 🔧 Common Hardware & Runtime Issues
1. **Graphic Interference (Dashboard):** Resolved by joining the UI thread during F7 menu calls.
2. **Audio Trigger Loop:** Adjust the `Energy Threshold` in **F7 → Listening** to calibrate for background noise.
3. **AI Backend Errors:** Make sure Ollama, llama-server, or your cloud provider is active and reachable.
4. **Linux Audio Headers:** If `PyAudio` reports a warning on Linux, install your distro's PortAudio package (`sudo apt install portaudio19-dev` on Debian/Ubuntu, `sudo dnf install portaudio-devel` on Fedora, `sudo pacman -S portaudio` on Arch).

### 🆘 Maintenance & Repair Panel in WebUI
1. Open the **Hecos Control Panel** (F7 or `/hecos/config/ui`).
2. Go to the **Help** tab.
3. Locate the **🔧 MAINTENANCE & REPAIR** section to run checks, fix broken paths, or manage the service.

### 📄 System & Setup Logs
- **Runtime logs:** `logs/` inside your Hecos folder.
- **Core Setup log:** `logs/setup_wizard.log`
- **Tray Setup / Crash logs:** `Hecos-Tray/logs/wizard.log` and `Hecos-Tray/logs/tray_crash.log`
