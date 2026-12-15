[[ 🇬🇧 English | 14_personas_en ]] | [[ 🇮🇹 Italiano | 14_personas_it ]] | [[ 🇪🇸 Español | 14_personas_es ]]

---

# 🎭 15. El Alma del Sistema: Almas Nativas (Souls)

Una capacidad fundamental del sistema modular es el cambio nativo de **Alma (Soul)**. Hecos no es solo un asistente rígido: adapta su comportamiento, tono, identidad visual y carácter según el **Alma** que cargues. Cada Alma está diseñada para cumplir un rol único en tu vida diaria.

<p align="center">
  <img src="https://github.com/Hecos-Project/Hecos-Assets/blob/main/Urania_9800_Logo_2.png?raw=true" alt="Hecos Chat Interface">
  <br>
  <em>Urania 9800, la Mascota oficial de Hecos y tu compañera amigable del día a día.</em>
</p>

Por defecto (y desde la HPM Store), Hecos incluye varias Almas preconfiguradas:
* **Hecos System Soul** — El sistema central neutral, rígido y distante. El verdadero Hecos, perfecto para la automatización pura y tareas precisas.
* **Urania 9800** — La mascota animada. Una verdadera amiga para el día a día, diseñada para una interacción casual, empática y alegre.
* **Sebastian Pro** — El perfecto mayordomo de estilo británico. Educado, eficiente y siempre dispuesto a servir.
* **Atlas** — El imponente y autoritario guardián digital.
* **Nova X-01** — Una entidad robótica precisa y analítica, para quienes prefieren interacciones puramente lógicas.

Puedes intercambiar estas Almas en cualquier momento, cambiando el carácter, el estilo y las directivas de comportamiento del sistema.

![Hecos Chat Interface](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_Change_Persona.png?raw=true)

---

## 🧩 Terminología y Nota Técnica (`Alma / Soul` vs `persona`)

> [!NOTE]
> **Por qué en el código o en los paquetes puedes encontrar `persona`:**
> En toda la interfaz de usuario — **Central Hub**, **Chat**, **Preset Manager**, **Module Manager** y **HPM Store** — las identidades de IA siempre se llaman **Almas** (*Souls* en inglés, *Anime* en italiano).
>
> Internamente, a **nivel de código y paquetes**, las Almas se denominan técnicamente **`persona`** (por ejemplo: `"type": "persona"` en los manifiestos `.hpkg`, la carpeta `hecos/personas/`, `packages/personas/` en los repositorios y claves internas como `ai.active_personality` o los endpoints `/api/persona/*`). Conservar el identificador técnico `persona` asegura total retrocompatibilidad con paquetes, APIs y configuraciones existentes.

---

## ⚖️ Diferencia entre Alma (`persona`) y Global Presets

Una distinción clave para comprender Hecos es la diferencia entre un **Alma (Soul)** y un **Global Preset**:

| Concepto | Qué define | Dónde se gestiona |
| :--- | :--- | :--- |
| **🎭 Alma (Soul)** *(código: `persona`)* | **Quién es la IA**: carácter, tono, trasfondo (lore), instrucciones de comportamiento, avatar y Soul Media Library. **No** te ata a un modelo LLM ni a una voz TTS concretos. | **Central Hub → Alma** (y paquetes **Almas** instalables desde la **HPM Store**). |
| **🎚️ Global Preset** | **La configuración operativa completa**: agrupa en un único perfil reutilizable todos los presets individuales creados en cada sección de Hecos — **Alma (Soul)** + **Backend y Modelo LLM** + **Preset de Inferencia** + **Voz y Motor TTS** + **Control de Payload y Herramientas**. | **Chat → Preset Manager** (ver [[🎚️ 25. Global Presets / Preset Manager\|24_global_presets_es]]). |

### Ejemplo Práctico
Puedes instalar o crear una sola **Alma** (ej. *Urania 9800*) y combinarla dentro de varios **Global Presets**:
* **`Urania — Local Rápido`**: Alma *Urania 9800* + modelo Ollama local + voz rápida Piper + herramientas activas.
* **`Urania — Estudio Avanzado`**: Alma *Urania 9800* + modelo Cloud o de razonamiento + voz expresiva Kokoro/Fish Speech + selección granular de herramientas.
* **`Hecos — Automatización Pura`**: Alma *Hecos System Soul* + preset de inferencia determinista + TTS mínimo + conjunto completo de automatización.

En resumen: el **Alma (Soul)** define *la identidad*, mientras que el **Global Preset** reúne todos los presets individuales (Alma, modelo, voz, inferencia, herramientas) para cambiar todo tu entorno con un solo clic.
