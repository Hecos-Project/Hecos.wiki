[[ 🇬🇧 English | 24_global_presets_en ]] | [[ 🇮🇹 Italiano | 24_global_presets_it ]] | [[ 🇪🇸 Español | 24_global_presets_es ]]

---

# 🎚️ 25. Global Presets

I **Global Presets** (Preset Globali) e i relativi **Overrides** sono un'architettura fondamentale di Hecos che consente di gestire e alternare configurazioni di sistema complete, separando chiaramente i **valori di default globali** dalle **sovrascritture temporanee di sessione**.

---

## Cosa sono i Global Presets?

Un Global Preset è un'"istantanea" organica di tutti i parametri chiave del sistema (modelli IA predefiniti, logiche dell'AI Router, istruzioni di sistema, preset audio/TTS e regole della sandbox). 

Invece di riconfigurare manualmente i singoli moduli uno alla volta, Hecos offre due pannelli complementari dedicati:

---

## 🎛️ I Due Livelli di Configurazione

### 1. Pannello Global Defaults (Sidebar – Tasto `F3`)
- **Ruolo:** Rappresenta e governa i **valori di default globali** del sistema.
- **Integrazione con Central Hub:** Questo pannello laterale è collegato direttamente alle impostazioni del **Central Hub**. Permette di modificare al volo i parametri più importanti di sistema (modello principale, personalità predefinita, voce, routing) senza dover navigare tra le varie sezioni del Central Hub.
- **Salvataggio & Snapshot:** Cattura l'intero assetto operativo in un profilo riutilizzabile ed esportabile (`.global_preset.json`).


### 3. Payload & Tools Control (Gestione dei Token e Schemi)
I pannelli integrano la sezione dedicata **Payload & Tools Control** che consente di definire granularmente cosa inviare al modello LLM ad ogni turno:
- **Function Calling Tools (JSON Schemas):** Abilita o disabilita l'invio degli schemi delle funzioni dei plugin (fino a ~25.000 token). Disattivandoli si ottengono risposte fulminee e zero sovraccarico di contesto.
- **Soul & Personality Directives:** Inietta o esclude le direttive di tono, stile e carattere dell'anima attiva (permette di operare in modalità "Pure LLM").
- **Memory Vault & History:** Controlla l'inclusione della cronologia pregressa e dei richiami di memoria a lungo termine per turni di dialogo isolati a turno singolo.

### 2. Pannello Chat Overrides (Session Overrides – Tasto `F2`)
- **Ruolo:** Gestisce le **sovrascritture di sessione** dedicate esclusivamente alla chat corrente.
- **Sperimentazione Dinamica:** Consente di deviare temporaneamente dalla configurazione globale per testare al volo un modello diverso, una temperatura differente o una personalità specifica in una determinata conversazione, con la garanzia che il preset di default non venga mai alterato.
- **Reset Immediato:** In qualsiasi momento è possibile ripristinare la chat ai default di sistema con un singolo clic.

---

## ⌨️ Scorciatoie da Tastiera e Accesso Rapido

| Funzione | Tasto Rapido | Metodo Alternativo |
| :--- | :---: | :--- |
| **Global Defaults Panel** | `F3` | Clic sul pulsante Global Defaults nella sidebar |
| **Chat Overrides Panel** | `F2` | Clic sul pulsante degli slider nella barra superiore della Chat |

---

## 🚀 Come Usarli

1. **Configurare o cambiare i default (`F3`):**
   - Premi `F3` (o clicca sull'icona nella sidebar) per aprire il pannello **Global Defaults**.
   - Modifica al volo i parametri essenziali di sistema, oppure importa/esporta un preset completo per cambiare scenario di lavoro.
2. **Sperimentare nella singola chat (`F2`):**
   - Durante una conversazione, premi `F2` per aprire il pannello **Chat Overrides**.
   - Seleziona un modello alternativo o adatta le istruzioni per un esperimento puntuale.
3. **Ripristinare la sessione:**
   - Clicca sul tasto di reset nella barra degli override per annullare le deviazioni temporanee e ritornare istantaneamente ai default globali.
