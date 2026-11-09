[[ 🇬🇧 English | 24_global_presets_en ]] | [[ 🇮🇹 Italiano | 24_global_presets_it ]] | [[ 🇪🇸 Español | 24_global_presets_es ]]

---

# 🎚️ 25. Global Presets & Soul Forge (Quick Config)

Los **Global Presets** y el panel unificado **Soul Forge (Quick Config)** constituyen el centro de control operativo de Hecos. Esta arquitectura permite gestionar, ajustar y alternar instantáneamente perfiles completos del sistema, manteniendo una separación clara e intuitiva entre los **valores predeterminados globales** y los **borradores temporales de sesión (Chat Drafts)**.

---

## ⚡ La Evolución hacia la Soul Forge Unificada

En versiones anteriores, Hecos empleaba dos paneles separados: el panel de *Global Defaults (`F3`)* y el panel de *Chat Overrides (`F2`)*. Esta disposición dual ha sido rediseñada para eliminar redundancias y agilizar el flujo de trabajo:

> [!NOTE]
> **Arquitectura Unificada:** Ambos paneles antiguos se han fusionado en una única interfaz: **Quick Config · Soul Forge**. Desde este panel lateral desplegable es posible calibrar todos los aspectos de Hecos (modelos LLM, personalidades o almas, parámetros de inferencia, síntesis de voz TTS y control de payload de herramientas), probarlos en tiempo real en la conversación activa o promoverlos a preset permanente con un solo clic.

---

## 🔄 Flujo de Trabajo: Borrador Inmediato & Promoción

La interacción con la Soul Forge se basa en el principio de **respuesta inmediata**:

1. **Borrador de Sesión Inmediato (`Draft Mode`):** Cualquier cambio aplicado a controles deslizantes, modelos, voces o directivas surte efecto **de inmediato en la conversación actual**. No se requiere guardar manualmente para experimentar: al enviar el siguiente mensaje, la IA responderá empleando la nueva configuración.
2. **Insignia de Sincronización:** En la parte superior del panel, la insignia indica si la configuración activa coincide con un perfil guardado (`✓ Synced`) o si contiene modificaciones temporales no guardadas (`● Draft (Unsaved)`).
3. **Barra de Promoción (`Promotion Bar`):** Cuatro botones específicos permiten gestionar los cambios:
   - **`Update Preset` (Actualizar):** Sobrescribe el preset seleccionado (`.global_preset.yaml` o `.json`) guardando los nuevos parámetros activos.
   - **`New Preset` (Nuevo Preset):** Guarda la configuración actual con un nombre personalizado para reutilizarla en cualquier momento.
   - **`Use as Default` (Usar como Predeterminado):** Establece la configuración activa (con o sin preset específico) como ajuste global predeterminado para todas las conversaciones futuras.
   - **`Reset Chat` (Restablecer):** Descarta todas las modificaciones temporales de la conversación actual y restaura inmediatamente los valores globales predeterminados.
4. **Importación y Exportación:** En la esquina superior derecha se encuentran los botones para exportar o importar archivos `.global_preset.json`, ideales para copias de seguridad, migraciones o compartir configuraciones con la comunidad.

---

## 🎛️ Anatomía del Panel Soul Forge

El panel se divide en 7 secciones funcionales organizadas para ofrecer tanto ajustes rápidos como una personalización milimétrica:

### 1. Preset & Promotion Bar (Barra de Contexto y Acciones)
- **Barra de Contexto:** Muestra de un vistazo la configuración aplicada a la conversación activa (*This chat*) frente al perfil predeterminado global para nuevas conversaciones (*New chats default*).
- **Selector Rápido de Global Presets:** Menú desplegable para cargar perfiles guardados, con botones para renombrar (`✏️`) o eliminar (`🗑️`) el preset activo.
- **Botones de Acción:** Acceso directo a *Update Preset*, *New Preset*, *Use as Default* y *Reset Chat*.

### 2. Model & Backend (Núcleo de Inteligencia)
Permite seleccionar el proveedor de inferencia y el modelo neuronal activo:
- **Backends Disponibles:**
  - `Ollama (Local)`: Inferencia local en GPU/CPU para modelos GGUF (ej. Gemma, Llama, Qwen, DeepSeek).
  - `Cloud API`: Conexión de alta velocidad con proveedores en la nube (OpenAI, Google Gemini, Anthropic, Groq, etc.).
  - `KoboldCPP`: Servidor local para arquitecturas GGUF con gestión optimizada de VRAM.
  - `Llama.cpp (GGUF)`: Integración directa nativa con el motor llama.cpp.
- **Model Name:** Selector dinámico que consulta el backend en tiempo real y enumera automáticamente los modelos instalados o configurados.

### 3. Soul & Instructions (Alma, Personalidad y Directivas)
- **Soul File:** Selector de la identidad cognitiva (archivo `.soul.yaml` o `.json`), que define el carácter, tono, estilo conversacional e historia del asistente.
- **Drawer Instructions & Notes (Plegable):**
  - **Include Global Direct Instructions:** Activa o desactiva las directivas base del sistema suministradas por el núcleo de Hecos.
  - **Include Global Safety Disclaimer:** Activa o desactiva las directivas de seguridad global.
  - **Custom Direct Instructions:** Campo de texto multilínea para añadir instrucciones complementarias para esta sesión o preset.
  - **Notes & Context:** Bloque para apuntes, enlaces o contexto adicional. Al activar `Send notes to AI as context`, estas notas se incorporan directamente al prompt.

### 4. Inference (Parámetros de Generación)
- **Inference Preset:** Selector rápido de perfiles preconfigurados (ej. *Creative*, *Precise*, *Balanced*, *Deterministic*).
- **Fine Tuning Drawer (Plegable con controles deslizantes):**
  - **Temperature (0.0 - 2.0):** Controla la creatividad y variabilidad de las respuestas. Valores bajos (0.2 - 0.4) favorecen el rigor lógico y la generación de código; valores altos (0.7 - 1.1) aportan espontaneidad y lenguaje natural.
  - **Top P (0.0 - 1.0):** Muestreo por núcleo (nucleus sampling); delimita la selección a los tokens que acumulan la probabilidad especificada.
  - **Repeat Penalty (0.5 - 2.0):** Penaliza la repetición de palabras o patrones verbales, previniendo bucles sintácticos.
  - **Max Tokens / Predict (128 - 32768):** Límite máximo de tokens generados en cada respuesta.
  - **Context Size (Auto / 512 - 131072):** Tamaño de la ventana de contexto asignada en memoria para el modelo.
  - **GPU Layers (Auto / -1 / Valor manual):** Capas del modelo derivadas a la VRAM de la GPU (`-1` deriva todas las capas posibles).

### 5. Voice & TTS Matrix (Síntesis de Voz Multimodal)
Hecos incorpora una arquitectura vocal modular con 4 motores neuronales:
- **TTS Engine:**
  - `Piper (Fast)`: Síntesis ONNX ultraligera con latencia mínima, ideal para CPU y sistemas compactos.
  - `Kokoro (Balanced)`: Modelo vocal de 82M parámetros con entonación natural, prosodia fluida y mínimo consumo de memoria.
  - `XTTS v2 (Quality)`: Motor generativo avanzado con clonación de voz instantánea multilingüe a partir de un archivo WAV de referencia.
  - `Fish Speech S2-Pro (Expressive)`: Modelo autorregresivo de última generación para diálogos de alta riqueza emocional y expresividad.
- **Botón Preview Voice:** Permite escuchar inmediatamente una frase de prueba con la configuración activa sin gastar turnos en el chat.
- **Fine Tuning Drawer y Controles Específicos:**
  - *Kokoro:* Incluye **Voice Blending** (mezcla de dos voces con ponderación Alpha/Beta), ajuste de silencios entre oraciones (*Sentence Silence*), volumen y velocidad.
  - *XTTS v2:* Ruta del archivo WAV para clonación, temperatura, velocidad, top_k, top_p, penalización de repetición y de longitud.
  - *Fish Speech:* Ruta del audio y texto de transcripción de referencia para la clonación, longitud de fragmentos (chunk length), temperatura, top_p y tokens máximos.

### 6. Payload & Tools Control (Optimización de Prompt y Tokens)
Esta sección estratégica permite determinar con exactitud qué elementos forman parte del prompt en cada turno:

```mermaid
flowchart TD
    UserMsg["Mensaje del Usuario"] --> PromptBuilder["Constructor de Prompt de Hecos"]
    
    subgraph PayloadControl ["Payload & Tools Control"]
        T1["Function Calling Tools<br/>(~25k Tokens en Esquemas)"]
        T2["Soul & Personality<br/>(Lore, Tono, Reglas)"]
        T3["Memory Vault & History<br/>(Memoria Episódica + Turnos)"]
        T4["Thinking in History<br/>(&lt;think&gt;...&lt;/think&gt;)"]
    end
    
    T1 -.->|Si está OFF: Modo Conversación Pura & Guardrail Activo| PromptBuilder
    T2 -.->|Si está OFF: Prompt Neutro / Pure LLM| PromptBuilder
    T3 -.->|Si está OFF: Consulta Única Aislada| PromptBuilder
    T4 -.->|Si está OFF: Omite razonamientos previos| PromptBuilder
    
    PromptBuilder --> LLM["Motor LLM (Ollama / Cloud)"]
```

- **Function Calling Tools (JSON Schemas) [~25k Tokens]:**
  - **Qué hace:** Inyecta los esquemas de funciones y herramientas de todos los plugins y módulos HPM instalados.
  - **Cuándo desactivarlo:** En conversaciones puramente de texto, escritura creativa o rol. Al desactivarlo se ahorran de golpe hasta **25.000 tokens de contexto**, reduciendo drásticamente la latencia de respuesta (TTFT) en modelos locales.
  - **Guardrail de Seguridad:** Cuando las herramientas están en `OFF`, el generador de prompts activa la directiva `CONVERSATION MODE` y el despachador de herramientas (`Tool Dispatcher`) bloquea de forma estricta cualquier ejecución accidental de comandos en segundo plano.
- **Soul & Personality Directives:**
  - **Qué hace:** Inyecta los rasgos de personalidad, manierismos y contexto histórico del alma activa.
  - **Cuándo desactivarlo:** Para trabajar con un modelo aséptico, técnico y puramente neutral ("Modo Pure LLM").
- **Memory Vault & History:**
  - **Qué hace:** Incluye los turnos recientes de la conversación y los recuerdos semánticos rescatados del Memory Vault episódico.
  - **Cuándo desactivarlo:** Para tareas aisladas de un solo turno (ej. resumir un texto o traducir código) donde el contexto anterior podría distorsionar la respuesta.
- **Include Thinking in History (`<think>`):**
  - **Qué hace:** En modelos de razonamiento (Gemma 4, DeepSeek R1, Qwen 2.5), decide si los bloques de pensamiento interno `<think>...</think>` generados en turnos anteriores se conservan en el historial o se limpian.
  - **Ventaja:** Al desactivarlo se optimiza el espacio de contexto manteniendo intactas las respuestas conversacionales finales.

### 7. Quick Test Lab (Banco de Pruebas Aislado)
Integrado en la parte inferior del panel, el **Quick Test Lab** proporciona un entorno de prueba seguro:
- **Pruebas Rápidas:** Permite enviar un mensaje de prueba (ej. *"Preséntate en dos frases."*) para verificar el comportamiento de los parámetros elegidos (modelo, temperatura, alma, payload, voz).
- **Cero Impacto en el Historial:** La interacción no se registra en la base de datos de chat ni altera la memoria a largo plazo.
- **Telemetría Completa:** Refleja la latencia de respuesta, un cuadro desplegable con el proceso de pensamiento de la IA (`💭 Thinking / Reasoning`), el texto generado y un botón para reproducirlo mediante el motor de voz configurado.

---

## ⌨️ Atajos de Teclado y Puntos de Acceso

| Acción | Atajo / Acceso | Descripción |
| :--- | :---: | :--- |
| **Panel Soul Forge** | `F3` | Abre o cierra el panel unificado Quick Config · Soul Forge |
| **Cierre Rápido** | `Esc` | Cierra el panel manteniendo las modificaciones activas en la conversación actual |
| **Insignia en la Barra Lateral** | Clic en `Global Preset` | Al hacer clic en la pastilla de estado de la barra lateral izquierda se despliega la Soul Forge |
| **Push-to-Talk (PTT)** | `Ctrl+Shift` | Activa la entrada por voz tipo walkie-talkie a nivel de hardware |
| **Restablecer Sesión** | Botón `Reset Chat` | Limpia las modificaciones de sesión y vuelve de inmediato a los valores globales |

---

## 🚀 Escenarios Prácticos de Uso

### 1. Chat Rápido y Ahorro de Recursos
1. Presione `F3` para abrir la Soul Forge.
2. Despliegue **Payload & Tools Control** y desactive **Function Calling Tools**.
3. Cierre con `Esc`: la conversación funcionará con mucha mayor fluidez y sin consumo innecesario de tokens.

### 2. Crear un Preset Personalizado "Asistente de Código"
1. Abra la Soul Forge (`F3`).
2. Seleccione un modelo enfocado en programación (ej. `qwen2.5-coder:7b` o backend Cloud).
3. En el desplegable de *Inference*, baje la **Temperature** a `0.2`.
4. Desactive **Soul & Personality** para obtener código directo y sin saludos conversacionales.
5. Haga clic en **`New Preset`**, asigne el nombre `Asistente de Código` y confirme.
6. ¡El perfil queda guardado y listo para ser cargado cuando lo necesite!

### 3. Fijar los Valores Predeterminados Globales
1. Ajuste el modelo, alma preferida, voz neuronal y parámetros óptimos para su hardware.
2. Haga clic en **`Use as Default`**.
3. A partir de ese instante, cualquier nueva conversación iniciada en Hecos cargará automáticamente esta configuración.
