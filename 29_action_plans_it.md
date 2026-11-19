[[ 🇬🇧 English | 29_action_plans_en ]] | [[ 🇮🇹 Italiano | 29_action_plans_it ]] | [[ 🇪🇸 Español | 29_action_plans_es ]]

---

# 📋 30. Multimodal Action Plans & Progression Tracking

Il sistema **Multimodal Action Plans** (`ACTION_PLANS`) è il motore core condiviso di Hecos per **progettare, revisionare, monitorare, riprendere, salvare ed eseguire piani multi-step** in qualunque dominio: sviluppo software, storyboard e shooting fotografici sequenziali, itinerari di viaggio, ricerche, eventi e workflow operativi.

> [!NOTE]
> **Motore Agnostico + Global Presets Dedicati:** Il core di Action Plans non impone un dominio né elimina i tool della configurazione attiva. Per ottenere i risultati migliori (specialmente con modelli locali), abbinalo a un **Global Preset dedicato** ([[🎚️ 25. Global Presets / Preset Manager|24_global_presets_it]]) con selezione granulare dei tool: es. `Hecos Coder` per il codice, `Hecos Storyboard & Photo Director` per sequenze fotografiche (`IMAGE_GEN`), o `Hecos Action Planner` per viaggi, ricerche e scalette generiche (`NETSEARCH`).

---

## 🔄 Ciclo di Vita di un Action Plan

1. **Progettazione (`Plan First` o `/plan`):**
   - Attiva il pulsante **`Plan First`** nella toolbar della chat (o invia `/plan <richiesta>`).
   - Il modello genera un **Blueprint Markdown strutturato** (`title`, `goal`, sezioni dettagliate, `steps` numerati e criteri di verifica) **senza eseguire ancora gli step**.
   - Il pulsante `Plan First` rimane attivo finché non lo spegni o non avvii l'esecuzione, così puoi raffinare il piano in più turni.
2. **Revisione Interattiva (`Revisiona` / `/plan revise` / `Vedi Piano`):**
   - Clicca **`Revisiona`** nella card (o scrivi `/plan revise <modifiche>`) per far aggiornare il piano dall'IA conservando cronologia (`v1`, `v2`, `v3`...).
   - Clicca **`Vedi Piano`** per aprire la modale Blueprint completa, leggere il Markdown formattato o passare a **`Modifica Markdown`** per modificarlo a mano e salvarlo.
3. **Esecuzione Flessibile (`Esegui Piano`, `Prossimo Step`, Spunta Manuale):**
   - Dal selettore **`Esegui con Preset`** scegli il Global Preset più adatto all'esecuzione (oppure *Current Chat Model*).
   - **`Esegui Piano` / `Continua Piano`**: esegue tutti gli step pendenti in sequenza, aggiornando live la barra di progresso.
   - **`Prossimo Step`**: esegue **un solo step alla volta** e si ferma per la tua verifica — ideale per **storyboard e shooting fotografici** (generi Foto 1, controlli posa/luce/coerenza, poi lanci Foto 2).
   - **Spunta Manuale (`○` / `✓`)**: cliccando direttamente sull'icona di qualsiasi step puoi marcarlo completato o da fare manualmente (perfetto per itinerari di viaggio, set reali o checklist personali).
4. **Checkpointing & Ripresa Automatica (`AgentResume`):**
   - Se un'esecuzione lunga si interrompe per timeout, stop manuale o riavvio, Hecos conserva lo stato degli step completati e il checkpoint dell'agente permettendoti di riprendere esattamente dal punto rimasto scoperto.

---

## 🪟 Controlli Finestra: Resize, Float & Pop-out Multi-Monitor

La card dell'Action Plan in chat offre controlli avanzati di layout:
- **Logica Presenter in Header (`Righe` · `Adatta` · `Salva UI`):** imposta quante righe/step tenere visibili, clicca **`Adatta`** per calibrare l'altezza reale del contenuto e spunta **`Salva UI`** per ricordare altezza, righe e posizione flottante tra una sessione e l'altra.
- **Maniglia Inferiore (`ns-resize`):** trascina il bordo inferiore della card per allungarla/ridurla fino al `70vh`; fai **doppio click** sulla maniglia per adattarla a tutti gli step.
- **Stacca / Float (`fa-up-down-left-right`):** sgancia il piano in una finestra flottante trascinabile ovunque nella pagina (ridimensionabile anche dall'angolo in basso a destra), riducendo il piano in chat a una **mini-barra compatta** con progresso e tasto **`Riaggancia`**.
- **Pop-out / Nuovo Tab (`fa-up-right-from-square`):** apre il piano nel viewer dedicato `/action-plan-viewer` (spostabile su un secondo monitor; `Shift+Click` apre direttamente un nuovo tab) con vista **Affiancato (Checklist + Blueprint)**, sincronizzazione live bidirezionale via `BroadcastChannel` e riaggancio automatico alla chat appena chiudi la finestra esterna.

---

## 💾 Salvataggio Automatico in `media/action_plans` ed Export/Import

- **Salvataggio Automatico (`hecos/media/action_plans/`):** ogni piano creato, revisionato, aggiornato step-by-step o completato viene automaticamente salvato e aggiornato in tempo reale come file Markdown leggibile (`.md`) nella cartella `hecos/media/action_plans/` (raggiungibile con un click dal pulsante **`Media`** in chat o da **Hub Centrale -> SISTEMA -> Piani d'Azione -> `Cartella Piani`**).
- **Dove Ripescare i Piani Completati:**
  - **In Chat:** una volta completato, il piano **non sparisce** — si compatta automaticamente in una barra verde apribile con un click per rivedere step, `Vedi Piano` ed `Esporta`.
  - **In `Central Hub -> SISTEMA -> Piani d'Azione`:** elenca tutti i piani recenti con apertura diretta in **`/action-plan-viewer`**, scaricamento rapido `.md` e apertura della cartella `media/action_plans`.
- **Esporta (`fa-file-export`):** disponibile nell'header della card, nella modale `Vedi Piano` e nella barra superiore del Pop-out. Dal menu *"Salva come"* della finestra nativa OS puoi scegliere fra **4 formati**, tutti reimportabili (directory predefinita: `hecos/media/action_plans`):
  - **`.md` (Markdown — Predefinito):** leggibile e modificabile da umani in VS Code, Obsidian o Notepad, con YAML frontmatter, blueprint completo e checklist `- [ ]` / `- [x]` con `Files:`, `Details:` e `Notes:`. Le modifiche fatte a mano vengono mantenute alla reimportazione.
  - **`.html` (Report HTML Standalone — `Shift+Click` rapido):** file unico apribile in qualsiasi browser offline con tema dark Hecos (e stampa/PDF pulita in tema chiaro via `@media print`), che incorpora al suo interno lo stato completo lossless del piano per reimportarlo fedelmente al 100%.
  - **`.yaml` / `.yml` (YAML strutturato):** formato pulito multilinea (blocchi `|`), leggibile da umani e lossless al 100%.
  - **`.hecos-plan.json` / `.json` (JSON):** formato compatto lossless per backup o automazioni/script.
- **Importa Piano (`fa-file-import`):** disponibile nell'header in alto della card del piano e nel Pop-out. Riconosce automaticamente tutti i 4 formati (`.md`, `.html`/`.htm`, `.yaml`/`.yml`, `.hecos-plan.json`/`.json`) e anche normali file Markdown esterni, caricando subito il piano pronto per revisione o esecuzione.
