[[ 🇬🇧 English | 29_action_plans_en ]] | [[ 🇮🇹 Italiano | 29_action_plans_it ]] | [[ 🇪🇸 Español | 29_action_plans_es ]]

---

# 📋 30. Multimodal Action Plans & Progression Tracking

The **Multimodal Action Plans** subsystem (`ACTION_PLANS`) is Hecos's shared core engine for **designing, revising, tracking, resuming, exporting, and executing multi-step plans** across any domain: software engineering, sequential photo shoots and storyboards, travel itineraries, research plans, events, and operational workflows.

> [!NOTE]
> **Agnostic Core + Dedicated Global Presets:** The Action Plans core does not lock you into coding or strip tools from your active configuration. For best speed and accuracy (especially on local models), pair it with a **dedicated Global Preset** ([[🎚️ 25. Global Presets / Preset Manager|24_global_presets_en]]) using Granular Tool Selection: e.g., `Hecos Coder` for software, `Hecos Storyboard & Photo Director` for image sequences (`IMAGE_GEN`), or `Hecos Action Planner` for travel, research, and general workflows (`NETSEARCH`).

---

## 🔄 Action Plan Lifecycle

1. **Plan Design (`Plan First` or `/plan`):**
   - Toggle **`Plan First`** in the chat toolbar (or send `/plan <request>`).
   - The model generates a structured **Markdown Blueprint** (`title`, `goal`, rich domain sections, numbered `steps`, and completion criteria) **without executing steps yet**.
   - `Plan First` stays ON until you toggle it off or launch execution, allowing multi-turn refinement.
2. **Interactive Revision (`Revise` / `/plan revise` / `View Plan`):**
   - Click **`Revise`** on the card (or send `/plan revise <feedback>`) to evolve the plan with AI while preserving revision history (`v1`, `v2`, `v3`...).
   - Click **`View Plan`** to inspect the full formatted Markdown blueprint or switch to **`Edit Markdown`** for direct manual edits.
3. **Flexible Execution (`Execute Plan`, `Next Step`, Manual Check-off):**
   - Pick the right Global Preset from **`Run with Preset`** (or keep *Current Chat Model*).
   - **`Execute Plan` / `Continue Plan`**: runs all pending steps sequentially with live progress updates.
   - **`Next Step`**: executes **only the next pending step** and pauses for review — ideal for **storyboards & photo shoots** (generate Shot 1, verify lighting/consistency, then trigger Shot 2).
   - **Manual Step Toggle (`○` / `✓`)**: click any step's status icon to toggle it `done` / `pending` manually (ideal for travel itineraries, live shoots, or personal checklists).
4. **Checkpointing & Automatic Resume (`AgentResume`):**
   - If a long execution is interrupted by timeout, manual stop, or restart, Hecos preserves completed step states and agent checkpoints so you can continue exactly from the remaining steps.

---

## 🪟 Window Controls: Resize, Float & Multi-Monitor Pop-out

The chat Action Plan card includes flexible workspace controls:
- **Presenter-Style Header Controls (`Rows` · `Adapt` · `Save UI`):** configure how many step rows to display, click **`Adapt`** to fit exact rendered step heights, and check **`Save UI`** to persist size, rows, and floating position across sessions.
- **Bottom Resize Handle (`ns-resize`):** drag the bottom bar to resize up to `70vh`, or **double-click** it to fit all steps instantly.
- **Float (`fa-up-down-left-right`):** detaches the plan into an in-page draggable floating window (with corner width+height resize), collapsing the chat header slot into a **compact mini-bar** with progress and a **`Dock`** button.
- **Pop-out / New Tab (`fa-up-right-from-square`):** opens `/action-plan-viewer` in a dedicated window (movable to a second monitor; `Shift+Click` opens a browser tab) featuring **Split view (Checklist + Blueprint)**, live two-way `BroadcastChannel` sync, and automatic re-docking into chat when the external window is closed.

---

## 💾 Auto-Save in `media/action_plans` & Native OS Export/Import

- **Automatic Save (`hecos/media/action_plans/`):** every created, revised, updated, or completed plan is automatically mirrored in real time as a clean human-readable `.md` file inside `hecos/media/action_plans/` (one click via **`Media`** in chat or **Central Hub -> SYSTEM -> Action Plans -> `Plans Folder`**).
- **Finding Completed & Past Plans:**
  - **In Chat:** once finished, plans **stay accessible** as a sleek collapsed summary bar (expand to inspect all step results, click `View Plan`, or `Export`).
  - **In `Central Hub -> SYSTEM -> Action Plans`:** lists all recent plans with one-click buttons to open them in **`/action-plan-viewer`**, download `.md`, or open `hecos/media/action_plans/`.
- **Export (`fa-file-export`):** available in the card header, `View Plan` modal, and Pop-out top bar. Choose from **4 formats** directly in the OS Save dialog (default directory: `hecos/media/action_plans`) — all re-importable:
  - **`.md` (Markdown — Default):** clean, human-editable in VS Code, Obsidian, or Notepad, featuring YAML frontmatter, full Markdown blueprint, and `- [ ]` / `- [x]` checklist with `Files:`, `Details:`, and `Notes:`. Manual edits are preserved when re-imported.
  - **`.html` (Standalone HTML Report — `Shift+Click` shortcut):** single-file offline report with Hecos dark-glass styling + clean light-theme PDF printing (`@media print`) and an embedded lossless plan payload for 100% faithful re-import.
  - **`.yaml` / `.yml` (Structured YAML):** clean multiline (`|`) human-readable format with 100% lossless round-trip.
  - **`.hecos-plan.json` / `.json` (JSON):** lossless format for scripting and archiving.
- **Import Plan (`fa-file-import`):** available in the top header of the plan card and in the Pop-out top bar. Auto-detects all 4 formats (`.md`, `.html`/`.htm`, `.yaml`/`.yml`, `.hecos-plan.json`/`.json`) as well as arbitrary external Markdown checklists, loading them immediately ready for review or execution.
