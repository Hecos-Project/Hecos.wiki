[[ 🇬🇧 English | 11_direct_commands_en ]] | [[ 🇮🇹 Italiano | 11_direct_commands_it ]] | [[ 🇪🇸 Español | 11_direct_commands_es ]]

---

# ⌨️ 12. Comandi Diretti (HDCS)

Immagina di avere una **bacchetta magica** che ti permette di dare ordini precisi ad Hecos senza dover fare lunghi discorsi con l'Intelligenza Artificiale. Questa bacchetta magica si chiama **HDCS (Hecos Direct Command System)**, o più semplicemente: i **Comandi Diretti**.

Normalmente, quando scrivi ad Hecos, l'AI deve leggere il tuo messaggio, pensare a cosa vuoi fare, scegliere lo strumento giusto e poi eseguirlo. A volte, però, tu sai *esattamente* cosa vuoi fare e vuoi che accada **subito**, in un batter d'occhio!

Ecco a cosa servono i comandi diretti. Iniziano tutti con una barra `/` (lo *slash*) e dicono al sistema di eseguire immediatamente un'azione, saltando completamente il "cervello" dell'AI.

![Hecos - Direct Comands](https://github.com/Hecos-Project/Hecos-Assets/blob/main///004_HecosChat_Direct_Commands.png?raw=true)


---

## 🎩 Come si usano nella Chat

Usare i comandi diretti nella chat è facilissimo, proprio come usare le emoji su WhatsApp!

1. Clicca sulla barra della chat dove di solito scrivi i tuoi messaggi.
2. Digita il carattere **`/`** (la barra obliqua).
3. **Magia!** Apparirà un menu a tendina proprio sopra la casella di testo.
4. Questo menu contiene *tutti* i comandi disponibili nel sistema, sia quelli predefiniti (friendly) che quelli auto-generati dai plugin.
5. Puoi scorrere la lista con il mouse o con le frecce della tastiera, oppure puoi continuare a scrivere per filtrare la lista. Ad esempio, se scrivi `/meteo`, vedrai apparire il comando del meteo.
6. Premi **Tab** o clicca con il mouse sul comando per sceglierlo.
7. Se il comando ha bisogno di informazioni aggiuntive (come la città per il meteo), ti lascerà uno spazio. Scrivi ad esempio `/meteo Roma` e premi **Invio**. Fatto!

---

## 🔍 La "Spotlight": I comandi sempre a portata di mano

E se non ti trovi nella chat? Magari stai guardando la pagina dei plugin o stai leggendo un'altra schermata. Non preoccuparti! Puoi usare i comandi diretti *ovunque* ti trovi grazie alla **Spotlight**.

La Spotlight è una speciale barra di ricerca fluttuante. Per evocarla:
1. Premi la combinazione segreta sulla tastiera: **`Ctrl + Alt + Spazio`** (premi Control, Alt e la barra spaziatrice insieme).
2. Lo schermo si scurirà leggermente e apparirà una barra di ricerca al centro.
3. Scrivi quello che stai cercando (es. `img` o `meteo` o `calendar`).
4. Seleziona il comando con le freccette e premi **Invio**. 
5. Hecos eseguirà l'azione istantaneamente in sottofondo e ti mostrerà un messaggino di conferma!

---

## 🎤 Comandi Vocali (Dettatura & Wake Word)

Puoi lanciare i comandi diretti anche usando la **Wake Word** o da satellite remoto: di’ la tua wake word seguita da **"slash"**, **"barra"** o **`/`** (es. *"haicos slash status"*, *"ecos slash mute"*, *"aicos barra unmute"*). Hecos toglie automaticamente la wake word ed esegue il vero comando diretto HDCS `/status`, `/mute` o `/unmute`.

> **Da non confondere con i Voice Aliases:** Le scorciatoie vocali istantanee zero-LLM (es. `"haicos check"` → *"Operativo."*) con canali stile Proactive e chime `.wav` hanno il loro capitolo dedicato in **[[🎧 Capitolo 33: Audio, Satelliti e Voice Aliases|32_audio_voice_aliases_it]]**.

Puoi lanciare i comandi diretti anche semplicemente **parlando**! Se utilizzi la funzione di dettatura vocale, il sistema è in grado di capire quando vuoi eseguire un comando invece di inviare un normale messaggio di testo.

Per attivarlo, ti basta iniziare la frase (come primissima parola) con uno dei seguenti "trigger" vocali:
* **"Comando"** (es. *"Comando meteo Roma"*)
* **"Command"** (es. *"Command clear"*)
* **"Slash"** (es. *"Slash help"*)

Il sistema intercetterà automaticamente la parola chiave, la trasformerà nel simbolo `/` e invierà l'istruzione direttamente al motore dei comandi! È estremamente comodo se non hai le mani libere sulla tastiera.

---

## 🧩 Usare i Comandi Diretti in "Flows" (Flussi)

Flows è il posto dove crei routine automatiche (i "Flussi") unendo tanti nodi come se fossero mattoncini Lego. 
A volte, potresti voler usare un comando diretto dentro un Flusso, per far sì che un'azione venga eseguita in modo precisissimo senza interpellare l'AI.

Per farlo, ti basta usare un nodo speciale:
1. Nel menu a sinistra di Flows, apri la categoria **SYSTEM** o **EXECUTOR**.
2. Trova il mattoncino chiamato **`execute_slash_command`** e trascinalo nel tuo schermo.
3. Questo nodo ha un campo di testo chiamato `command`. Lì dentro devi scriverci il comando che vuoi eseguire!
4. **Il trucco del prestigiatore:** Se fai clic sulla casella di testo del nodo e digiti `/`, si aprirà la tendina dell'autocompletamento proprio come nella chat! Seleziona il comando, e verrà scritto per te.
5. In alternativa, puoi sempre premere `Ctrl + Alt + Spazio` per cercare il comando. Se sei dentro la casella di testo del nodo, premendo Invio il comando non verrà eseguito subito, ma verrà **incollato** magicamente nel nodo, pronto per essere salvato!

---

## 📖 Catalogo Completo dei Comandi Diretti

Ecco l'elenco completo di tutti i comandi diretti integrati in Hecos, divisi per categoria. Ciascun comando include la descrizione, i suoi sinonimi (alias) ed esempi pratici d'uso.

---

### 1. Comandi di Sistema (Categoria CORE)

Questi sono i comandi fondamentali per gestire l'applicazione Hecos, la chat, i documenti generati e le configurazioni di sistema.

| Comando Base | Alias Alternativi | Descrizione |
| :--- | :--- | :--- |
| `/help` | `/?`, `/comandi` | Mostra l'elenco di tutti i comandi slash e le funzionalità attive nel sistema. |
| `/status` | `/info` | Mostra lo stato del sistema (modello AI in uso, plugin caricati, utilizzo RAM e versione). |
| `/clear` | `/pulisci`, `/reset` | Cancella l'intera cronologia della conversazione corrente della chat per liberare memoria. |
| `/config get` | | Legge un valore di configurazione interno usando la notazione a punti (es. `categoria.chiave`). |
| `/config set` | | Imposta temporaneamente in memoria RAM un valore di configurazione. |
| `/reload` | `/reload_commands` | Forza il ricaricamento del registro di tutti i comandi (utile dopo l'aggiunta di nuovi plugin). |
| `/diagnostics` | `/diag`, `/diagnosi` | Esegue un checkup completo del sistema (CPU, RAM, GPU VRAM, storage, backend e plugin) generando un report Markdown. |
| `/show` | `/file`, `/anteprima` | Mostra l'anteprima interattiva di un file locale in chat (con pulsante Visual Editor per file HTML). |
| `/docs` | `/documenti`, `/docs_list` | Elenca tutti i documenti generati in `media/documents` con link cliccabili, peso e conteggio immagini. |
| `/info` | `/module info`, `/pkg info` | Mostra la capability card dettagliata per un modulo o pacchetto installato. |
| `/copyright` | `/author`, `/credits` | Mostra le informazioni su autore, licenza e copyright di Hecos. |

#### Esempi pratici:
* **`/help`**
  1. `/help` (mostra l'elenco generale dei comandi)
  2. `/?` (mostra l'elenco rapido)
  3. `/comandi` (mostra l'elenco in italiano)
* **`/status`**
  1. `/status` (visualizza il modello AI attivo e le risorse usate)
  2. `/info` (mostra la versione di Hecos in esecuzione)
  3. `/status` (utile per verificare se il backend Ollama/Kobold è online)
* **`/clear`**
  1. `/clear` (svuota la chat corrente)
  2. `/pulisci` (riazzera il contesto della conversazione)
  3. `/reset` (inizia una conversazione da zero)
* **`/config get`**
  1. `/config get ai.model` (mostra il modello AI configurato)
  2. `/config get reminder.reminder_mode` (mostra come vengono riprodotti i promemoria)
  3. `/config get system.theme` (mostra il tema dell'interfaccia)
* **`/config set`**
  1. `/config set ai.model masska129/gemma-4-abliterated:12b-qat` (imposta temporaneamente il modello)
  2. `/config set reminder.max_reminders 30` (limita i promemoria massimi attivi a 30)
  3. `/config set system.theme dark` (cambia il tema dell'interfaccia in scuro)
* **`/reload`**
  1. `/reload` (ricarica tutti i comandi registrati)
  2. `/reload_commands` (aggiorna la lista dell'autocompletamento)
  3. `/reload` (da usare se un nuovo plugin non viene visualizzato)
* **`/diagnostics`**
  1. `/diagnostics` (avvia la scansione e stampa il report completo dello stato dell'host)
  2. `/diag` (scorciatoia rapida per la diagnostica)
* **`/show`**
  1. `/show C:\Hecos\hecos\media\documents\report.html` (apre l'anteprima del documento specificato)
  2. `/show mio_documento.html` (cerca automaticamente il file in `media/documents`)
* **`/docs`**
  1. `/docs` (elenca tutti i documenti disponibili con link per aprirli)
  2. `/docs rivista` (filtra i file che contengono la parola "rivista")

---

### 2. Comandi di Controllo Payload e Token (Categoria PAYLOAD)

Questi comandi consentono di **ispezionare e controllare al volo la composizione del payload** inviato al modello LLM. Poiché il catalogo plugin genera schemi JSON delle funzioni fino a **~85.000 caratteri (~25.000 token)**, questi toggle permettono di azzerare la latenza, ottimizzare la VRAM e testare modelli locali con risposte istantanee.

| Comando Base | Alias Alternativi | Descrizione |
| :--- | :--- | :--- |
| `/payload` | `/context`, `/tokens` | Mostra una card riassuntiva con lo stato dei toggle di sessione e il conteggio caratteri/token dell'ultimo invio all'LLM. |
| `/tools` | `/tools on`, `/tools off`, `/tools_toggle`, `/fc` | Attiva o disattiva l'invio degli schemi JSON dei tool (Function Calling) al modello. |
| `/notools` | `/notool`, `/disable_tools` | Disattiva immediatamente i tool JSON, liberando ~25.000 token per la massima velocità di inferenza. |
| `/sendtools` | `/enable_tools` | Riattiva l'invio degli schemi JSON dei tool quando si desidera che l'AI utilizzi strumenti o ricerche. |
| `/nosoul` | `/raw`, `/pure_llm` | Disattiva le direttive di personalità e carattere (modalità Pure LLM: risposte asettiche, logiche e zero-shot). |
| `/memory` | `/memory on`, `/memory off`, `/memoria` | Attiva o disattiva l'inclusione della cronologia conversazione e dei richiami del vault di memoria nel prompt. |
| `/nomemory` | `/nomem` | Disattiva la memoria e la cronologia pregressa per eseguire interrogazioni isolate a turno singolo. |

#### Esempi pratici:
* **`/payload`**
  1. `/payload` (mostra quanti caratteri e token sono stati inviati nell'ultimo turno di chat)
  2. `/context` (ispeziona lo stato attivo dei toggle Tools, Soul e Memory)
  3. `/tokens` (verifica la stima dei token consumati dal prompt)
* **`/tools` / `/notools` / `/sendtools`**
  1. `/notools` (disattiva subito tutti i tool: il modello risponde in frazioni di secondo senza sovraccarico)
  2. `/tools off` (stessa funzione di `/notools`)
  3. `/tools on` oppure `/sendtools` (riabilita l'esecuzione di tool, ricerche SearXNG o modifiche file)
* **`/nosoul` (e `/soul on`)**
  1. `/nosoul` (disattiva il tono della persona attiva: l'LLM risponderà in modo puramente logico e neutrale)
  2. `/raw` (attiva la modalità Pure LLM senza prefissi animici)
  3. `/soul on` (riattiva il carattere e le istruzioni di stile della personalità attiva)
* **`/memory` / `/nomemory`**
  1. `/nomemory` (elimina lo storico precedente dal prompt inviato all'LLM: ottimo per cambiare argomento all'istante)
  2. `/memory off` (risposte zero-shot pure senza richiami della memoria a lungo termine)
  3. `/memory on` (riattiva la continuità contestuale della conversazione)

---

### 2b. Comandi Multimodal Action Plans (`/plan` & `/code`)

Orchestra Blueprint strutturati e sequenze multi-step (codice, storyboard fotografici, viaggi, workflow) direttamente dalla chat (vedi [[📋 30. Multimodal Action Plans & Progression|29_action_plans_it]]):

| Comando Base | Alias Alternativi | Descrizione |
| :--- | :--- | :--- |
| `/plan <richiesta>` | `/piano <richiesta>` | Genera un **Blueprint Markdown strutturato** in modalità Architetto senza eseguire ancora gli step. |
| `/plan revise <note>` | `/piano revise <note>` | Revisiona in-place il piano attivo aggiornando versione (`v2`, `v3`...) e checklist. |
| `/plan show` | `/plan status`, `/plan list`, `/plan clear`, `/plan approve` | Mostra stato e step (`show`/`status`), annulla (`clear`/`cancel`), approva (`approve`) o ispeziona la modalità (`mode`). |
| `/code [task]` | `/coder`, `/sviluppa` | Avvia l'esecuzione del piano approvato con il preset Coder (o avvia un flusso Coder diretto). |

#### Esempi pratici:
* **`/plan progetta uno shooting fotografico di 6 scatti in castello gotico`** (crea Blueprint + Checklist in attesa di avvio)
* **`/plan revise aggiungi luce naturale calda allo scatto 3`** (aggiorna il piano attivo alla revisione successiva)
* **`/plan show`** (mostra stato ed avanzamento del piano attivo)
* **`/code`** (esegue il piano software approvato step-by-step)

---

### 3. Comandi Audio e Sintesi Vocale (Categoria AUDIO)

Comandi dedicati al motore audio e alla sintesi vocale text-to-speech.

| Comando Base | Alias Alternativi | Descrizione |
| :--- | :--- | :--- |
| `/speak` | `/tts`, `/say`, `/parla`, `/voce` | Sintesi vocale diretta bypassando l'LLM (riproduce immediatamente il testo specificato con la voce attiva). |
| `/voice` | `/audio` | Accende, spegne, commuta o controlla la Voce Globale (`F6`): `/voice [on\|off\|toggle\|status]`. |
| `/mute` | `/silenzio` | Disattiva subito la Voce Globale (`F6`) fermando eventuale TTS/Proactive in corso. |
| `/unmute` | `/smuta` | Riattiva subito la Voce Globale (`F6`). |

#### Esempi pratici:
* **`/speak`**
  1. `/speak Ciao Tony, tutti i sistemi di bordo sono operativi!` (sintetizza l'audio con il motore TTS attivo)
  2. `/tts Hello world, testing audio synthesis pipeline` (test rapido della pronuncia in inglese)
  3. `/parla Attenzione, temperatura della GPU nei limiti ottimali` (annuncio audio istantaneo)

---

### 4. Comandi del Gestore Pacchetti (Categoria HPM)

Comandi modellati su standard come `npm` o `pip` per gestire l'ecosistema di pacchetti e moduli Hecos.

| Comando Base | Alias Alternativi | Descrizione |
| :--- | :--- | :--- |
| `/hpm list` | | Elenca tutti i pacchetti installati nel sistema con versione e autore. |
| `/hpm info <id>` | | Mostra la scheda dettagliata di un pacchetto (versione, autore, strumenti esposti). |
| `/hpm search <testo>` | | Cerca pacchetti disponibili all'interno del catalogo remoto Hecos Store. |
| `/hpm install <id>` | | Scarica e installa un pacchetto dallo Store ufficiale. |
| `/hpm uninstall <id>` | | Disinstalla in sicurezza un pacchetto rimuovendone i moduli. |
| `/hpm update <id\|all>` | | Aggiorna un pacchetto (oppure tutti con `all`) all'ultima versione disponibile. |

#### Esempi pratici:
* **`/hpm list`**
  1. `/hpm list` (mostra la tabella dei pacchetti installati)
* **`/hpm search`**
  1. `/hpm search vision` (cerca pacchetti correlati all'analisi visiva)
  2. `/hpm search weather` (cerca estensioni meteo)
* **`/hpm install` / `/hpm update`**
  1. `/hpm install net_search` (installa il modulo di ricerca web)
  2. `/hpm update all` (aggiorna tutti i pacchetti all'ultima release)
  3. `/hpm info calendar` (mostra i dettagli del modulo calendario)

---

### 4b. Comandi Diretti Autocoscienza Ecosistema, Pacchetti & Estensioni (`AWARENESS`)

Comandi diretti multi-repository con ricerca per capacità e installazione/attivazione a caldo (**Hot-Swap**): funzionano sia digitati in chat/Spotlight sia emessi autonomamente dai modelli locali (vedi [[🧭 31. Autocoscienza Pacchetti & Estensioni|30_ecosystem_awareness_it]]).

| Comando Base | Alias Alternativi | Descrizione |
| :--- | :--- | :--- |
| `/store [stato] [repo] [tipo]` | `/ecosystem`, `/pacchetti`, `/packages` | Elenca pacchetti installati, attivi, disattivati (`disabled`), disponibili (`available`) e aggiornamenti (`updates`) su tutti i repository configurati. |
| `/find_pkg <query>` | `/store_search`, `/cerca_pacchetto`, `/capability` | Cerca per capacità o parola chiave tra estensioni locali disattivate e tutti i repository Store. |
| `/pkg_info <package_id>` | `/store_info`, `/info_pacchetto` | Mostra scheda dettagliata, tool esposti, comandi slash e stato del pacchetto indicato. |
| `/pkg_install <package_id>` *(Admin)* | `/acquire_pkg`, `/installa_pacchetto`, `/pkg_enable` | Installa dallo Store o riattiva un pacchetto locale disattivato con hot-reload immediato nello stesso turno. |
| `/store_sync` | `/repo_sync`, `/aggiorna_store` | Forza la sincronizzazione dei cataloghi su tutti i repository HPM configurati. |

#### Esempi pratici:
* `/store available` — mostra i pacchetti pronti per l'installazione.
* `/find_pkg meteo` — individua il pacchetto `weather_pro` e indica se è attivo, disabilitato o disponibile nello Store.
* `/pkg_info mail` — apre i dettagli del pacchetto email.
* `/pkg_install weather_pro` — installa o abilita a caldo `weather_pro`.
* `/store_sync` — aggiorna le cache di tutti i repository.

---

### 5. Comandi dei Flussi (Categoria FLOWS)

Questi comandi consentono di visualizzare, avviare e monitorare i flussi di automazione creati nella sezione **Flows**.

| Comando Base | Alias Alternativi | Descrizione |
| :--- | :--- | :--- |
| `/flow list` | `/flows`, `/flow ls` | Elenca tutti i flussi disponibili salvati nel workspace (`workspace/flows/`). |
| `/flow run` | `/flow exec` | Esegue immediatamente un flusso specifico cercandolo per nome. |
| `/flow trigger` | `/trigger` | Attiva manualmente il trigger di un flusso specifico (funziona esattamente come run). |
| `/flow status` | `/flow log` | Mostra l'ultimo log di esecuzione (il risultato dell'avvio) di un determinato flusso. |

#### Esempi pratici:
* **`/flow list`**
  1. `/flow list` (mostra la lista con trigger e stato attivo/disattivo)
  2. `/flows` (elenco rapido dei file YAML)
  3. `/flow ls` (mostra l'elenco sintetico)
* **`/flow run`**
  1. `/flow run morning_routine` (avvia la routine mattutina programmata)
  2. `/flow run check_weather_alert` (avvia il controllo meteo pianificato)
  3. `/flow exec spegni_tutto` (esegue il flusso di spegnimento dei dispositivi)
* **`/flow status`**
  1. `/flow status morning_routine` (mostra se l'esecuzione della routine è andata a buon fine)
  2. `/flow log check_weather_alert` (mostra i dettagli di debug dell'ultimo controllo meteo)
  3. `/flow status backup_dati` (legge il log del flusso di backup)

---

### 6. Comandi dei Plugin (Categoria PLUGINS)

Questi comandi sono esposti dai vari moduli aggiuntivi abilitati all'interno di Hecos.

| Comando Base | Alias Alternativi | Descrizione |
| :--- | :--- | :--- |
| `/soul` | `/persona`, `/personality` | Cambia al volo la personalità attiva di Hecos (es. `/soul Motoko`) oppure ne gestisce lo stato (`/soul on` / `/soul off`). |
| `/souls` | `/personas` | Elenca tutte le anime/personalità installate nel sistema. |
| `/calendar` | `/calendario`, `/appuntamenti` | Mostra i prossimi eventi salvati sul calendario di Hecos. |
| `/img` | `/image`, `/photo`, `/foto` | Genera un'immagine tramite l'AI partendo da una descrizione testuale. |
| `/list` | `/lists`, `/liste` | Mostra tutte le liste attive salvate (Spesa, Da fare, ecc.). |
| `/lista` | | Mostra tutti gli elementi all'interno di una lista specifica. |
| `/list add` | `/lista aggiungi` | Aggiunge un elemento a una lista (la crea automaticamente se non esiste). |
| `/list done` | `/lista spunta` | Segna un elemento come completato (spuntato) in una lista. |
| `/reminder` | `/ricorda`, `/promemoria` | Imposta un promemoria con data/ora in linguaggio naturale. |
| `/reminders` | `/promemoria list` | Elenca tutti i promemoria attivi con i relativi identificativi ID. |
| `/meteo` | `/weather`, `/tempo` | Mostra le condizioni meteo attuali o le previsioni per una città. |

#### Esempi pratici:
* **`/soul`**
  1. `/soul Motoko` (passa alla personalità "Motoko")
  2. `/persona 2` (passa alla seconda personalità della lista)
  3. `/soul off` (disattiva la personalità in favore della modalità Pure LLM)
* **`/calendar`**
  1. `/calendar` (mostra l'agenda dei prossimi giorni)
  2. `/calendario` (visualizza i prossimi appuntamenti)
  3. `/appuntamenti` (elenca gli impegni odierni)
* **`/img`**
  1. `/img un gattino nello spazio con un casco da astronauta` (genera l'immagine corrispondente)
  2. `/photo ritratto cyberpunk di una ragazza, luci al neon, 8k` (genera una foto artistica)
  3. `/foto tramonto sul mare stile dipinto a olio` (genera un quadro digitale)
* **`/list` / `/lista` / `/list add` / `/list done`**
  1. `/list add Spesa Pane` (aggiunge "Pane" alla lista "Spesa")
  2. `/lista Spesa` (mostra gli elementi presenti nella lista "Spesa")
  3. `/list done Spesa Pane` (spunta l'elemento "Pane" come acquistato)
* **`/reminder` / `/reminders`**
  *(Vedi la sezione dedicata qui sotto per tutti i dettagli sul funzionamento)*
  1. `/reminder comprare il latte alle 18:30` (imposta un promemoria per le 18:30)
  2. `/reminders` (mostra i promemoria attivi con i loro ID per poterli annullare)
  3. `/ricorda telefonare a Marco tra 15 minuti` (imposta un promemoria relativo)
* **`/meteo`**
  1. `/meteo Roma` (mostra il meteo per Roma)
  2. `/weather Milano` (mostra la situazione meteorologica di Milano)
  3. `/tempo` (mostra il meteo per la città predefinita configurata nel sistema)

---

## ⏰ Focus: Come usare i Promemoria (`/reminder` vs `/reminder.set_reminder`)

Il plugin dei promemoria ha due modi per essere invocato tramite i comandi diretti. Comprendere la differenza è fondamentale per evitare errori di sintassi.

### 1. Il comando amichevole: `/reminder`
Questo è il comando progettato per gli esseri umani. Utilizza un parser intelligente (in linguaggio naturale) che analizza la tua frase, estrae la data/ora e il titolo del promemoria e imposta tutto correttamente.

* **Sintassi:** `/reminder <titolo del promemoria> alle <ora/data>`
* **Come funziona:** Il sistema legge il testo dopo il comando, cerca parole chiave come "alle", "il", "tra", "in" e calcola automaticamente il momento corretto.

#### Esempi di utilizzo corretto:
1. **`/reminder ritirare i vestiti in lavanderia alle 17:45`** (imposta un promemoria per oggi alle 17:45)
2. **`/ricorda spegnere il forno tra 20 minuti`** (imposta un promemoria relativo che scadrà esattamente tra 20 minuti)
3. **`/promemoria compleanno della mamma il 25/08 alle 09:00`** (imposta un promemoria per una data specifica futura)
4. **`/reminder togliere la torta dal forno tra 30 minuti --interactive`** (usa il flag `--interactive` o `-i` alla fine per forzare un promemoria interattivo che suona in loop finché non viene stoppato o posticipato)

> [!TIP]
> Se vuoi vedere i promemoria salvati o devi annullarne uno, digita `/reminders`. Ti mostrerà una lista con degli identificativi ID da 8 caratteri. A quel punto puoi eliminare un promemoria usando il comando auto-generato `/reminder.cancel_reminder <ID>` (es. `/reminder.cancel_reminder a1b2c3d4`).

---

### 2. Il comando tecnico/auto-generato: `/reminder.set_reminder`
Questo comando fa parte dei comandi auto-generati dal sistema (vedi sotto) ed è associato direttamente alla funzione Python interna del plugin. 

* **Perché NON usarlo direttamente in chat:** La funzione Python si aspetta argomenti ben precisi e strutturati. Se scrivi semplicemente `/reminder.set_reminder comprare il latte alle 18:30`, il sistema assegnerà l'intera stringa `"comprare il latte alle 18:30"` al primo parametro (`title`), lasciando vuoto il secondo parametro richiesto (`when`). Questo provocherà un errore del tipo:
  `❌ Argomenti errati per /reminder.set_reminder` (missing required argument 'when').
* **Quando usarlo:** È utilissimo all'interno dei **Flussi (Flows)** dove i dati e i parametri vengono passati in modo esplicito tramite campi separati, oppure se si passa un singolo argomento strutturato per funzioni che richiedono solo quello.

---

## ⚙️ Comandi Avanzati Auto-generati (`/<tag>.<method>`)

Hecos ha una caratteristica speciale: **genera automaticamente un comando diretto per ogni singolo strumento (tool) di ogni plugin o modulo caricato**, nel formato:
`/<tag_plugin>.<nome_metodo>`

Questi comandi sono pensati principalmente per programmatori o per essere inseriti nei nodi dei Flussi, ma sono a tua disposizione anche nella chat o nella Spotlight.

### Come funzionano?
Quando esegui un comando del tipo `/<tag>.<method> <argomenti>`, Hecos prende tutto il testo che scrivi dopo lo spazio e lo passa come **primo argomento** alla funzione del plugin. Se la funzione richiede un solo parametro, funzionerà perfettamente al primo colpo!

#### Esempi di comandi auto-generati comuni:
* **`/executor.reboot_system`** (riavvia il sistema Hecos)
  * Esempio 1: `/executor.reboot_system` (riavvia immediatamente senza parametri)
  * Esempio 2: `/executor.reboot_system`
  * Esempio 3: `/executor.reboot_system`
* **`/executor.kill_process`** (termina un processo di Windows per nome)
  * Esempio 1: `/executor.kill_process chrome.exe` (termina Google Chrome)
  * Esempio 2: `/executor.kill_process notepad` (chiude il Blocco Note)
  * Esempio 3: `/executor.kill_process vlc` (chiude il lettore multimediale VLC)
* **`/browser.open_url`** (apre una pagina web nel browser controllato dall'AI)
  * Esempio 1: `/browser.open_url https://www.google.com` (naviga su Google)
  * Esempio 2: `/browser.open_url https://wikipedia.org` (apre Wikipedia)
  * Esempio 3: `/browser.open_url localhost:7070` (apre la WebUI locale)
