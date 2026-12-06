[[ 🇬🇧 English | 30_ecosystem_awareness_en ]] | [[ 🇮🇹 Italiano | 30_ecosystem_awareness_it ]] | [[ 🇪🇸 Español | 30_ecosystem_awareness_es ]]

---

# 🧭 31. Autoconciencia de Paquetes, Extensiones y Repositorios (`AWARENESS`)

El subsistema de **Autoconciencia del Ecosistema y Multi-Repositorio** (`hecos/core/agent/module_awareness/`) proporciona a Hecos visibilidad completa sobre todo el ecosistema de módulos, aplicaciones, plugins y extensiones — tanto locales (activos o desactivados) como disponibles en todos los repositorios HPM configurados (`Hecos Official`, `Hecos-Elite`, repositorios corporativos o locales).

> [!NOTE]
> **Dónde activarlo:** Activar o desactivar `AWARENESS` se gestiona desde el **Module Manager** (`plugins.AWARENESS.enabled`). Las políticas operativas, directivas editables para la IA y guardias anti-alucinación se configuran en la pestaña **Autoconciencia del Ecosistema** dentro del **Central Hub** (`#tab-awareness`).

---

## 🔍 Capacidades Principales

1. **Visión Unificada Multi-Repositorio (Caché < 1ms):**
   - Agrega en un único resumen los **módulos integrados del core**, los paquetes HPM **activos**, los **instalados pero desactivados** (`installed_disabled`), los **disponibles en tiendas/repositorios** (`available`) y las **actualizaciones pendientes** (`updates`).
   - Opcionalmente inyecta un bloque compacto en el System Prompt desde caché RAM con contadores reales y sintaxis de comandos directos.
2. **Store Spotlight y Capability Matcher (Sin LLM):**
   - Antes de ejecutar herramientas, `capability_matcher.py` compara la intención del usuario con descripciones, etiquetas y capacidades en memoria RAM (< 1ms), destacando en el turno las extensiones pertinentes no instaladas o desactivadas (por ejemplo `weather_pro` para el clima o `mail` para correo).
3. **Adquisición e Instalación en Caliente (*Hot-Swap / Hot-Reload*):**
   - Reactiva paquetes locales deshabilitados o descarga archivos `.hpkg` firmados con Ed25519 desde los repositorios configurados, valida hashes SHA-256 y firmas criptográficas, sincroniza las plantillas WebUI/widget y carga las nuevas herramientas **en el mismo turno de chat** sin reiniciar Hecos.
4. **Directivas y Guardias Transparentes (estilo Messenger):**
   - Cada instrucción enviada al modelo (`routing_override.yaml` para `[AWARENESS]` y reglas de System Prompt) y ambas guardias anti-alucinación pueden **inspeccionarse, editarse, activarse/desactivarse o restablecerse por defecto** desde la interfaz:
     - **Guardia 1 (`guard_fake_install`)**: interviene si la IA afirma en texto haber instalado o activado un paquete sin ejecutar `AWARENESS__acquire_package` / `/pkg_install`.
     - **Guardia 2 (`guard_store_query`)**: interviene si el usuario pregunta qué hay en el Store o pide una extensión y la IA simula la respuesta sin consultar `AWARENESS`.
   - Los overrides y guardias de paquetes externos (`messenger`, `reminder`, `lists`, etc.) se mantienen aislados dentro del panel de configuración de cada paquete.

---

## ⌨️ Comandos Directos (`/slash`) y Herramientas IA (`AWARENESS__*`)

Puedes ejecutar estos comandos directamente en el **Chat** o en **Spotlight** (`Ctrl + Alt + Espacio`) omitiendo el LLM, o dejar que la IA utilice las herramientas nativas / comandos directos equivalentes.

| Comando Base | Alias Alternativos | Sintaxis y Parámetros | Herramienta IA | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `/store` | `/ecosystem`, `/pacchetti`, `/packages` | `/store [estado] [repo] [tipo]` | `AWARENESS__list_ecosystem` | Lista repositorios configurados y paquetes filtrados por estado (`all`, `available`/`disponibles`, `installed`/`instalados`, `active`/`activos`, `disabled`/`desactivados`, `updates`/`actualizaciones`), repositorio o tipo (`plugin`, `app`, `widget`, `core_module`, `persona`, `playbook`, `library`, `theme`). |
| `/find_pkg` | `/store_search`, `/cerca_pacchetto`, `/capability` | `/find_pkg <capacidad o palabra clave>` | `AWARENESS__search_capability` | Busca paquetes locales desactivados y en todos los repositorios Store configurados según una capacidad o palabra clave. |
| `/pkg_info` | `/store_info`, `/info_pacchetto` | `/pkg_info <package_id>` | `AWARENESS__inspect_package` | Muestra detalles completos de un paquete (versión instalada/remota, estado, repositorio, herramientas, comandos slash y dependencias). |
| `/pkg_install` *(Admin)* | `/acquire_pkg`, `/installa_pacchetto`, `/pkg_enable` | `/pkg_install <package_id> [auto\|install\|enable\|update] [confirm]` | `AWARENESS__acquire_package` | Instala un paquete desde un repositorio HPM o reactiva un paquete local deshabilitado con recarga en caliente. Requiere rol Admin. |
| `/store_sync` | `/repo_sync`, `/aggiorna_store` | `/store_sync` | `AWARENESS__refresh_repositories` | Fuerza la actualización inmediata de los catálogos en todos los repositorios HPM configurados. |

### Ejemplos Prácticos
* **Explorar el Store o ver actualizaciones:**
  - `/store available` (o `/store disponibles`) → muestra los paquetes aún no instalados.
  - `/store disabled` (o `/store desactivados`) → muestra los paquetes locales desactivados.
  - `/store updates` (o `/store actualizaciones`) → lista paquetes con actualización disponible.
* **Buscar extensiones por capacidad:**
  - `/find_pkg weather` (o `/find_pkg meteo`) → localiza `weather_pro` indicando su estado y repositorio.
  - `/find_pkg email` → busca módulos de correo electrónico.
* **Inspeccionar, instalar o sincronizar:**
  - `/pkg_info weather_pro` → muestra la ficha completa de `weather_pro`.
  - `/pkg_install weather_pro` (o `/pkg_install weather_pro confirm`) → instala o activa en caliente `weather_pro`.
  - `/store_sync` → actualiza las cachés de todos los repositorios.

---

## ⚙️ Políticas y Configuración

En el panel **Autoconciencia del Ecosistema** del Central Hub puedes ajustar:

1. **Modo de Adquisición desde el Store (`acquisition_mode`):**
   - `suggest_only`: solo informa qué paquete cubre la necesidad sin instalar nada.
   - `ask_approval` *(Recomendado)*: identifica el paquete y solicita confirmación antes de instalar (`user_confirmed`).
   - `auto_trusted_signed`: descarga, verifica e instala en caliente de forma autónoma paquetes **firmados con Ed25519** desde repositorios de confianza.
2. **Política de Módulos Locales Desactivados (`auto_enable_disabled_packages`):**
   - `never`: mantiene desactivados los módulos que hayas apagado manualmente.
   - `ask_approval`: pide confirmación antes de reactivarlos.
   - `auto`: reactiva y recarga en caliente el módulo local cuando sea necesario.
3. **Repositorios de Confianza (`trusted_repositories`) y Caché:**
   - Selecciona qué repositorios (`Hecos Official`, `Hecos Elite`, repos propios) están autorizados para auto-instalación firmada.
   - Configura el TTL de caché (`catalog_sync_ttl_minutes`, por defecto `60` min) y la comprobación al arranque (`background_update_check_on_boot`).
4. **Overrides por Global Preset:**
   - Cada **Global Preset / Soul** ([[🎚️ 25. Global Presets / Preset Manager|24_global_presets_es]]) puede sobrescribir estas políticas por perfil.

---

### Ver también
- [[⌨️ 12. Comandos Directos (HDCS)|11_direct_commands_es]]
- [[🧭 21. Enrutamiento IA & Overrides|20_routing_es]]
- [[📦 27. Hecos Module Manager|26_package_manager_es]]
- [[🛒 28. HPM Store & Ecosistema Modular|27_hpm_store_es]]
