[[ 🇬🇧 English | 27_hpm_store_en ]] | [[ 🇮🇹 Italiano | 27_hpm_store_it ]] | [[ 🇪🇸 Español | 27_hpm_store_es ]]

---

# 🛒 28. HPM Store & Ecosistema Modulare

L'**HPM Store** è il catalogo centrale ufficiale da cui attingere per trasformare Hecos nel compagno cibernetico su misura per qualsiasi esigenza.

Lungi dall'offrire una manciata di strumenti preimpostati, lo Store mette a disposizione un catalogo in costante espansione di pacchetti certificati, capaci di dotare l'IA di abilità che spaziano dall'automazione industriale alla produzione multimediale, dall'organizzazione personale alla gestione di reti e dispositivi smart.

---

## 🌐 Il Catalogo Ufficiale dello Store

Lo Store remoto ufficiale di Hecos è ospitato all'indirizzo pubblico e sicuro:
```text
https://hecos-project.github.io/store/index.json
```
Ogni volta che apri la scheda **Store** nella WebUI o digiti `/hpm search` nella chat, Hecos interroga questo indice crittografato per recuperare l'elenco aggiornato dei moduli compatibili, le relative descrizioni, gli autori, le dimensioni e le dipendenze richieste.

---

## 🧩 La Mappa dell'Ecosistema: Categorie di Pacchetti

L'ecosistema di Hecos comprende un'ampia varietà di categorie modulari pensate per coprire ogni scenario applicativo:

### 1. Produttività & Organizzazione Personale
- **`drive` (Hecos Drive):** Un vero e proprio file manager locale sicuro integrato nell'ecosistema, con upload, anteprime, condivisione e cartelle protette.
- **`lists` (Gestione Liste & Note):** Applicazione autonoma e widget di Control Room per creare liste della spesa, to-do list e appunti con date di creazione e completamento tracciate.
- **`calendar` (Calendario Intelligente):** Pianificatore di appuntamenti con interpretazione naturale del linguaggio ("Hecos, fissa una riunione domani alle 15:00") e avvisi integrati.
- **`document_maker`:** Generatore di documenti formattati, fogli di calcolo e report professionali in formato PDF e HTML generati direttamente dall'agente.
- **`reminders`:** Pianificatore avanzato di promemoria a breve e lungo termine con notifiche di sistema attive.

### 2. Multimedia, Immagini & Sintesi Vocale
- **`image_gen` (Generazione Immagini):** Generatore di immagini ad altissima risoluzione basato su modelli all'avanguardia (Flux, Stable Diffusion, ComfyUI, DALL-E) integrato direttamente nella chat e nella Control Room.
- **`presenter` (Hecos Presenter):** Sala di regia vocale per podcast, presentazioni e audiolibri con doppiaggio sintetico multivoce sincronizzato.
- **`music_player` / Media Engine:** Riproduttore audio e video ad alta fedeltà con supporto VLC a 64 bit e fallback integrato.

### 3. Connettività, Web & Comunicazione
- **`net_search` (Ricerca Web in Tempo Reale):** Modulo reattivo che consente ad Hecos di interrogare internet in tempo reale per consultare notizie dell'ultima ora, meteo e documentazione tecnica.
- **`messenger` / Telegram Bot:** Bridge bidirezionale per conversare con la propria istanza di Hecos direttamente tramite chat di Telegram ovunque ci si trovi.
- **`webhooks`:** Ricezione e invio di eventi HTTP per integrare Hecos con servizi esterni (es. Home Assistant, GitHub, webhook aziendali).

### 4. Automazione di Sistema & Robotica
- **`flows` (Automazioni Visive):** Ambiente di programmazione visuale basato su nodi (stile Node-RED/ComfyUI) per orchestrare pipeline logiche tra sensori, modelli IA e azioni del PC.
- **`os_automation`:** Strumento per automatizzare il controllo di mouse, tastiera e finestre del sistema operativo.
- **`browser_automation`:** Navigatore headless per interagire con portali web, compilare form ed estrarre dati complessi.

### 5. Intelligenza Aggiuntiva & Integrazioni IA
- **`mcp_tools` (Model Context Protocol):** Hub universale per connettere qualsiasi server MCP esterno ad Hecos.
- **`vision_tools`:** Capacità di ispezione visiva avanzata, analisi di screenshot in tempo reale e OCR documentale multilingua.

### 6. Anime (Souls), Personalità e Temi
- Pacchetti di personalità installabili con un clic, completi di avatar, prompt di sistema ottimizzati, voce neurale associata e tratti caratteriali dedicati.
- Temi estetici per rinnovare completamente la palette cromatica e lo stile visuale della WebUI di Hecos.

---

## 🖱️ Esplorazione e Installazione One-Click nello Store

Nel **Module Manager** (sezione **Store**):
1. **Navigazione Visuale:** I pacchetti sono presentati con schede arricchite da icone, versioni, categoria e una sintetica spiegazione delle loro capacità.
2. **Installazione in un Clic:** Cliccando sul pulsante **`Installa`**, HPM si occupa di tutto:
   - Scarica l'archivio `.hpkg` verificando la firma digitale Ed25519 per garantire l'assoluta integrità e sicurezza del codice.
   - Installa in background le dipendenze Python necessarie.
   - Monta dinamicamente le rotte API, gli strumenti per l'agente e il **pannello di configurazione nel Central Hub**.
3. **Dettagli Approfonditi:** Il pulsante informativo consente di leggere il `README.md` completo del pacchetto, la lista degli strumenti esposti per il Function Calling e i requisiti di sistema prima di procedere.

---

## 🏢 Repository Personalizzati (Module Manager Settings)

Hecos non ti vincola al repository ufficiale. Aziende, programmatori e utenti avanzati possono configurare repository privati o locali:

1. Nel **Module Manager**, clicca sull'icona dell'ingranaggio in alto a destra (**Module Manager Settings**).
2. Nella sezione **Package Repositories**, puoi aggiungere URL a server HTTP/HTTPS personalizzati o percorsi di rete locali:
   ```text
   Official = https://hecos-project.github.io/store/index.json
   Aziendale = https://packages.miazienda.internal/repo.json
   Locale = C:\MieiPacchetti\local_index.json
   ```
3. I repository configurati appariranno immediatamente nel selettore dello Store, consentendo di distribuire pacchetti proprietari o personalizzati all'interno della propria rete locale senza alcuna dipendenza da internet.

