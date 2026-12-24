[[ 🇬🇧 English | 11_direct_commands_en ]] | [[ 🇮🇹 Italiano | 11_direct_commands_it ]] | [[ 🇪🇸 Español | 11_direct_commands_es ]]

---

# ⌨️ 12. Direct Commands (HDCS)

Imagine having a **magic wand** that lets you give precise orders to Hecos without having to have a long conversation with the Artificial Intelligence. This magic wand is called **HDCS (Hecos Direct Command System)**, or simply: **Direct Commands**.

Normally, when you write to Hecos, the AI has to read your message, think about what you want to do, choose the right tool, and then execute it. Sometimes, however, you know *exactly* what you want to do and you want it to happen **immediately**, in the blink of an eye!

That's what direct commands are for. They all start with a slash **`/`** and tell the system to execute an action right away, completely bypassing the AI's "brain".

![Hecos - Direct Comands](https://github.com/Hecos-Project/Hecos-Assets/blob/main///004_HecosChat_Direct_Commands.png?raw=true)


---

## 🎩 How to use them in the Chat

Using direct commands in the chat is as easy as using emojis on WhatsApp!

1. Click on the chat bar where you usually type your messages.
2. Type the **`/`** (slash) character.
3. **Magic!** A dropdown menu will appear right above the text box.
4. This menu contains *all* of the commands available in the system, both the user-friendly aliases and the auto-generated plugin tools.
5. You can scroll through the list with your mouse or keyboard arrow keys, or you can keep typing to filter the list. For example, if you type `/weather`, you will see the weather command appear.
6. Press **Tab** or click on the command with your mouse to choose it.
7. If the command needs extra information (like the city for the weather), it will leave a space for you. Type, for example, `/weather London` and press **Enter**. Done!

---

## 🔍 The "Spotlight": Commands always at your fingertips

What if you're not in the chat? Maybe you're looking at the plugins page or reading another screen. Don't worry! You can use direct commands *wherever* you are thanks to the **Spotlight**.

The Spotlight is a special floating search bar. To summon it:
1. Press the secret combination on your keyboard: **`Ctrl + Alt + Space`** (press Control, Alt, and the spacebar together).
2. The screen will slightly dim and a beautiful search bar will appear in the center.
3. Type what you're looking for (e.g. `img` or `weather` or `calendar`).
4. Select the command with the arrow keys and press **Enter**. 
5. Hecos will execute the action instantly in the background and show you a little confirmation message!

---

## 🎤 Voice Commands (Dictation & Wake Word)

You can launch direct commands simply by **speaking**:
- **Push-to-Talk (`Ctrl+Shift`):** start with **"Slash"** or **"Barra"** (e.g. *"Slash status"*).
- **Continuous Listening / Remote Satellite (Wake Word):** say your **wake word** followed by **"slash"**, **"barra"**, or **`/`** (e.g. *"haicos slash status"*, *"ecos slash unmute"*). Hecos strips the wake-word prefix automatically and executes the real `/status` or `/unmute` HDCS command.

> **Do not confuse with Voice Aliases:** Instant zero-LLM replies (such as `"haicos check"` → *"Operational."*) with Proactive-style output channels and `.wav` chimes are documented separately in **[[🎧 Chapter 33: Audio, Satellites & Voice Aliases|32_audio_voice_aliases_en]]**.

The older dictation trigger list also remains available when starting a phrase directly with **"Comando"**, **"Command"**, or **"Slash"** (automatically converted to `/`).

---

## 🧩 Using Direct Commands in "Flows"

Flows is the place where you create automatic routines by linking many nodes together as if they were Lego bricks. 
Sometimes, you might want to use a direct command inside a Flow, to ensure an action is executed precisely without asking the AI.

To do this, you just need to use a special node:
1. In the left menu of Flows, open the **SYSTEM** or **EXECUTOR** category.
2. Find the brick called **`execute_slash_command`** and drag it onto your screen.
3. This node has a text field called `command`. That's where you need to write the command you want to execute!
4. **The magician's trick:** If you click on the text box of the node and type `/`, the autocomplete dropdown will open just like in the chat! Select the command, and it will be written for you.
5. Alternatively, you can always press `Ctrl + Alt + Space` to search for the command. If you are inside the node's text box, pressing Enter won't execute the command right away, but will magically **paste** it into the node, ready to be saved!

---

## 📖 Complete Catalog of Direct Commands

Here is the complete list of all direct commands integrated into Hecos, categorized. Each command includes its description, alternative aliases, and practical examples of usage.

---

### 1. System Commands (CORE Category)

These are the fundamental commands for managing the Hecos application, the chat session, generated documents, and system configurations.

| Base Command | Alternative Aliases | Description |
| :--- | :--- | :--- |
| `/help` | `/?`, `/comandi` | Shows the list of all available slash commands and active capabilities in the system. |
| `/status` | `/info` | Shows system status (active AI model, loaded plugins, RAM usage, and Hecos version). |
| `/clear` | `/pulisci`, `/reset` | Clears the entire current chat conversation history to free memory. |
| `/config get` | | Reads an internal configuration value using dot notation (e.g., `category.key`). |
| `/config set` | | Temporarily sets a configuration value in RAM memory. |
| `/reload` | `/reload_commands` | Forces a reload of the command registry (useful after installing new plugins). |
| `/diagnostics` | `/diag`, `/diagnosi` | Runs a comprehensive hardware and software health check (CPU, RAM, GPU VRAM, storage, backend, plugins) producing a Markdown report. |
| `/show` | `/file`, `/anteprima` | Displays an interactive preview of a local file in chat (with Visual Editor button for HTML documents). |
| `/docs` | `/documenti`, `/docs_list` | Lists all generated documents in `media/documents` with clickable links, file size, and image count. |
| `/info` | `/module info`, `/pkg info` | Shows the capability card for an installed module or package. |
| `/copyright` | `/author`, `/credits` | Displays Hecos authorship, license, and copyright details. |

#### Practical Examples:
* **`/help`**
  1. `/help` (shows the main command list)
  2. `/?` (shows the quick reference help)
  3. `/comandi` (shows the command list in Italian)
* **`/status`**
  1. `/status` (visualizes active model and resources)
  2. `/info` (shows the running Hecos version info)
  3. `/status` (useful for checking if Ollama/Kobold backend is online)
* **`/clear`**
  1. `/clear` (empties the current chat screen)
  2. `/pulisci` (clears the conversation context)
  3. `/reset` (starts a fresh conversation)
* **`/config get`**
  1. `/config get ai.model` (shows the configured AI model)
  2. `/config get reminder.reminder_mode` (shows how reminders are alerted)
  3. `/config get system.theme` (shows interface theme)
* **`/config set`**
  1. `/config set ai.model masska129/gemma-4-abliterated:12b-qat` (temporarily overrides the model)
  2. `/config set reminder.max_reminders 30` (caps max active reminders at 30)
  3. `/config set system.theme dark` (switches UI theme to dark)
* **`/reload`**
  1. `/reload` (reloads all registered commands)
  2. `/reload_commands` (refreshes autocomplete palette)
  3. `/reload` (use if a newly loaded plugin does not show up)
* **`/diagnostics`**
  1. `/diagnostics` (runs full system diagnostics report)
  2. `/diag` (quick shortcut for diagnostics)
* **`/show`**
  1. `/show C:\Hecos\hecos\media\documents\report.html` (opens preview for the specified document)
  2. `/show my_document.html` (searches for the file automatically in `media/documents`)
* **`/docs`**
  1. `/docs` (lists all available generated documents)
  2. `/docs invoice` (filters documents containing the word "invoice")

---

### 2. Payload and Token Control Commands (PAYLOAD Category)

These commands allow you to **inspect and dynamically control the payload composition** sent to the LLM model. Because the plugin ecosystem generates function JSON schemas totaling up to **~85,000 characters (~25,000 tokens)**, these toggles allow you to eliminate latency, optimize VRAM, and achieve instant responses from local models.

| Base Command | Alternative Aliases | Description |
| :--- | :--- | :--- |
| `/payload` | `/context`, `/tokens` | Displays a detailed summary card showing active session toggles and byte/token counts of the last LLM request. |
| `/tools` | `/tools on`, `/tools off`, `/tools_toggle`, `/fc` | Enables or disables injecting function calling JSON tool schemas into the model prompt. |
| `/notools` | `/notool`, `/disable_tools` | Instantly disables tool schemas, freeing ~25,000 tokens for maximum inference speed and zero overhead. |
| `/sendtools` | `/enable_tools` | Re-enables tool schemas when you want the AI to call plugins, search tools, or file helpers. |
| `/nosoul` | `/raw`, `/pure_llm` | Disables personality directives and persona instructions (Pure LLM mode for neutral, zero-shot responses). |
| `/memory` | `/memory on`, `/memory off`, `/memoria` | Enables or disables injecting conversation history and memory vault blocks into the prompt. |
| `/nomemory` | `/nomem` | Disables memory and past history for isolated single-turn prompts. |

#### Practical Examples:
* **`/payload`**
  1. `/payload` (inspects characters and token estimates sent in the latest turn)
  2. `/context` (checks whether Tools, Soul, and Memory toggles are ON or OFF)
  3. `/tokens` (verifies prompt overhead)
* **`/tools` / `/notools` / `/sendtools`**
  1. `/notools` (strips all tool schemas immediately: local models respond in sub-seconds)
  2. `/tools off` (same effect as `/notools`)
  3. `/tools on` or `/sendtools` (re-enables external tool execution and SearXNG web searches)
* **`/nosoul` (and `/soul on`)**
  1. `/nosoul` (disables persona character conditioning: LLM answers objectively and cleanly)
  2. `/raw` (activates Pure LLM mode without soul prefixes)
  3. `/soul on` (re-enables active personality traits and style directives)
* **`/memory` / `/nomemory`**
  1. `/nomemory` (omits past chat turns from the prompt: ideal for switching topics cleanly)
  2. `/memory off` (pure zero-shot query without memory vault recalls)
  3. `/memory on` (restores conversational history continuity)

---

### 2b. Multimodal Action Plans & Architect/Coder Commands (`/plan` & `/code`)

Orchestrate structured blueprints (coding, photo shoots, travel, workflows) directly from chat without manual mode switching (see [[📋 30. Multimodal Action Plans & Progression|29_action_plans_en]]):

| Base Command | Alternative Aliases | Description |
| :--- | :--- | :--- |
| `/plan <task>` | `/piano <task>` | Designs a structured **Multimodal Action Plan Blueprint** in Architect mode without executing steps yet. |
| `/plan revise <notes>` | `/piano revise <notes>` | Revises the active pending plan in-place, preserving unaffected sections and incrementing version (`v2`, `v3`...). |
| `/plan show` | `/plan status`, `/plan list`, `/plan clear`, `/plan approve` | Inspects the active plan (`show`/`status`), clears it (`clear`/`cancel`), approves it (`approve`), or checks planning mode (`mode`). |
| `/code [task]` | `/coder`, `/sviluppa` | Executes the active approved plan with a Coding preset (or launches a direct Coder workflow for `<task>`). |

#### Practical Examples:
* **`/plan build a REST API with SQLite and unit tests`** (generates the Blueprint + Checklist awaiting approval)
* **`/plan Add evening portrait shots in warm candlelight`** *(or `/plan revise ...`)* (revises the active storyboard plan in-place)
* **`/plan show`** (prints active plan status and steps)
* **`/code`** (executes the active approved software plan step by step)

---

### 3. Audio & Speech Synthesis Commands (AUDIO Category)

Commands dedicated to the audio subsystem and direct text-to-speech synthesis.

| Base Command | Alternative Aliases | Description |
| :--- | :--- | :--- |
| `/speak` | `/tts`, `/say`, `/parla`, `/voce` | Direct TTS speech synthesis bypassing the LLM (immediately pronounces the specified text with the active voice). |
| `/voice` | `/audio` | Enable, disable, toggle, or inspect global Voice Output (`F6`): `/voice [on\|off\|toggle\|status]`. |
| `/mute` | `/silenzio` | Mute global Voice Output (`F6`) immediately and stop active TTS/Proactive playback. |
| `/unmute` | `/smuta` | Enable/unmute global Voice Output (`F6`) immediately. |

#### Practical Examples:
* **`/speak`**
  1. `/speak Hello Tony, all core systems are running at peak efficiency!` (synthesizes audio with the active TTS engine)
  2. `/tts Hello world, testing audio synthesis pipeline` (quick pronunciation test)
  3. `/say Warning: system battery level below 20 percent` (instant voice alert)

---

### 4. Package Manager Commands (HPM Category)

Commands modeled after standards like `npm` or `pip` to manage Hecos modular packages and extensions.

| Base Command | Alternative Aliases | Description |
| :--- | :--- | :--- |
| `/hpm list` | | Lists all installed packages in the system with version and author details. |
| `/hpm info <id>` | | Displays capability card and metadata for a specific package. |
| `/hpm search <query>` | | Searches the remote Hecos Package Store catalog. |
| `/hpm install <id>` | | Downloads and installs a package from the official Store. |
| `/hpm uninstall <id>` | | Safely uninstalls an installed package. |
| `/hpm update <id\|all>` | | Updates a package (or all packages with `all`) to the latest version. |

#### Practical Examples:
* **`/hpm list`**
  1. `/hpm list` (displays installed package registry)
* **`/hpm search`**
  1. `/hpm search vision` (searches for computer vision extensions)
  2. `/hpm search weather` (searches for weather modules)
* **`/hpm install` / `/hpm update`**
  1. `/hpm install net_search` (installs the web search package)
  2. `/hpm update all` (updates all installed packages to their latest release)
  3. `/hpm info calendar` (shows detailed documentation and tools for the calendar package)

---

### 4b. Ecosystem Self-Awareness, Packages & Extensions Commands (`AWARENESS`)

Multi-repository direct commands for capability discovery and hot-swap installation/enabling — usable both directly in Chat/Spotlight and autonomously by local LLMs (see [[🧭 31. Ecosystem Self-Awareness & Extensions|30_ecosystem_awareness_en]]).

| Base Command | Alternative Aliases | Description |
| :--- | :--- | :--- |
| `/store [status] [repo] [type]` | `/ecosystem`, `/pacchetti`, `/packages` | Lists active, `installed`, `disabled`, `available` packages and `updates` across all configured repositories. |
| `/find_pkg <query>` | `/store_search`, `/cerca_pacchetto`, `/capability` | Searches disabled local modules and all configured Store repositories by capability or keyword. |
| `/pkg_info <package_id>` | `/store_info`, `/info_pacchetto` | Displays full package metadata, exposed tools, slash commands, repository, and dependencies. |
| `/pkg_install <package_id>` *(Admin)* | `/acquire_pkg`, `/installa_pacchetto`, `/pkg_enable` | Installs a package from configured repositories or re-enables a disabled local package with instant hot-reload. |
| `/store_sync` | `/repo_sync`, `/aggiorna_store` | Force-refreshes package catalogs across all configured HPM repositories. |

#### Practical Examples:
* `/store available` — lists packages available to install from configured repositories.
* `/find_pkg weather` — locates `weather_pro` across local/disabled packages and configured Stores.
* `/pkg_info mail` — inspects full details of the mail package.
* `/pkg_install weather_pro` — installs or hot-enables `weather_pro`.
* `/store_sync` — immediately updates all repository catalog caches.

---

### 5. Flow Commands (FLOWS Category)

These commands allow you to list, run, and monitor automation flows created in the **Flows** editor.

| Base Command | Alternative Aliases | Description |
| :--- | :--- | :--- |
| `/flow list` | `/flows`, `/flow ls` | Lists all available flows saved in the workspace (`workspace/flows/`). |
| `/flow run` | `/flow exec` | Executes a specific flow immediately by name. |
| `/flow trigger` | `/trigger` | Manually triggers a specific flow (works identically to run). |
| `/flow status` | `/flow log` | Shows the last execution log (result) of a specific flow. |

#### Practical Examples:
* **`/flow list`**
  1. `/flow list` (lists flows with trigger type and active/inactive status)
  2. `/flows` (quick view of flow YAML files)
  3. `/flow ls` (compact flow listing)
* **`/flow run`**
  1. `/flow run morning_routine` (triggers the scheduled morning routine)
  2. `/flow run check_weather_alert` (runs the weather check flow)
  3. `/flow exec turn_off_everything` (runs a shutdown sequence flow)
* **`/flow status`**
  1. `/flow status morning_routine` (verifies whether the routine executed successfully)
  2. `/flow log check_weather_alert` (inspects debug logs of the latest run)
  3. `/flow status backup_data` (reads backup execution log)

---

### 6. Plugin Commands (PLUGINS Category)

These commands are exposed by the various modular plugins enabled in Hecos.

| Base Command | Alternative Aliases | Description |
| :--- | :--- | :--- |
| `/soul` | `/persona`, `/personality` | Switches the active Hecos persona (e.g. `/soul Motoko`) or manages state (`/soul on` / `/soul off`). |
| `/souls` | `/personas` | Lists all installed personalities in the system. |
| `/calendar` | `/calendario`, `/appuntamenti` | Shows upcoming events saved in the Hecos calendar. |
| `/img` | `/image`, `/photo`, `/foto` | Generates an AI image from a text description. |
| `/list` | `/lists`, `/liste` | Shows all saved lists (Groceries, To-Do, etc.). |
| `/lista` | | Shows all items inside a specific named list. |
| `/list add` | `/lista aggiungi` | Adds an item to a list (creates the list if it doesn't exist). |
| `/list done` | `/lista spunta` | Marks an item as done / checked off in a list. |
| `/reminder` | `/ricorda`, `/promemoria` | Sets a reminder with natural language date/time parsing. |
| `/reminders` | `/promemoria list` | Lists all active reminders with their unique 8-character IDs. |
| `/meteo` | `/weather`, `/tempo` | Shows current weather conditions or forecasts for a city. |

#### Practical Examples:
* **`/soul`**
  1. `/soul Motoko` (switches to the "Motoko" personality)
  2. `/persona 2` (switches to the second personality in the list)
  3. `/soul off` (disables personality directives in favor of Pure LLM mode)
* **`/calendar`**
  1. `/calendar` (shows upcoming schedule for the next few days)
  2. `/calendario` (displays next appointments)
  3. `/appuntamenti` (lists today's events)
* **`/img`**
  1. `/img a cute kitten in deep space wearing an astronaut helmet` (generates the image)
  2. `/photo cyberpunk girl portrait, neon lights, 8k resolution` (generates an artistic photo)
  3. `/foto sunset over the ocean, oil painting style` (generates a digital painting)
* **`/list` / `/lista` / `/list add` / `/list done`**
  1. `/list add Groceries Bread` (adds "Bread" to the "Groceries" list)
  2. `/lista Groceries` (shows items in "Groceries")
  3. `/list done Groceries Bread` (marks "Bread" as completed)
* **`/reminder` / `/reminders`**
  *(See detailed section below for reminder syntax)*
  1. `/reminder pick up dry cleaning at 17:45` (sets a reminder for 17:45 today)
  2. `/reminders` (lists active reminders with IDs to cancel or check them)
  3. `/ricorda call Mark in 15 minutes` (sets a relative reminder)
* **`/meteo`**
  1. `/weather London` (shows weather for London)
  2. `/meteo Rome` (shows weather for Rome)
  3. `/tempo` (shows weather for the default city configured in system.yaml)

---

## ⏰ Focus: How to use Reminders (`/reminder` vs `/reminder.set_reminder`)

The reminder plugin can be invoked in two ways via direct commands. Understanding the difference is essential to avoid syntax errors.

### 1. The Friendly Command: `/reminder`
Designed for humans, it uses a smart natural language parser to extract date, time, and title automatically.

* **Syntax:** `/reminder <title> at/in <time/date>`
* **How it works:** It scans for keywords like "at", "in", "on", "tomorrow" and calculates the exact timestamp.

#### Usage Examples:
1. **`/reminder pick up dry cleaning at 17:45`** (sets reminder for today at 17:45)
2. **`/ricorda turn off the oven in 20 minutes`** (relative timer expiring in 20 minutes)
3. **`/promemoria mom birthday on 25/08 at 09:00`** (future specific date)
4. **`/reminder take cake out of oven in 30 minutes --interactive`** (uses `--interactive` / `-i` flag to sound continuously until dismissed)

> [!TIP]
> Type `/reminders` to view all active reminders with their 8-character IDs. You can cancel any reminder with `/reminder.cancel_reminder <ID>` (e.g. `/reminder.cancel_reminder a1b2c3d4`).

---

### 2. The Auto-generated Technical Command: `/reminder.set_reminder`
Bound directly to the plugin's internal Python method.

* **Why avoid it in interactive chat:** It expects distinct structured parameters (`title`, `when`). Passing `"buy milk at 18:30"` as a raw string maps everything to `title`, causing an error: `❌ Missing required argument 'when'`.
* **When to use it:** Perfect inside **Flows** where parameters are passed via individual structured node inputs.

---

## ⚙️ Advanced Auto-Generated Commands (`/<tag>.<method>`)

Hecos automatically generates a direct command for every single tool method across all loaded plugins, formatted as:
`/<plugin_tag>.<method_name>`

### How they work:
When executing `/<tag>.<method> <arguments>`, Hecos passes the trailing text as the **first parameter** to the plugin function. If the method requires a single parameter, it works out of the box!

#### Common Examples:
* **`/executor.reboot_system`** (reboots Hecos runtime immediately)
* **`/executor.kill_process <name>`** (terminates a Windows process: e.g. `/executor.kill_process chrome.exe`)
* **`/browser.open_url <url>`** (navigates AI browser to an URL: e.g. `/browser.open_url https://wikipedia.org`)
