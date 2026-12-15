[[ 🇬🇧 English | 26_package_manager_en ]] | [[ 🇮🇹 Italiano | 26_package_manager_it ]] | [[ 🇪🇸 Español | 26_package_manager_es ]]

---

# 📦 27. Hecos Module Manager

L'**Hecos Module Manager** (alimentato internamente da **HPM — Hecos Package Manager**) è il centro di controllo unificato dell'estensibilità di Hecos. Tutto in Hecos è un **modulo** — dai componenti *Core System* ai pacchetti `.hpkg` installabili — gestito da un'unica schermata senza ripetizioni o sovrapposizioni concettuali.

Hecos nasce con un **Core minimale, solido e leggero**, progettato per gestire esclusivamente il runtime essenziale (il server WebUI, l'agente conversazionale, la sandbox e la sicurezza). Tutto il resto—dalle capacità dell'IA alle applicazioni visuali—è implementato attraverso **moduli e pacchetti installabili**. Grazie a questa architettura, Hecos non è un software rigido o limitato, ma una piattaforma potenzialmente infinita in grado di fare praticamente qualunque cosa.

---

## 🧩 Il Concetto Chiave: "Tutto in Hecos è un Modulo"

In Hecos non esiste la distinzione rigida tra "funzioni native" e "componenti esterni": **ogni funzionalità è un modulo autonomo**. 

I pacchetti HPM (distribuiti nel formato crittografato `.hpkg`) rappresentano il formato unificato con cui vengono distribuiti e installati tutti i componenti dell'ecosistema:
- **Core Modules:** Funzionalità di sistema avanzate che operano a livello profondo.
- **Plugins:** Capacità operative reattive e strumenti richiamati dall'IA per interagire con il mondo reale (automazione OS, ricerche web, visione, audio).
- **Autonomous Apps (App Autonome):** Vere e proprie applicazioni web complete dotate di interfaccia a pieno schermo, rotte API indipendenti e database locale (es. *Drive*, *Flows*, *Lists*, *Calendar*).
- **System Apps:** Strumenti dedicati alla manutenzione, diagnostica e backup.
- **Anime / Souls *(tipo codice: `persona`)*:** Pacchetti di identità, tono, lore, avatar e direttive comportamentali per l'assistente.
- **Widgets:** Componenti visuali interattivi pronti per essere agganciati alla bacheca della Control Room.
- **Libraries & Assets:** Risorse condivise, dataset e modelli ausiliari.

---

## ⚙️ Integrazione Automatica nel Central Hub

Uno dei punti di forza più straordinari dell'architettura HPM è l'integrazione a caldo con il **Central Hub**:

> [!IMPORTANT]
> **Pannello di Controllo Dinamico Istantaneo:** Ogni pacchetto Hecos include nel proprio manifest la definizione di un `ConfigPanelDescriptor` (template HTML, script JS e stili CSS). Non appena installi un pacchetto `.hpkg`, **il suo pannello di configurazione dedicato compare istantaneamente nel menu laterale del Central Hub**, senza alcun bisogno di riavviare il server Hecos o ricaricare i processi di backend.

Inoltre, il gestore dei pacchetti isola la configurazione di ciascun modulo mediante **Pydantic** e file TOML strutturati, garantendo validazione automatica dei tipi, fallback sicuri in caso di file corrotti e zero conflitti con le altre componenti del sistema.

---

## 🐍 Gestione Isolata delle Dipendenze Python

I moduli Hecos possono richiedere librerie esterne complesse (come `opencv`, `pillow`, `requests`, `reportlab`, ecc.). 
HPM include un **Dependency Resolver** integrato:
- Ogni pacchetto elenca le proprie dipendenze nel file `hpkg_manifest.json` (o `hpkg_manifest.toml`).
- All'atto dell'installazione, HPM analizza i requisiti e li installa automaticamente all'interno del virtual environment dedicato di Hecos (`C:\Hecos\python_env\`), senza mai sporcare l'ambiente Python globale del computer ospitante.

---

## 🖥️ Interfaccia Web del Module Manager

È possibile accedere alla console visiva del Module Manager in due modi:
1. Cliccando sul pulsante **`MODULE MANAGER`** situato in fondo alla barra laterale sinistra della Chat.
2. Dal **Central Hub**, aprendo la card **Module Manager** nella schermata iniziale o navigando su `/hecos/config/ui#packages`.

![Hecos Package Manager](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_Package_Manager_005.png?raw=true)

L'interfaccia è suddivisa in 4 pannelli operativi principali:

### 1. Package Library (Libreria Pacchetti Installati)
- **Visualizzazione Flessibile:** Commuta istantaneamente tra vista a elenco compatto (**List View**) e vista a griglia di tessere interattive (**Wall View**).
- **Controllo di Stato On/Off:** Ogni pacchetto dispone di uno switch rapido per abilitarlo o disabilitarlo in tempo reale. Un modulo disabilitato scarica immediatamente i suoi tool dal prompt dell'IA senza dover essere disinstallato.
- **Barra di Ricerca e Filtri:** Ricerca immediata con `Ctrl+F` e filtri veloci per categoria (*PLUGINS*, *MULTIMEDIA*, *CONNETTIVITÀ*, *UTILITY*) e tipo di modulo (*Plugin*, *App*, *Widget*, *Persona*).
- **Selezione Multipla (Batch Operations):** Permette di selezionare più pacchetti contemporaneamente per disinstallazioni di gruppo veloci e pulite.
- **Verifica Aggiornamenti:** Il pulsante `Check for updates` interroga il repository per verificare la presenza di nuove release per tutti i pacchetti installati.

### 2. Installazione Drag & Drop
Al vertice della libreria pacchetti si trova l'area di rilascio rapido:
- Trascina qualsiasi file `.hpkg` o `.zip` direttamente nel riquadro per avviarne l'installazione immediata.
- **Opzioni di Sviluppo:** Toggle per consentire l'installazione di pacchetti non firmati (*Allow unsigned packages*, utile per sviluppatori che testano moduli in locale) e per saltare l'installazione delle dipendenze (*Skip dependency installation* per reinstallazioni rapide).
- **Barra di Avanzamento Unificata:** Mostra in tempo reale lo stato dell'installazione (estrazione, verifica firme crittografiche Ed25519, installazione ruote pip e registrazione nel database SQLite `packages.db`).

### 3. Core System (Moduli Fondamentali)
Permette di ispezionare i moduli integrati di basso livello del sistema (inclusi i driver audio, il router IA, la gestione memoria e l'interfaccia web), impedendone la rimozione accidentale.

### 4. Widget Layout
Consente di abilitare, disabilitare e riorganizzare i widget visuali che popolano la bacheca operativa della **Control Room**.

---

## ⌨️ Comandi Diretti (CLI / Chat HDCS)

Per gli utenti avanzati, sviluppatori o per l'automazione tramite script, HPM è completamente accessibile da terminale o direttamente nella barra di input della Chat tramite i comandi `/hpm`:

| Comando | Sintassi | Descrizione |
| :--- | :--- | :--- |
| **Lista Pacchetti** | `/hpm list` | Mostra l'elenco di tutti i moduli installati, versione e autore |
| **Ricerca Store** | `/hpm search <query>` | Cerca pacchetti disponibili nello Store remoto (es. `/hpm search weather`) |
| **Dettagli Modulo** | `/hpm info <package_id>` | Visualizza descrizione, autore, licenza e requisiti minimi di un pacchetto |
| **Installazione** | `/hpm install <package_id>` | Scarica e installa un pacchetto dallo Store ufficiale |
| **Disinstallazione** | `/hpm uninstall <package_id>` | Rimuove in modo pulito il pacchetto e i suoi file |
| **Aggiornamento** | `/hpm update <id \| all>` | Aggiorna un singolo pacchetto o tutti i moduli all'ultima versione disponibile |

---

## 🤖 Estensione Autonoma da parte dell'Agente IA

Uno degli aspetti più avveniristici di Hecos è la capacità dell'agente IA di **estendere autonomamente le proprie facoltà**:

```mermaid
flowchart TD
    User["Utente: 'Hecos, inviami una mail di riepilogo'"] --> Agent["Agente IA (Hecos Core)"]
    Agent --> Check{"Modulo 'mail' installato?"}
    Check -- No --> SearchStore["Agente esegue: /hpm search mail"]
    SearchStore --> FindPkg["Trovato pacchetto: 'mail_manager'"]
    FindPkg --> AutoInstall["Agente esegue: /hpm install mail_manager"]
    AutoInstall --> Reg["HPM installa dipendenze & registra modulo"]
    Reg --> Ready["Nuovo tool immediatamente operativo!"]
    Ready --> Execute["Agente invia la mail all'utente"]
```

1. Quando l'utente chiede all'assistente di compiere un'operazione per la quale non è attualmente presente un tool attivo, l'agente esamina le proprie capacità.
2. Grazie alla conoscenza dello Store remoto (`https://hecos-project.github.io/store/index.json`), l'IA può autonomamente cercare il modulo mancante tramite `/hpm search <parola_chiave>`.
3. L'agente può notificare l'utente oppure richiedere l'installazione tramite `/hpm install <id>`, attivando il nuovo strumento e portando a termine il compito richiesto in totale trasparenza.

