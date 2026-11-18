[[ 🇬🇧 English | 27_hpm_store_en ]] | [[ 🇮🇹 Italiano | 27_hpm_store_it ]] | [[ 🇪🇸 Español | 27_hpm_store_es ]]

---

# 🛒 28. HPM Store & Ecosistema Modular

La **HPM Store** es el catálogo central oficial que permite convertir a Hecos en el compañero cibernético perfecto para cualquier flujo de trabajo.

Lejos de limitarse a un puñado de herramientas predeterminadas, la Store ofrece un repositorio en constante crecimiento de paquetes certificados. Estos dotan a la IA de capacidades que van desde la automatización avanzada hasta la producción multimedia, la organización personal y la gestión de redes o dispositivos inteligentes.

---

## 🌐 El Catálogo Oficial de la Store

El catálogo remoto oficial de Hecos está alojado en una dirección pública y segura:
```text
https://hecos-project.github.io/store/index.json
```
Cada vez que abre la pestaña **Store** en la WebUI o introduce `/hpm search` en el chat, Hecos consulta este índice en tiempo real para obtener la lista actualizada de módulos compatibles, sus descripciones, autores, tamaños y dependencias requeridas.

---

## 🧩 Mapa del Ecosistema: Categorías de Paquetes

El ecosistema de Hecos abarca una amplia variedad de categorías modulares diseñadas para responder a cualquier necesidad:

### 1. Productividad & Organización Personal
- **`drive` (Hecos Drive):** Un gestor de archivos local seguro y completo integrado en el sistema, con carga de documentos, previsualizaciones, etiquetas y carpetas protegidas.
- **`lists` (Gestión de Listas & Notas):** Aplicación autónoma y widget para la Control Room que permite gestionar listas de tareas, notas y compras con registro temporal de fechas de creación y finalización.
- **`calendar` (Calendario Inteligente):** Planificador con interpretación de lenguaje natural ("Hecos, programa una reunión mañana a las 15:00") y recordatorios directos del sistema operativo.
- **`document_maker`:** Generación automatizada de documentos estructurados, hojas de cálculo e informes profesionales en formato PDF y HTML creados por el agente.
- **`reminders`:** Programación avanzada de recordatorios a corto y largo plazo con notificaciones interactivas de escritorio.

### 2. Multimedia, Imagen & Síntesis de Voz
- **`image_gen` (Generación de Imágenes):** Generador de imágenes de alta resolución impulsado por motores neuronales de vanguardia (Flux, Stable Diffusion, ComfyUI, DALL-E), integrado directamente en el chat y en la Control Room.
- **`presenter` (Hecos Presenter):** Estudio de doblaje y locución multivoz sincronizada para podcasts, audiolibros y presentaciones.
- **`music_player` / Motor Multimedia:** Reproductor de audio y vídeo de alta fidelidad basado en VLC de 64 bits con respaldo automático en FFplay.

### 3. Conectividad, Web & Comunicación
- **`net_search` (Búsqueda Web en Vivo):** Herramienta reactiva que permite a Hecos consultar internet en tiempo real para obtener noticias de última hora, el tiempo o documentación técnica.
- **`messenger` / Bot de Telegram:** Enlace bidireccional para conversar con su instancia local de Hecos directamente desde Telegram en cualquier lugar.
- **`webhooks`:** Recepción y envío de eventos HTTP para conectar Hecos con servicios externos (ej. Home Assistant, GitHub o webhooks corporativos).

### 4. Automatización del Sistema & Control de Dispositivos
- **`flows` (Automatizaciones Visuales):** Entorno de programación visual mediante nodos (similar a Node-RED o ComfyUI) para crear flujos de trabajo automatizados entre sensores, modelos de IA y acciones del sistema operativo.
- **`os_automation`:** Control programático del ratón, teclado y gestión de ventanas del sistema operativo.
- **`browser_automation`:** Navegador automatizado en segundo plano para interactuar con sitios web, rellenar formularios y extraer información estructurada.

### 5. Inteligencia Ampliada & Herramientas de IA
- **`mcp_tools` (Model Context Protocol):** Hub universal para conectar cualquier servidor y registro de herramientas MCP externo directamente con Hecos.
- **`vision_tools`:** Inspección visual avanzada, análisis de capturas de pantalla en tiempo real y OCR multilingüe para documentos.

### 6. Almas (Souls), Personalidades y Temas
- Personalidades de IA instalables en un solo clic, con avatares, instrucciones de sistema personalizadas, voces neuronales y rasgos característicos únicos.
- Paquetes de temas para transformar por completo el diseño visual, paleta de colores y estilos de la WebUI de Hecos.

---

## 🖱️ Exploración e Instalación en un Clic

En el **Module Manager** (dentro de la pestaña **Store**):
1. **Navegación Visual:** Los paquetes se presentan en tarjetas visuales con iconos representativos, etiquetas de versión, categoría y un resumen claro de sus capacidades.
2. **Instalación en un Clic:** Al pulsar el botón **`Instalar`**, HPM realiza todo el proceso de forma automática:
   - Descarga el archivo `.hpkg` verificando su firma digital Ed25519 para garantizar su total autenticidad y seguridad.
   - Instala en segundo plano las librerías de Python requeridas.
   - Registra de forma dinámica las rutas API, las herramientas del agente y el **panel de configuración dentro del Central Hub**.
3. **Inspección Detallada:** El modal de información permite consultar el archivo `README.md` completo, la lista de funciones expuestas para Function Calling y los requisitos del sistema antes de instalar.

---

## 🏢 Repositorios Personalizados (Module Manager Settings)

Hecos no impone el uso exclusivo del repositorio oficial. Tanto empresas como desarrolladores pueden añadir repositorios propios o locales:

1. En el **Module Manager**, haga clic en el icono del engranaje en la esquina superior derecha (**Module Manager Settings**).
2. En la sección **Package Repositories**, introduzca URLs personalizadas (HTTP/HTTPS) o rutas de red local:
   ```text
   Official = https://hecos-project.github.io/store/index.json
   Empresa = https://packages.miempresa.internal/repo.json
   Local = C:\MisPaquetes\local_index.json
   ```
3. Los repositorios configurados aparecerán de inmediato en el selector de la Store, permitiendo distribuir paquetes privados o propietarios en entornos locales sin depender de internet.

