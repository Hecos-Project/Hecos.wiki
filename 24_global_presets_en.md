[[ 🇬🇧 English | 24_global_presets_en ]] | [[ 🇮🇹 Italiano | 24_global_presets_it ]] | [[ 🇪🇸 Español | 24_global_presets_es ]]

---

# 🎚️ 25. Global Presets / Preset Manager

**Global Presets** and the **Preset Manager** drawer form the core operational control deck of Hecos. This architecture allows you to assemble, configure, search, and test complete system snapshots on the fly, maintaining an intuitive distinction between **global system defaults** and **temporary session drafts (Chat Drafts)**.

---

## ⚡ Evolution into the Unified Preset Manager

In earlier releases, Hecos maintained separate configuration panels for global defaults and per-chat overrides. This architecture has been unified into a single, cohesive drawer: **Preset Manager**:

> [!NOTE]
> **Unified Architecture:** From the **Preset Manager** drawer, you can search and load saved presets, calibrate every facet of Hecos (LLM backends and models, Souls, inference parameters, TTS voice synthesis, and granular payload tool selection), test changes live in your conversation, or promote them to a permanent preset with a single click.

> [!TIP]
> **Soul (`persona`) vs Global Presets:** A **Soul** (technically named `persona` in code and `.hpkg` packages) defines *only* the AI's identity, character, tone, and avatar (see [[🎭 15. Souls (AI Identities)|14_personas_en]]). A **Global Preset** bundles together **all individual presets** created across the various Hecos sections — **Soul** + **LLM Model** + **Inference Preset** + **TTS Voice Preset** + **Payload & Tools** — so you can switch complete setups in one click.

---

## 🔄 Workflow: Instant Session Drafts & Promotion

Interacting with the Preset Manager is built on the principle of **instant live feedback**:

1. **Instant Session Drafts (`Draft Mode`):** Any modification made to sliders, models, voices, or instructions takes **immediate effect in the active chat**. No manual saving is required to experiment: as soon as you send your next message, the AI responds using your newly adjusted settings.
2. **Sync Status Badge:** Located at the top of the panel, the status badge indicates whether your current settings match a saved profile (`✓ Synced`) or contain active unsaved modifications (`● Live draft (N mod.)`).
3. **The Promotion Bar:** Four dedicated action buttons let you choose how to persist or discard changes:
   - **`Update Preset`:** Overwrites the currently selected preset file (`.global_preset.yaml` or `.json`) with your active parameters.
   - **`New Preset`:** Saves your current settings under a new custom name, making it reusable across future sessions.
   - **`Use as Default`:** Sets the current configuration (with or without a named preset) as the global system default for all newly created chats.
   - **`Reset Chat`:** Discards all temporary session modifications in the active conversation and instantly restores global defaults.
4. **Import & Export:** Buttons in the top-right corner allow you to export or import `.global_preset.json` files for instant backups, server migrations, or community sharing.

---

## 🎛️ Preset Manager Panel Breakdown

The panel is organized into 7 functional sections, designed for both intuitive quick-access and granular fine-tuning:

### 1. Preset & Promotion Bar (Context & Action Deck)
- **Context Bar:** Displays at a glance the active settings for the current conversation (*This chat*) versus the default profile applied to newly created chats (*New chats default*).
- **Searchable Global Preset Picker & Total Counter:**
  - Displays the **total number of saved presets** (`N presets`) next to the selector label and the live **visible / total** count (`M / N`) inside the search bar while filtering.
  - Real-time text filter by preset name, ID, model, Soul, tags, or description.
  - Each preset entry displays inline telemetry badges: **creation date** (`📅 DD/MM/YY`), **usage count** (`⚡ N×`), and **last-used timestamp** (`🕒 DD/MM HH:MM` or `Never`), with a hover preview card showing model, Soul, TTS, and inference specs.
  - Accompanied by quick action buttons to **Rename** (`✏️`), **Duplicate** (`📋`), or **Delete** (`🗑️`) the selected preset.
- **Action Buttons:** Fast access to *Update Preset*, *New Preset*, *Use as Default*, and *Reset Chat*.

### 2. Model & Backend (Intelligence Core)
Enables you to select the inference provider and active neural model:
- **Available Backends:**
  - `Ollama (Local)`: Local GPU/CPU inference for quantized GGUF models (e.g., Gemma, Llama, Qwen, DeepSeek).
  - `Cloud API`: High-speed cloud providers (OpenAI, Google Gemini, Anthropic, Groq, etc.).
  - `KoboldCPP`: Highly compatible local GGUF server with optimized VRAM paging.
  - `Llama.cpp (GGUF)`: Direct native integration with the llama.cpp engine.
- **Model Name:** Dynamic selector that queries the chosen backend in real time and automatically populates installed and configured models.

### 3. Soul & Instructions (Identity & Directives)
- **Soul File:** Selects the cognitive Soul identity (`.yaml` file inside `hecos/personas/`), shaping the assistant's character, tone, emotional demeanor, and background lore.
- **Instructions & Notes Drawer (Collapsible):**
  - **Include Global Direct Instructions:** Toggles the foundational core system prompt instructions provided by Hecos.
  - **Include Global Safety Disclaimer:** Toggles safety boundaries and ethical guidelines.
  - **Custom Direct Instructions:** Multi-line text field for supplemental instructions specific to this session or preset.
  - **Notes & Context:** Scratchpad for session notes, links, or context. Checking `Send notes to AI as context` injects these notes straight into the prompt context.

### 4. Inference (Generation Parameters)
- **Inference Preset:** Quick selector for predefined profiles (e.g., *Creative*, *Precise*, *Balanced*, *Deterministic*).
- **Fine Tuning Drawer (Collapsible precision sliders):**
  - **Temperature (0.0 - 2.0):** Governs response creativity and entropy. Low values (0.2 - 0.4) enforce logical precision and clean code; higher values (0.7 - 1.1) produce expressive, natural prose.
  - **Top P (0.0 - 1.0):** Nucleus sampling threshold; restricts generation to the cumulative probability mass of the top tokens.
  - **Repeat Penalty (0.5 - 2.0):** Penalizes repetitive token sequences, eliminating phrase loops and redundant outputs.
  - **Max Tokens / Predict (128 - 32768):** Maximum number of tokens the model can generate in a single turn.
  - **Context Size (Auto / 512 - 131072):** Maximum context window allocated for the model.
  - **GPU Layers (Auto / -1 / Manual value):** Number of transformer layers offloaded to GPU VRAM (`-1` offloads all eligible layers).

### 5. Voice & TTS Matrix (Multimodal Speech Synthesis)
Hecos features a modular 4-engine neural voice architecture:
- **TTS Engine:**
  - `Piper (Fast)`: Ultra-lightweight ONNX synthesis running at near-zero latency, ideal for CPUs and mini-PCs.
  - `Kokoro (Balanced)`: 82M-parameter voice model delivering exceptional naturalness, fluent prosody, and tiny memory footprint.
  - `XTTS v2 (Quality)`: Advanced generative TTS with zero-shot multilingual voice cloning from a reference WAV sample.
  - `Fish Speech S2-Pro (Expressive)`: State-of-the-art autoregressive neural voice model for emotionally rich, nuanced dialogue.
- **Preview Voice Button:** Instantly test timbre, cadence, and speed using the active configuration without consuming chat turns.
- **Fine Tuning Drawer & Engine-Specific Controls:**
  - *Kokoro:* Features **Voice Blending** (mix two distinct voices with custom Alpha/Beta weights), sentence silence pause duration, volume, and playback speed.
  - *XTTS v2:* Speaker reference WAV audio file path for voice cloning, temperature, speed, top_k, top_p, repetition penalty, and length penalty.
  - *Fish Speech:* Audio reference file path and transcription text for clone conditioning, chunk length, temperature, top_p, and max tokens.

### 6. Payload & Tools Control (Prompt Overhead & Token Optimization)
This critical section gives you surgical control over what components enter the LLM prompt on every turn:

```mermaid
flowchart TD
    UserMsg["User Message"] --> PromptBuilder["Hecos Prompt Builder"]
    
    subgraph PayloadControl ["Payload & Tools Control"]
        T1["Function Calling Tools<br/>(~25k Schema Tokens)"]
        T2["Soul Directives<br/>(Lore, Demeanor, Style)"]
        T3["Memory Vault & History<br/>(Episodic Memory + Turns)"]
        T4["Thinking in History<br/>(&lt;think&gt;...&lt;/think&gt;)"]
    end
    
    T1 -.->|When OFF: Pure Conversation Mode & Guardrail Active| PromptBuilder
    T2 -.->|When OFF: Neutral / Pure LLM Prompt| PromptBuilder
    T3 -.->|When OFF: Isolated Single-Turn Query| PromptBuilder
    T4 -.->|When OFF: Prunes Past Reasoning Chains| PromptBuilder
    
    PromptBuilder --> LLM["LLM Engine (Ollama / Cloud)"]
```

- **Function Calling Tools (JSON Schemas) [All vs Granular Selection]:**
  - **What it does:** Injects tool execution schemas and protocols into the prompt.
  - **All (Auto) vs Granular Selection:** You can let Hecos expose all active non-lazy tools automatically, OR switch to **Granular Selection** to filter modules and cherry-pick individual tools (e.g., only `CODER__*` and `EXECUTOR__read_file`) with live per-module and total token-budget estimation (`selected / total tools · ~Xk tok`). Selecting `None` in granular mode cleanly disables tool overhead without losing your saved list.
  - **When to disable:** In pure conversational dialogue, roleplay, or creative writing. Turning this off (or narrowing via Granular Selection) drastically reduces prompt token overhead and Time-To-First-Token (TTFT) on local GPUs.
  - **Security Guardrail:** When tools are switched `OFF`, the prompt builder activates strict `CONVERSATION MODE`, and the system `Tool Dispatcher` enforces a hard barrier preventing accidental background tool execution.
- **Soul Directives:**
  - **What it does:** Injects the active Soul's lore rules, expressive quirks, and character instructions.
  - **When to disable:** When you require an objective, neutral, technical assistant ("Pure LLM Mode") without Soul styling.
- **Memory Vault & History:**
  - **What it does:** Sends recent conversation turns and long-term memories retrieved from the Episodic Memory Vault.
  - **When to disable:** For isolated, one-shot tasks (e.g., summarizing an article or translating a snippet) where past chat context would pollute or distract the response.
- **Enable Thinking & Include Thinking in History (`<think>`):**
  - **What it does:** Controls native chain-of-thought reasoning emission (for reasoning-capable models such as Gemma 4, DeepSeek R1, Qwen 3/2.5) and determines whether `<think>...</think>` blocks from earlier turns remain in conversation history.
  - **Benefit:** Disabling `<think>` history cleans up memory and preserves precious context space while keeping the model's final conversational answers.

### 7. Quick Test Lab (Isolated Sandbox Tester)
Located at the bottom of the panel, the **Quick Test Lab** provides an isolated test environment:
- **Instant Testing:** Enter a test prompt (e.g., *"Briefly introduce yourself in two sentences."*) to verify model, temperature, soul, and payload behavior immediately.
- **Zero History Pollution:** Interactions in the lab are never saved to the chat database or Episodic Memory Vault.
- **Complete Telemetry:** Displays generation latency, an expandable reasoning box (`💭 Thinking / Reasoning`), the output text, and a speaker button to listen to the result using your active TTS engine.

---

## ⌨️ Shortcuts & Access Points

| Action | Shortcut / Access | Description |
| :--- | :---: | :--- |
| **Preset Manager Drawer** | `F3` | Toggles open the **Preset Manager** drawer |
| **Quick Close** | `Esc` | Closes open picker dropdowns first, or closes the Preset Manager drawer while keeping modifications active |
| **Sidebar Status Pill** | Click `Global Preset` / `Preset Manager` | Clicking the status pill in the left chat sidebar opens the Preset Manager |
| **Push-to-Talk (PTT)** | `Ctrl+Shift` | Triggers hardware-level walkie-talkie voice input |
| **Reset Session** | Click `Reset Chat` | Clears session overrides and reverts immediately to global defaults |

---

## 🚀 Typical Workflows

### 1. High-Speed, Resource-Friendly Chat
1. Press `F3` to open the Preset Manager.
2. Expand the **Payload & Tools Control** drawer and switch **Function Calling Tools** to `OFF` (or select only needed tools in **Granular Selection**).
3. Press `Esc` to close: your conversation now runs with minimal schema overhead and significantly faster response times.

### 2. Creating a Custom "Hecos Coder" Preset
1. Open the Preset Manager (`F3`).
2. Pick your preferred coding model (e.g., `qwen2.5-coder:14b` or a Cloud backend).
3. In the *Inference* drawer, set **Temperature** to `0.2`.
4. Under *Payload & Tools Control*, choose **Granular Selection** and enable only coding-relevant modules (`CODER`, `EXECUTOR` file tools).
5. Turn off **Persona & Personality** for concise, non-conversational code output.
6. Click **`New Preset`**, name it `Hecos Coder`, and submit.
7. The preset is saved with creation and usage tracking, ready to filter and load in one click!

### 3. Setting Permanent System Defaults
1. Calibrate your ideal model, favorite soul, neural voice, and inference settings for your hardware.
2. Click **`Use as Default`**.
3. All new chats created in Hecos will automatically initialize with this configuration.

---

## 🧭 Best Practice: Agnostic Core & Dedicated Global Presets per Function

Hecos's core engine is deliberately **domain-agnostic**: in *Base Configuration* (no preset active), all active module tools remain available normally without hardcoded core restrictions.

However, for both **local models** (where `num_ctx` and GPU VRAM are finite) and cloud providers, the recommended workflow is to **create or use a dedicated, fine-tuned Global Preset for each specific function** instead of sending 150+ tools in a single generic profile:

| Function / Domain | Recommended Preset | Granular Tool Selection (`custom`) | Key Benefits |
| :--- | :--- | :--- | :--- |
| **Software Development** | `Hecos Coder` / `Hecos Coder pro` | `ACTION_PLANS__*`, `EXECUTOR__*`, `CODER__*` | Low temperature (`0.15–0.2`), zero roleplay overhead, automatic syntax/test checks and verified file links |
| **Storyboards & Photo Shoots** | `Hecos Storyboard & Photo Director` | `ACTION_PLANS__*`, `IMAGE_GEN__*` | Visual continuity bible (subject, wardrobe, lighting), shot-by-shot prompts, and **1-shot-at-a-time (`Next Step`)** generation |
| **General Planning, Travel & Research** | `Hecos Action Planner` | `ACTION_PLANS__*`, `NETSEARCH__*` | Itineraries, event schedules, manually checkable checklists, and live web research |
| **Pure Chat / Creative Writing** | Dedicated conversational preset | `Function Calling Tools: OFF` | Lowest latency (TTFT), zero tokens spent on unused JSON tool schemas |

> [!TIP]
> **Inheriting the Active Hub Model:** You can leave a Global Preset's **Model** field blank so it automatically inherits your Central Hub's active model, or pin a specialized model only for that profile. To learn how to combine dedicated presets with multi-step plans, see [[📋 30. Action Plans & Progression Tracking|29_action_plans_en]].
