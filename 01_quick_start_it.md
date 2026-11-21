[[ 🇬🇧 English | 01_quick_start_en ]] | [[ 🇮🇹 Italiano | 01_quick_start_it ]] | [[ 🇪🇸 Español | 01_quick_start_es ]]

---

# ⚡ 1. Guida Rapida di Avvio

Benvenuto in Hecos! Segui questi passi per installare e configurare il sistema sul tuo PC in pochi minuti — **anche senza avere Python installato**.

## 1. Installazione

### Metodo Consigliato — Installer Grafico Ufficiale (1 clic)

> [!TIP]
> **Il modo più semplice per tutti gli utenti!** Non serve installare Python a mano né configurare nulla da terminale. Scarica un solo file dalla pagina delle Release di GitHub e segui la procedura guidata a finestra:

- **Windows:** scarica e fai doppio clic su **`INSTALL_HECOS_WINDOWS.bat`**
- **Linux / macOS:** scarica ed esegui **`bash INSTALL_HECOS_LINUX.sh`** (oppure da terminale con un solo comando: `curl -fsSL https://raw.githubusercontent.com/Hecos-Project/Hecos/main/INSTALL_HECOS_LINUX.sh | bash`)

Lo script verifica l'ambiente (se manca Python, scarica automaticamente un **Python 3.11 portatile** verificato con checksum SHA256) e apre una **finestra di installazione guidata a 5 step**:
1. **Benvenuto & Lingua** — Scegli la lingua dell'interfaccia (Italiano, Inglese, Spagnolo, Francese, Tedesco) e controlla cosa è già presente sul PC.
2. **Scegli cosa installare** — Puoi installare:
   - **Hecos Completo (Core + Tray — Consigliato):** scarica e collega automaticamente sia il motore Core sia la Tray Dashboard.
   - **Solo Hecos Core:** motore IA, WebUI e CLI senza icona Tray (ideale per server o utilizzo standalone).
   - **Solo Hecos Tray:** pannello Tray & Dashboard collegato a un Core esistente.
3. **Cartella & Opzioni** — Scegli liberamente il disco e la cartella di destinazione (con pulsante **Sfoglia…**), attiva l'avvio automatico all'accensione, il motore vocale locale **Piper TTS** e il collegamento sul Desktop.
4. **Installazione Live** — Barra di progresso e log tecnico in tempo reale. Le librerie vengono installate usando le versioni testate in `constraints.txt`, evitando aggiornamenti a sorpresa che potrebbero rompere il sistema.
5. **Pronto!** — Verifica automatica finale (**Doctor**) e pulsante diretto **"Avvia Hecos adesso"**.

> [!IMPORTANT]
> **Percorso di Installazione**: Ora puoi installare Hecos su **qualsiasi disco o cartella** (es. `C:\Hecos`, `D:\Apps\Hecos` su Windows, oppure `~/Hecos` su Linux): Core e Tray si trovano automaticamente tramite il registro condiviso `install.toml`. L'unico requisito è evitare percorsi contenenti **spazi, accenti o caratteri speciali** (es. `! & ( )`) ed è consigliabile evitare cartelle sincronizzate come `OneDrive` o protette come `Program Files`.

> [!WARNING]
> **Dipendenze Esterne di Sistema**: Hecos include un **External Dependency Manager (EDM)** automatico. Se dopo l'installazione mancano componenti opzionali di sistema (come `VC_redist`, `Tesseract OCR` o `Node.js`), la WebUI ti avviserà e ti permetterà di installarli con un clic.

---

### Metodi Alternativi (CLI, Server e Installazioni Modulari)

Se preferisci la riga di comando, sei su un server Linux senza schermo, oppure hai già scaricato i pacchetti manualmente:

| Metodo | File | Quando usarlo |
|---|---|---|
| **Installer CLI (Riga di Comando)** | `scripts/windows/setup/HECOS_SETUP_WIZARD.bat`<br>`scripts/linux/setup/HECOS_SETUP_WIZARD.sh` | Server Linux/SSH, automazione (`--unattended`), diagnostica rapida (`--doctor`) o riparazione (`Quick Repair`). |
| **Launcher da Terminale** | `HECOS GLOBAL LAUNCHER.bat`<br>`HECOS GLOBAL LAUNCHER.sh` | Avvio di WebUI, Console, Coding Studio CLI e Doctor senza usare la Tray (include anche la voce *Install / Setup*). |
| **Setup Standalone dalla Tray** | `HECOS_TRAY_SETUP.bat`<br>`HECOS_TRAY_SETUP.sh` | Alternativa legacy se scarichi prima solo `Hecos-Tray`: configura il proprio Python portatile con `tkinter` e permette di scaricare il Core. |

> [!NOTE]
> Su installazioni già complete, riaprire il setup esegue un controllo intelligente istantaneo (`< 1 secondo`) e **salta `pip`** se tutte le dipendenze risultano già installate e compatibili.

---

## 2. Prima Configurazione nella WebUI

Una volta completato il setup e avviato Hecos, la WebUI ti permette di:
- Selezionare il modello IA (locale con Ollama / llama.cpp oppure cloud).
- Configurare le chiavi API e le voci IA (Piper, Kokoro, Fish Speech, ecc.).
- Attivare i plugin e i pacchetti dall'**Hecos Store**.

## 3. Avvio Quotidiano di Hecos

Dopo la configurazione iniziale, il modo più comodo per usare Hecos ogni giorno è:
- Avvia **Hecos Tray** dal collegamento sul Desktop (o automaticamente all'accensione del PC).
- Fai **doppio clic** sull'icona nella barra delle applicazioni per aprire la **Tray Dashboard**.
- Clicca su **Avvia Hecos** per portare il sistema online: la **WebUI** si apre nel browser (oppure premi **F11** in qualsiasi momento).
- Se hai scelto **Solo Hecos Core** senza Tray, usa **`HECOS GLOBAL LAUNCHER.bat`** (o `.sh`) nella cartella di Hecos.

## 4. Pannello di Controllo (F7)

Per modificare i parametri, aggiungere nuove chiavi API o attivare i plugin:
- Premi **F7** sulla tastiera o clicca sull'icona ingranaggio/logo nella WebUI per aprire l'**Hecos Hub**.
- Le modifiche vengono salvate istantaneamente.

## 5. Tray — Il Tuo Telecomando Universale

Hecos Tray è il centro di controllo rapido dell'intero sistema:
- L'icona si trova accanto all'orologio di sistema, sempre disponibile senza occupare spazio.
- **Doppio clic** sull'icona per aprire la **Tray Dashboard** (avvio/arresto Hecos, log in tempo reale, processi attivi, gestione aggiornamenti).
- **Clic destro** per il menu rapido con le azioni più comuni.

---
*Sei pronto! Inizia ad esplorare il potenziale del tuo nuovo livello operativo IA sovrano e locale.*
