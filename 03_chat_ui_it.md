[[ 🇬🇧 English | 03_chat_ui_en ]] | [[ 🇮🇹 Italiano | 03_chat_ui_it ]] | [[ 🇪🇸 Español | 03_chat_ui_es ]]

---

# 💬 4. Interfaccia Chat & UI

> *"L'interfaccia conversazionale principale dove parli con Hecos, invii immagini e lanci comandi. Un nesso cibernetico che collega il tuo core locale al cloud."*
> — Tour WebUI Hecos

La **Chat** è l'interfaccia principale della WebUI di Hecos. Fornisce un ambiente ricco e moderno per interagire con la tua IA.

![Hecos Chat Interface](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_ImageGen_Module_1.png?raw=true)

---

### 🎛️ PANORAMICA DEL SISTEMA

---

## Funzionalità Principali
- **Testo Ricco e Codice:** Supporta il rendering completo di Markdown, tabelle e blocchi di codice con evidenziazione della sintassi.
- **Input Multimodale:** Trascina e rilascia immagini direttamente nella chat per farle analizzare a Hecos usando le sue capacità di Visione.
- **Preset Manager (`F3`):** Cassetto laterale per cercare e caricare i Global Preset e calibrare al volo modelli, persona, inferenza, voce TTS e selezione granulare dei tool nel payload con reattività immediata.
- **Integrazione Vocale:** Clicca sull'icona del microfono o usa la combinazione `Ctrl+Shift` per dettare messaggi usando la funzione Push-to-Talk.
- **Cronologia Sessioni:** La barra laterale sinistra ti permette di gestire più conversazioni, rinominarle o eliminarle. Tutte le sessioni sono salvate nel tuo Episodic Memory Vault locale.
- **Modalità Privacy:** Scegli tra Normale (salvata), Auto-Wipe (solo in RAM) o Incognito (nessuna traccia) per ogni conversazione.
- **Comandi Diretti:** Digita `/` nella barra di input per accedere all'HDCS (Hecos Direct Command System) per azioni istantanee senza dialoghi superflui.

---

## 🛠️ Analisi Approfondita: L'Interfaccia Cibernetica

### 1. Barra Laterale Sinistra: Configurazione Neurale
La barra laterale funge da console di telemetria e controllo per la sessione attiva. Muovendosi dall'alto verso il basso:

* **Preset Manager (`F3`)**: Pillola di stato interattiva sempre visibile che mostra il Preset Globale attivo (o lo stato `Preset Manager / Configure`). Cliccandola, oppure premendo `F3`, si apre all'istante il **Preset Manager** per cercare i preset salvati e modificare parametri, backend, personalità, sintesi vocale e payload.
* **Stato del Sistema**: Diagnostica in tempo reale che mostra il tipo di architettura (backend **Cloud** o **Locale**), il **Nome del Modello** attivo e la matrice della personalità caricata—definita come l'**Anima** (Soul, ad esempio, `Motoko Kusanagi`).
* **Livello di Privacy**: Stati di conversazione blindati dal punto di vista informatico:
    * `Normale`: Operazioni standard, registri persistenti.
    * `Auto-Wipe`: Sessione in memoria volatile; i dati vengono automaticamente eliminati dalla RAM al riavvio del sistema.
    * `Incognito`: Routing oscuro. Nessuna traccia, nessun registro, zero impronte lasciate sul sistema.
* **Griglia Audio**: Pannello di telemetria vocale ad alta fedeltà con tre stati attivabili:
    * `Audio Continuo`: Ascolto persistente in background.
    * `Attivazione Vocale`: Avvia l'elaborazione al rilevamento dell'attività vocale (VAD).
    * `PTT (Push-to-Talk)`: Input a doppia modalità. Clicca sull'icona della chat per passare da standard On/Off a PTT. In alternativa, usa la combinazione di tasti scelta rapida **`Ctrl+Shift`** per attivare una modalità walkie-talkie a livello hardware.
* **Control Room**: Un nodo comprimibile e a comparsa integrato direttamente nella vista chat per gestire i widget attivi, le pipeline dei widget e gli stati ambientali.
* **Pulsante Module Manager:** Situato nella parte inferiore della barra laterale (`MODULE MANAGER`), apre direttamente `/hecos/config/ui#packages` per gestire *Package Library*, *Core System*, *Widget Layout* e *Store*.

![Hecos Chat Interface](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_Chat_0020.png?raw=true)

### 2. Motore Chat Principale e Terminale Superiore
La vista di elaborazione centrale gestisce il rendering dei dati e il monitoraggio ambientale.

* **Indicatori del Ponte Superiore**: Relè ad accesso rapido che tracciano lo stato del flusso audio insieme ai nodi di macro-navigazione: **Central Hub**, **Drive** (il file manager locale di Hecos) e il **Pannello Flows** per il routing visivo dell'automazione.
* **Indicatore Online**: Un faro di stato centrale che pulsa visivamente per confermare se il core locale o il proxy cloud sta trasmettendo attivamente le risposte.
* **Barra di Input Dinamica e HDCS (Hecos Direct Command System)**: Inizializzando l'input di testo con il carattere **`/`** viene visualizzata istantaneamente la finestra sovrapposta dei Comandi Diretti. 
    
    I comandi possono anche essere attivati tramite sintesi vocale. Dire **"slash"**, **"command"** o **"comando"** seguito dall'identificatore della direttiva attiva immediatamente lo script. 
    
    > *Esempio di Esecuzione:* Pronunciare *"slash souls"* si compila in `/souls`, attivando una stampa diagnostica completa di tutte le personalità dei compagni installate localmente (anime) senza intasare la finestra del contesto di chat.

### 3. Barra Strumenti Input & Card Multimodal Action Plans
Subito sopra la casella di testo trovi i pulsanti rapidi per allegati documento/immagine, **Reader**, **Media** (apre `hecos/media/` con `images`, `documents`, `audio`, `workspace` e `action_plans/`) e il pulsante **`Plan First`** (*Modalità Architetto*).

* **Card Live Action Plan (`#agent-plan-slot`):** Mostra Blueprint formattati (`Vedi Piano`), checklist interattiva, controlli righe e altezza stile Presenter (**`Righe`** · **`Adatta`** · **`Salva UI`** + maniglia inferiore), selettore **`Esegui con Preset`**, **`Esegui Piano`** / **`Prossimo Step`** / spunta manuale (`○` / `✓`), finestra flottante trascinabile (**`Stacca`**), **`Pop-out`** multi-monitor (`/action-plan-viewer`) ed **Esporta / Importa** nativo OS (`.md` predefinito, `.html` standalone stampabile, `.yaml`, `.json`). Al termine, i piani completati restano compattati in una barra verde riespandibile per rivederli o esportarli in qualsiasi momento. Vedi [[📋 30. Multimodal Action Plans & Progression|29_action_plans_it]].
