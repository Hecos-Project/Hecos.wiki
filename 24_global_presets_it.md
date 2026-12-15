[[ 🇬🇧 English | 24_global_presets_en ]] | [[ 🇮🇹 Italiano | 24_global_presets_it ]] | [[ 🇪🇸 Español | 24_global_presets_es ]]

---

# 🎚️ 25. Global Presets / Preset Manager

I **Global Presets** e il pannello **Preset Manager** costituiscono il fulcro di controllo operativo di Hecos. Questa architettura consente di assemblare, cercare, personalizzare e alternare al volo configurazioni di sistema complete, mantenendo una netta separazione tra i **valori di default globali** e le **bozze di sessione temporanee (Chat Drafts)**.

---

## ⚡ L'Evoluzione verso il Preset Manager Unificato

Nelle versioni precedenti, Hecos manteneva pannelli separati per i default globali e gli override di chat. Questa architettura è stata unificata in un'unica interfaccia chiara: **Preset Manager**:

> [!NOTE]
> **Architettura Unificata:** Dal cassetto laterale **Preset Manager** è possibile cercare i preset salvati e calibrare ogni aspetto di Hecos (modelli, Anime/Souls, parametri di inferenza, motori TTS e selezione granulare dei tool nel payload), testarlo in tempo reale nella conversazione attiva o promuoverlo a preset permanente con un solo clic.

> [!TIP]
> **Differenza tra Anima (`persona`) e Global Presets:** Un'**Anima (Soul)** — tecnicamente chiamata `persona` nel codice e nei pacchetti `.hpkg` — definisce *solo* l'identità, il carattere, il tono e l'avatar dell'AI (vedi [[🎭 15. Anime (Souls)|14_personas_it]]). Un **Global Preset** invece **accorpa tutti i singoli preset** creati nelle varie sezioni di Hecos — **Anima** + **Modello LLM** + **Preset di Inferenza** + **Preset Voce TTS** + **Payload e Tool** — permettendoti di cambiare l'intero assetto operativo con un solo clic.

---

## 🔄 Il Flusso di Lavoro: Bozza Immediata & Promozione

L'interazione con il Preset Manager si basa sul principio della **reattività istantanea**:

1. **Bozza di Sessione Immediata (`Draft Mode`):** Qualsiasi modifica apportata a cursori, modelli, voci o direttive ha effetto **immediato sulla chat corrente**. Non è richiesto alcun salvataggio preventivo per sperimentare: inviando un messaggio, l'IA risponderà subito con i nuovi parametri.
2. **Badge di Stato:** In cima al pannello, il badge segnala se la configurazione corrente è allineata (`✓ Synced`) oppure se include modifiche temporanee non salvate (`● Live draft (N mod.)`).
3. **Barra di Promozione (`Promotion Bar`):** Quattro pulsanti dedicati permettono di decidere cosa fare della configurazione attiva:
   - **`Update Preset` (Aggiorna):** Sovrascrive il file di preset selezionato (`.global_preset.yaml` o `.json`) memorizzando i nuovi parametri correnti.
   - **`New Preset` (Nuovo Preset):** Salva l'assetto operativo corrente sotto un nuovo nome, rendendolo riutilizzabile in qualunque momento.
   - **`Use as Default` (Usa come Default):** Fissa la configurazione corrente (con o senza preset specifico) come impostazione predefinita di sistema per tutte le nuove conversazioni future.
   - **`Reset Chat` (Ripristina):** Annulla tutte le modifiche temporanee apportate alla chat attiva e ripristina all'istante i default globali.
4. **Import & Export:** In alto a destra sono presenti i pulsanti per esportare o importare archivi `.global_preset.json`, ideali per il backup, la migrazione o la condivisione di preset tra diverse istanze di Hecos.

---

## 🎛️ Anatomia del Pannello Preset Manager

Il pannello è strutturato in 7 sezioni logiche, progettate per garantire controllo granulare sia ai principianti che agli sviluppatori esperti:

### 1. Preset & Promotion Bar (Barra di Contesto e Azione)
- **Barra di Contesto:** Mostra chiaramente la configurazione attiva per la chat corrente (*This chat*) e quella impostata come default globale di sistema per le nuove chat (*New chats default*).
- **Global Preset Selettore Ricercabile & Contatore Totale:**
  - Mostra il **numero totale di preset salvati** (`N presets`) accanto all'etichetta e il rapporto dinamico **visibili / totale** (`M / N`) dentro la barra di ricerca mentre filtri.
  - Filtro testuale in tempo reale per nome preset, ID, modello, Anima (Soul), tag o descrizione.
  - Accanto ad ogni preset nel menu compaiono i badge statistici: **data di creazione** (`📅 GG/MM/AA`), **numero di utilizzi** (`⚡ N×`) e **data/ora di ultimo utilizzo** (`🕒 GG/MM HH:MM` o `Never`), con card di anteprima al passaggio del mouse.
  - Pulsanti dedicati per **Rinominare** (`✏️`), **Duplicare** (`📋`) o **Eliminare** (`🗑️`) il preset selezionato.
- **Pulsanti di Azione:** Accesso rapido a *Update Preset*, *New Preset*, *Use as Default* e *Reset Chat*.

### 2. Model & Backend (Motore di Intelligenza)
Permette di selezionare il fornitore di inferenza e il modello attivo:
- **Backend Disponibili:**
  - `Ollama (Local)`: Inferenza locale su GPU/CPU per modelli GGUF/Ollama (es. Gemma, Llama, Qwen, DeepSeek).
  - `Cloud API`: Connessione a provider cloud ad altissime prestazioni (OpenAI, Gemini, Anthropic, Groq, ecc.).
  - `KoboldCPP`: Server locale ottimizzato per architetture GGUF con gestione avanzata della VRAM.
  - `Llama.cpp (GGUF)`: Integrazione diretta con il runtime nativo llama.cpp.
- **Model Name:** Selettore dinamico che interroga in tempo reale il backend scelto e popola automaticamente la lista dei modelli disponibili.

### 3. Soul & Instructions (Anima e Direttive)
- **Soul File:** Selettore dell'Anima (file `.yaml` in `hecos/personas/`), che definisce tono, carattere, lore e identità di base dell'assistente.
- **Drawer Instructions & Notes (Espandibile):**
  - **Include Global Direct Instructions:** Attiva o disattiva le istruzioni operative base di sistema fornite dal core di Hecos.
  - **Include Global Safety Disclaimer:** Include o esclude le avvertenze etiche e di sicurezza globali.
  - **Custom Direct Instructions:** Area di testo per inserire direttive di comportamento supplementari, valide esclusivamente per questa sessione o preset.
  - **Notes & Context:** Blocco per appunti, note di sessione o documentazione di riferimento. Con il toggle `Send notes to AI as context` attivo, queste note vengono iniettate direttamente nel prompt come contesto ausiliario.

### 4. Inference (Parametri di Generazione)
- **Inference Preset:** Selettore rapido di profili preimpostati (es. *Creative*, *Precise*, *Balanced*, *Deterministic*).
- **Fine Tuning Drawer (Espandibile con cursori di precisione):**
  - **Temperature (0.0 - 2.0):** Regola l'entropia e la creatività delle risposte. Valori bassi (0.2 - 0.4) favoriscono rigore logico e codice; valori alti (0.7 - 1.1) stimolano inventiva e conversazione naturale.
  - **Top P (0.0 - 1.0):** Nucleus sampling; restringe la scelta dell'LLM ai token con probabilità cumulata pari alla percentuale specificata.
  - **Repeat Penalty (0.5 - 2.0):** Penalizza la ripetizione di parole o pattern verbali, prevenendo loop o frasi ridondanti.
  - **Max Tokens / Predict (128 - 32768):** Numero massimo di token generabili per singola risposta.
  - **Context Size (Auto / 512 - 131072):** Dimensione effettiva della finestra di contesto caricata in memoria per il modello.
  - **GPU Layers (Auto / -1 / Valore manuale):** Numero di layer della rete neurale allocati su VRAM GPU (`-1` scarica tutti i layer compatibili).

### 5. Voice & TTS Matrix (Sintesi Vocale Multimodale)
Hecos integra un'architettura vocale modulare a 4 motori neurali:
- **TTS Engine:**
  - `Piper (Fast)`: Sintesi ONNX ultraleggera a latenza zero, ideale per CPU e sistemi compatti.
  - `Kokoro (Balanced)`: Motore a 82M parametri con qualità vocale eccezionale, eccellente prosodia naturale e bassissimo footprint.
  - `XTTS v2 (Quality)`: Modello generativo avanzato con supporto nativo al Voice Cloning multilingua istantaneo.
  - `Fish Speech S2-Pro (Expressive)`: Architettura autoregressiva all'avanguardia per sintesi vocale altamente espressiva e dinamica.
- **Pulsante Preview Voice:** Consente di ascoltare immediatamente una frase di test con le impostazioni correnti senza consumare turni di conversazione.
- **Fine Tuning Drawer & Controlli Motore Specifici:**
  - *Kokoro:* Supporta il **Voice Blending** (miscelazione percentuale di due timbri vocali con pesi Alpha/Beta), regolazione di velocità, volume e tempo di pausa tra i periodi (*Sentence Silence*).
  - *XTTS v2:* Selezione del file di riferimento WAV per il clone vocale immediato, temperature, speed, top_k, top_p, repetition penalty e length penalty.
  - *Fish Speech:* Percorso del campione audio di riferimento e testo di riferimento trascritto, con parametri di inferenza dedicati (chunk length, temp, top_p, repeat penalty).

### 6. Payload & Tools Control (Ottimizzazione Profonda di Prompt e Token)
Questa sezione strategica permette di decidere esattamente cosa inviare all'LLM ad ogni turno, ottimizzando drasticamente velocità, costi e consumo di contesto:

```mermaid
flowchart TD
    UserMsg["Messaggio Utente"] --> PromptBuilder["Hecos Prompt Builder"]
    
    subgraph PayloadControl ["Payload & Tools Control"]
        T1["Function Calling Tools<br/>(~25.000 Token Schemi)"]
        T2["Soul Directives<br/>(Anima, Lore, Tono, Stile)"]
        T3["Memory Vault & History<br/>(Episodic Memory + Turni)"]
        T4["Thinking in History<br/>(&lt;think&gt;...&lt;/think&gt;)"]
    end
    
    T1 -.->|Se OFF: Modalità Conversazione Pura & Guardrail attivo| PromptBuilder
    T2 -.->|Se OFF: Prompt Neutro / Pure LLM| PromptBuilder
    T3 -.->|Se OFF: Richiesta Singola Isolata| PromptBuilder
    T4 -.->|Se OFF: Filtra catene di ragionamento pregresse| PromptBuilder
    
    PromptBuilder --> LLM["Modello LLM (Ollama / Cloud)"]
```

- **Function Calling Tools (JSON Schemas) [All vs Granular Selection]:**
  - **Cosa fa:** Inietta gli schemi operativi e i protocolli dei moduli attivi nel prompt.
  - **All (Auto) vs Granular Selection:** Puoi esporre automaticamente tutti i tool attivi non-lazy, oppure passare a **Granular Selection** per filtrare i moduli e selezionare solo i singoli tool desiderati (es. solo `CODER__*` e `EXECUTOR__read_file`) con stima in tempo reale dei token per modulo e totali (`selezionati / totali · ~Xk tok`).
  - **Quando disattivarlo:** Nelle conversazioni puramente testuali o di scrittura creativa. Disattivandolo (o riducendolo con la selezione granulare) si abbatte drasticamente l'overhead di token e il Time-To-First-Token (TTFT) sui modelli locali.
  - **Guardrail di Sicurezza:** Quando i tools sono su `OFF`, il prompt builder attiva la direttiva `CONVERSATION MODE` e il `Tool Dispatcher` di sistema blocca categoricamente qualsiasi esecuzione involontaria di funzioni in background.
- **Soul Directives (Direttive Anima):**
  - **Cosa fa:** Inietta le sfumature caratteriali, i modi di dire, l'emotività e il background dell'Anima attiva.
  - **Quando disattivarlo:** Quando si desidera un modello puramente asettico, tecnico e neutrale ("Pure LLM Mode"), privo di colorazioni caratteriali.
- **Memory Vault & History:**
  - **Cosa fa:** Invia all'LLM i turni recenti della conversazione e i richiami di memoria semantica a lungo termine estratti dal Memory Vault.
  - **Quando disattivarlo:** Per compiti "one-shot" isolati (es. riassunto di un testo, traduzione di un codice) in cui la cronologia pregressa rischierebbe di distrarre il modello o intasare il contesto.
- **Enable Thinking & Include Thinking in History (`<think>`):**
  - **Cosa fa:** Controlla l'attivazione del ragionamento interno (su modelli compatibili come Gemma 4, DeepSeek R1, Qwen 3/2.5) e stabilisce se i blocchi `<think>...</think>` dei turni precedenti restano nella cronologia.
  - **Vantaggio:** Disattivarlo mantiene pulita la memoria e preserva la finestra di contesto senza perdere il filo logico delle risposte finali.

### 7. Quick Test Lab (Banco di Prova Diretto)
Situato alla base del pannello, il **Quick Test Lab** offre un ambiente di sperimentazione isolato:
- **Test Istantaneo:** Permette di inserire un prompt di prova rapido (es. *"Presentati in due frasi."*) e verificare all'istante il comportamento dei parametri selezionati (temperatura, anima, payload, voce).
- **Zero Inquinamento della Cronologia:** L'interazione non viene salvata nel database della chat e non altera l'Episodic Memory Vault.
- **Telemetria Completa:** Mostra la latenza di risposta, un box espandibile con l'eventuale processo di pensiero dell'IA (`💭 Thinking / Reasoning`), la risposta generata e un pulsante per riascoltarla direttamente con il motore vocale configurato.

---

## ⌨️ Scorciatoie da Tastiera e Metodi di Accesso

| Metodo | Scorciatoia / Azione | Descrizione |
| :--- | :---: | :--- |
| **Preset Manager Drawer** | `F3` | Apre o chiude il pannello **Preset Manager** |
| **Chiusura Rapida** | `Esc` | Chiude prima l'eventuale menu picker aperto, poi il pannello Preset Manager mantenendo le modifiche attive in chat |
| **Sidebar Status Pill** | Clic su `Global Preset` / `Preset Manager` | Cliccando la pillola nella barra laterale sinistra della Chat si apre il Preset Manager |
| **Push-to-Talk (PTT)** | `Ctrl+Shift` | Attiva la dettatura vocale walkie-talkie hardware-level |
| **Reset Sessione** | Pulsante `Reset Chat` | Annulla le modifiche di sessione tornando ai default globali |

---

## 🚀 Scenari Operativi Tipici

### 1. Conversazione Veloce a Risparmio di Risorse
1. Premi `F3` per aprire il Preset Manager.
2. Apri il drawer **Payload & Tools Control** e disattiva **Function Calling Tools** (o seleziona solo i tool indispensabili in **Granular Selection**).
3. Chiudi con `Esc` e conversa: il modello risponderà con latenza ridotta e minimo overhead di token.

### 2. Creare un Preset Specializzato (es. "Hecos Coder")
1. Apri il Preset Manager (`F3`).
2. Seleziona il modello desiderato (es. `qwen2.5-coder:14b` o un backend Cloud).
3. Riduci la **Temperature** a `0.2` nel drawer *Inference*.
4. In **Payload & Tools Control**, seleziona **Granular Selection** e abilita solo i moduli di sviluppo (`CODER`, `EXECUTOR`).
5. Disattiva **Persona & Personality** per ottenere risposte sintetiche e prive di convenevoli.
6. Clicca su **`New Preset`**, assegna il nome `Hecos Coder` e conferma.
7. Il nuovo preset è ora pronto e tracciato per data di creazione e utilizzi!

### 3. Fissare i Propri Default di Sistema
1. Configura modello, anima preferita, voce neurale e parametri ottimali per la tua macchina.
2. Clicca su **`Use as Default`**.
3. Da questo momento in poi, ogni nuova chat aperta su Hecos inizierà automaticamente con questo assetto perfetto.

---

## 🧭 Best Practice: Core Agnostico & Global Presets Dedicati per Ogni Funzione

Il motore di base di Hecos è progettato per essere **completamente agnostico rispetto al dominio**: nella configurazione base (*Base Configuration*), tutti i tool attivi dei moduli installati restano normalmente disponibili senza filtri imposti dal core.

Tuttavia, sia sui **modelli locali** (dove la finestra `num_ctx` e la VRAM sono risorse preziose) sia sui modelli cloud, la pratica migliore in assoluto è **creare o selezionare un Global Preset dedicato e ottimizzato per ogni funzione specifica**, invece di usare un'unica configurazione generica con 150+ tool caricati contemporaneamente:

| Funzione / Dominio | Preset Consigliato | Selezione Tool Granulare (`custom`) | Vantaggi |
| :--- | :--- | :--- | :--- |
| **Sviluppo Software** | `Hecos Coder` / `Hecos Coder pro` | `ACTION_PLANS__*`, `EXECUTOR__*`, `CODER__*` | Temperatura bassa (`0.15–0.2`), zero bloat roleplay, verifica sintassi/test e link reali su disco |
| **Storyboard & Shooting Fotografici** | `Hecos Storyboard & Photo Director` | `ACTION_PLANS__*`, `IMAGE_GEN__*` | Scheda di coerenza visiva (soggetto, outfit, luci), prompt dettagliati per scatto ed esecuzione **1 scatto alla volta (`Prossimo Step`)** |
| **Pianificazione Generale, Viaggi & Ricerche** | `Hecos Action Planner` | `ACTION_PLANS__*`, `NETSEARCH__*` | Itinerari, eventi, scalette operative, checklist spuntabili a mano e ricerche web verificate |
| **Conversazione Pura / Scrittura** | Preset conversazionale dedicato | `Function Calling Tools: OFF` | Massima velocità (TTFT minimo), zero token sprecati in schemi JSON |

> [!TIP]
> **Ereditare il Modello Globale:** Nei Global Preset dedicati puoi lasciare il campo **Modello** vuoto così che il preset erediti automaticamente il modello configurato nel Central Hub, oppure vincolare un modello specifico (es. un modello coder o creativo) solo per quel profilo. Per approfondire come orchestrare questi preset con i piani multi-step, consulta [[📋 30. Action Plans & Progression Tracking|29_action_plans_it]].
