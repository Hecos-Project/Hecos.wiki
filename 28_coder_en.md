[[ 🇬🇧 English | 28_coder_en ]] | [[ 🇮🇹 Italiano | 28_coder_it ]] | [[ 🇪🇸 Español | 28_coder_es ]]

---

# 💻 29. Hecos Coder & Workspace Runner

**Hecos Coder** (`id = "coder"`, `type = "system_app"`) is the modular **Software Development, AI Coding & Workspace Runner Suite** for Hecos, distributed via **Hecos-Packages** (`apps`).

> [!NOTE]
> **Modular by Design:** Non-developer users do not need coding tools cluttering their Chat topbar or Central Hub. When **Coder** is installed and enabled in **Module Manager → Package Library**, the **`Workspace`** button appears automatically in the Chat topbar (`is_hpm_installed('coder')`), alongside the **`Coder (Development)`** panel in the Central Hub.

---

## 🛠️ Core Capabilities

### 1. Workspace Runner (`/workspace` & Chat Modal)
- **Live Project & Process Orchestration:** Lists generated projects inside `hecos/media/workspace`, executes Python scripts (`Run`), runs `unittest` / `pytest` suites (`Test`), and monitors persistent web apps (Flask, FastAPI, Streamlit) with live health-check URL detection and inline log streaming.
- **Process Watchdog & Safe Deletion:** Tracks both Hecos-managed runs (`ManagedProcessRegistry`) and external OS child/orphan processes locking workspace folders. Stopping a project or clicking **Stop All** kills locking process trees on Windows before deleting project files.
- **Isolated `Esc` Handling:** Pressing `Esc` inside the Workspace Runner modal, Source Viewer, or embedded **Monaco Workspace Explorer** closes **only that modal** cleanly without interrupting active chat generation or voice playback.

### 2. Aider Sidecar Engine & Tree-Sitter Code Intelligence
- **Invisible Multi-File Delegation (`CODER__run_aider_task`):** Runs Aider inside an isolated virtual environment (`tools/aider_env`), automatically inheriting model, backend, and `num_ctx` settings from the configured Global Preset (default: `hecos_coder`).
- **AST Repo Map & Code Search (`CODER__repo_map`, `CODER__search_code`):** Extracts compact symbol maps (classes, functions, line numbers) before editing to keep token usage minimal.
- **Non-Destructive Git Checkpoints (`CODER__git_checkpoint`, `CODER__git_restore`):** Creates clean snapshot commits without mutating `HEAD` and supports rollback on regressions.

### 3. Native Windows CLI & Aider Bridge
Three native terminal integrations accessible from Chat cards, Workspace Runner, and the **Coder (Development)** Hub panel:
1. **Action Trace Console (`Action Console`):** Real-time stream of file writes, syntax checks, tests, and HTTP probes recorded by Hecos (`CLI` / SSE trace).
2. **Workspace PowerShell (`Workspace CLI`):** Native Windows terminal opened directly in the project folder with `python_env` and `aider_env` on `PATH`.
3. **Interactive Aider CLI (`Interactive Aider`):** Direct interactive Aider terminal session (and standalone `HECOS_CODING_CLI_WIN.bat` launcher) configured with Hecos's active LLM/Ollama settings.

---

## ⚙️ Central Hub Panel (`#coder`)
When **Coder** is active, the **Coder (Development)** tab in the Central Hub lets you configure:
- UI script execution toggle, auto syntax verification on write, and automatic unit test runs on `.py` edits.
- Project test timeout (`run_project_test`) and optional Python interpreter override.
- Aider Sidecar Global Preset, direct model override, `num_ctx` override, edit format (`diff` / `whole` / `udiff`), and live sidecar install/update status.
- Coding Anti-Hallucination Guard and custom model behavior overrides.

---

## 📋 Integration with Multimodal Action Plans
**Hecos Coder** pairs natively with [[📋 30. Multimodal Action Plans & Progression|29_action_plans_en]] (`Plan First` / `/plan`): design complete software Implementation Plans (`[NEW]`/`[MODIFY]`/`[DELETE]` file specs + verification suite), refine them across turns with **`Revise`** or **`/plan revise`**, then launch execution with **`Execute Plan`** (or **`/code`**) selecting `Hecos Coder` / `Hecos Coder Pro` from **`Run with Preset`**.
