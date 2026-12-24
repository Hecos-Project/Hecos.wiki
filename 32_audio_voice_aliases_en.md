[[ 🇬🇧 English | 32_audio_voice_aliases_en ]] | [[ 🇮🇹 Italiano | 32_audio_voice_aliases_it ]] | [[ 🇪🇸 Español | 32_audio_voice_aliases_es ]]

---

# 🎧 33. Audio, Satellites & Voice Aliases

**Audio & Voice Studio** is the central hub for everything Hecos speaks and hears: Text-to-Speech (`Voice (F6)`), Speech-to-Text (`Listening (F4)`), multi-device microphones and remote satellites, continuous ambient perception, **Voice Aliases**, and the **Live Perception Journal**.

> **Where to find it:** Open **Central Hub → Audio & Voice**. Use the two master switches in the top-right header to toggle **Listening (`F4`)** and **Voice (`F6`)** globally at any time.

---

## 🗂️ The 5 Modular `Listening` Sub-Tabs

| Sub-Tab | Purpose |
| :--- | :--- |
| **STT & Capture** | Choose between **Whisper Local** (offline, private) and **Google Web Speech** (cloud opt-in), listening language, energy/silence thresholds, and WebUI mic button preview behavior. |
| **Input Sources** | Pick the active local server microphone, turn **any device** with the WebUI open into a wireless satellite, register external devices (Watch/ESP32/Webhook), and configure **Audio Output Routing**. |
| **Perception & Wake Word** | Configure continuous listening mode (`AI Discretion`, `Smart Filter`, `Wake Word`, `Passive`), **Silero VAD**, **Echo Guard (Barge-in)**, **Wake Words**, **Urgent Alert Keywords**, **STT Word Corrections**, and **Cross-Device Dedup**. |
| **Voice Aliases** | Dedicated tab for **zero-LLM instant spoken shortcuts** (quick status/check replies or direct command triggers) with Proactive-style output channels (`Voice TTS`, `Toast`, `Chat`, `Presenter`, `OS Tray`). |
| **Live Journal** | Persistent Month → Day audit log (RAM-only in **Incognito**) showing every heard phrase, source device, correction (`stt_fix:...`), cross-device duplicate drops, and AI routing verdicts. |

---

## ⚡ Voice Aliases vs Direct Commands (HDCS)

It is important **not** to confuse **Voice Aliases** with **Direct Commands (HDCS)** — they serve different roles and live in separate systems:

| Feature | 🎧 Voice Aliases *(Chapter 33)* | ⌨️ Direct Commands / HDCS *(Chapter 12)* |
| :--- | :--- | :--- |
| **What it is** | Spoken phrase shortcuts mapped to an **instant reply** (e.g. *"Operational."*) or shortcut action | Explicit `/command` instructions (e.g. `/status`, `/mute`, `/img`, `/search`) |
| **Uses the AI model (LLM)?** | **No** — zero latency, works even when Ollama is offline | **No** — executes directly bypassing the LLM |
| **Where you type / say it** | Spoken in continuous listening or from any satellite | Typed in Chat (`/`), **Spotlight**, **Flows**, **PTT (`Ctrl+Shift`)**, or **Wake Word + `slash`/`barra`/`/`** |
| **Output routing** | Configurable per alias using **Proactive Companion** channels (`Voice TTS`, `Toast`, `Chat`, `Presenter`, `OS Tray`) + optional `.wav` chime | Returns structured command output directly in Chat / Flow |
| **Best for** | Instant robot-style audio health checks (`"haicos check"` → `"Operational."`, `"haicos rispondi"` → `"Ready."`) | Controlling Hecos (`/status`, `/voice on/off`, `/mute`, `/unmute`, `/clear`, plugin commands) |

> [!TIP]
> **Using Direct Commands with Wake Word:** Say your wake word followed by `slash`, `barra`, or `/` and the command — for example: **`"haicos slash status"`**, **`"haicos slash mute"`**, or **`"haicos slash unmute"`**. Hecos strips the wake-word prefix and converts it into the real `/status`, `/mute`, or `/unmute` HDCS command automatically.

---

## 📡 Multi-Device Input Sources & Satellites

### 1. Active Local Input Device (Server)
Select any microphone attached directly to the server running Hecos (built-in, USB, webcam). If a selected device fails or is unplugged, Hecos shows a notice and automatically falls back to the OS default mic with a 30-second retry cooldown.

> [!NOTE]
> On Windows, Bluetooth **Hands-Free HF Audio (`WDM-KS`)** entries (such as a paired iPhone) are tagged `[WDM-KS · may fail]` because Windows usually blocks opening them outside an active phone call. To use a phone microphone reliably, use **This Device as Wake Word Satellite** instead.

### 2. This Device as Wake Word Satellite (WebUI)
**This device** means whichever device has the Hecos WebUI open right now (server browser, phone, tablet, or smartwatch browser).
- Give it a friendly label (e.g. `iPhone`, `Tablet`) and press **`Start Satellite`**.
- **HTTPS required remotely:** Open Hecos on your phone over `https://<server-ip>:<port>` so the browser grants microphone access.
- **Keep locked (auto-reconnect):** Enabled by default — reopening or reloading the WebUI automatically reconnects the satellite. *(iOS Safari requires one tap on the page after a cold restart to unlock the microphone and Web Audio `AudioContext`; a floating **`Tap to resume Satellite`** pill makes this one tap.)*
- **Remote Unlock:** From **any other device** (e.g. the server UI), click **`Unlock`** next to any online/locked satellite to disconnect it remotely.

### 3. Headless External Devices (No WebUI)
Smartwatch shortcuts (iOS Shortcuts, Android Tasker/MacroDroid), ESP32-S3 mics, or LAN scripts can send JSON text or WAV/FLAC/AIFF/OGG audio directly to:

```text
POST https://<server-ip>:<port>/api/audio/sources/ingest
```

Optional Bearer Token authentication can be configured per device in **Add Device**.

---

## 🔊 Audio Output Routing (Platform-Neutral: `Server` vs `Satellite`)

Every satellite can independently choose where spoken replies play — configurable both under **`This Device as Wake Word Satellite`** and on every device row in **`Registered Satellites & Manual Devices`**:

| Mode | Where audio plays |
| :--- | :--- |
| **`Both (Satellite + Server)`** *(default)* | Plays on both the satellite and the server speakers |
| **`Satellite Only`** | Plays only on the remote satellite |
| **`Server Speakers`** | Plays only on the server speakers |
| **`Silent`** | Text / Toast / Presenter only — no spoken audio |

- **Mobile playback:** Uses the already-unlocked Web Audio **`AudioContext`** first (reliable asynchronous playback on iOS Safari) with a reusable `HTMLAudioElement` fallback, and pauses satellite upload briefly while speaking so the device does not hear itself.
- **Race protection:** Even when both a local server mic and a phone satellite are active in the same room and the local mic finishes STT slightly earlier, Hecos still routes the audio to the online satellite according to its configured output mode.
- **Remember `Voice (F6)`:** Global Voice Output must be **ON** for spoken replies (toggle with `F6` or `/voice on` / `/unmute`).

---

## 🔍 Transparent STT Word Corrections & Cross-Device Dedup

Hecos intentionally keeps **zero hidden hardcoded word lists** in the audio perception code:

- **STT Word Corrections (`wrong=right`):** Editable, resizable multi-line box under **Perception & Wake Word**. Empty by default. Enter explicit comma- or newline-separated rules (for example, `iqos che=haicos check, iqos=haicos, aicos=haicos, ecos=haicos`). Every rewrite is visibly logged in the **Live Journal** as `stt_fix:...`.
- **Pronunciation Tip (e.g. Italian / Silent `H`):** If you sometimes drop the `H` when speaking, add variants without `H` directly to your **Wake Words** and **Voice Aliases** triggers (e.g. `ecos check, aicos check, ecos rispondi, aicos rispondi`).
- **Avoid broad single-word overwrites:** Never write `ecos=haicos check` (that would break `"ecos rispondi"`!). Use `ecos=haicos` for single words, and full phrases like `iqos che=haicos check` when needed.
- **Cross-Device Dedup Window (`sec`):** Prevents double reactions when two microphones in the same room hear the same phrase (default `2.5s`; set `0` to disable). Dropped duplicates appear transparently in the **Live Journal** as `cross_source_duplicate:<source_id>`.
- **Fragment Isolation:** Consecutive fragment stitching is strictly isolated **per `source_id`**, so two microphones never merge their transcripts into one sentence.

---

## 🎧 Setting Up Voice Aliases

Open **Audio & Voice → Listening → Voice Aliases**:

1. Keep **Enable Instant Voice Aliases** ON.
2. Each row defines:
   - **Triggers (CSV):** Spoken phrases that match (longest match wins; case/punctuation ignored).
   - **Action Type:** `Instant Reply` (speaks/shows text immediately) or `Direct Command` (forwards a slash command like `/stop`).
   - **Reply / Command:** The instant response text or `/command`.
   - **Chime Sound (optional):** Short `.wav` confirmation sound from `hecos/assets/sounds`.
   - **Output Channels:** Exact same toggles as **Proactive Companion** — **`Voice TTS`**, **`Toast`**, **`Chat`**, **`Presenter`**, **`OS Tray`** *(defaults to **Voice TTS + Toast**)*.
3. Use the **`▶` Test** button to verify audio, toast, chat, and Presenter output immediately.

---

## 🔀 Listening Modes: Hybrid, Strict PTT & Hands-Free

`Push-to-Talk (Ctrl+Shift)` and continuous listening (`Wake Words / Voice Aliases`) can **coexist on the same microphone**:

| Smart Ambient Perception | Push-to-Talk (`Ctrl+Shift`) | Behavior |
| :---: | :---: | :--- |
| **ON** | **ON** | **Hybrid Mode (Recommended):** Wake Words, Voice Aliases, and Alerts stay active hands-free **AND** pressing `Ctrl+Shift` interrupts immediately (~64 ms) to send a direct command with no wake word needed. |
| **OFF** | **ON** | **Strict PTT (Privacy):** Server mic ignores all background audio until you hold `Ctrl+Shift`. |
| **ON** | **OFF** | **Hands-Free Only:** Continuous listening active, keyboard PTT hotkey disabled. |

*(Remote Web Satellites such as phones remain independent in all modes.)*

---

## 🛠️ Quick Troubleshooting

- **Server mic ignores Wake Words / Voice Aliases:** Make sure **`Smart Ambient Perception`** is **ON** and **`Listening (F4)`** is **ON** (with **PTT + Ambient ON**, Hecos runs in **Hybrid Mode**).
- **Phone does not send audio after browser/server restart:** Tap **`Tap to resume Satellite`** (or **`Start Satellite`**) once on iOS Safari to unlock the mic and `AudioContext`.
- **Toast appears but no voice plays:** Check that **`Voice (F6)`** is **ON** (or run `/voice status` / `/unmute`).
- **Wake word + `/status` shows as `no_wake_word_context_saved`:** Remember that a custom **Wake Words** CSV replaces the automatic list — make sure the name you say (e.g. `hecos`, `haicos`, `ecos`, `aicos`) is included there.
