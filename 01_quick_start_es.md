[[ 🇬🇧 English | 01_quick_start_en ]] | [[ 🇮🇹 Italiano | 01_quick_start_it ]] | [[ 🇪🇸 Español | 01_quick_start_es ]]

---

# ⚡ 1. Guía de Inicio Rápido

¡Bienvenido a Hecos! Sigue estos pasos para instalar y configurar el sistema en tu PC en pocos minutos — **incluso si no tienes Python instalado**.

## 1. Instalación

### Método Recomendado — Instalador Gráfico Oficial (1 clic)

> [!TIP]
> **¡La forma más sencilla para todos los usuarios!** No necesitas instalar Python manualmente ni usar comandos de consola. Descarga un solo archivo desde la página de Releases de GitHub y sigue el asistente gráfico:

- **Windows:** descarga y haz doble clic en **`INSTALL_HECOS_WINDOWS.bat`**
- **Linux / macOS:** descarga y ejecuta **`bash INSTALL_HECOS_LINUX.sh`** (o desde terminal en una línea: `curl -fsSL https://raw.githubusercontent.com/Hecos-Project/Hecos/main/INSTALL_HECOS_LINUX.sh | bash`)

El instalador comprueba tu entorno automáticamente (si falta Python, descarga un **Python 3.11 portátil** verificado con SHA256) y abre un **Asistente de Instalación de 5 pasos**:
1. **Bienvenida e Idioma** — Elige el idioma (Español, Italiano, Inglés, Francés, Alemán) y comprueba lo que ya está instalado.
2. **Elige qué instalar** — Selecciona el modo que prefieras:
   - **Hecos Completo (Core + Tray — Recomendado):** descarga y enlaza automáticamente tanto el motor Core como la Tray Dashboard.
   - **Solo Hecos Core:** motor de IA, WebUI y CLI sin icono en la bandeja (ideal para servidores o uso independiente).
   - **Solo Hecos Tray:** panel Tray y Dashboard enlazado a un Core existente.
3. **Ubicación y Opciones** — Elige cualquier disco o carpeta (con botón **Examinar…**), activa el inicio automático, el motor de voz local **Piper TTS** y el acceso directo en el Escritorio.
4. **Instalación en Vivo** — Barra de progreso real y registro técnico en directo. Las dependencias se instalan usando versiones probadas en `constraints.txt`, evitando actualizaciones inesperadas que puedan romper el entorno.
5. **¡Listo!** — Verificación automática (**Doctor**) y botón directo **"Iniciar Hecos ahora"**.

> [!IMPORTANT]
> **Ruta de Instalación**: Ahora puedes instalar Hecos en **cualquier disco o carpeta** (ej. `C:\Hecos`, `D:\Apps\Hecos` en Windows, o `~/Hecos` en Linux): Core y Tray se encuentran automáticamente mediante el registro compartido `install.toml`. Evita rutas con **espacios, acentos o caracteres especiales** (`! & ( )`) y carpetas sincronizadas (`OneDrive`) o del sistema (`Program Files`).

> [!WARNING]
> **Dependencias Externas del Sistema**: Hecos incluye un **External Dependency Manager (EDM)** automático. Si faltan componentes opcionales del sistema (como `VC_redist`, `Tesseract OCR` o `Node.js`), la WebUI te avisará y permitirá instalarlos con un solo clic.

---

### Métodos Alternativos (CLI, Servidores e Instalaciones Modulares)

Si prefieres la línea de comandos, usas un servidor Linux sin pantalla o ya descargaste los paquetes manualmente:

| Método | Archivo | Cuándo usarlo |
|---|---|---|
| **Asistente CLI (Consola)** | `scripts/windows/setup/HECOS_SETUP_WIZARD.bat`<br>`scripts/linux/setup/HECOS_SETUP_WIZARD.sh` | Servidores Linux/SSH, modo desatendido (`--unattended`), diagnóstico (`--doctor`) o reparación (`Quick Repair`). |
| **Lanzador Global de Terminal** | `HECOS GLOBAL LAUNCHER.bat`<br>`HECOS GLOBAL LAUNCHER.sh` | Iniciar WebUI, Consola, Coding Studio CLI y Doctor sin usar la Tray (incluye acceso directo al Setup). |
| **Setup Independiente de Tray** | `HECOS_TRAY_SETUP.bat`<br>`HECOS_TRAY_SETUP.sh` | Flujo alternativo si descargas primero solo `Hecos-Tray`: instala su propio Python portátil con `tkinter` y permite descargar el Core. |

> [!NOTE]
> En equipos ya configurados, volver a abrir el setup realiza una comprobación rápida (`< 1 segundo`) y **omite `pip`** si todas las dependencias ya están satisfechas.

---

## 2. Primera Configuración en la WebUI

Una vez finalizado el setup y abierto Hecos, la WebUI te permite:
- Seleccionar el modelo de IA (local con Ollama / llama.cpp o en la nube).
- Configurar tus claves API y voces de IA (Piper, Kokoro, Fish Speech, etc.).
- Activar complementos e instalar paquetes desde la **Hecos Store**.

## 3. Uso Diario de Hecos

Después de la configuración inicial, el flujo diario más rápido es:
- Inicia **Hecos Tray** desde el acceso directo del Escritorio (o automáticamente al iniciar sesión).
- Haz **doble clic** en el icono de la bandeja para abrir la **Tray Dashboard**.
- Haz clic en **Iniciar Hecos** para poner el sistema en línea: la **WebUI** se abre automáticamente (o pulsa **F11** en cualquier momento).
- Si instalaste **Solo Hecos Core**, usa **`HECOS GLOBAL LAUNCHER.bat`** (o `.sh`) en la carpeta de Hecos.

## 4. Panel de Control (F7)

Para modificar parámetros, añadir claves API o activar complementos:
- Pulsa **F7** en tu teclado o haz clic en el icono de engranaje/logo en la WebUI para abrir el **Hecos Hub**.
- Los cambios se guardan al instante.

## 5. Tray — Tu Mando a Distancia Universal

Hecos Tray es el centro de control rápido de todo el sistema:
- El icono permanece junto al reloj del sistema, siempre disponible sin ocupar espacio.
- **Doble clic** en el icono para abrir la **Tray Dashboard** (iniciar/detener Hecos, logs en tiempo real, gestor de procesos, actualizaciones).
- **Clic derecho** para acceder al menú rápido con las acciones más comunes.

---
*¡Todo listo! Comienza a explorar el potencial de tu nueva capa operativa de IA soberana y local.*
