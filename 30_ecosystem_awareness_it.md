[[ 🇬🇧 English | 30_ecosystem_awareness_en ]] | [[ 🇮🇹 Italiano | 30_ecosystem_awareness_it ]] | [[ 🇪🇸 Español | 30_ecosystem_awareness_es ]]

---

# 🧭 31. Autocoscienza Ecosistema, Pacchetti & Estensioni (`AWARENESS`)

Il sottosistema di **Autocoscienza Ecosistema & Multi-Repository** (`hecos/core/agent/module_awareness/`) rende Hecos consapevole dell'intero ecosistema di moduli, app, plugin ed estensioni — sia quelli già presenti in locale (attivi o disattivati) sia quelli disponibili nei repository HPM configurati (`Hecos Official`, `Hecos-Elite`, repository aziendali o locali).

> [!NOTE]
> **Dove si abilita:** L'abilitazione/disabilitazione di `AWARENESS` è governata dal **Module Manager** (`plugins.AWARENESS.enabled`). Tutte le policy operative, le istruzioni inviate all'IA e le guardie anti-allucinazione sono invece configurabili dal pannello dedicato **Autocoscienza Ecosistema** nell'**Hub Centrale** (`#tab-awareness`).

---

## 🔍 Cosa fa concretamente

1. **Visione Unificata Multi-Repository (Cache < 1ms):**
   - Aggrega in un unico snapshot i **moduli core integrati**, i pacchetti HPM **installati e attivi**, i pacchetti **installati ma disattivati** (`installed_disabled`), i pacchetti **disponibili negli Store** (`available`) e gli **aggiornamenti disponibili** (`updates`) su tutti i repository configurati.
   - Inietta nel System Prompt (se abilitato) un riepilogo compatto da cache RAM con i contatori reali e la sintassi dei comandi diretti.
2. **Store Spotlight & Capability Matcher (Zero-LLM):**
   - Prima ancora di invocare tool costosi, `capability_matcher.py` confronta l'intento dell'utente con descrizioni, keyword, tool e capability dei pacchetti in cache RAM (< 1ms) evidenziando nel turno eventuali estensioni pertinenti non ancora attive o non ancora installate (es. `weather_pro` per richieste meteo, `mail` per email).
3. **Installazione & Riattivazione a Caldo (*Hot-Swap / Hot-Reload*):**
   - Può riattivare moduli locali disabilitati oppure scaricare pacchetti `.hpkg` firmati Ed25519 dallo Store, validarne hash e firma crittografica, sincronizzare i template WebUI/widget e caricare a caldo i nuovi tool **nello stesso turno di conversazione**, senza bisogno di riavviare Hecos.
4. **Direttive & Guardie Trasparenti (stile Messenger):**
   - Ogni prompt inviato al modello (`routing_override.yaml` per `[AWARENESS]` e le regole di System Prompt) e le due guardie runtime anti-allucinazione sono **visibili, modificabili, disattivabili o ripristinabili ai valori di default** dalla UI:
     - **Guardia 1 (`guard_fake_install`)**: interviene se l'IA dichiara nel testo di aver installato o attivato un pacchetto senza aver eseguito `AWARENESS__acquire_package` / `/pkg_install`.
     - **Guardia 2 (`guard_store_query`)**: interviene se l'utente chiede cosa è disponibile nello Store o richiede un'estensione specifica ma l'IA risponde simulando risultati senza interrogare `AWARENESS`.
   - Gli override e le guardie di eventuali pacchetti esterni (es. `messenger`, `reminder`, `lists`) restano separati e gestiti all'interno dei rispettivi pannelli pacchetto.

---

## ⌨️ Comandi Diretti (`/slash`) & Tool AI (`AWARENESS__*`)

Puoi usare i comandi diretti direttamente in **Chat** o tramite **Spotlight** (`Ctrl + Alt + Spazio`) saltando il modello AI, oppure lasciare che l'AI invochi i corrispondenti tool nativi / comandi diretti in autonomia.

| Comando Base | Alias Alternativi | Sintassi & Parametri | Tool AI Corrispondente | Descrizione |
| :--- | :--- | :--- | :--- | :--- |
| `/store` | `/ecosystem`, `/pacchetti`, `/packages` | `/store [stato] [repo] [tipo]` | `AWARENESS__list_ecosystem` | Elenca pacchetti e repository configurati filtrando per stato (`all`, `available`/`disponibili`, `installed`/`installati`, `active`/`attivi`, `disabled`/`disattivati`, `updates`/`aggiornamenti`), nome repository o tipo (`plugin`, `app`, `widget`, `core_module`, `persona`, `playbook`, `library`, `theme`). |
| `/find_pkg` | `/store_search`, `/cerca_pacchetto`, `/capability` | `/find_pkg <capacità o parola chiave>` | `AWARENESS__search_capability` | Cerca pacchetti compatibili tra moduli locali disattivati e tutti i repository Store configurati in base a una funzione o parola chiave. |
| `/pkg_info` | `/store_info`, `/info_pacchetto` | `/pkg_info <package_id>` | `AWARENESS__inspect_package` | Mostra la scheda completa di un pacchetto (versione locale/remota, stato, repository di provenienza, tool esposti, comandi diretti e dipendenze). |
| `/pkg_install` *(Admin)* | `/acquire_pkg`, `/installa_pacchetto`, `/pkg_enable` | `/pkg_install <package_id> [auto\|install\|enable\|update] [confirm]` | `AWARENESS__acquire_package` | Installa un pacchetto da un repository Store configurato o riattiva un pacchetto locale disattivato con caricamento a caldo dei tool. Richiede ruolo Admin. |
| `/store_sync` | `/repo_sync`, `/aggiorna_store` | `/store_sync` | `AWARENESS__refresh_repositories` | Forza il refresh immediato dei cataloghi remoti/locali su tutti i repository HPM configurati. |

### Esempi pratici d'uso rapido
* **Esplorare lo Store o verificare gli aggiornamenti:**
  - `/store available` (oppure `/store disponibili`) → mostra solo i pacchetti non ancora installati.
  - `/store disabled` (oppure `/store disattivati`) → mostra i pacchetti installati ma attualmente spenti.
  - `/store updates` (oppure `/store aggiornamenti`) → elenca i pacchetti con nuova versione sui repository.
* **Cercare un'estensione per capacità:**
  - `/find_pkg meteo` → individua il pacchetto `weather_pro` e indica se è attivo, disattivato o pronto nello Store.
  - `/find_pkg email` → cerca i moduli in grado di gestire la posta elettronica.
* **Ispezionare, installare o sincronizzare:**
  - `/pkg_info weather_pro` → mostra dettagli completi, tool e stato del pacchetto `weather_pro`.
  - `/pkg_install weather_pro` (oppure `/pkg_install weather_pro confirm`) → scarica/installa o attiva a caldo `weather_pro`.
  - `/store_sync` → aggiorna subito la cache di tutti i repository.

---

## ⚙️ Policy e Configurazione nel Pannello

Dalla sezione **Autocoscienza Ecosistema** nell'Hub Centrale puoi controllare:

1. **Modalità Installazione Pacchetti dallo Store (`acquisition_mode`):**
   - `suggest_only`: l'IA informa su quale pacchetto o estensione serve senza installare nulla.
   - `ask_approval` *(Consigliato)*: l'IA individua il pacchetto e chiede conferma all'utente prima di installarlo (`user_confirmed`).
   - `auto_trusted_signed`: l'IA può scaricare, verificare e installare a caldo autonomamente i pacchetti **firmati Ed25519** provenienti dai soli repository contrassegnati come fidati.
2. **Policy Moduli Locali Disattivati (`auto_enable_disabled_packages`):**
   - `never`: non riattiva mai un modulo che hai spento manualmente.
   - `ask_approval`: chiede conferma prima di riattivarlo.
   - `auto`: riattiva e ricarica a caldo il modulo locale quando serve.
3. **Repository Fidati (`trusted_repositories`) & Cache:**
   - Scegli quali repository (es. `Hecos Official`, `Hecos Elite`, repo privati) sono autorizzati per l'auto-installazione firmata.
   - Imposta la durata della cache cataloghi (`catalog_sync_ttl_minutes`, default `60` min) e il controllo aggiornamenti all'avvio (`background_update_check_on_boot`).
4. **Override per Global Preset:**
   - Ogni **Global Preset / Soul** ([[🎚️ 25. Global Presets / Preset Manager|24_global_presets_it]]) può sovrascrivere le impostazioni di `AWARENESS` per quel profilo specifico.

---

### Vedi anche
- [[⌨️ 12. Comandi Diretti (HDCS)|11_direct_commands_it]]
- [[🧭 21. Routing IA & Override|20_routing_it]]
- [[📦 27. Hecos Module Manager|26_package_manager_it]]
- [[🛒 28. HPM Store & Ecosistema Modulare|27_hpm_store_it]]
