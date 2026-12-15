[[ 🇬🇧 English | 26_package_manager_en ]] | [[ 🇮🇹 Italiano | 26_package_manager_it ]] | [[ 🇪🇸 Español | 26_package_manager_es ]]

---

# 📦 27. Hecos Module Manager

El **Hecos Module Manager** (impulsado internamente por **HPM — Hecos Package Manager**) es el centro de control unificado de la extensibilidad de Hecos. Todo en Hecos es un **módulo** — desde componentes *Core System* hasta paquetes `.hpkg` instalables — gestionado desde una sola interfaz coherente.

Hecos está diseñado sobre un **núcleo (Core) minimalista, sólido y ligero**, concebido para gestionar únicamente los servicios indispensables: el servidor WebUI, el ciclo del agente conversacional, el entorno de sandbox y la seguridad del sistema. Todo lo demás—desde las capacidades de IA hasta completas aplicaciones visuales—se estructura a través de **módulos y paquetes instalables**. Gracias a este enfoque, Hecos no es una herramienta estática con límites prefijados, sino una plataforma abierta capaz de realizar prácticamente cualquier tarea.

---

## 🧩 El Concepto Fundamental: "Todo en Hecos es un Módulo"

En Hecos no existe una división estricta entre "funciones del sistema" y "extensiones de terceros": **cada capacidad es un módulo autónomo**.

Los paquetes HPM (distribuidos en el formato cifrado y firmado `.hpkg`) unifican la distribución de todos los componentes del ecosistema:
- **Core Modules:** Módulos centrales que operan a bajo nivel en el sistema.
- **Plugins:** Herramientas reactivas invocadas por el LLM para interactuar con el entorno (automatización del SO, búsqueda en la red, visión, audio).
- **Autonomous Apps (Aplicaciones Autónomas):** Auténticas aplicaciones web locales completas, con interfaz a pantalla completa, rutas API independientes y almacenamiento propio (ej. *Drive*, *Flows*, *Lists*, *Calendar*).
- **System Apps:** Herramientas dedicadas a mantenimiento, diagnóstico y copias de seguridad.
- **Almas / Souls *(tipo en código: `persona`)*:** Paquetes de identidad, tono, trasfondo, avatar y directivas para los compañeros de IA.
- **Widgets:** Componentes visuales interactivos diseñados para integrarse en la Control Room.
- **Libraries & Assets:** Librerías compartidas, recursos multimedia y modelos auxiliares.

---

## ⚙️ Integración Automática en el Central Hub

Una de las características más destacadas de la arquitectura HPM es su integración inmediata con el **Central Hub**:

> [!IMPORTANT]
> **Paneles de Control Dinámicos:** Cada paquete de Hecos define en su manifiesto un `ConfigPanelDescriptor` (plantilla HTML, scripts JS y estilos CSS). En el mismo instante en que se instala un paquete `.hpkg`, **su panel de configuración dedicado aparece de forma automática en la barra lateral del Central Hub**, sin necesidad de reiniciar el servidor Hecos ni recargar procesos en segundo plano.

Asimismo, la configuración de cada módulo se aísla mediante modelos **Pydantic** y archivos TOML estructurados, garantizando validación de tipos, recuperación automática ante archivos dañados y ausencia total de conflictos entre módulos.

---

## 🐍 Entorno Virtual de Python Aislado

Los módulos de Hecos suelen requerir dependencias complejas de Python (como `opencv`, `pillow`, `requests`, `reportlab`, etc.).
HPM incorpora un **Dependency Resolver** integrado:
- Cada paquete especifica sus dependencias en el archivo `hpkg_manifest.json` (o `hpkg_manifest.toml`).
- Al instalarlo, HPM descarga e instala automáticamente las librerías necesarias dentro del entorno virtual propio de Hecos (`C:\Hecos\python_env\`), protegiendo completamente la instalación global de Python de su equipo.

---

## 🖥️ Interfaz Web del Module Manager

Se puede acceder a la consola gráfica del gestor de módulos de dos maneras:
1. Haciendo clic en el botón **`MODULE MANAGER`** situado en la parte inferior de la barra lateral izquierda del Chat.
2. Desde el **Central Hub**, pulsando la tarjeta **Module Manager** en la pantalla de bienvenida o navegando a `/hecos/config/ui#packages`.

![Hecos Package Manager](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_Package_Manager_005.png?raw=true)

La interfaz se compone de 4 paneles operativos principales:

### 1. Package Library (Biblioteca de Paquetes Instalados)
- **Visualización Flexible:** Alterne al instante entre una vista de lista compacta (**List View**) y una cuadrícula de tarjetas interactivas (**Wall View**).
- **Interruptor de Activación:** Cada paquete cuenta con un conmutador rápido para activarlo o desactivarlo al vuelo. Desactivar un módulo retira sus herramientas del prompt del LLM sin requerir su desinstalación.
- **Buscador y Filtros:** Búsqueda inmediata con `Ctrl+F` y filtros rápidos por categoría (*PLUGINS*, *MULTIMEDIA*, *CONECTIVIDAD*, *UTILIDADES*) y tipo de módulo (*Plugin*, *App*, *Widget*, *Persona*).
- **Selección Múltiple (Operaciones Batch):** Permite seleccionar varios paquetes a la vez para realizar desinstalaciones en lote limpias y eficientes.
- **Comprobación de Actualizaciones:** El botón `Check for updates` consulta el repositorio remoto para comprobar si existen nuevas versiones para los paquetes instalados.

### 2. Instalador Drag & Drop
Ubicado en la parte superior de la biblioteca de paquetes:
- Arrastre y suelte cualquier archivo `.hpkg` o `.zip` directamente en la zona designada para iniciar la instalación de inmediato.
- **Opciones para Desarrolladores:** Conmutadores para admitir paquetes no firmados (*Allow unsigned packages*, ideal para pruebas locales de desarrollo) y omitir la instalación de dependencias (*Skip dependency installation* para reinstalaciones rápidas).
- **Barra de Progreso Unificada:** Monitorización en tiempo real de la extracción, verificación de firmas Ed25519, instalación de dependencias pip y registro en la base de datos `packages.db`.

### 3. Core System (Módulos del Sistema)
Permite inspeccionar los módulos integrados de bajo nivel (como controladores de audio, enrutamiento de IA, almacén de memoria y entorno WebUI), protegiéndolos contra eliminaciones accidentales.

### 4. Widget Layout
Permite activar, desactivar y ordenar los widgets visuales que componen el tablero de control de la **Control Room**.

---

## ⌨️ Comandos Directos (CLI / Chat HDCS)

Para usuarios avanzados, sesiones en terminal o automatización mediante scripts, HPM es totalmente accesible desde cualquier chat a través de los comandos `/hpm`:

| Comando | Sintaxis | Descripción |
| :--- | :--- | :--- |
| **Lista de Paquetes** | `/hpm list` | Muestra la lista de todos los módulos instalados, su versión y autor |
| **Buscar en la Tienda** | `/hpm search <consulta>` | Busca paquetes disponibles en el catálogo remoto (ej. `/hpm search weather`) |
| **Detalles del Módulo** | `/hpm info <id_paquete>` | Muestra descripción, autor, licencia y requisitos mínimos del sistema |
| **Instalar Paquete** | `/hpm install <id_paquete>` | Descarga e instala un paquete desde la Store oficial |
| **Desinstalar Paquete** | `/hpm uninstall <id_paquete>` | Elimina de forma limpia el paquete y sus archivos |
| **Actualizar Paquetes** | `/hpm update <id \| all>` | Actualiza un paquete específico o todos los módulos instalados |

---

## 🤖 Extensión Autónoma por el Agente de IA

Uno de los aspectos más innovadores de Hecos es la capacidad del asistente conversacional para **extender sus facultades de forma completamente autónoma**:

```mermaid
flowchart TD
    User["Usuario: 'Hecos, envía un correo con este informe'"] --> Agent["Agente de IA (Hecos Core)"]
    Agent --> Check{"¿Está instalado el módulo 'mail'?"}
    Check -- No --> SearchStore["El agente ejecuta: /hpm search mail"]
    SearchStore --> FindPkg["Encuentra el paquete: 'mail_manager'"]
    FindPkg --> AutoInstall["El agente ejecuta: /hpm install mail_manager"]
    AutoInstall --> Reg["HPM instala dependencias y monta el módulo"]
    Reg --> Ready["¡Nueva herramienta lista para operar!"]
    Ready --> Execute["El agente envía el correo al usuario"]
```

1. Cuando un usuario solicita una acción y el modelo detecta que carece de la herramienta adecuada en su prompt, el agente analiza sus requerimientos.
2. Al estar conectado al catálogo remoto de la Store (`https://hecos-project.github.io/store/index.json`), la IA puede buscar el módulo necesario con `/hpm search <palabra_clave>`.
3. El agente puede avisar al usuario o solicitar la instalación mediante `/hpm install <id>`, activando la herramienta al instante y completando la tarea sin complicaciones.

