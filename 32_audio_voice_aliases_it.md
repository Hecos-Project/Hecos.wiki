[[ 🇬🇧 English | 32_audio_voice_aliases_en ]] | [[ 🇮🇹 Italiano | 32_audio_voice_aliases_it ]] | [[ 🇪🇸 Español | 32_audio_voice_aliases_es ]]

---

# 🎧 33. Audio, Satelliti e Voice Aliases

**Audio & Voice Studio** è il centro di controllo di tutto ciò che Hecos ascolta e dice: sintesi vocale (`Voice (F6)`), riconoscimento vocale (`Listening (F4)`), microfoni multi-dispositivo e satelliti remoti, percezione ambientale continua, **Voice Aliases** e **Live Perception Journal**.

> **Dove trovarlo:** Apri **Central Hub → Audio & Voice**. In alto a destra trovi i due interruttori globali **Listening (`F4`)** e **Voice (`F6`)**.

---

## 🗂️ I 5 Sotto-Tab Modulari di `Listening`

| Sotto-Tab | Funzione |
| :--- | :--- |
| **STT & Capture** | Scelta tra **Whisper Local** (offline, privato) e **Google Web Speech** (cloud opt-in), lingua di ascolto, soglie microfono e comportamento del tasto microfono in WebUI. |
| **Input Sources** | Selezione microfono locale del server, modalità satellite da **qualsiasi dispositivo** con WebUI aperta, dispositivi esterni (Watch/ESP32/Webhook) e **Audio Output Routing**. |
| **Perception & Wake Word** | Modalità ascolto continuo (`AI Discretion`, `Smart Filter`, `Wake Word`, `Passive`), **Silero VAD**, **Echo Guard (Barge-in)**, **Wake Words**, **Alert Keywords**, **STT Word Corrections** e **Cross-Device Dedup**. |
| **Voice Aliases** | Tab dedicato alle **scorciatoie vocali istantanee zero-LLM** (risposte immediate o comandi rapidi) con gli stessi canali di uscita di **Proactive Companion** (`Voice TTS`, `Toast`, `Chat`, `Presenter`, `OS Tray`). |
| **Live Journal** | Registro persistente raggruppato per **Mese → Giorno** (solo RAM in **Incognito**) con ogni frase udita, dispositivo sorgente, correzioni (`stt_fix:...`), duplicati scartati tra dispositivi e decisioni AI. |

---

## ⚡ Voice Aliases vs Comandi Diretti (HDCS)

È fondamentale **non confondere** i **Voice Aliases** con i **Comandi Diretti (HDCS)** — hanno scopi diversi e restano sistemi separati:

| Caratteristica | 🎧 Voice Aliases *(Capitolo 33)* | ⌨️ Comandi Diretti / HDCS *(Capitolo 12)* |
| :--- | :--- | :--- |
| **Cos'è** | Scorciatoie vocali associate a una **risposta istantanea** (es. *"Operativo."*) o a un trigger rapido | Istruzioni esplicite `/comando` (es. `/status`, `/mute`, `/img`, `/search`) |
| **Usa il modello AI (LLM)?** | **No** — latenza zero, funziona anche con Ollama spento | **No** — esegue direttamente bypassando l'LLM |
| **Come si attiva** | Pronunciando la frase in ascolto continuo o da qualsiasi satellite | Scrivendo `/` in Chat, **Spotlight**, **Flows**, **PTT (`Ctrl+Shift`)** oppure **Wake Word + `slash`/`barra`/`/`** |
| **Canali di uscita** | Configurabili per ogni riga come **Proactive Companion** (`Voice TTS`, `Toast`, `Chat`, `Presenter`, `OS Tray`) + chime `.wav` opzionale | Risultato strutturato diretto in Chat / Flow |
| **Ideale per** | Check vocali istantanei stile robot (`"haicos check"` → *"Operativo."*, `"haicos rispondi"` → *"Eccomi, pronto e in ascolto."*) | Controllare Hecos (`/status`, `/voice on/off`, `/mute`, `/unmute`, `/clear`, comandi plugin) |

> [!TIP]
> **Usare i Comandi Diretti con la Wake Word:** Pronuncia la wake word seguita da `slash`, `barra` o `/` e il comando — ad esempio: **`"haicos slash status"`**, **`"haicos slash mute"`** o **`"haicos slash unmute"`**. Hecos rimuove automaticamente il prefisso della wake word e converte la frase nel vero comando HDCS `/status`, `/mute` o `/unmute`.

---

## 📡 Input Sources & Satelliti Multi-Dispositivo

### 1. Microfono Locale del Server (`Active Local Input Device`)
Seleziona il microfono collegato direttamente al server che ospita Hecos (integrato, USB, webcam). Se un dispositivo non si apre o viene scollegato, Hecos mostra un avviso e torna in automatico al microfono predefinito OS con un cooldown di 30 s.

> [!NOTE]
> Su Windows gli ingressi Bluetooth **Hands-Free HF Audio (`WDM-KS`)** (es. iPhone abbinato via BT) sono contrassegnati con `[WDM-KS · may fail]` perché Windows blocca l'apertura fuori da una chiamata attiva. Per usare il microfono dello smartphone in modo affidabile, usa **`This Device as Wake Word Satellite`**.

### 2. `This Device as Wake Word Satellite` (WebUI)
**This device** indica qualunque dispositivo su cui è aperta la WebUI di Hecos in quel momento (browser del server, telefono, tablet o smartwatch con browser).
- Assegna un'etichetta (es. `iPhone`, `Tablet`) e premi **`Start Satellite`**.
- **HTTPS obbligatorio da remoto:** Apri Hecos dal telefono via `https://<ip-server>:<porta>` per consentire l'accesso al microfono.
- **Blocco persistente (`Keep locked`):** Attivo di default — riaprendo o ricaricando la WebUI, il satellite tenta di riagganciarsi in automatico. *(Su iOS Safari, dopo un riavvio completo del browser serve un tocco sullo schermo per sbloccare microfono e `AudioContext`: compare il banner **`Tap to resume Satellite`**).*
- **Sblocco remoto (`Unlock`):** Da **qualunque altro dispositivo** (es. dal server), puoi premere **`Unlock`** accanto al satellite connesso per scollegarlo a distanza.

### 3. Dispositivi Esterni senza WebUI
Comandi Rapidi iOS, Android Tasker/MacroDroid, microfoni ESP32-S3 o script in LAN possono inviare testo JSON oppure file WAV/FLAC/AIFF/OGG direttamente a:

```text
POST https://<ip-server>:<porta>/api/audio/sources/ingest
```

È possibile impostare un **Bearer Token** opzionale per dispositivo in **Add Device**.

---

## 🔊 Audio Output Routing (`Server` vs `Satellite`)

Ogni satellite sceglie in modo indipendente dove far uscire la voce — sia sotto **`This Device as Wake Word Satellite`** sia nella riga del dispositivo in **`Registered Satellites & Manual Devices`**:

| Modalità | Dove esce l'audio |
| :--- | :--- |
| **`Both (Satellite + Server)`** *(default)* | Sia sul satellite sia sulle casse del server |
| **`Satellite Only`** | Solo sul satellite remoto |
| **`Server Speakers`** | Solo sulle casse del server *(indipendentemente dal fatto che il server sia PC, Mac o altro)* |
| **`Silent`** | Solo testo / Toast / Presenter — nessun audio |

- **Riproduzione su mobile:** Usa prima il **`Web Audio AudioContext`** già sbloccato al tap su *Start Satellite* (compatibile con l'autoplay asincrono di iOS Safari), con fallback su un `HTMLAudioElement` riutilizzabile, mettendo temporaneamente in pausa l'upload microfonico mentre parla per evitare eco.
- **Se il microfono locale arriva prima:** Quando entrambi i microfoni sono attivi nella stessa stanza, se il microfono locale del server conclude l'STT un attimo prima del telefono, Hecos instrada comunque la voce anche verso il satellite online secondo la sua impostazione.
- **Controlla `Voice (F6)`:** Per sentire la voce parlata, `Voice (F6)` deve essere **ON** (oppure esegui `/voice on` / `/unmute`).

---

## 🔍 Correzioni STT Trasparenti & Deduplica Cross-Device

Hecos mantiene **zero parole hardcodate o nascoste** nel codice di percezione audio:

- **STT Word Corrections (`wrong=right`):** Casella multi-riga ridimensionabile (triangolino in basso a destra) in **Perception & Wake Word**. Vuota di default. Inserisci regole esplicite separate da virgola o a capo (es. `iqos che=haicos check, i post che=haicos check, iqos=haicos, i post=haicos, aicos=haicos, ecos=haicos`). Ogni sostituzione è tracciata in chiaro nel **Live Journal** come `stt_fix:...`.
- **Consiglio pronuncia senza `H` (italiano):** Se a volte non pronunci la `H`, aggiungi le varianti senza `H` direttamente nei **Wake Words** e nei trigger dei **Voice Aliases** (es. `ecos check, aicos check, ecos rispondi, aicos rispondi`).
- **Attenzione alle regole troppo ampie:** Non scrivere `ecos=haicos check` (trasformerebbe *"ecos rispondi"* in *"haicos check rispondi"*!). Usa `ecos=haicos` per la singola parola e frasi intere come `iqos che=haicos check` per i casi specifici.
- **Cross-Device Dedup Window (`sec`):** Evita doppie risposte quando due microfoni nella stessa stanza sentono la stessa frase (default `2.5s`; `0` per disabilitare). I duplicati scartati compaiono nel journal come `cross_source_duplicate:<source_id>`.
- **Isolamento per sorgente:** L'unione di frammenti consecutivi (`stitch_fragment`) è separata per `source_id`, così due microfoni non mescolano mai le proprie frasi.

---

## 🎧 Configurare i Voice Aliases

Apri **Audio & Voice → Listening → Voice Aliases**:

1. Lascia attivo **Enable Instant Voice Aliases**.
2. In ogni riga imposti:
   - **Triggers (CSV):** Frasi vocali che attivano l'alias (vince il match più lungo; ignora maiuscole e punteggiatura).
   - **Tipo:** `Instant Reply` (risposta immediata) o `Direct Command` (inoltra uno slash command come `/stop`).
   - **Testo / Comando:** La risposta istantanea o il `/comando`.
   - **Chime `.wav` (opzionale):** Breve suono di conferma da `hecos/assets/sounds`.
   - **Canali di uscita:** Pulsanti identici a **Proactive Companion** — **`Voice TTS`**, **`Toast`**, **`Chat`**, **`Presenter`**, **`OS Tray`** *(default: **Voice TTS + Toast**)*.
3. Usa il pulsante **`▶` Test** per verificare subito audio, toast, chat e Presenter.

---

## 🔀 Modalità di Ascolto: Hybrid, Strict PTT e Hands-Free

**Push-to-Talk (`Ctrl+Shift`)** e ascolto continuo (**Wake Words / Voice Aliases**) **coesistono sullo stesso microfono**:

| Smart Ambient Perception | Push-to-Talk (`Ctrl+Shift`) | Comportamento |
| :---: | :---: | :--- |
| **ON** | **ON** | **Modalità Hybrid (Consigliata):** Wake Words, Voice Aliases e Alert restano sempre attivi a mani libere **E** premere `Ctrl+Shift` interrompe subito (~64 ms) per inviare un comando diretto senza wake word. |
| **OFF** | **ON** | **Strict PTT (Privacy):** Il microfono del server ignora tutto l'audio ambientale finché non tieni premuto `Ctrl+Shift`. |
| **ON** | **OFF** | **Solo Hands-Free:** Ascolto continuo attivo, hotkey PTT disattivata. |

*(I satelliti remoti come lo smartphone restano indipendenti in qualsiasi modalità.)*

---

## 🛠️ Risoluzione Rapida Problemi

- **Il microfono del server ignora Wake Words / Voice Aliases:** Verifica che **`Smart Ambient Perception`** e **`Listening (F4)`** siano **ON** (con **PTT + Ambient ON**, Hecos lavora in **Modalità Hybrid**).
- **Il telefono non invia audio dopo il riavvio del browser/server:** Tocca **`Tap to resume Satellite`** (o **`Start Satellite`**) una volta su iOS Safari per sbloccare microfono e `AudioContext`.
- **Compare il Toast ma non si sente la voce:** Verifica che **`Voice (F6)`** sia **ON** (oppure usa `/voice status` o `/unmute`).
- **Wake word + `/status` finisce in `no_wake_word_context_saved`:** Se usi una lista personalizzata di **Wake Words**, sostituisce quella automatica — assicurati di includere la parola che pronunci (es. `hecos`, `haicos`, `ecos`, `aicos`).
