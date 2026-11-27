[[ 🇬🇧 English | 00_introduction_en ]] | [[ 🇮🇹 Italiano | 00_introduction_it ]] | [[ 🇪🇸 Español | 00_introduction_es ]]

---

# 🪐 1. Benvenuti in Hecos

*Si pronuncia **Haicos** · IPA: `/ˈhaɪ.kos/` (ha‑i‑cos)*

**The Native Modular AI Operating Layer — Privacy · Speed · Simplicity**
*Hecos vive sul tuo computer. I tuoi ricordi, i tuoi dati, la tua privacy restano sul tuo computer.*

> 💡 Hecos è il tuo compagno quotidiano. Puoi parlargli di quello che vuoi; può controllare il tuo computer, inviare messaggi e, grazie alla sua funzione nativa di cambio personalità, può fare da maggiordomo, da amico o persino da partner virtuale. Hai bisogno che funzioni senza l'IA? Nessun problema — Hecos esegue potenti flussi di automazione, risponde ai comandi diretti e gestisce il tuo calendario, i promemoria, le piattaforme di messaggistica, gli account email e le liste in completa autonomia.

🛠️ **Sotto il cofano (Per sviluppatori e utenti avanzati):** Hecos si è evoluto in una piattaforma modulare distribuita a tutti gli effetti. L'ecosistema presenta un'architettura **Client-Server disaccoppiata** composta da un Core CLI headless (il server backend) e un'interfaccia WebUI avanzata (il client). Il sistema sincronizza una vista Chat interattiva, una **Control Room** in tempo reale alimentata da widget di telemetria live e **Hecos Flows**—un motore di automazione visiva che esegue flussi di lavoro con o senza il carico computazionale degli LLM.

Le utilità infrastrutturali includono un pannello di configurazione unificato (**Central Hub**), un file manager remoto sicuro, un sistema di routing proxy integrato, **Comandi Diretti** granulari, pipeline vocali dinamiche con VAD e un motore di backup centralizzato. Le estensioni sono gestite nativamente tramite l'**Hecos Package Manager (HPM)**, prelevando componenti `.hpkg` indipendenti direttamente dal nuovo **Hecos Store** integrato.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main//Urania_9800_Logo.png?raw=true)

## 👤 Cos'è Hecos?
Molto più di un semplice chatbot, Hecos è un **Layer Agentico** per il tuo computer. Seguendo il paradigma "LLM come CPU" (LLM-as-CPU), Hecos agisce come l'orchestratore principale, gestendo la memoria, strumenti specializzati e profili cognitivi per assisterti in flussi di lavoro complessi—dalla gestione avanzata dei file all'esecuzione di codice locale.

## 🧠 Architettura Core: Modulare ed Estensibile
Il cuore di Hecos risiede nella sua **Modularità**. Ogni funzione—che sia un motore di Visione specializzato, un motore di ricerca Web o uno strumento personalizzato—è un componente collegabile. Questo permette a Hecos di crescere e adattarsi al panorama dell'IA in rapida evoluzione senza vincoli legacy.

Le estensioni, le app e le patch sono pacchettizzate in pacchetti `.hpkg` indipendenti distribuiti attraverso l'ecosistema.

## 🗣️ Interazione Multi-Modale e Contesto
Hecos colma il divario tra uomo e macchina attraverso interfacce ad alta fedeltà e una gestione nativa del contesto:
- **Pipeline Vocale Neurale**: Utilizzando il "Push-to-Talk" a bassa latenza e TTS/VAD avanzati, puoi utilizzare il sistema interamente tramite la voce.
- **Personas Cognitive**: Hecos può scambiare la sua "Persona" o profilo cognitivo all'istante, adattando il suo tono, la sua base di conoscenza e i permessi di accesso agli strumenti.
- **Multimodal Action Plans**: Motore di pianificazione Architect-first (`Plan First` / `/plan`) e tracciamento progressivo per sviluppo codice, shooting fotografici e storyboard sequenziali (`IMAGE_GEN`), viaggi, ricerche e workflow — con revisione interattiva, esecuzione step-by-step, finestra Pop-out multi-monitor, salvataggio automatico Markdown e ripresa automatica (vedi [[📋 30. Multimodal Action Plans|29_action_plans_it]]).
- **Memoria Semantica RAG**: Un caveau avanzato di memoria semantica basato su vettori che consente al sistema di memorizzare, richiamare e contestualizzare le interazioni in modo sicuro e permanente.

## 🖥️ Due Facce della Stessa Medaglia: Console e WebUI
Hecos è un sistema moderno che offre due modi per interagire:
1. **Hecos Console (Il Cuore)**: Questa è la finestra di comando che vedi quando avvii il programma. È dove il sistema "pensa", esegue i controlli di sicurezza e ti permette di gestire tutto rapidamente usando la tastiera.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main///Hecos_Core_001_1.png?raw=true)

2. **WebUI (Il Volto)**: Questa è l'interfaccia moderna che apri nel tuo browser. Qui puoi chattare visivamente, inviare immagini e configurare ogni dettaglio con una semplice e intuitiva interfaccia grafica.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main////001_HecosPortal_001.png?raw=true)

3. **Hecos Tray (Il Telecomando) - Novità!**: Hecos può funzionare tranquillamente solo con la Console e la WebUI, ma la **Tray** è diventata quasi indispensabile per avere il pieno controllo del sistema.
È un'icona leggerissima che risiede in basso a destra, accanto all'orologio del tuo computer.
Facendo doppio clic sull'icona della Tray, si aprirà la fantastica **Tray Dashboard**, un pannello di controllo ultra-veloce (si apre in meno di un secondo) che ti permette di:
- Verificare se Hecos è acceso o spento (e accenderlo con un clic)
- **Aggiornare e gestire il Core** direttamente dalla scheda Updates (mentre per la prima installazione da zero il metodo più semplice è l'**Installer Grafico Ufficiale** `INSTALL_HECOS_WINDOWS.bat` / `INSTALL_HECOS_LINUX.sh`, che installa Core e Tray insieme in un clic!)
- Leggere i **Log in tempo reale** senza dover aprire la WebUI
- Vedere i **Processi** di Hecos attivi in background
- Avviare rapidamente il Browser o accedere da Mobile

Pensa alla Tray come a un "telecomando universale": Hecos è la vera e propria "intelligenza" nel motore (Core), mentre la Tray è lo strumentino che tieni sempre a portata di mano per gestirlo comodamente!

![Hecos Tray](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_Tray_Dashboard_31.png?raw=true)

## 🏛️ I Cinque Pilastri della WebUI
La WebUI di Hecos è elegantemente suddivisa in cinque aree principali, ciascuna con uno scopo specifico:
- **La Chat** — L'interfaccia conversazionale principale dove parli con Hecos, invii immagini e lanci comandi.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main///003_HecosChat_001.png?raw=true)

- **Central Hub** — Il centro di configurazione e gestione. Installa pacchetti, preleva estensioni ufficiali dall'**Hecos Store**, regola le impostazioni e gestisci gli utenti.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main////008_HecosCentralHub_002.png?raw=true)

- **Control Room** — Una dashboard live in cui i widget interattivi vengono eseguiti fianco a fianco per fornire telemetria in tempo reale, monitoraggio del sistema, visione hardware e informazioni sul calendario all'utente.

![Hecos - Control Room ](https://github.com/Hecos-Project/Hecos-Assets/blob/main////005_HecosChat_Direct_ControlRoom_integrata.png?raw=true)

- **Flows** — Il builder visuale di automazioni. Crea routine, cicli e automazioni complesse concatenando nodi funzionali tra loro, con esecuzione con o senza l'ausilio dell'IA.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main////012_Hecos_Flows_003.png?raw=true)

- **Hecos Drive** — Il file explorer remoto, gestore e editor di codice integrato, condiviso simmetricamente tra te e l'IA.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main////016_Hecos_Drive_FileManager_002.png?raw=true)

## 📦 Architettura Modulare & L'Ecosistema dello Store

Mentre i servizi essenziali di base come l'**Hecos Proxy** (per il routing locale sicuro e l'isolamento di rete dei moduli) e il **Presenter** (briefing vocali in tempo reale, commento eventi e logging) rimangono nativamente integrati nel motore Core, Hecos è progettato attorno a un ecosistema infinitamente estendibile gestito dall'**Hecos Package Manager (HPM)**.

La quasi totalità delle capacità della piattaforma è distribuita sotto forma di pacchetti autonomi e isolati in formato `.hpkg`:
- **Automazione PC & Browser**: Integrazione profonda con il sistema operativo, controllo finestre e flussi di automazione web.
- **Net Search**: Motore autonomo di ricerca e recupero file senza censure su clear e dark web.
- **Comunicazione**: Ponti Messenger multi-network e orchestrazione della posta elettronica.
- **Produttività & Ufficio**: Liste dinamiche, Promemoria, Calendario, Document Reader e suite Document Maker.
- **Strumenti di Sistema**: Backup centralizzato con un clic, utility SysNet e widget di telemetria per la Control Room.
- **Intelligenza & Training**: Playbook interattivi (simulazioni guidate, personal coach, roleplay) e preset Soul personalizzati.

👉 **Esplora & Aggiorna:** Per scoprire nuovi moduli, temi, estensioni e aggiornamenti ufficiali, consulta l'**[Hecos Store](https://hecos-project.github.io/store/)** direttamente dalla WebUI o tramite il catalogo online.

## 🔒 Privacy e Intelligenza Locale
A differenza di molti assistenti popolari, Hecos mette la tua privacy al primo posto. Molte delle sue funzionalità sono progettate per essere eseguite direttamente sul tuo computer (**localmente** tramite strumenti come Ollama o KoboldCpp). Questo significa che i tuoi dati, i tuoi caveau di memoria semantica e le tue conversazioni rimangono con te, senza viaggiare necessariamente su Internet.

---
*Pronto? Inizia esplorando il capitolo successivo per muovere i tuoi primi passi con Hecos!*
