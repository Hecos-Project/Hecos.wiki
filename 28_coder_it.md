[[ 🇬🇧 English | 28_coder_en ]] | [[ 🇮🇹 Italiano | 28_coder_it ]] | [[ 🇪🇸 Español | 28_coder_es ]]

---

# 💻 29. Hecos Coder & Workspace Runner

**Hecos Coder** (`id = "coder"`, `type = "system_app"`) è il pacchetto modulare dedicato allo **Sviluppo Software, AI Coding & Workspace Runner**, distribuito tramite **Hecos-Packages** (`apps`).

> [!NOTE]
> **Architettura Pulita e Modulare:** Per chi non sviluppa codice, il pulsante `Workspace` non appesantisce la barra superiore della Chat. Quando il pacchetto **Coder** è installato e attivo in **Module Manager → Package Library**, compaiono automaticamente sia il pulsante **`Workspace`** nella topbar (`is_hpm_installed('coder')`), sia la sezione dedicata **`Coder (Development)`** nel Central Hub.

---

## 🛠️ Funzionalità Principali

### 1. Workspace Runner (`/workspace` & Modale in Chat)
- **Esecuzione e Monitoraggio Progetti:** Elenchi interattivi dei progetti presenti in `hecos/media/workspace`, avvio rapido di script Python (`Run`), esecuzione suite `unittest` / `pytest` (`Test`) e avvio di web app persistenti (Flask, FastAPI, Streamlit) con rilevamento automatico degli URL locali e console log live.
- **Process Watchdog & Eliminazione Sicura:** Rileva e termina sia i processi gestiti dal `ManagedProcessRegistry` sia eventuali processi orfani di Windows che bloccano le cartelle del workspace (risolvendo i blocchi file su Windows al momento dell'eliminazione dei progetti).
- **Gestione Isolata del tasto `Esc`:** Premendo `Esc` quando sono aperti Workspace Runner, Source Viewer o **Monaco Workspace Explorer** (in modale), si chiude **esclusivamente la finestra modale aperta**, senza interrompere eventuali risposte IA o sintesi vocale in corso.

### 2. Motore Aider Sidecar & Code Intelligence (Tree-Sitter)
- **Delega Multi-File Trasparente (`CODER__run_aider_task`):** Esegue Aider nell'ambiente isolato `tools/aider_env`, ereditando modello, backend e `num_ctx` dal Global Preset configurato (default: `hecos_coder`).
- **AST Repo Map & Ricerca Codice (`CODER__repo_map`, `CODER__search_code`):** Genera mappe compatte di classi, funzioni e numeri di riga per risparmiare contesto.
- **Checkpoint Git Non Distruttivi (`CODER__git_checkpoint`, `CODER__git_restore`):** Crea snapshot di sicurezza senza alterare `HEAD` e permette rollback immediati.

### 3. CLI Bridge Nativo per Windows
Tre strumenti terminale richiamabili dalle card della Chat, dal Workspace Runner e dal pannello Hub **Coder (Development)**:
1. **Action Trace Console (`Action Console`):** Flusso live delle azioni di sviluppo (scritture su disco, controlli sintattici, test eseguiti, probe HTTP).
2. **Workspace PowerShell (`Workspace CLI`):** Terminale Windows aperto nella cartella del progetto con `python_env` e `aider_env` già configurati nel `PATH`.
3. **Interactive Aider CLI (`Interactive Aider`):** Sessione interattiva Aider diretta (lanciabile anche esternamente con `HECOS_CODING_CLI_WIN.bat`) collegata ai modelli configurati in Hecos.

---

## ⚙️ Pannello Central Hub (`#coder`)
Con **Coder** abilitato, la scheda **Coder (Development)** permette di regolare:
- Esecuzione script da UI, verifica sintattica automatica alla scrittura e riesecuzione automatica dei test unitari.
- Timeout test di progetto e interprete Python opzionale.
- Global Preset per Aider Sidecar, override diretto del modello, override `num_ctx`, formato di modifica (`diff` / `whole` / `udiff`) e stato live di installazione/aggiornamento di Aider.
- Anti-Hallucination Guard e direttive comportamentali per i modelli di coding.

---

## 📋 Integrazione con Multimodal Action Plans
**Hecos Coder** lavora in sinergia nativa con [[📋 30. Multimodal Action Plans & Progression|29_action_plans_it]] (`Plan First` / `/plan`): progetta Implementation Plan completi (specifiche `[NEW]`/`[MODIFY]`/`[DELETE]` e suite di test), raffinali con **`Revisiona`** o **`/plan revise`**, poi avvia l'implementazione con **`Esegui Piano`** (o **`/code`**) selezionando `Hecos Coder` / `Hecos Coder Pro` dal menu **`Esegui con Preset`**.
