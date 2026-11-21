[[ 🇬🇧 English | 23_troubleshooting_en ]] | [[ 🇮🇹 Italiano | 23_troubleshooting_it ]] | [[ 🇪🇸 Español | 23_troubleshooting_es ]]

---

# 🛠️ 24. Risoluzione dei Problemi & Diagnostica

Se incontri difficoltà con l'avvio, i percorsi o le dipendenze, segui questi passaggi rapidi per ripristinare il corretto funzionamento di Hecos.

### 🩺 Diagnostica Automatica (`Doctor`) e Riparazione Rapida
Hecos include uno strumento di diagnostica completo che verifica Core, percorso di installazione, Python/tkinter, registro condiviso `install.toml`, Tray, pacchetti essenziali/opzionali, Piper TTS e avvio automatico:
- **Dall'Installer Grafico:** apri `INSTALL_HECOS_WINDOWS.bat` (o `INSTALL_HECOS_LINUX.sh`) e clicca **Diagnostica (Doctor)** nella barra laterale in basso a sinistra.
- **Dal Global Launcher:** apri `HECOS GLOBAL LAUNCHER.bat` (o `.sh`) e scegli **System Diagnostics (Doctor)**.
- **Da Riga di Comando:** esegui `scripts\windows\setup\HECOS_SETUP_WIZARD.bat --doctor` (su Linux: `bash scripts/linux/setup/HECOS_SETUP_WIZARD.sh --doctor`).
- **Riparazione Completa (`Quick Repair`):** apri `HECOS_SETUP_WIZARD` → opzione **4 (Quick Repair)**, oppure spunta *Forza verifica / riparazione completa dipendenze* nell'Installer Grafico per reinstallare pacchetti mancanti, sistemare i percorsi di Piper e rigenerare l'autostart.

### 🔧 Problemi Comuni Hardware & Runtime
- **Reset Console**: Se l'interfaccia terminale appare bloccata, prova a premere `CTRL+C` per forzare l'arresto e riavviare il programma.
- **Problemi Audio**: Verifica che il microfono sia selezionato correttamente nel pannello **F7** sotto `AUDIO`. Se usi la WebUI, assicurati di aver accettato i certificati di sicurezza Hecos PKI.
- **Errori Backend IA**: Assicurati che Ollama o il tuo fornitore cloud siano attivi e raggiungibili.
- **Loop Innesco Audio:** Regola l'`Energy Threshold` in **F7 → Listening** per calibrare il rumore di fondo.
- **Dipendenze audio su Linux:** se `PyAudio` segnala un avviso durante l'installazione, installa le librerie di sistema della tua distro (`sudo apt install portaudio19-dev` su Debian/Ubuntu, `sudo dnf install portaudio-devel` su Fedora, `sudo pacman -S portaudio` su Arch).

### 🆘 Pannello Manutenzione nella WebUI
1. Apri il **Pannello di Controllo di Hecos** (F7 o `/hecos/config/ui`).
2. Vai alla scheda **Aiuto**.
3. Trova la sezione **🔧 MANUTENZIONE E RIPARAZIONE** per controllare o riparare percorsi e servizio.

### 📄 Log di Sistema e Setup
- **Log di runtime:** cartella `logs/` dentro Hecos.
- **Log del Setup Core:** `logs/setup_wizard.log`
- **Log della Tray:** `Hecos-Tray/logs/wizard.log` e `Hecos-Tray/logs/tray_crash.log`
