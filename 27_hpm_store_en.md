[[ 🇬🇧 English | 27_hpm_store_en ]] | [[ 🇮🇹 Italiano | 27_hpm_store_it ]] | [[ 🇪🇸 Español | 27_hpm_store_es ]]

---

# 🛒 28. HPM Store & Modular Ecosystem

The **HPM Store** is the official central catalog for turning Hecos into a tailor-made cybernetic assistant for any workload.

Far from offering a rigid, narrow set of pre-bundled utilities, the Store provides a constantly evolving registry of verified packages. These empower your AI with abilities ranging from industrial automation to creative multimedia production, personal organization, network management, and smart device control.

---

## 🌐 The Official Store Catalog

The official remote Hecos Store catalog is hosted at the following secure, public endpoint:
```text
https://hecos-project.github.io/store/index.json
```
Whenever you open the **Store** pane in the WebUI or execute `/hpm search` in chat, Hecos queries this index in real time to fetch the latest catalog of compatible modules, their descriptions, authors, package sizes, and required dependencies.

---

## 🧩 Ecosystem Map: Package Categories

The Hecos ecosystem encompasses a rich variety of modular categories designed to cover virtually any use case:

### 1. Productivity & Personal Organization
- **`drive` (Hecos Drive):** A full-featured, secure local file manager embedded into the ecosystem, offering file uploads, previews, tagging, and protected folders.
- **`lists` (Lists & Note Taking):** An autonomous application and Control Room widget for managing to-do lists, shopping notes, and project steps with tracked completion timestamps.
- **`calendar` (Intelligent Calendar):** A smart scheduling hub supporting natural language event creation ("Hecos, schedule a team sync tomorrow at 3 PM") with active OS alerts.
- **`document_maker`:** Automated generation of formatted documents, spreadsheets, and professional PDF/HTML reports created directly by the conversational agent.
- **`reminders`:** Advanced short-term and long-term reminder scheduling with interactive desktop notifications.

### 2. Multimedia, Imaging & Speech Synthesis
- **`image_gen` (Image Generation):** High-resolution image synthesis driven by state-of-the-art neural engines (Flux, Stable Diffusion, ComfyUI, DALL-E) integrated natively into the chat and Control Room.
- **`presenter` (Hecos Presenter):** A multi-track voice studio for podcasting, narrations, and audiobooks featuring synchronized neural voiceover casting.
- **`music_player` / Media Engine:** High-fidelity audio and video playback powered by a 64-bit VLC backend with seamless FFplay fallback.

### 3. Connectivity, Web & Real-Time Communication
- **`net_search` (Live Web Search):** A reactive agent tool that enables Hecos to query the live internet for breaking news, real-time weather, and technical references.
- **`messenger` / Telegram Bot:** A bidirectional communication bridge allowing you to talk to your local Hecos instance directly from Telegram on your smartphone.
- **`webhooks`:** Inbound and outbound HTTP event routing to connect Hecos with external services (e.g., Home Assistant, GitHub, or enterprise webhooks).

### 4. System Automation & Device Control
- **`flows` (Visual Automations):** A node-based visual workflow builder (similar to Node-RED or ComfyUI) to wire together automated pipelines between sensors, AI models, and OS actions.
- **`os_automation`:** Hardware-level programmatic control of mouse movements, keyboard keystrokes, and window management.
- **`browser_automation`:** Headless browser automation to navigate complex websites, fill forms, and scrape structured data.

### 5. Extended Intelligence & AI Tooling
- **`mcp_tools` (Model Context Protocol):** A universal bridge to connect any external MCP server and tool registry directly into Hecos.
- **`vision_tools`:** Advanced visual inspection, live desktop screenshot analysis, and multilingual document OCR.

### 6. Souls *(code: `persona`)* & Aesthetic Themes
- Complete AI companion Souls downloadable in a single click, featuring custom avatars, tailored system prompts, media libraries, and distinct character traits.
- Theme packs that transform the visual appearance, color palette, and layout styling of the Hecos WebUI.

---

## 🖱️ One-Click Store Browsing & Installation

Inside the **Module Manager** (under the **Store** tab):
1. **Visual Card Browsing:** Packages are presented as rich cards displaying icons, version tags, categories, and concise capability summaries.
2. **One-Click Installation:** Clicking the **`Install`** button triggers a completely automated installation:
   - Downloads the `.hpkg` archive while verifying its Ed25519 digital signature to guarantee tamper-proof security.
   - Installs any necessary Python dependencies in the background.
   - Dynamically mounts API endpoints, LLM agent tools, and the **custom configuration panel inside the Central Hub**.
3. **Deep Inspection:** The info modal lets you inspect the package's complete `README.md`, exposed tool functions, and system compatibility before installing.

---

## 🏢 Custom & Private Repositories (Module Manager Settings)

Hecos does not lock you into the official store. Organizations, developers, and advanced users can easily attach custom or private repositories:

1. Inside the **Module Manager**, click the gear icon in the top right corner (**Module Manager Settings**).
2. Under **Package Repositories**, enter URLs pointing to custom HTTP/HTTPS endpoints or local file network shares:
   ```text
   Official = https://hecos-project.github.io/store/index.json
   Enterprise = https://packages.mycompany.internal/repo.json
   Local = C:\MyPackages\local_index.json
   ```
3. Your configured repositories will appear immediately in the Store dropdown, enabling seamless air-gapped or private package distribution across your local infrastructure.

