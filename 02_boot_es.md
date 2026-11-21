[[ 🇬🇧 English | 02_boot_en ]] | [[ 🇮🇹 Italiano | 02_boot_it ]] | [[ 🇪🇸 Español | 02_boot_es ]]

---

# 🚀 2. Arranque y Controles Iniciales

Al iniciar Hecos, el sistema ejecuta su secuencia de **Arranque Sincronizado**.

### Diagnóstico Previo
Por defecto, el sistema verifica:
- Integridad de carpetas vitales (`core/`, `plugins/`, `memory/`, etc.).
- Estado del hardware (CPU y RAM dentro de los límites).
- Estado de los módulos de Audio y Voz.
- Respuesta del servidor de IA (Backend).
- Escaneo de Plugins activos/desactivados.

### ⚡ Instalador Unificado y Setup

> [!TIP]
> **Método Recomendado — Instalador Gráfico Oficial:** Descarga y ejecuta **`INSTALL_HECOS_WINDOWS.bat`** (Windows) o **`INSTALL_HECOS_LINUX.sh`** (Linux/macOS). No necesitas tener Python instalado: abre una ventana guiada de 5 pasos para instalar **Hecos Completo (Core + Tray)**, **Solo Core** o **Solo Tray**, con progreso en vivo y verificación final **Doctor**.

> [!IMPORTANT]
> **Ruta de Instalación**: Puedes instalar Hecos en cualquier disco o carpeta (por defecto `C:\Hecos` + `C:\Hecos-Tray` en Windows, `~/Hecos` + `~/Hecos-Tray` en Linux). Solo evita rutas con **espacios, acentos o caracteres especiales** (`! & ( )`) y carpetas sincronizadas como `OneDrive`. Core y Tray se conectan automáticamente mediante el registro compartido `install.toml`.

> [!WARNING]
> **Dependencias del Sistema**: El External Dependency Manager (EDM) integrado en la WebUI ayuda a instalar componentes opcionales del sistema (`VC_redist`, `Tesseract OCR`, `Node.js`). Las librerías de Python se mantienen estables con `constraints.txt`.

**Instalador por Línea de Comandos (CLI / Servidores Linux):**
- **Windows:** `scripts\windows\setup\HECOS_SETUP_WIZARD.bat` (admite `--unattended`, `--doctor`, `--gui`)
- **Linux / macOS:** `bash scripts/linux/setup/HECOS_SETUP_WIZARD.sh` (o `bash INSTALL_HECOS_LINUX.sh --cli`)

**Alternativa iniciando desde Hecos Tray:**
- **Windows:** `HECOS_TRAY_SETUP.bat` dentro de `Hecos-Tray`
- **Linux:** `bash HECOS_TRAY_SETUP.sh` dentro de `Hecos-Tray`

> [!TIP]
> **Inicios Posteriores**: Después de la configuración inicial, la forma más rápida de usar Hecos cada día es iniciar **Hecos Tray** (o activarlo al arrancar el sistema) y abrir la **Tray Dashboard** con doble clic en el icono.

### 🧩 Lanzador e Inicio de Componentes Individuales
Para usuarios de terminal o para iniciar componentes por separado sin la Tray:
- **Global Launcher (Menú de Terminal):** `HECOS GLOBAL LAUNCHER.bat` (Win) / `HECOS GLOBAL LAUNCHER.sh` (Linux) — inicia WebUI, Consola, Coding Studio CLI, Setup y Diagnóstico (`Doctor`).
- **Interfaz Web (Watchdog):** `HECOS_WEBUI_RUN_WIN.bat` (Win) / `HECOS_WEBUI_RUN_LINUX.sh` (Linux)
- **Consola de Terminal:** `scripts\windows\run\HECOS_CONSOLE_RUN_WIN.bat` (Win) / `scripts/linux/run/HECOS_CONSOLE_RUN.sh` (Linux)
- **Hecos Tray:** `START_HECOS_TRAY_WIN.bat` (Win) / `START_HECOS_TRAY_LINUX.sh` (Linux) dentro de `Hecos-Tray`

### 🏎️ Inicio Rápido (Fast Boot)
Puedes activar el **Inicio Rápido** en el Panel de Control (**F7**) bajo `SYSTEM` para omitir el chequeo inicial y reducir el tiempo de carga a **~0.5 segundos**.
