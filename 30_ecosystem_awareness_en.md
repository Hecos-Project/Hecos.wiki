[[ 🇬🇧 English | 30_ecosystem_awareness_en ]] | [[ 🇮🇹 Italiano | 30_ecosystem_awareness_it ]] | [[ 🇪🇸 Español | 30_ecosystem_awareness_es ]]

---

# 🧭 31. Ecosystem Self-Awareness, Packages & Extensions (`AWARENESS`)

The **Ecosystem & Multi-Repository Self-Awareness** subsystem (`hecos/core/agent/module_awareness/`) gives Hecos live visibility over the entire ecosystem of modules, apps, plugins, and extensions — covering local built-ins, active and disabled HPM packages, and packages available across every configured HPM repository (`Hecos Official`, `Hecos-Elite`, corporate or local repositories).

> [!NOTE]
> **Where to enable it:** Enabling or disabling `AWARENESS` is controlled from the **Module Manager** (`plugins.AWARENESS.enabled`). Operational policies, editable AI directives, and anti-hallucination guards are managed inside the **Ecosystem Self-Awareness** tab in the **Central Hub** (`#tab-awareness`).

---

## 🔍 Core Capabilities

1. **Unified Multi-Repository Visibility (< 1ms Cache):**
   - Aggregates **core built-in modules**, **active HPM packages**, **installed-but-disabled packages** (`installed_disabled`), **Store-available packages** (`available`), and **pending updates** (`updates`) across all configured repositories.
   - Optionally injects a compact cached summary block into the System Prompt with live counts and direct command hints.
2. **Store Spotlight & Zero-LLM Capability Matcher:**
   - Before invoking tools, `capability_matcher.py` matches user intent against package descriptions, tags, tools, and capabilities in RAM (< 1ms) and highlights relevant uninstalled or disabled extensions directly in the turn (e.g., `weather_pro` for weather requests, `mail` for email).
3. **Hot-Swap / Hot-Reload Acquisition:**
   - Re-enables disabled local packages or downloads Ed25519-signed `.hpkg` packages from configured repositories, verifies SHA-256 hashes and cryptographic signatures, syncs WebUI/widget template loaders, and hot-loads new AI tools **within the same conversation turn** without restarting Hecos.
4. **Transparent Directives & Guards (Messenger Style):**
   - Every AI instruction (`routing_override.yaml` under `[AWARENESS]` and System Prompt rules) and both runtime anti-hallucination guards can be **inspected, edited, toggled ON/OFF, or reset to defaults** directly in the UI:
     - **Guard 1 (`guard_fake_install`)**: intervenes if the AI claims in plain text to have installed or enabled a package without executing `AWARENESS__acquire_package` / `/pkg_install`.
     - **Guard 2 (`guard_store_query`)**: intervenes if the user asks about Store availability or missing extensions and the AI guesses instead of querying `AWARENESS`.
   - Overrides and guards for external packages (such as `messenger`, `reminder`, or `lists`) remain scoped to each package's own settings panel.

---

## ⌨️ Direct Commands (`/slash`) & AI Tools (`AWARENESS__*`)

You can run these direct commands straight from **Chat** or **Spotlight** (`Ctrl + Alt + Space`) bypassing the LLM, or let the AI invoke the corresponding native tools / direct commands autonomously.

| Base Command | Alternative Aliases | Syntax & Parameters | Matching AI Tool | Description |
| :--- | :--- | :--- | :--- | :--- |
| `/store` | `/ecosystem`, `/pacchetti`, `/packages` | `/store [status] [repo] [type]` | `AWARENESS__list_ecosystem` | Lists configured repositories and packages filtered by status (`all`, `available`, `installed`, `active`, `disabled`, `updates`), repository name, or package type (`plugin`, `app`, `widget`, `core_module`, `persona`, `playbook`, `library`, `theme`). |
| `/find_pkg` | `/store_search`, `/cerca_pacchetto`, `/capability` | `/find_pkg <capability or keyword>` | `AWARENESS__search_capability` | Searches disabled local packages and all configured Store repositories for a capability or keyword. |
| `/pkg_info` | `/store_info`, `/info_pacchetto` | `/pkg_info <package_id>` | `AWARENESS__inspect_package` | Inspects full package metadata (installed/store version, status, repository, exposed tools, slash commands, and dependencies). |
| `/pkg_install` *(Admin)* | `/acquire_pkg`, `/installa_pacchetto`, `/pkg_enable` | `/pkg_install <package_id> [auto\|install\|enable\|update] [confirm]` | `AWARENESS__acquire_package` | Installs a package from configured HPM repositories or re-enables a disabled local package with hot-reload. Requires Admin role. |
| `/store_sync` | `/repo_sync`, `/aggiorna_store` | `/store_sync` | `AWARENESS__refresh_repositories` | Force-refreshes package catalogs across all configured HPM repositories. |

### Practical Quick Examples
* **Browse the Store or check updates:**
  - `/store available` → lists uninstalled packages available in configured stores.
  - `/store disabled` → lists locally installed packages currently toggled off.
  - `/store updates` → lists installed packages with newer versions available.
* **Search extensions by capability:**
  - `/find_pkg weather` → finds `weather_pro` and shows whether it is active, disabled, or available in the Store.
  - `/find_pkg email` → locates mail-capable extensions.
* **Inspect, install, or sync:**
  - `/pkg_info weather_pro` → displays full details, tools, and repository info for `weather_pro`.
  - `/pkg_install weather_pro` (or `/pkg_install weather_pro confirm`) → installs or hot-enables `weather_pro`.
  - `/store_sync` → immediately refreshes all repository catalog caches.

---

## ⚙️ Policies & Configuration

From the **Ecosystem Self-Awareness** panel in the Central Hub you can configure:

1. **Store Package Acquisition Mode (`acquisition_mode`):**
   - `suggest_only`: informs the user which package provides the requested capability without installing anything.
   - `ask_approval` *(Recommended)*: identifies the matching package and asks the user for confirmation before installing (`user_confirmed`).
   - `auto_trusted_signed`: autonomously downloads, verifies, and hot-installs **Ed25519-signed** packages from repositories marked as trusted.
2. **Disabled Local Packages Policy (`auto_enable_disabled_packages`):**
   - `never`: leaves manually disabled modules off until you re-enable them yourself.
   - `ask_approval`: asks confirmation before re-enabling.
   - `auto`: automatically re-enables and hot-loads the local module when needed.
3. **Trusted Repositories (`trusted_repositories`) & Cache TTL:**
   - Choose which repositories (`Hecos Official`, `Hecos Elite`, custom repos) are trusted for autonomous signed installation.
   - Adjust catalog cache duration (`catalog_sync_ttl_minutes`, default `60` min) and boot-time update checks (`background_update_check_on_boot`).
4. **Global Preset Overrides:**
   - Any **Global Preset / Soul** ([[🎚️ 25. Global Presets / Preset Manager|24_global_presets_en]]) can override `AWARENESS` policies per profile.

---

### See Also
- [[⌨️ 12. Direct Commands (HDCS)|11_direct_commands_en]]
- [[🧭 21. AI Routing & Overrides|20_routing_en]]
- [[📦 27. Hecos Module Manager|26_package_manager_en]]
- [[🛒 28. HPM Store & Modular Ecosystem|27_hpm_store_en]]
