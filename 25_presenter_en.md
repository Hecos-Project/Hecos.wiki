[[ 🇬🇧 English | 25_presenter_en ]] | [[ 🇮🇹 Italiano | 25_presenter_it ]] | [[ 🇪🇸 Español | 25_presenter_es ]]

---

# 🎙️ 26. Hecos Presenter

**Hecos Presenter** is a native Hecos module combining a **real-time chat commentator/broadcaster** with a **unified notification and dynamic logging system**.

---

## 🎙️ Why is it called "Presenter"? (The Chat Commentator)

The name **Presenter** stems from the primary role this component plays within the user experience: **a live presenter and real-time color commentator**.

When the Presenter is active, the AI model assigned to it (which can be configured via its own dedicated **Global Preset**) does not respond as the primary assistant. Instead, it acts as an **on-the-fly observer and commentator following everything occurring in the session**:

1. **Commentary on User Messages:** As soon as the user sends a message, question, or command, the Presenter can chime in to analyze the prompt, provide witty or contextual remarks, or explain underlying reasoning.
2. **Commentary on Assistant Responses:** Once the primary model completes its response or executes an action, the Presenter provides live play-by-play commentary on the outcome, highlighting key nuances or offering helpful insights.
3. **Playbooks Synergy:** The Presenter serves as the narrative engine behind Hecos **Playbooks**. During guided training modules, technical walkthroughs, conversational language learning, or interactive roleplay scenarios, the Presenter acts as the master of ceremonies, coach, or referee directing the simulation step by step.

---

## 📰 Notification Feed & Event Logging

Alongside its narrative commentator role, the Presenter features an unobtrusive live display bar directly above the chat input box:

- **Real-Time News Ticker:** Instantly displays internal background operations (such as `.hpkg` package installations, persona switches, and tool executions).
- **Unified Toasts ("Flash & Archive"):** Centered, temporary floating alerts confirm quick interactions (e.g., keyboard shortcuts, push-to-talk microphone state) before seamlessly fading away and archiving into the Presenter feed.
- **Model Decoupling:** The Presenter can run on a lightweight model or separate API endpoint, delivering instantaneous commentary without consuming the main chat's token budget or conversation memory.

---

## 🎛️ Interface Features

- **Dynamic Resizing:** Easily drag the top handle to customize the height of the Presenter log window, or use the preset row buttons (4, 20, 100 rows).
- **Session Memory:** The UI automatically remembers your preferred height and display preferences across browser reloads.
- **Dedicated Directives:** Inside the configuration panel, you can toggle live commentary, assign specific system instructions to the commentator, and permit or restrict tool execution.

---

## 🚀 How to Use It

1. **Viewing:** The Presenter interface sits directly above the chat message input box.
2. **Adjusting Height:** Click and drag the upper border to expand the log and commentary history, or use the up/down controls for quick sizing.
3. **Configuration:** Open the **Central Hub** → **Presenter** tab to assign a dedicated Global Preset, tune commentary directives, and configure live event triggers.
