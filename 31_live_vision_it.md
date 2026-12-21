[[ 🇬🇧 English | 31_live_vision_en ]] | [[ 🇮🇹 Italiano | 31_live_vision_it ]] | [[ 🇪🇸 Español | 31_live_vision_es ]]

---

# 👁️ 32. Vision Core & Continuous Live Vision

**Vision Core** è il centro visivo di Hecos. Permette al tuo assistente di guardare attraverso le webcam, riconoscere chi è davanti allo schermo, leggere oggetti o testi su richiesta e commentare in tempo reale in modo naturale — **sempre in locale e in privato di default**.

> **Dove trovarlo:** Apri il **Central Hub** e vai nella sezione **Multimodal Perception / Vision**. Puoi anche attivare o disattivare la visione continua in un clic dalla **barra laterale della Chat** (pulsante `VISION` o scorciatoia `Alt + V`).

---

## 🔒 Privacy al Primo Posto: Comandi Sempre Tu

Prima di tutto, Hecos mette al sicuro la tua privacy:

- **Otturatore Privacy Principale (Master Shutter):** Se è chiuso, Hecos non può accedere a nessuna fotocamera in background.
- **Solo in Memoria (Nessuna Foto Salvata):** Le immagini restano solo nella memoria temporanea e vengono cancellate subito dopo il controllo — nulla finisce sul disco finché non decidi tu di fare uno scatto.
- **Pausa Automatica in Incognito:** Quando attivi la modalità **Incognito**, l'osservazione dalle telecamere si mette in pausa da sola.
- **Locale di Default:** L'analisi avviene sul tuo computer. L'invio delle immagini a servizi cloud è **bloccato su OFF** finché non esegui volontariamente lo sblocco a 2 passaggi.
- **Zone Ignorate:** Puoi mascherare parti dell'inquadratura (per esempio un poster, una finestra o uno specchio) per evitare falsi allarmi o finti volti.

---

## 📷 Videocamere e Preset Pronti all'Uso

Puoi collegare una o più webcam — USB, fotocamera del browser o telecamere di rete — e monitorarle insieme.

Non vuoi perdere tempo con decine di impostazioni? Scegli uno dei **10 Visual Perception Presets** in cima alla scheda:

- **Balanced Companion (Default):** Buon equilibrio quotidiano tra velocità e qualità.
- **Max Power Local Real-Time (Native 100%):** Massima nitidezza, commento live attivo e tutti i rilevatori accesi.
- **Low-Spec / CPU Eco Mode:** Più leggero, pensato per computer meno potenti.
- **Preset Mirati:** Configurazioni pronte per concentrarsi sulle **persone**, sull'**intera stanza**, sulla **lettura di testi/etichette**, sulla **scrivania singola** (niente falsi allarmi di estranei) o sulla **sicurezza**.

Passa il mouse sopra ogni preset per leggere subito cosa è **ON**, cosa è **OFF** e a cosa serve.

---

## 👀 Continuous Live Vision ("Occhi Sempre Aperti")

Con Live Vision, Hecos osserva la webcam e interviene spontaneamente come una persona reale, senza bisogno che tu gli carichi ogni volta una foto.

- **Profili di Reattività:**
  - **Quiet:** Interviene solo per cambiamenti evidenti.
  - **Balanced:** Commenti naturali e discreti, come un amico nella stanza.
  - **Live:** Osservazione e reazioni rapide in tempo reale.
- **Reazioni Veloci in Un Solo Passaggio:** Hecos capisce la scena e prepara il commento insieme, rispettando la lingua e il carattere del tuo **Global Preset** attivo.
- **Non ti Interrompe:** Di default si mette in pausa mentre sta già parlando o generando una risposta in chat.

---

## 💬 Memoria Conversazionale (Per Non Ripetersi)

Hecos tiene una piccola memoria separata delle **ultime frasi che ha davvero pronunciato**, distinta da quello che vede nell'immagine.

Così si comporta in modo più umano: invece di ripetere sempre la stessa frase se la scena cambia poco, aggiunge un dettaglio nuovo, fa una domanda oppure resta in silenzio se non ha nulla di interessante da aggiungere.

- **Clear Memory:** Pulisce in un clic quello che ricorda degli ultimi istanti, senza spegnere la telecamera.
- **Istruzioni Visibili e Modificabili:** Tutte le indicazioni che guidano i commenti sono visibili nel pannello. Restano **bloccate** di default per evitare modifiche accidentali: attiva **Unlock Edit** per personalizzarle oppure clicca **Reset Default** per tornare all'originale.

---

## 🏷️ Focus Tags e Regole per Categoria

Al posto di due liste separate, ora esiste un unico sistema semplice per dire a Hecos **a cosa fare attenzione**.

Ogni categoria (come *Safety Alert*, *Person Entered*, *Object Shown*, *Gesture*, *Appearance / Attire*, *Pet*, *Eating*, *Drinking*, *Activity Change* o *Environment*) include:

- **Interruttore ON / OFF:** Disattiva ciò che non ti interessa. Se spegni tutto, Hecos resta completamente zitto: nulla si riattiva di nascosto.
- **Priorità (`P1`–`P10`):** Se succedono due cose nello stesso momento, vince quella con il numero più alto.
- **Nota Personalizzata (Directive):** Scrivi a parole tue cosa deve notare e come reagire (es. *"Quando vedi il mio gatto sii molto entusiasta"*).
- **Attesa (Cooldown) e Bypass:** Decidi ogni quanto può commentare la stessa categoria, oppure spunta **Bypass** per farla parlare subito.
- **Tag / Gruppi:** Raggruppa le categorie in etichette riutilizzabili — utile anche per usi futuri oltre la scrivania (es. `driving`, `outdoor` o `vehicles` se lo userai in auto).
  - Clicca il **nome del tag** per filtrare la lista.
  - Clicca il **pallino colorato** accanto al tag per accendere o spegnere tutto il gruppo in un colpo solo.
  - Usa **Select All / Deselect All** per attivare o disattivare rapidamente tutte le categorie visibili.
  - Puoi aggiungere **tag e categorie personalizzate senza limiti**.

---

## ⚡ Instant Optical Read (`F2`), Immagini in Chat, Volti e Rilevamento Oggetti

- **Immagini in Chat:** Puoi anche trascinare una foto o caricare un file direttamente in Chat (o fare uno scatto rapido dalla webcam) per farlo descrivere, leggere testi o fare domande. Funziona con i **moderni modelli visivi locali** (es. tramite Ollama) e, se decidi di sbloccarlo, anche con i modelli cloud opzionali.
- **Instant Optical Read (`F2`):** Vuoi fargli guardare **una cosa specifica qui e adesso** (un'etichetta, un foglietto, un oggetto in mano)? Premi lo scatto rapido per acquisire un'immagine ad alta definizione e ricevere subito la descrizione.
- **Riconoscimento Volti & Face Login Opzionale:** Riconosce le persone registrate sul tuo computer usando solo il processore. Se vuoi, puoi attivare l'accesso col volto nella schermata di login.
- **Indicatori a Schermo (Optical HUD):** Nel widget Webcam Feed puoi mostrare riquadri in diretta su volti, zone in movimento, ombre filtrate e oggetti comuni (persone, animali, tazze, telefoni, portatili, auto e molto altro).

---

### Vedi Anche
- [[🤝 33. Proactive Companion|32_proactive_companion_it]]
- [[🎚️ 25. Global Presets / Preset Manager|24_global_presets_it]]
- [[🎛️ 6. Control Room|05_control_room_it]]
