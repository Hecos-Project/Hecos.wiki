[[ 🇬🇧 English | 02_boot_en ]] | [[ 🇮🇹 Italiano | 02_boot_it ]] | [[ 🇪🇸 Español | 02_boot_es ]]

---

# 🚀 2. Avvio e Controllo Iniziale

All'avvio di Hecos, il sistema esegue la sequenza di **Avvio Sincronizzato**.

### Diagnostica Pre-Avvio
Il sistema verifica di default:
- Integrità delle cartelle vitali (`core/`, `plugins/`, `memory/`, ecc.).
- Stato dell'hardware (CPU e RAM entro i limiti).
- Stato dei moduli Audio e Voce.
- Risposta del server IA (Backend).
- Scansione dei Plugin attivi/disattivati.

### ⚡ Installer Unificato & Setup

> [!TIP]
> **Metodo Consigliato — Installer Grafico Ufficiale:** Scarica **`INSTALL_HECOS_WINDOWS.bat`** (Windows) o **`INSTALL_HECOS_LINUX.sh`** (Linux/macOS) e avvialo. Non serve Python preinstallato: apre una finestra guidata a 5 step per installare **Hecos Completo (Core + Tray)**, **Solo Core** o **Solo Tray**, con barra di progresso live e verifica finale **Doctor**.

> [!IMPORTANT]
> **Percorso di Installazione**: Puoi installare Hecos su qualsiasi disco o cartella (default `C:\Hecos` + `C:\Hecos-Tray` su Windows, `~/Hecos` + `~/Hecos-Tray` su Linux). Evita solo percorsi con **spazi, accenti o caratteri speciali** (`! & ( )`) e preferibilmente cartelle sincronizzate come `OneDrive`. Core e Tray si trovano automaticamente tramite il registro condiviso `install.toml`.

> [!WARNING]
> **Dipendenze di Sistema**: L'External Dependency Manager (EDM) integrato nella WebUI gestisce automaticamente eventuali componenti di sistema mancanti (es. `VC_redist`, `Tesseract OCR`, `Node.js`). Le dipendenze Python sono bloccate su versioni testate tramite `constraints.txt`.

**Installer da Riga di Comando (CLI / Server Linux):**
- **Windows:** `scripts\windows\setup\HECOS_SETUP_WIZARD.bat` (supporta `--unattended`, `--doctor`, `--gui`)
- **Linux / macOS:** `bash scripts/linux/setup/HECOS_SETUP_WIZARD.sh` (oppure `bash INSTALL_HECOS_LINUX.sh --cli`)

**Alternativa partendo da Hecos Tray:**
- **Windows:** `HECOS_TRAY_SETUP.bat` nella cartella `Hecos-Tray`
- **Linux:** `bash HECOS_TRAY_SETUP.sh` nella cartella `Hecos-Tray`

> [!TIP]
> **Avvii Successivi**: Dopo la configurazione iniziale, il modo più veloce per usare Hecos ogni giorno è avviare **Hecos Tray** (o lasciarlo in avvio automatico) e aprire la **Tray Dashboard** con un doppio clic sull'icona.

### 🧩 Launcher & Avvio dei Singoli Componenti
Per chi preferisce il terminale o vuole avviare un singolo componente senza la Tray:
- **Global Launcher (Menu da Terminale):** `HECOS GLOBAL LAUNCHER.bat` (Win) / `HECOS GLOBAL LAUNCHER.sh` (Linux) — avvia WebUI, Console, Coding Studio CLI, Setup e Diagnostica (`Doctor`).
- **Interfaccia Web (Watchdog):** `HECOS_WEBUI_RUN_WIN.bat` (Win) / `HECOS_WEBUI_RUN_LINUX.sh` (Linux)
- **Console Terminale:** `scripts\windows\run\HECOS_CONSOLE_RUN_WIN.bat` (Win) / `scripts/linux/run/HECOS_CONSOLE_RUN.sh` (Linux)
- **Hecos Tray:** `START_HECOS_TRAY_WIN.bat` (Win) / `START_HECOS_TRAY_LINUX.sh` (Linux) nella cartella `Hecos-Tray`

### 🏎️ Avvio Rapido (Fast Boot)
Puoi attivare il **Fast Boot** nel Pannello di Controllo (**F7**) sotto `SYSTEM` per saltare il controllo iniziale e ridurre il tempo di caricamento a **~0,5 secondi**.
