[[ 🇬🇧 English | 25_presenter_en ]] | [[ 🇮🇹 Italiano | 25_presenter_it ]] | [[ 🇪🇸 Español | 25_presenter_es ]]

---

# 🎙️ 26. Hecos Presenter

**Hecos Presenter** è il modulo nativo di Hecos che combina un **telecronista e commentatore in tempo reale della chat** con un **sistema unificato di notifiche e logging dinamico**.

---

## 🎙️ Perché si chiama "Presenter"? (Il Telecronista della Chat)

Il nome **Presenter** nasce dal ruolo primario che questo componente assume nell'ecosistema: **un vero e proprio presentatore e telecronista dal vivo**.

Quando il Presenter è attivo, il modello IA a esso assegnato (configurabile anche attraverso un **Global Preset** dedicato) non risponde direttamente all'utente come assistente conversazionale primario, ma si posiziona come **osservatore e commentatore in tempo reale di tutto ciò che avviene nella chat**:

1. **Commento sulla frase dell'utente:** Non appena l'utente invia un messaggio, una domanda o un comando, il Presenter interviene commentando la richiesta, aggiungendo osservazioni di contesto, reazioni o dettagli sul ragionamento.
2. **Commento sulla frase del modello:** Quando il modello principale produce la sua risposta o richiama un'azione di sistema, il Presenter fa la telecronaca del risultato, evidenziando aspetti salienti, sfumature logiche o spunti di riflessione.
3. **Sinergia con i Playbook:** Il Presenter è il motore scenico fondamentale che rende possibili i **Playbook** di Hecos. In scenari di training operativo guidato, simulazioni interattive, sessioni di coaching/roleplay o apprendimento linguistico, il Presenter agisce da maestro di cerimonia, tutor o arbitro che guida e scandisce l'interazione passo dopo passo.

---

## 📰 Notifiche, Feed e Registro Eventi

Oltre al ruolo attivo di telecronista, il Presenter fornisce una dashboard visiva non intrusiva posizionata subito sopra il box di input della chat:

- **Ticker di Notizie in Tempo Reale:** Traccia istantaneamente gli eventi di background (installazione di pacchetti `.hpkg`, cambi di personalità, esecuzione di tool).
- **Toast Unificati ("Flash & Archive"):** Notifiche fluttuanti al centro dello schermo informano su interazioni rapide (es. scorciatoie da tastiera, pressione tasto microfono) prima di svanire in modo naturale ed essere archiviate nel log del Presenter senza generare popup invasivi.
- **Disaccoppiamento dei Modelli:** Il Presenter può essere eseguito su un modello leggero o su un endpoint dedicato, garantendo commenti immediati senza intaccare il contesto o il consumo di token della conversazione principale.

---

## 🎛️ Caratteristiche dell'Interfaccia

- **Ridimensionamento Dinamico:** Puoi trascinare la maniglia superiore del Presenter per regolarne liberamente l'altezza, oppure utilizzare i selettori rapidi a righe fisse (4, 20, 100 righe).
- **Memoria di Sessione:** L'interfaccia memorizza automaticamente l'altezza e lo stato di visualizzazione scelti, ripristinandoli a ogni riavvio o ricaricamento della pagina.
- **Istruzioni Personalizzate:** Nel pannello di configurazione puoi attivare o disattivare il commentario live, personalizzare le istruzioni di sistema del telecronista e concedergli o meno la facoltà di eseguire comandi diretti.

---

## 🚀 Come Usarlo

1. **Visualizzazione:** Il pannello del Presenter è posizionato direttamente sopra la barra di inserimento messaggi nella schermata di Chat.
2. **Controllo Dimensioni:** Trascina il bordo superiore verso l'alto per visualizzare lo storico dei log e dei commenti, oppure usa le frecce su/giù per alternare tra le visualizzazioni compatta ed estesa.
3. **Personalizzazione:** Vai nel **Central Hub** → scheda **Presenter** per selezionare il Global Preset associato al telecronista, impostare le direttive di commento e abilitare o disabilitare il commento live.
