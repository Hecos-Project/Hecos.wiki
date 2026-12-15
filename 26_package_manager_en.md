[[ 🇬🇧 English | 26_package_manager_en ]] | [[ 🇮🇹 Italiano | 26_package_manager_it ]] | [[ 🇪🇸 Español | 26_package_manager_es ]]

---

# 📦 27. Hecos Module Manager

The **Hecos Module Manager** (powered internally by **HPM — Hecos Package Manager**) is the unified control center for Hecos extensibility. Everything in Hecos is a **module** — from Core System components to packaged `.hpkg` extensions — managed from a single interface without overlapping "Manager" menus.

Hecos is engineered with a **minimal, lightweight, and rock-solid Core**, specifically designed to handle only essential system runtimes: the WebUI server, conversational agent loop, sandbox execution layer, and security boundaries. Everything else—from AI capabilities to full visual applications—is implemented through **installable modules and packages**. Thanks to this modular architecture, Hecos is never constrained to a fixed set of capabilities: it is an open-ended platform capable of performing virtually any task.

---

## 🧩 The Core Concept: "Everything in Hecos is a Module"

In Hecos, there is no rigid boundary between "native system functions" and "third-party extensions": **every capability is an autonomous module**.

HPM packages (distributed in the cryptographically signed `.hpkg` format) serve as the unified packaging standard across the entire ecosystem:
- **Core Modules:** Deep system components handling foundational operations.
- **Plugins:** Reactive tools and capabilities called by the LLM for real-world interactions (OS automation, web search, computer vision, audio playback).
- **Autonomous Apps:** Full-blown local web applications with dedicated full-screen views, independent API routes, and local database storage (e.g., *Drive*, *Flows*, *Lists*, *Calendar*).
- **System Apps:** Maintenance, diagnostic, hardware monitoring, and backup utilities.
- **Souls *(code type: `persona`)*:** Identity, tone, lore, avatar, and behavioral instruction packs for your AI companions.
- **Widgets:** Interactive UI components embeddable directly into the Control Room telemetry board.
- **Libraries & Assets:** Shared helper packages, asset packs, and auxiliary models used across other modules.

---

## ⚙️ Seamless Central Hub Integration

One of the standout features of the HPM architecture is hot-mounted **Central Hub integration**:

> [!IMPORTANT]
> **Instant Configuration Panels:** Every Hecos package defines a `ConfigPanelDescriptor` inside its manifest (HTML template fragments, JS scripts, and CSS styling). As soon as an `.hpkg` package is installed, **its dedicated configuration panel immediately appears inside the Central Hub navigation drawer**, without needing to restart the Hecos server or reload background processes.

Furthermore, module configurations are strictly isolated using **Pydantic** data models and structured TOML files, guaranteeing type safety, automatic fallback on corrupted files, and zero configuration collisions across modules.

---

## 🐍 Isolated Python Virtual Environment

Hecos modules often require sophisticated Python dependencies (such as `opencv`, `pillow`, `requests`, `reportlab`, etc.).
HPM provides an integrated **Dependency Resolver**:
- Each package declares its exact dependencies in its `hpkg_manifest.json` (or `hpkg_manifest.toml`).
- During installation, HPM automatically downloads and compiles the required wheels into Hecos's dedicated virtual environment (`C:\Hecos\python_env\`), completely preserving the integrity of your host machine's global Python installation.

---

## 🖥️ Module Manager Web Interface

You can open the visual Module Manager console in two ways:
1. Clicking the **`MODULE MANAGER`** button located at the bottom of the left chat sidebar.
2. From the **Central Hub**, navigating to the `/hecos/config/ui#packages` tab or clicking the **Module Manager** card on the welcome screen.

![Hecos Package Manager](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_Package_Manager_005.png?raw=true)

The interface is structured into 4 main operational panes:

### 1. Package Library (Installed Modules)
- **Flexible Display:** Toggle seamlessly between a compact **List View** and a visual **Wall View** of cards.
- **Instant On/Off Toggle:** Every package features a quick toggle switch to enable or disable it on the fly. Disabling a module immediately unloads its tools and schemas from the LLM prompt without requiring an uninstallation.
- **Search Bar & Category Filters:** Search with `Ctrl+F` and filter quickly by category (*PLUGINS*, *MULTIMEDIA*, *CONNECTIVITY*, *UTILITIES*) and module type (*Plugin*, *App*, *Widget*, *Persona*).
- **Batch Selection Mode:** Select multiple packages at once for fast, clean multi-package uninstalls.
- **Update Checker:** The `Check for updates` button queries the remote repository to check for newer releases across all installed packages.

### 2. Drag & Drop Installer
Located at the top of the Package Library pane:
- Drag and drop any `.hpkg` or `.zip` file into the designated area to trigger instant installation.
- **Developer Options:** Toggles to allow unsigned packages (*Allow unsigned packages* for local module development) and skip dependency downloads (*Skip dependency installation* for rapid reinstallations).
- **Unified Progress Bar:** Real-time visual tracking of extraction, Ed25519 cryptographic signature verification, pip wheel installation, and database registry commits (`packages.db`).

### 3. Core System (Built-in Modules)
Inspects low-level, foundational system modules (audio drivers, AI routing, memory vaults, and WebUI runtime), shielding them against accidental removal.

### 4. Widget Layout
Enables you to toggle, configure, and reorder visual telemetry widgets deployed onto the **Control Room** dashboard.

---

## ⌨️ Direct Commands (CLI / Chat HDCS)

For advanced users, power terminal sessions, or automated scripting, HPM is accessible directly from any chat prompt using `/hpm` commands:

| Command | Syntax | Description |
| :--- | :--- | :--- |
| **List Packages** | `/hpm list` | Displays all installed packages, their version, and author |
| **Search Store** | `/hpm search <query>` | Searches available packages in the remote store catalog (e.g. `/hpm search weather`) |
| **Package Details** | `/hpm info <package_id>` | Shows description, author, license, and minimum Hecos version requirements |
| **Install Package** | `/hpm install <package_id>` | Downloads and installs a package from the official Store |
| **Uninstall Package** | `/hpm uninstall <package_id>` | Cleanly uninstalls the module and purges its files |
| **Update Packages** | `/hpm update <id \| all>` | Updates a specific package or all modules to the latest version |

---

## 🤖 Autonomous Extension by the AI Agent

One of the most powerful paradigms of Hecos is the ability of the conversational assistant to **autonomously extend its own faculties**:

```mermaid
flowchart TD
    User["User: 'Hecos, summarize and email me this report'"] --> Agent["AI Agent (Hecos Core)"]
    Agent --> Check{"Is 'mail' tool installed?"}
    Check -- No --> SearchStore["Agent runs: /hpm search mail"]
    SearchStore --> FindPkg["Found package: 'mail_manager'"]
    FindPkg --> AutoInstall["Agent runs: /hpm install mail_manager"]
    AutoInstall --> Reg["HPM installs dependencies & mounts module"]
    Reg --> Ready["New tool immediately live!"]
    Ready --> Execute["Agent delivers email to user"]
```

1. When a user requests an action for which no active tool exists in the prompt, the agent surveys its missing capabilities.
2. Aware of the remote Store catalog (`https://hecos-project.github.io/store/index.json`), the AI can query the store via `/hpm search <keyword>`.
3. The agent can prompt the user or execute `/hpm install <id>`, instantly registering the tool and fulfilling the user's task autonomously.

