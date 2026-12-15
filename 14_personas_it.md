[[ 🇬🇧 English | 14_personas_en ]] | [[ 🇮🇹 Italiano | 14_personas_it ]] | [[ 🇪🇸 Español | 14_personas_es ]]

---

# 🎭 15. L'Anima del Sistema: Anime Native (Souls)

Una capacità fondamentale del sistema modulare è il cambio nativo di **Anima (Soul)**. Hecos non è solo un assistente rigido: adatta il suo comportamento, il tono, l'identità visiva e il carattere in base all'**Anima** che carichi. Ogni Anima è progettata per ricoprire un ruolo unico nella tua vita quotidiana.

<p align="center">
  <img src="https://github.com/Hecos-Project/Hecos-Assets/blob/main/Urania_9800_Logo_2.png?raw=true" alt="Hecos Chat Interface">
  <br>
  <em>Urania 9800, la Mascotte ufficiale di Hecos e la tua amica di tutti i giorni.</em>
</p>

Di default (e tramite l'HPM Store), Hecos include diverse Anime preconfigurate:
* **Hecos System Soul** — Il sistema core neutrale, rigido e distaccato. Il vero Hecos, perfetto per l'automazione cruda e compiti precisi.
* **Urania 9800** — La vivace mascotte. Una vera amica di tutti i giorni, progettata per un'interazione casuale, empatica e allegra.
* **Sebastian Pro** — Il perfetto maggiordomo in stile britannico. Educato, efficiente e sempre pronto a servire.
* **Atlas** — L'imponente e autoritario guardiano digitale.
* **Nova X-01** — Un'entità robotica precisa e analitica, per chi preferisce interazioni puramente logiche.

Puoi cambiare queste Anime in qualsiasi momento, modificando il carattere, lo stile e le direttive comportamentali del sistema.

![Hecos Chat Interface](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_Change_Persona.png?raw=true)

---

## 🧩 Terminologia e Nota Tecnica (`Anima / Soul` vs `persona`)

> [!NOTE]
> **Perché nel codice o nei pacchetti potresti trovare `persona`:**
> In tutta l'interfaccia utente — **Central Hub**, **Chat**, **Preset Manager**, **Module Manager** e **HPM Store** — le identità AI vengono sempre chiamate **Anime** (*Souls* in inglese, *Almas* in spagnolo).
>
> Sotto il cofano, a **livello di codice e pacchetti**, le Anime sono tecnicamente chiamate **`persona`** (ad esempio: `"type": "persona"` nei manifest dei pacchetti `.hpkg`, la cartella `hecos/personas/`, `packages/personas/` nei repository e chiavi interne di configurazione come `ai.active_personality` o gli endpoint `/api/persona/*`). Mantenere l'identificativo tecnico `persona` garantisce la piena retrocompatibilità con tutti i pacchetti, le API e le configurazioni esistenti.

---

## ⚖️ Differenza tra Anima (`persona`) e Global Presets

Una distinzione fondamentale per capire l'architettura di Hecos è la differenza tra un'**Anima (Soul)** e un **Global Preset**:

| Concetto | Cosa definisce | Dove si gestisce |
| :--- | :--- | :--- |
| **🎭 Anima (Soul)** *(codice: `persona`)* | **Chi è l'AI**: carattere, tono, lore di background, istruzioni comportamentali, avatar e Soul Media Library. **Non** vincola a uno specifico modello LLM o motore vocale. | **Central Hub → Anima** (e pacchetti **Anime** installabili dall'**HPM Store**). |
| **🎚️ Global Preset** | **L'assetto operativo completo**: accorpa in un unico profilo riutilizzabile tutti i singoli preset creati nelle varie sezioni di Hecos — **Anima (Soul)** + **Backend & Modello LLM** + **Preset di Inferenza** + **Voce e Motore TTS** + **Controllo Payload e Tool**. | **Chat → Preset Manager** (vedi [[🎚️ 25. Global Presets / Preset Manager\|24_global_presets_it]]). |

### Esempio Pratico
Puoi installare o creare una singola **Anima** (es. *Urania 9800*) e combinarla dentro più **Global Presets** diversi:
* **`Urania — Locale Veloce`**: Anima *Urania 9800* + modello Ollama locale + voce veloce Piper + tutti i tool attivi.
* **`Urania — Studio Avanzato`**: Anima *Urania 9800* + modello Cloud o di ragionamento + voce espressiva Kokoro/Fish Speech + selezione granulare dei tool.
* **`Hecos — Automazione Pura`**: Anima *Hecos System Soul* + preset di inferenza deterministico + TTS minimo/silenzioso + tool di sistema completi.

In sintesi: l'**Anima (Soul)** definisce *l'identità*, mentre il **Global Preset** raccoglie e coordina tutti i preset delle singole sezioni (Anima, modello, voce, inferenza, tool) per farti passare da un assetto operativo all'altro con un solo clic.
