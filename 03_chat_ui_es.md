[[ 🇬🇧 English | 03_chat_ui_en ]] | [[ 🇮🇹 Italiano | 03_chat_ui_it ]] | [[ 🇪🇸 Español | 03_chat_ui_es ]]

---

# 💬 4. Interfaz de Chat & UI

> *"La interfaz conversacional principal donde hablas con Hecos, envías imágenes y activas comandos. Un nexo cibernético que conecta tu núcleo local con la nube."*
> — Tour WebUI Hecos

El **Chat** es la interfaz principal de la WebUI de Hecos. Proporciona un entorno rico y moderno para interactuar con tu IA.

![Hecos Chat Interface](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_ImageGen_Module_1.png?raw=true)

---

### 🎛️ VISTA GENERAL DEL SISTEMA

---

## Características Clave
- **Texto Enriquecido y Código:** Admite renderizado completo de Markdown, tablas y bloques de código con resaltado de sintaxis.
- **Entrada Multimodal:** Arrastra y suelta imágenes directamente en el chat para que Hecos las analice utilizando sus capacidades de Visión.
- **Preset Manager (`F3`):** Panel lateral para buscar y cargar Global Presets y ajustar en caliente modelos LLM, personas, inferencia, síntesis de voz TTS y selección granular de herramientas con respuesta inmediata.
- **Integración de Voz:** Haz clic en el icono del micrófono o usa `Ctrl+Shift` para dictar mensajes utilizando la función Push-to-Talk.
- **Historial de Sesiones:** La barra lateral izquierda te permite administrar múltiples conversaciones, renombrarlas o eliminarlas. Todas las sesiones se guardan en tu Bóveda de Memoria Episódica local.
- **Modos de Privacidad:** Elige entre Normal (guardado), Auto-Wipe (solo en RAM) o Incógnito (sin dejar rastro) para cada conversación.
- **Comandos Directos:** Escribe `/` en la barra de entrada para acceder al HDCS (Hecos Direct Command System) para acciones instantáneas sin rodeos conversacionales.

---

## 🛠️ Análisis Profundo: La Interfaz Cibernética

### 1. Barra Lateral Izquierda: Configuración Neural
La barra lateral actúa como el panel de control y telemetría para la sesión activa. Moviéndose de arriba a abajo:

* **Preset Manager (`F3`):** Pastilla de estado interactiva que indica el Global Preset activo (o el estado `Preset Manager / Configure`). Al hacer clic en ella (o pulsar `F3`) se despliega el **Preset Manager** para buscar perfiles guardados y configurar modelos, parámetros, voz y control de payload en cualquier momento.
* **Stato del Sistema:** Diagnósticos en tiempo real que muestran el tipo de arquitectura (backend **Cloud** o **Local**), el **Nombre del Modelo** activo y la matriz de personalidad cargada, conocida como el **Alma** (Soul, por ejemplo, `Motoko Kusanagi`).
* **Capa de Privacidad:** Estados de conversación reforzados cibernéticamente:
    * `Normal`: Operaciones estándar, registros persistentes.
    * `Auto-Wipe`: Sesión en memoria volátil; los datos se borran automáticamente de la RAM al reiniciar el sistema.
    * `Incognito`: Enrutamiento oscuro. Cero huellas, cero registros, cero rastros dejados atrás.
* **Cuadrícula de Audio:** Panel de telemetría de voz de alta fidelidad con tres estados de alternancia:
    * `Continuous Audio`: Escucha persistente en segundo plano.
    * `Voice Activation`: Activa el procesamiento al detectar actividad de voz (VAD).
    * `PTT (Push-to-Talk)`: Entrada de modo dual. Haz clic en el icono de chat para cambiar entre Encendido/Apagado estándar o PTT. Alternativamente, usa la combinación de teclas rápidas **`Ctrl+Shift`** para activar un modo de walkie-talkie a nivel de hardware.
* **Control Room:** Un nodo plegable y deslizable integrado directamente dentro de la vista de chat para administrar widgets activos, pipelines de widgets y estados ambientales.
* **Botón Module Manager:** Ubicado en la parte inferior de la barra lateral (`MODULE MANAGER`), abre directamente `/hecos/config/ui#packages` para gestionar *Package Library*, *Core System*, *Widget Layout* y *Store*.

![Hecos Chat Interface](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_Chat_0020.png?raw=true)

### 2. Motor de Chat Principal y Terminal Superior
La vista de procesamiento central maneja el renderizado de datos y el monitoreo ambiental.

* **Indicadores del Panel Superior:** Relés de acceso rápido que rastrean el estado del flujo de audio junto con los nodos de macro-navigación: **Central Hub**, **Drive** (el administrador de archivos local de Hecos) y el **Panel de Flows** para el enrutamiento de automatización visual.
* **Indicador en Línea:** Un faro de estado central que pulsa visualmente para confirmar si el núcleo local o el proxy en la nube está transmitiendo activamente las respuestas.
* **Barra de Entrada Dinámica y HDCS (Sistema de Comandos Directos de Hecos):** Inicializar la entrada de texto con el carácter **`/`** despliega instantáneamente la ventana superpuesta de Comandos Directos. 
    
    Los comandos también se pueden vincular a través de síntesis de voz. Decir **"slash"**, **"command"** o **"comando"** seguido del identificador de la directiva activa el script de inmediato. 
    
    > *Ejemplo de Ejecución:* Pronunciar *"slash souls"* se compila en `/souls`, activando una impresión de diagnóstico completa de todas las almas de compañía instaladas localmente sin obstruir la ventana del contexto del chat.

### 3. Barra de Entrada y Tarjeta Multimodal Action Plans
Justo encima de la caja de chat se encuentran los accesos rápidos para adjuntos, **Reader**, **Media** (abre `hecos/media/` con `images`, `documents`, `audio`, `workspace` y `action_plans/`) y el botón **`Plan First`** (*Modo Arquitecto*).

* **Tarjeta en Vivo de Action Plan (`#agent-plan-slot`):** Muestra Blueprints en Markdown (`View Plan`), checklist interactiva, controles de filas/altura estilo Presenter (**`Rows`** · **`Adapt`** · **`Save UI`** + asa inferior), selector **`Run with Preset`**, **`Execute Plan`** / **`Next Step`** / marcado manual (`○` / `✓`), ventana flotante (**`Float`**), **`Pop-out`** multimonitor (`/action-plan-viewer`) y **Export / Import** nativo del SO (`.md` predeterminado, `.html` imprimible, `.yaml`, `.json`). Al finalizar, el plan permanece colapsado en una barra verde desplegable para revisión o exportación. Véase [[📋 30. Multimodal Action Plans & Progression|29_action_plans_es]].
