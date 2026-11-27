[[ 🇬🇧 English | 00_introduction_en ]] | [[ 🇮🇹 Italiano | 00_introduction_it ]] | [[ 🇪🇸 Español | 00_introduction_es ]]

---

# 🪐 1. Welcome to Hecos

*Pronounced **Haicos** · IPA: `/ˈhaɪ.kos/` (ha‑i‑cos)*

**The Native Modular AI Operating Layer — Privacy · Speed · Simplicity**
*Hecos lives on your computer. Your memories, your data, your privacy remain on your computer.*

> 💡 Hecos is your everyday companion. You can talk to it about whatever you want; it can control your computer, send messages, and with its native personality-switching feature, it can act as a butler, a friend, or even your virtual partner. Need it to work without AI? No problem — Hecos runs powerful automation flows, responds to direct commands, and manages your calendar, reminders, messenger platforms, mail accounts, and lists completely on its own.

🛠️ **Under the Hood (For Developers & Power Users):** Hecos has evolved into a fully fledged, distributed modular platform. The ecosystem features a decoupled **Client-Server architecture** consisting of a headless CLI Core (the backend server) and an advanced WebUI (the client). The system synchronizes an interactive Chat view, a real-time **Control Room** powered by live telemetry widgets, and **Hecos Flows**—a visual automation engine that executes workflows with or without LLM overhead. 

Infrastructure utilities include a unified configuration panel (**Central Hub**), a secure remote file manager, an integrated proxy routing system, granular **Direct Commands**, dynamic Voice/VAD pipelines, and a centralized backup engine. Extensions are handled natively through the **Hecos Package Manager (HPM)**, fetching standalone `.hpkg` components directly from the newly integrated **Hecos Store**.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main//Urania_9800_Logo.png?raw=true)

## 👤 What is Hecos?
More than a simple chatbot, Hecos is an **Agentic Layer** for your computer. Following the "LLM-as-CPU" paradigm, Hecos acts as the master orchestrator, managing memory, specialized tools, and cognitive profiles to assist you in complex workflows—from advanced file management to local code execution.

## 🧠 Core Architecture: Modular & Extensible
The heart of Hecos lies in its **Modularity**. Every function—be it a specialized Vision engine, a Web searcher, or a custom Tool—is a pluggable component. This allows Hecos to grow and adapt to the rapidly evolving AI landscape without legacy constraints. 

Extensions, apps, and patches are bundled into standalone `.hpkg` packages distributed via the ecosystem.

## 🗣️ Multi-Modal Interaction & Context
Hecos bridges the gap between human and machine through high-fidelity interfaces and native context handling:
- **Neural Voice Pipeline**: Using low-latency "Push-to-Talk" and advanced TTS/VAD, you can operate the system entirely via voice.
- **Cognitive Personas**: Hecos can swap its "Persona" or cognitive profile instantly, adapting its tone, knowledge base, and tool-access permissions.
- **Multimodal Action Plans**: An Architect-first blueprint and step-progression engine (`Plan First` / `/plan`) spanning software development, sequential photo shoots (`IMAGE_GEN`), research, and multi-step workflows — with interactive revision, one-step-at-a-time execution, multi-monitor pop-outs, automatic Markdown backups, and crash recovery (see [[📋 30. Multimodal Action Plans|29_action_plans_en]]).
- **RAG Semantic Memory**: An advanced vector-based semantic memory vault that allows the system to store, recall, and contextualize interactions securely and permanently.

## 🖥️ Two Sides of the Same Coin: Console and WebUI
Hecos is a modern system that offers two ways to interact:
1. **Hecos Console (The Heart)**: This is the command window you see when you start the program. It’s where the system "thinks," performs security checks, and lets you manage everything quickly using your keyboard.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main///Hecos_Core_001_1.png?raw=true)

2. **WebUI (The Face)**: This is the modern interface you open in your browser. Here you can chat visually, send images, and configure every detail with a simple and intuitive graphic interface.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main////001_HecosPortal_001.png?raw=true)

3. **Hecos Tray (The Remote Control) - New!**: Hecos can run perfectly fine with just the Console and the WebUI, but the **Tray** has become almost indispensable for full control over the system.
It is a very lightweight icon that lives in the bottom right corner of your screen, next to your computer's clock.
By double-clicking the Tray icon, you will open the amazing **Tray Dashboard**, an ultra-fast control panel (it opens in less than a second) that allows you to:
- Check if Hecos is currently ON or OFF (and turn it on with a click)
- **Update and manage the Core** directly from the Updates tab (while for a fresh installation the simplest method is the **Official Graphical Installer** `INSTALL_HECOS_WINDOWS.bat` / `INSTALL_HECOS_LINUX.sh`, which installs both Core and Tray in one click!)
- Read **Live Logs** without having to open the WebUI
- See the active Hecos **Processes** running in the background
- Quickly launch the Browser or access via Mobile

Think of the Tray as a "universal remote": Hecos is the actual "brain" in the engine (Core), while the Tray is the handy tool you keep nearby to manage it comfortably!

![Hecos Tray](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_Tray_Dashboard_31.png?raw=true)

## 🏛️ The Five Pillars of the WebUI
The Hecos WebUI is elegantly divided into five main areas, each with a specific purpose:
- **The Chat** — The main conversational interface where you talk with Hecos, send images, and trigger commands.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main///003_HecosChat_001.png?raw=true)

- **Central Hub** — The configuration and management center. Install packages, fetch official extensions from the **Hecos Store**, tune settings, and manage users.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main////008_HecosCentralHub_002.png?raw=true)

- **Control Room** — A live dashboard where interactive widgets run side by side to feed live telemetry, system monitoring, hardware vision, and calendar info to the user.

![Hecos - Control Room ](https://github.com/Hecos-Project/Hecos-Assets/blob/main////005_HecosChat_Direct_ControlRoom_integrata.png?raw=true)

- **Flows** — The visual automation builder. Create routines, loops, and complex automations by chaining functional nodes together, executing with or without AI overhead.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main////012_Hecos_Flows_003.png?raw=true)

- **Hecos Drive** — The integrated remote file explorer, manager, and code editor, shared symmetrically between you and the AI.

![Hecos - Helping Companion System](https://github.com/Hecos-Project/Hecos-Assets/blob/main////016_Hecos_Drive_FileManager_002.png?raw=true)

## 📦 Modular Architecture & The Hecos Store

While essential baseline services such as the **Hecos Proxy** (for secure local routing and module network isolation) and the **Presenter** (real-time voice briefings, event commentary, and live logging) remain natively integrated into the Core engine, Hecos is built around an infinitely extensible modular ecosystem managed by the **Hecos Package Manager (HPM)**.

Nearly all platform capabilities are distributed as standalone, sandboxed `.hpkg` packages:
- **PC & Browser Automation**: Deep operating system bridging, window control, and web scraping loops.
- **Net Search**: Autonomous uncensored retrieval across the clear and dark web.
- **Communications**: Multi-network Messenger bridges and Mail orchestration.
- **Productivity & Office**: Dynamic Lists, Reminders, Calendar, Document Reader, and Document Maker suites.
- **System Tooling**: Centralized Backup snapshots, SysNet tools, and Control Room telemetry widgets.
- **Intelligence & Training**: Interactive Playbooks (guided training, language coaching, roleplays) and custom Soul presets.

👉 **Explore & Update:** For new extensions, community add-ons, and package updates, browse the official **[Hecos Store](https://hecos-project.github.io/store/)** directly inside the WebUI or via the online catalog.

## 🔒 Privacy and Local Intelligence
Unlike many popular assistants, Hecos puts your privacy first. Many of its features are designed to run directly on your computer (**locally** via tools like Ollama or KoboldCpp). This means your data, semantic memory vaults, and conversations stay with you, without necessarily traveling over the internet.

---
*Ready? Start by exploring the next chapter to take your first steps with Hecos!*