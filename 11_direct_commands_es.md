[[ 🇬🇧 English | 11_direct_commands_en ]] | [[ 🇮🇹 Italiano | 11_direct_commands_it ]] | [[ 🇪🇸 Español | 11_direct_commands_es ]]

---

# ⌨️ 12. Comandos Directos (HDCS)

Imagina tener una **varita mágica** que te permita dar órdenes precisas a Hecos sin tener que mantener una larga conversación con la Inteligencia Artificial. Esta varita mágica se llama **HDCS (Hecos Direct Command System)**, o simplemente: **Comandos Directos**.

Normalmente, cuando escribes a Hecos, la IA tiene que leer tu mensaje, pensar qué quieres hacer, elegir la herramienta adecuada y luego ejecutarla. Sin embargo, a veces sabes *exactamente* lo que quieres hacer y deseas que suceda **inmediatamente**, ¡en un abrir y cerrar de ojos!

Para eso sirven los comandos directos. Todos comienzan con una barra inclinada **`/`** (slash) y le indican al sistema que ejecute una acción de inmediato, omitiendo por completo el "cerebro" de la IA.

![Hecos - Direct Comands](https://github.com/Hecos-Project/Hecos-Assets/blob/main///004_HecosChat_Direct_Commands.png?raw=true)


---

## 🎩 Cómo usarlos en el Chat

¡Usar comandos directos en el chat es tan fácil como usar emojis en WhatsApp!

1. Haz clic en la barra de chat donde sueles escribir tus mensajes.
2. Escribe el carácter **`/`** (la barra inclinada).
3. **¡Magia!** Aparecerá un menú desplegable justo encima del cuadro de texto.
4. Este menú contiene *todos* los comandos disponibles en el sistema, tanto los alias intuitivos como las herramientas de plugins autogeneradas.
5. Puedes desplazarte por la lista con el ratón o las teclas de flecha del teclado, o seguir escribiendo para filtrar la lista. Por ejemplo, si escribes `/weather`, verás aparecer el comando meteorológico.
6. Presiona **Tab** o haz clic con el ratón en el comando para seleccionarlo.
7. Si el comando necesita información adicional (como la ciudad para el clima), dejará un espacio. Escribe, por ejemplo, `/weather Madrid` y presiona **Enter**. ¡Listo!

---

## 🔍 El "Spotlight": Comandos siempre a mano

¿Qué pasa si no estás en la ventana del chat? Tal vez estés explorando la página de plugins o leyendo otra pantalla. ¡No te preocupes! Puedes usar comandos directos *dondequiera* que estés gracias al **Spotlight**.

Spotlight es una barra de búsqueda flotante especial. Para abrirla:
1. Presiona la combinación de teclado: **`Ctrl + Alt + Espacio`** (mantén presionados Control, Alt y la barra espaciadora a la vez).
2. La pantalla se oscurecerá ligeramente y aparecerá una elegante barra de búsqueda en el centro.
3. Escribe lo que buscas (por ejemplo, `img` o `weather` o `calendar`).
4. Selecciona el comando con las flechas y presiona **Enter**.
5. ¡Hecos ejecutará la acción instantáneamente en segundo plano y te mostrará un mensaje de confirmación!

---

## 🎤 Comandos de Voz (Dictado & Wake Word)

También puedes lanzar comandos directos usando la **Wake Word** o desde un satélite remoto: di tu wake word seguida de **"slash"**, **"barra"** o **`/`** (ej. *"haicos slash status"*, *"ecos slash unmute"*). Hecos quita la wake word automáticamente y ejecuta el comando HDCS real `/status` o `/unmute`.

> **No confundir con Voice Aliases:** Los atajos vocales instantáneos sin LLM (ej. `"haicos check"` → *"Operativo."*) con canales estilo Proactive y chimes `.wav` tienen su propio capítulo en **[[🎧 Capítulo 33: Audio, Satélites y Voice Aliases|32_audio_voice_aliases_es]]**.

¡Puedes lanzar comandos directos simplemente **hablando**! Si usas la función de dictado por voz, el sistema es capaz de entender cuándo deseas ejecutar un comando en lugar de enviar un mensaje de texto normal.

Para activarlo, simplemente inicia tu frase (como primera palabra) con uno de los siguientes disparadores de voz:
* **"Comando"** (p. ej., *"Comando weather Madrid"*)
* **"Command"** (p. ej., *"Command clear"*)
* **"Slash"** (p. ej., *"Slash help"*)

¡El sistema interceptará automáticamente la palabra clave, la transformará en el símbolo `/` y enviará la instrucción directamente al motor de comandos!

---

## 🧩 Uso de Comandos Directos en "Flows" (Flujos)

Flows es el lugar donde creas rutinas automatizadas vinculando muchos nodos como si fueran piezas de Lego.
A veces, es posible que desees utilizar un comando directo dentro de un Flujo para garantizar que una acción se ejecute con precisión sin consultar a la IA.

Para hacer esto, solo necesitas usar un nodo especial:
1. En el menú de la izquierda de Flows, abre la categoría **SYSTEM** o **EXECUTOR**.
2. Busca el bloque llamado **`execute_slash_command`** y arrástralo a la pantalla.
3. Este nodo tiene un campo de texto llamado `command`. ¡Allí es donde debes escribir el comando a ejecutar!
4. **El truco de magia:** Si haces clic en el cuadro de texto del nodo y escribes `/`, se abrirá el menú de autocompletado igual que en el chat.
5. Alternativamente, puedes presionar `Ctrl + Alt + Espacio` para buscar el comando. Dentro del cuadro de texto del nodo, al presionar Enter, el comando se **pegará** mágicamente en el nodo.

---

## 📖 Catálogo Completo de Comandos Directos

Aquí está la lista completa de todos los comandos directos integrados en Hecos, divididos por categoría.

---

### 1. Comandos del Sistema (Categoría CORE)

Estos son los comandos fundamentales para administrar la aplicación Hecos, la sesión de chat, los documentos generados y las configuraciones del sistema.

| Comando Base | Alias Alternativos | Descripción |
| :--- | :--- | :--- |
| `/help` | `/?`, `/comandi` | Muestra la lista de todos los comandos slash y capacidades activas en el sistema. |
| `/status` | `/info` | Muestra el estado del sistema (modelo de IA activo, plugins cargados, uso de RAM y versión). |
| `/clear` | `/pulisci`, `/reset` | Borra todo el historial de la conversación actual para liberar memoria. |
| `/config get` | | Lee un valor de configuración interna utilizando la notación de puntos (ej. `categoria.clave`). |
| `/config set` | | Establece temporalmente un valor de configuración en la memoria RAM. |
| `/reload` | `/reload_commands` | Fuerza la recarga del registro de comandos (útil después de instalar nuevos plugins). |
| `/diagnostics` | `/diag`, `/diagnosi` | Ejecuta un diagnóstico exhaustivo de hardware y software (CPU, RAM, GPU VRAM, almacenamiento, backend y plugins) en Markdown. |
| `/show` | `/file`, `/anteprima` | Muestra una vista previa interactiva de un archivo local en el chat (con botón Visual Editor para archivos HTML). |
| `/docs` | `/documenti`, `/docs_list` | Lista todos los documentos generados en `media/documents` con enlaces clicables, tamaño y conteo de imágenes. |
| `/info` | `/module info`, `/pkg info` | Muestra la tarjeta técnica de capacidades (capability card) de un módulo o paquete instalado. |
| `/copyright` | `/author`, `/credits` | Muestra los detalles oficiales de autoría, licencia y copyright de Hecos. |

#### Ejemplos Prácticos:
* **`/help`**
  1. `/help` (muestra la lista general de comandos)
  2. `/?` (muestra la ayuda rápida)
* **`/status`**
  1. `/status` (visualiza el modelo activo y los recursos del sistema)
  2. `/info` (muestra la versión actual de Hecos)
* **`/clear`**
  1. `/clear` (vacía la conversación actual)
  2. `/pulisci` (reinicia el contexto)
* **`/config get` / `/config set`**
  1. `/config get ai.model` (muestra el modelo de IA configurado)
  2. `/config set system.theme dark` (cambia el tema de la interfaz a oscuro)
* **`/diagnostics`**
  1. `/diagnostics` (ejecuta el escaneo de salud del sistema)
* **`/show`**
  1. `/show C:\Hecos\hecos\media\documents\informe.html` (abre la vista previa del documento)
* **`/docs`**
  1. `/docs` (lista todos los documentos disponibles)

---

### 2. Comandos de Control de Payload y Tokens (Categoría PAYLOAD)

Estos comandos permiten **inspeccionar y controlar en tiempo real la composición del payload** enviado al modelo LLM. Dado que el catálogo de plugins genera esquemas JSON de funciones de hasta **~85.000 caracteres (~25.000 tokens)**, estos interruptores permiten eliminar la latencia, optimizar la VRAM y obtener respuestas inmediatas con modelos locales.

| Comando Base | Alias Alternativos | Descripción |
| :--- | :--- | :--- |
| `/payload` | `/context`, `/tokens` | Muestra una tarjeta con el estado de los interruptores de sesión y el recuento de caracteres/tokens del último envío al LLM. |
| `/tools` | `/tools on`, `/tools off`, `/tools_toggle`, `/fc` | Activa o desactiva el envío de los esquemas JSON de herramientas (Function Calling) al modelo. |
| `/notools` | `/notool`, `/disable_tools` | Desactiva inmediatamente los esquemas JSON de herramientas, liberando ~25.000 tokens para máxima velocidad. |
| `/sendtools` | `/enable_tools` | Reactiva el envío de esquemas JSON cuando deseas que la IA use herramientas o búsquedas web. |
| `/nosoul` | `/raw`, `/pure_llm` | Desactiva las directivas de personalidad (modo Pure LLM: respuestas neutrales y lógicas). |
| `/memory` | `/memory on`, `/memory off`, `/memoria` | Activa o desactiva la inclusión del historial de chat y recuerdos del vault en el prompt. |
| `/nomemory` | `/nomem` | Desactiva la memoria e historial para consultas aisladas de turno único. |

#### Ejemplos Prácticos:
* **`/payload`**
  1. `/payload` (muestra los caracteres y estimación de tokens del turno actual)
  2. `/context` (inspecciona el estado de Tools, Soul y Memory)
* **`/tools` / `/notools` / `/sendtools`**
  1. `/notools` (elimina todos los esquemas de herramientas: respuestas en fracciones de segundo)
  2. `/tools off` (mismo efecto que `/notools`)
  3. `/tools on` o `/sendtools` (habilita la ejecución de herramientas externas)
* **`/nosoul` (y `/soul on`)**
  1. `/nosoul` (desactiva el estilo de personalidad: respuesta puramente técnica)
  2. `/raw` (activa el modo Pure LLM)
  3. `/soul on` (reactiva las directivas de personalidad activa)
* **`/memory` / `/nomemory`**
  1. `/nomemory` (omite el historial previo: ideal para cambiar de tema instantáneamente)
  2. `/memory on` (restaura la continuidad del diálogo)

---

### 2b. Comandos Multimodal Action Plans (`/plan` y `/code`)

Orquesta Blueprints estructurados (código, sesiones fotográficas, viajes, flujos operativos) directamente desde el chat (véase [[📋 30. Multimodal Action Plans & Progression|29_action_plans_es]]):

| Comando Base | Alias Alternativos | Descripción |
| :--- | :--- | :--- |
| `/plan <solicitud>` | `/piano <solicitud>` | Genera un **Blueprint en Markdown** en modo Arquitecto sin ejecutar pasos todavía. |
| `/plan revise <notas>` | `/piano revise <notas>` | Revisa el plan activo conservando versiones (`v2`, `v3`...) y actualizando la checklist. |
| `/plan show` | `/plan status`, `/plan list`, `/plan clear`, `/plan approve` | Inspecciona el estado (`show`/`status`), cancela (`clear`/`cancel`), aprueba (`approve`) o consulta el modo (`mode`). |
| `/code [tarea]` | `/coder`, `/sviluppa` | Ejecuta el plan aprobado con el preset Coder (o lanza una tarea directa de programación). |

---

### 3. Comandos de Audio y Síntesis de Voz (Categoría AUDIO)

Comandos dedicados al subsistema de audio y síntesis de voz text-to-speech.

| Comando Base | Alias Alternativos | Descripción |
| :--- | :--- | :--- |
| `/speak` | `/tts`, `/say`, `/parla`, `/voce` | Síntesis de voz directa omitiendo el LLM (pronuncia el texto especificado con la voz activa). |
| `/voice` | `/audio` | Activa, desactiva, alterna o consulta la salida de voz global (`F6`): `/voice [on\|off\|toggle\|status]`. |
| `/mute` | `/silenzio` | Silencia inmediatamente la salida de voz global (`F6`). |
| `/unmute` | `/smuta` | Reactiva inmediatamente la salida de voz global (`F6`). |

#### Ejemplos Prácticos:
* **`/speak`**
  1. `/speak Hola Tony, todos los sistemas están en línea` (reproduce la voz directamente)
  2. `/tts Hello world, testing audio engine` (prueba rápida de pronunciación)

---

### 4. Comandos del Gestor de Paquetes (Categoría HPM)

Comandos para administrar el ecosistema modular de paquetes y extensiones de Hecos.

| Comando Base | Alias Alternativos | Descripción |
| :--- | :--- | :--- |
| `/hpm list` | | Lista todos los paquetes instalados con versión y autor. |
| `/hpm info <id>` | | Muestra los detalles de un paquete específico. |
| `/hpm search <texto>` | | Busca paquetes en el catálogo remoto de Hecos Store. |
| `/hpm install <id>` | | Descarga e instala un paquete desde la tienda oficial. |
| `/hpm uninstall <id>` | | Desinstala de forma segura un paquete. |
| `/hpm update <id\|all>` | | Actualiza un paquete (o todos) a la última versión disponible. |

#### Ejemplos Prácticos:
* **`/hpm list`**
  1. `/hpm list` (muestra los paquetes instalados)
* **`/hpm search`**
  1. `/hpm search vision` (busca módulos de visión por computadora)
* **`/hpm install` / `/hpm update`**
  1. `/hpm install net_search` (instala el módulo de búsqueda web)
  2. `/hpm update all` (actualiza todos los paquetes a la última versión)

---

### 4b. Comandos Directos de Autoconciencia de Paquetes y Extensiones (`AWARENESS`)

Comandos multi-repositorio para búsqueda por capacidades e instalación/activación en caliente (**Hot-Swap**), disponibles tanto en Chat/Spotlight como para modelos LLM locales (ver [[🧭 31. Autoconciencia de Paquetes y Extensiones|30_ecosystem_awareness_es]]).

| Comando Base | Alias Alternativos | Descripción |
| :--- | :--- | :--- |
| `/store [estado] [repo] [tipo]` | `/ecosystem`, `/pacchetti`, `/packages` | Lista paquetes activos, `installed`, `disabled`, `available` y actualizaciones (`updates`) en todos los repositorios configurados. |
| `/find_pkg <consulta>` | `/store_search`, `/cerca_pacchetto`, `/capability` | Busca por capacidad o palabra clave entre módulos locales deshabilitados y todos los repositorios Store. |
| `/pkg_info <package_id>` | `/store_info`, `/info_pacchetto` | Muestra ficha completa, herramientas, comandos slash, repositorio y dependencias del paquete. |
| `/pkg_install <package_id>` *(Admin)* | `/acquire_pkg`, `/installa_pacchetto`, `/pkg_enable` | Instala desde un repositorio configurado o reactiva un paquete local deshabilitado con recarga en caliente. |
| `/store_sync` | `/repo_sync`, `/aggiorna_store` | Fuerza la actualización de los catálogos en todos los repositorios HPM configurados. |

#### Ejemplos Prácticos:
* `/store available` — muestra los paquetes disponibles para instalar.
* `/find_pkg weather` — localiza `weather_pro` indicando si está activo, deshabilitado o en el Store.
* `/pkg_info mail` — inspecciona los detalles del paquete de correo.
* `/pkg_install weather_pro` — instala o habilita en caliente `weather_pro`.
* `/store_sync` — actualiza inmediatamente las cachés de todos los repositorios.

---

### 5. Comandos de Flujos (Categoría FLOWS)

Estos comandos le permiten enumerar, ejecutar y verificar el estado de los flujos de automatización creados en la sección **Flows**.

| Comando Base | Alias Alternativos | Descripción |
| :--- | :--- | :--- |
| `/flow list` | `/flows`, `/flow ls` | Enumera todos los flujos disponibles guardados en el espacio de trabajo (`workspace/flows/`). |
| `/flow run` | `/flow exec` | Ejecuta un flujo específico inmediatamente por su nombre. |
| `/flow trigger` | `/trigger` | Activa manualmente un flujo específico (funciona idénticamente a run). |
| `/flow status` | `/flow log` | Muestra el último registro de ejecución (el resultado de la última ejecución) de un flujo. |

#### Ejemplos Prácticos:
* **`/flow list`**
  1. `/flow list` (enumera flujos con su tipo de disparador y estado)
  2. `/flows` (enumera todos los archivos YAML rápidamente)
* **`/flow run`**
  1. `/flow run morning_routine` (ejecuta la rutina matutina programada)
* **`/flow status`**
  1. `/flow status morning_routine` (muestra si la rutina tuvo éxito)

---

### 6. Comandos de Plugins (Categoría PLUGINS)

Comandos expuestos por los diversos módulos y plugins activados en Hecos.

| Comando Base | Alias Alternativos | Descripción |
| :--- | :--- | :--- |
| `/soul` | `/persona`, `/personality` | Cambia la personalidad activa de Hecos (ej. `/soul Motoko`) o gestiona su estado (`/soul on` / `/soul off`). |
| `/souls` | `/personas` | Enumera todas las personalidades instaladas en el sistema. |
| `/calendar` | `/calendario`, `/appuntamenti` | Muestra los próximos eventos guardados en el calendario de Hecos. |
| `/img` | `/image`, `/photo`, `/foto` | Genera una imagen mediante IA a partir de una descripción textual. |
| `/list` | `/lists`, `/liste` | Muestra todas las listas activas guardadas (Compras, Tareas, etc.). |
| `/lista` | | Muestra todos los elementos dentro de una lista específica. |
| `/list add` | `/lista aggiungi` | Añade un elemento a una lista (la crea si no existe). |
| `/list done` | `/lista spunta` | Marca un elemento como completado en una lista. |
| `/reminder` | `/ricorda`, `/promemoria` | Establece un recordatorio con fecha/hora en lenguaje natural. |
| `/reminders` | `/promemoria list` | Enumera todos los recordatorios activos con sus identificadores ID. |
| `/meteo` | `/weather`, `/tempo` | Muestra las condiciones climáticas actuales o pronósticos para una ciudad. |

#### Ejemplos Prácticos:
* **`/soul`**
  1. `/soul Motoko` (cambia a la personalidad "Motoko")
  2. `/persona 2` (cambia a la segunda personalidad de la lista)
  3. `/soul off` (desactiva la personalidad para modo Pure LLM)
* **`/calendar`**
  1. `/calendar` (muestra los próximos eventos)
* **`/img`**
  1. `/img un lindo gatito en el espacio con traje de astronauta` (genera la imagen)
* **`/list` / `/lista` / `/list add`**
  1. `/list add Compras Leche` (añade "Leche" a la lista "Compras")
  2. `/lista Compras` (muestra los elementos de "Compras")
* **`/reminder` / `/reminders`**
  1. `/reminder recoger la ropa en la tintorería a las 17:45` (fija un recordatorio)
  2. `/reminders` (lista los recordatorios activos con sus ID)

---

## ⏰ Focus: Cómo usar los Recordatorios (`/reminder` vs `/reminder.set_reminder`)

El plugin de recordatorios tiene dos modos para ser invocado mediante comandos directos. Comprender la diferencia es fundamental.

### 1. El comando amigable: `/reminder`
Diseñado para seres humanos, utiliza un analizador inteligente de lenguaje natural.

* **Sintaxis:** `/reminder <título> a las/en <hora/fecha>`
* **Cómo funciona:** Busca palabras clave como "a las", "en", "el" y calcula la fecha automáticamente.

---

### 2. El comando técnico/autogenerado: `/reminder.set_reminder`
Vinculado directamente a la función interna de Python.

* **Por qué NO usarlo en chat:** Espera argumentos estructurados (`title`, `when`). Al escribir en chat asigna toda la frase a `title` causando error. Úselo en **Flows**.

---

## ⚙️ Comandos Avanzados Autogenerados (`/<tag>.<method>`)

Hecos genera automáticamente un comando directo para cada herramienta de cada plugin cargado:
`/<tag_plugin>.<nombre_metodo>`

#### Ejemplos comunes:
* **`/executor.reboot_system`** (reinicia el sistema Hecos)
* **`/executor.kill_process chrome.exe`** (termina Google Chrome)
* **`/browser.open_url https://wikipedia.org`** (navega a una URL con el navegador de la IA)
