[[ 🇬🇧 English | 03_chat_ui_en ]] | [[ 🇮🇹 Italiano | 03_chat_ui_it ]] | [[ 🇪🇸 Español | 03_chat_ui_es ]]

---

# 💬 4. Chat Interface & UI

> *"The main conversational interface where you talk with Hecos, send images, and trigger commands. A cybernetic nexus connecting your local core to the cloud."*

The **Chat** is the primary interface of the Hecos WebUI. It provides a rich, modern environment for interacting with your AI.

![Hecos Chat Interface](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_ImageGen_Module_1.png?raw=true)

---

### 🎛️ SYSTEM OVERVIEW

---

## Key Features
- **Rich Text & Code:** Supports full Markdown rendering, tables, and code blocks with syntax highlighting.
- **Multimodal Input:** Drag and drop images directly into the chat to have Hecos analyze them using its Vision capabilities.
- **Preset Manager (`F3`):** Slide-out drawer to search and load Global Presets and calibrate LLM backends, models, personas, generation parameters, TTS voices, and granular payload tools with instant live feedback.
- **Voice Integration:** Click the microphone icon or use `Ctrl+Shift` to dictate messages using Push-to-Talk.
- **Session History:** The left sidebar allows you to manage multiple conversations, rename them, or delete them. All sessions are saved in your local Episodic Memory Vault.
- **Privacy Modes:** Choose between Normal (saved), Auto-Wipe (RAM only), or Incognito (no trace) for each conversation.
- **Direct Commands:** Type `/` in the input bar to access the HDCS (Hecos Direct Command System) for instant actions without conversational overhead.

---

## 🛠️ Deep Dive: The Cybernetic Interface

### 1. Left Sidebar: Neural Configuration
The sidebar acts as the telemetry and control deck for the active companion session. Moving from top to bottom:

* **Preset Manager (`F3`):** An interactive status pill displaying the active Global Preset (or `Configure` status). Clicking this pill or pressing `F3` opens the **Preset Manager** to search saved presets and adjust backends, models, inference sliders, voice synthesis, and payload controls on the fly.
* **System Status:** Real-time diagnostics displaying the architecture type (**Cloud** or **Local** backend), the active **Model Name**, and the loaded personality matrix—referred to as the **Soul** (e.g., `Motoko Kusanagi`).
* **Privacy Layer:** Cyber-hardened conversation states:
    * `Normal`: Standard operations, persistent logs.
    * `Auto-Wipe`: Volatile memory session; data automatically purges from RAM upon system reboot.
    * `Incognito`: Dark routing. Zero footprint, zero logs, zero traces left behind.
* **Audio Grid:** High-fidelity voice telemetry panel featuring three toggle states:
    * `Continuous Audio`: Persistent background listening.
    * `Voice Activation`: Triggers processing upon voice activity detection.
    * `PTT (Push-to-Talk)`: Dual-mode input. Click the chat icon to switch between standard On/Off or PTT. Alternatively, use the **`Ctrl+Shift`** hotkey combo to engage a hardware-level walkie-talkie mode.
* **Control Room:** A collapsible, slide-out node integrated directly within the chat view to manage active widgets, widgets pipelines, and environmental states.
* **Module Manager Link:** Located at the absolute bottom of the sidebar (`MODULE MANAGER`), this shortcut opens `/hecos/config/ui#packages` to manage Package Library, Core System modules, Widget Layout, and Store extensions.

![Hecos Chat Interface](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_Chat_0020.png?raw=true)

### 2. Main Chat Engine & Top Terminal
The central processing view handles data rendering and environmental monitoring.

* **Top Deck Indicators:** Quick-access relays tracking audio stream status alongside macro-navigation nodes: **Central Hub**, **Drive** (The Hecos localized file manager), and the **Flows Panel** for visual automation routing.
* **Online Indicator:** A central status beacon pulsing visually to confirm whether the localized core or cloud proxy is actively streaming responses.
* **Dynamic Input Bar & HDCS (Hecos Direct Command System):** Initializing your string input with the **`/`** character instantly deploys the Direct Commands overlay window. 
    
    Commands can also be hot-linked via voice synthesis. Saying **"slash"**, **"command"**, or **"comando"** followed by the directive identifier activates the script immediately. 
    
    > *Execution Example:* Voicing *"slash souls"* compiles into `/souls`, triggering a complete diagnostic printout of all locally installed companion personalities (souls) without clogging the chat context window.

### 3. Input Toolbar & Multimodal Action Plans Card
Just above the chat box, quick-action buttons provide document/image attachments, **Reader**, **Media** (opening `hecos/media/` with `images`, `documents`, `audio`, `workspace`, and `action_plans/`), and the **`Plan First`** toggle (`Architect Mode`).

* **Live Action Plan Card (`#agent-plan-slot`):** Displays structured Blueprints (`View Plan`), interactive checklists, Presenter-style row & height controls (**`Rows`** · **`Adapt`** · **`Save UI`** + bottom resize grip), **`Run with Preset`** selector, **`Execute Plan`** / **`Next Step`** / manual step toggle (`○` / `✓`), **`Float`** draggable window, **`Pop-out`** multi-monitor window (`/action-plan-viewer`), and native OS **Export / Import** (`.md` default, standalone `.html`, `.yaml`, `.json`). Completed plans collapse neatly into an expandable green summary bar so you can review or export them at any time. See [[📋 30. Multimodal Action Plans & Progression|29_action_plans_en]].
