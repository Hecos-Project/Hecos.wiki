[[ 🇬🇧 English | 24_global_presets_en ]] | [[ 🇮🇹 Italiano | 24_global_presets_it ]] | [[ 🇪🇸 Español | 24_global_presets_es ]]

---

# 🎚️ 25. Global Presets

**Global Presets** and their companion **Overrides** form a core architecture in Hecos that enables users to manage, save, and toggle system-wide configurations, maintaining a clean distinction between **global system defaults** and **temporary session overrides**.

---

## What are Global Presets?

A Global Preset is a unified snapshot of your core environment settings (including default LLM models, AI Router parameters, system prompts, audio/TTS engines, and sandbox rules).

Rather than tweaking individual module settings across multiple menus, Hecos provides two dedicated, complementary control panels:

---

## 🎛️ The Two Configuration Layers

### 1. Global Defaults Panel (Sidebar – Shortcut `F3`)
- **Role:** Governs the **system-wide default values**.
- **Central Hub Integration:** This sidebar drawer connects directly to the **Central Hub** configuration core. It lets you tweak essential system defaults on the fly (primary model, default persona, voice, routing logic) without having to drill down into the Central Hub settings.
- **Snapshots & Portability:** Captures your current configuration into reusable and shareable preset files (`.global_preset.json`).


### 3. Payload & Tools Control (Token & Prompt Overhead Optimization)
Both panels integrate the dedicated **Payload & Tools Control** section, allowing you to configure exactly what components are injected into the LLM prompt:
- **Function Calling Tools (JSON Schemas):** Enable or disable injecting plugin tool schemas (saving up to ~25,000 prompt tokens). Turning this off maximizes inference speed and eliminates prompt bloat.
- **Soul & Personality Directives:** Injects or omits persona style and tone directives (allows running in clean "Pure LLM" mode).
- **Memory Vault & History:** Controls whether past turns and long-term memory vault context are sent, enabling single-turn isolated queries.

### 2. Chat Overrides Panel (Session Overrides – Shortcut `F2`)
- **Role:** Handles **session-level overrides** isolated strictly to the active chat conversation.
- **Dynamic Experimentation:** Allows you to temporarily deviate from global defaults to test different models, higher temperatures, or experimental personas inside a specific chat, without ever modifying or corrupting your base global settings.
- **Instant Reset:** You can wipe session overrides and snap back to global defaults with a single click at any time.

---

## ⌨️ Keyboard Shortcuts & Quick Access

| Feature | Shortcut | Alternative Method |
| :--- | :---: | :--- |
| **Global Defaults Panel** | `F3` | Click the Global Defaults button in the sidebar |
| **Chat Overrides Panel** | `F2` | Click the sliders/override icon in the chat topbar |

---

## 🚀 How to Use Them

1. **Configure or update system defaults (`F3`):**
   - Press `F3` (or click the sidebar button) to open the **Global Defaults** panel.
   - Adjust core defaults on the fly, or export/import preset snapshots to instantly retool your workspace.
2. **Experiment within a single chat (`F2`):**
   - While chatting, press `F2` to slide open the **Chat Overrides** panel.
   - Select an alternate model, adjust creativity, or load an alternative persona for testing.
3. **Reset session overrides:**
   - Click the reset button in the session overrides header to clear temporary overrides and return directly to your global defaults.
