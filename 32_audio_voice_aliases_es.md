[[ 🇬🇧 English | 32_audio_voice_aliases_en ]] | [[ 🇮🇹 Italiano | 32_audio_voice_aliases_it ]] | [[ 🇪🇸 Español | 32_audio_voice_aliases_es ]]

---

# 🎧 33. Audio, Satélites y Voice Aliases

**Audio & Voice Studio** es el centro de control de todo lo que Hecos escucha y dice: síntesis de voz (`Voice (F6)`), reconocimiento de voz (`Listening (F4)`), micrófonos multidispositivo y satélites remotos, percepción ambiental continua, **Voice Aliases** y el **Live Perception Journal**.

> **Dónde encontrarlo:** Abre **Central Hub → Audio & Voice**. En la esquina superior derecha tienes los dos interruptores globales **Listening (`F4`)** y **Voice (`F6`)**.

---

## 🗂️ Las 5 Sub-Pestañas Modulares de `Listening`

| Sub-Pestaña | Función |
| :--- | :--- |
| **STT & Capture** | Elige entre **Whisper Local** (offline, privado) y **Google Web Speech** (cloud opt-in), idioma de escucha, umbrales de micrófono y vista previa del botón de micrófono en WebUI. |
| **Input Sources** | Selecciona el micrófono local del servidor, convierte **cualquier dispositivo** con la WebUI abierta en satélite inalámbrico, registra dispositivos externos (Watch/ESP32/Webhook) y configura **Audio Output Routing**. |
| **Perception & Wake Word** | Configura el modo continuo (`AI Discretion`, `Smart Filter`, `Wake Word`, `Passive`), **Silero VAD**, **Echo Guard (Barge-in)**, **Wake Words**, **Alert Keywords**, **STT Word Corrections** y **Cross-Device Dedup**. |
| **Voice Aliases** | Pestaña dedicada a **atajos vocales instantáneos sin LLM** (respuestas rápidas o comandos directos) con los mismos canales de salida que **Proactive Companion** (`Voice TTS`, `Toast`, `Chat`, `Presenter`, `OS Tray`). |
| **Live Journal** | Registro persistente agrupado por **Mes → Día** (solo RAM en **Incógnito**) con cada frase escuchada, dispositivo origen, correcciones (`stt_fix:...`), duplicados descartados y decisiones de la IA. |

---

## ⚡ Voice Aliases vs Comandos Directos (HDCS)

Es clave **no confundir** los **Voice Aliases** con los **Comandos Directos (HDCS)** — cumplen funciones distintas y son sistemas separados:

| Característica | 🎧 Voice Aliases *(Capítulo 33)* | ⌨️ Comandos Directos / HDCS *(Capítulo 12)* |
| :--- | :--- | :--- |
| **Qué es** | Atajos hablados asociados a una **respuesta instantánea** (ej. *"Operativo."*) o acción rápida | Instrucciones explícitas `/comando` (ej. `/status`, `/mute`, `/img`, `/search`) |
| **¿Usa el modelo de IA (LLM)?** | **No** — latencia cero, funciona incluso con Ollama apagado | **No** — ejecuta directamente omitiendo el LLM |
| **Cómo se activa** | Diciendo la frase en escucha continua o desde cualquier satélite | Escribiendo `/` en Chat, **Spotlight**, **Flows**, **PTT (`Ctrl+Shift`)** o **Wake Word + `slash`/`barra`/`/`** |
| **Canales de salida** | Configurables por fila como **Proactive Companion** (`Voice TTS`, `Toast`, `Chat`, `Presenter`, `OS Tray`) + chime `.wav` opcional | Resultado estructurado directo en Chat / Flow |
| **Ideal para** | Comprobaciones instantáneas de audio estilo robot (`"haicos check"` → *"Operativo."*) | Controlar Hecos (`/status`, `/voice on/off`, `/mute`, `/unmute`, `/clear`, comandos de plugins) |

> [!TIP]
> **Comandos Directos con Wake Word:** Di tu wake word seguida de `slash`, `barra` o `/` y el comando — por ejemplo: **`"haicos slash status"`**, **`"haicos slash mute"`** o **`"haicos slash unmute"`**. Hecos elimina el prefijo de wake word y lo convierte automáticamente en `/status`, `/mute` o `/unmute`.

---

## 📡 Input Sources & Satélites Multidispositivo

### 1. Micrófono Local del Servidor (`Active Local Input Device`)
Selecciona un micrófono conectado al servidor de Hecos (integrado, USB, webcam). Si falla o se desconecta, Hecos muestra un aviso y vuelve automáticamente al micrófono predeterminado del sistema con un cooldown de 30 s.

> [!NOTE]
> En Windows, las entradas Bluetooth **Hands-Free HF Audio (`WDM-KS`)** (como un iPhone emparejado) aparecen marcadas como `[WDM-KS · may fail]` porque Windows bloquea abrirlas fuera de una llamada activa. Para usar el micrófono del teléfono de forma fiable, usa **`This Device as Wake Word Satellite`**.

### 2. `This Device as Wake Word Satellite` (WebUI)
**This device** significa cualquier dispositivo que tenga abierta la WebUI de Hecos en ese momento (navegador del servidor, teléfono, tablet o navegador de reloj inteligente).
- Pon un nombre (ej. `iPhone`, `Tablet`) y pulsa **`Start Satellite`**.
- **HTTPS obligatorio en remoto:** Abre `https://<ip-servidor>:<puerto>` desde el teléfono para permitir el acceso al micrófono.
- **Bloqueo persistente (`Keep locked`):** Activo por defecto — al reabrir o recargar la WebUI el satélite se reconecta automáticamente. *(En iOS Safari, tras reiniciar el navegador hace falta un toque en el banner **`Tap to resume Satellite`** para desbloquear el micrófono y `AudioContext`.)*
- **Desbloqueo remoto (`Unlock`):** Desde **cualquier otro dispositivo**, pulsa **`Unlock`** junto al satélite para desconectarlo a distancia.

### 3. Dispositivos Externos sin WebUI
Atajos de iOS, Tasker/MacroDroid en Android, micrófonos ESP32-S3 o scripts en LAN pueden enviar texto JSON o audio WAV/FLAC/AIFF/OGG directamente a:

```text
POST https://<ip-servidor>:<puerto>/api/audio/sources/ingest
```

---

## 🔊 Audio Output Routing (`Server` vs `Satellite`)

Cada satélite puede elegir dónde suenan las respuestas tanto bajo **`This Device as Wake Word Satellite`** como en su fila dentro de **`Registered Satellites & Manual Devices`**:

- **`Both (Satellite + Server)`** *(por defecto)* — en el satélite y en los altavoces del servidor
- **`Satellite Only`** — solo en el satélite remoto
- **`Server Speakers`** — solo en los altavoces del servidor
- **`Silent`** — solo texto / Toast / Presenter

La reproducción móvil prioriza el **`Web Audio AudioContext`** ya desbloqueado (reproducción asíncrona fiable en iOS Safari) y silencia brevemente la subida del micrófono mientras reproduce para evitar eco.

---

## 🔍 Correcciones STT Transparentes y Deduplicación

Hecos mantiene **cero listas de palabras ocultas o hardcodeadas** en el código:

- **STT Word Corrections (`wrong=right`):** Campo multilínea redimensionable en **Perception & Wake Word**, vacío por defecto. Cada sustitución configurada por el usuario (ej. `iqos che=haicos check, iqos=haicos, aicos=haicos, ecos=haicos`) se muestra en el **Live Journal** como `stt_fix:...`.
- **Pronunciación sin `H`:** Añade variantes como `ecos` y `aicos` directamente en **Wake Words** y en los triggers de **Voice Aliases**.
- **Evita reglas demasiado amplias:** Usa `ecos=haicos` (no `ecos=haicos check`, que alteraría frases como *"ecos responde"*).
- **Cross-Device Dedup Window (`sec`):** Evita reacciones duplicadas cuando dos micrófonos escuchan la misma frase (`2.5s` por defecto; `0` desactiva). Los duplicados descartados aparecen como `cross_source_duplicate:<source_id>`.

---

## 🔀 Modos de Escucha: Hybrid, Strict PTT y Hands-Free

**Push-to-Talk (`Ctrl+Shift`)** y la escucha continua (**Wake Words / Voice Aliases**) **coexisten en el mismo micrófono**:

| Smart Ambient Perception | Push-to-Talk (`Ctrl+Shift`) | Comportamiento |
| :---: | :---: | :--- |
| **ON** | **ON** | **Modo Hybrid (Recomendado):** Wake Words, Voice Aliases y alertas siguen activos **Y** pulsar `Ctrl+Shift` interrumpe al instante (~64 ms) para enviar un comando directo sin wake word. |
| **OFF** | **ON** | **Strict PTT (Privacidad):** El micrófono del servidor ignora todo el audio hasta mantener pulsado `Ctrl+Shift`. |
| **ON** | **OFF** | **Solo Hands-Free:** Escucha continua activa, tecla PTT desactivada. |

---

## 🛠️ Solución Rápida de Problemas

- **El micrófono del servidor ignora Wake Words / Voice Aliases:** Verifica que **`Smart Ambient Perception`** y **`Listening (F4)`** estén **ON** (con **PTT + Ambient ON**, Hecos funciona en **Modo Hybrid**).
- **El teléfono no envía audio tras reiniciar el navegador/servidor:** Pulsa **`Tap to resume Satellite`** (o **`Start Satellite`**) una vez en Safari.
- **Aparece el Toast pero no hay voz:** Verifica que **`Voice (F6)`** esté **ON** (o usa `/voice status` / `/unmute`).
