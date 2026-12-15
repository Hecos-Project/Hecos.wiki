[[ 🇬🇧 English | 14_personas_en ]] | [[ 🇮🇹 Italiano | 14_personas_it ]] | [[ 🇪🇸 Español | 14_personas_es ]]

---

# 🎭 15. The Soul of the Machine: Native Souls

A fundamental capability of Hecos is native **Soul Switching**. Hecos isn't just a rigid assistant — it adapts its behavior, tone, visual identity, and character based on the **Soul** you load. Each Soul is designed to fulfill a unique role in your daily life.

<p align="center">
  <img src="https://github.com/Hecos-Project/Hecos-Assets/blob/main/Urania_9800_Logo_2.png?raw=true" alt="Hecos Chat Interface">
  <br>
  <em>Urania 9800, the official Hecos Mascot and your everyday friendly companion.</em>
</p>

Out of the box (and via the HPM Store), Hecos includes several pre-configured Souls:
* **Hecos System Soul** — The neutral, rigid, and detached core system. Perfect for raw automation and precise tasks.
* **Urania 9800** — The lively mascot. A true, everyday friend designed for casual, empathetic, and cheerful interaction.
* **Sebastian Pro** — The perfect, highly professional butler. Polite, efficient, and eager to serve.
* **Atlas** — The imposing, authoritative digital guardian.
* **Nova X-01** — A precise, analytical robotic entity for those who prefer purely logical interactions.

You can hot-swap these Souls at any time, changing not just the tone and directives, but the very "soul" of the system.

![Hecos Chat Interface](https://github.com/Hecos-Project/Hecos-Assets/blob/main/Hecos_Change_Persona.png?raw=true)

---

## 🧩 Terminology & Technical Note (`Soul` vs `persona`)

> [!NOTE]
> **Why you may see `persona` in code or package files:**
> Across the entire user interface — **Central Hub**, **Chat**, **Preset Manager**, **Module Manager**, and **HPM Store** — AI identities are always called **Souls** (*Anime* in Italian, *Almas* in Spanish).
>
> Under the hood, at the **code and package level**, Souls are technically named **`persona`** (for example: `"type": "persona"` inside `.hpkg` package manifests, the `hecos/personas/` directory, `packages/personas/` in repositories, and internal configuration keys such as `ai.active_personality` or `/api/persona/*`). Keeping the technical identifier `persona` guarantees 100% backward compatibility with existing packages, APIs, and user configurations.

---

## ⚖️ Soul (`persona`) vs Global Presets

A very common question for new users is the difference between a **Soul** and a **Global Preset**. They serve two complementary layers of Hecos:

| Concept | What it defines | Where it lives / is configured |
| :--- | :--- | :--- |
| **🎭 Soul** *(code: `persona`)* | **Who the AI is**: character traits, tone, background lore, behavioral directives, avatar, and Soul Media Library. It does **not** lock you to a specific LLM model or TTS voice. | **Central Hub → Soul** (and installable **Souls** packages in the **HPM Store**). |
| **🎚️ Global Preset** | **The complete operational setup**: bundles together all the individual presets and choices configured across Hecos into one single, reusable profile — **Soul** + **LLM Backend & Model** + **Inference Preset** + **TTS Voice & Engine Preset** + **Payload & Tools Selection**. | **Chat → Preset Manager** (see [[🎚️ 25. Global Presets / Preset Manager\|24_global_presets_en]]). |

### Practical Example
You can create or install a single **Soul** (e.g., *Urania 9800*) and pair it inside multiple **Global Presets**:
* **`Urania — Fast Local`**: Soul *Urania 9800* + Ollama local 9B model + Piper fast voice + all tools enabled.
* **`Urania — Deep Studio`**: Soul *Urania 9800* + Cloud/large reasoning model + Kokoro/Fish Speech expressive voice + granular coding tools.
* **`Hecos — Pure Automation`**: Soul *Hecos System Soul* + deterministic inference preset + silent/minimal TTS + full automation toolset.

In short: **Souls** define the *identity*, while **Global Presets** combine every individual preset (Soul, model, voice, inference, tools) so you can switch your entire workspace setup with one click.
