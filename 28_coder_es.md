[[ 🇬🇧 English | 28_coder_en ]] | [[ 🇮🇹 Italiano | 28_coder_it ]] | [[ 🇪🇸 Español | 28_coder_es ]]

---

# 💻 29. Hecos Coder & Workspace Runner

**Hecos Coder** (`id = "coder"`, `type = "system_app"`) es el paquete modular dedicado al **Desarrollo de Software, AI Coding & Workspace Runner**, distribuido a través de **Hecos-Packages** (`apps`).

> [!NOTE]
> **Modular por Diseño:** Para usuarios que no programan, el botón `Workspace` no recarga la barra superior del Chat. Cuando el paquete **Coder** está instalado y activo en **Module Manager → Package Library**, aparecen automáticamente tanto el botón **`Workspace`** en la barra superior (`is_hpm_installed('coder')`) como la pestaña **`Coder (Development)`** en el Central Hub.

---

## 🛠️ Capacidades Principales

### 1. Workspace Runner (`/workspace` y Modal en Chat)
- **Ejecución y Supervisión de Proyectos:** Catálogo interactivo de proyectos en `hecos/media/workspace`, ejecución directa de scripts Python (`Run`), baterías de pruebas `unittest` / `pytest` (`Test`) y aplicaciones web locales con detección de URLs y consola de logs en vivo.
- **Process Watchdog y Eliminación Segura:** Detecta y detiene procesos gestionados y procesos huérfanos en Windows que bloquean archivos del proyecto antes de eliminar carpetas del workspace.
- **Gestión Aislada de la tecla `Esc`:** Pulsar `Esc` dentro de Workspace Runner, el visor de código o **Monaco Workspace Explorer** cierra únicamente esa ventana modal sin cancelar la respuesta o voz activas.

### 2. Motor Aider Sidecar & Code Intelligence (Tree-Sitter)
- **Delegación Multi-Archivo (`CODER__run_aider_task`):** Ejecuta Aider dentro de `tools/aider_env`, heredando modelo, backend y `num_ctx` del Global Preset configurado (por defecto `hecos_coder`).
- **AST Repo Map (`CODER__repo_map`, `CODER__search_code`):** Genera mapas compactos de símbolos y líneas de código.
- **Checkpoints Git (`CODER__git_checkpoint`, `CODER__git_restore`):** Instantáneas no destructivas y reversión rápida de cambios.

### 3. CLI Bridge Nativo para Windows
Tres integraciones de terminal disponibles desde el Workspace Runner y el panel **Coder (Development)**:
1. **Action Trace Console:** Flujo en vivo de escrituras, validaciones sintácticas, tests y sondas HTTP.
2. **Workspace PowerShell:** Consola Windows en la carpeta del proyecto con `python_env` y `aider_env` en el `PATH`.
3. **Interactive Aider CLI:** Sesión interactiva de Aider (también ejecutable con `HECOS_CODING_CLI_WIN.bat`) vinculada a los modelos activos de Hecos.

---

## ⚙️ Panel en Central Hub (`#coder`)
Permite configurar ejecución desde la UI, verificación automática al guardar, timeouts de test, Global Preset y modelo de Aider, formato de edición (`diff` / `whole` / `udiff`) y directivas anti-alucinación para desarrollo de software.

---

## 📋 Integración con Multimodal Action Plans
**Hecos Coder** se integra de forma nativa con [[📋 30. Multimodal Action Plans & Progression|29_action_plans_es]] (`Plan First` / `/plan`): diseña planos completos de software (`[NEW]`/`[MODIFY]`/`[DELETE]` y pruebas de verificación), ajústalos con **`Revise`** o **`/plan revise`**, y ejecútalos con **`Execute Plan`** (o **`/code`**) seleccionando `Hecos Coder` / `Hecos Coder Pro` en **`Run with Preset`**.
