[[ 🇬🇧 English | 29_action_plans_en ]] | [[ 🇮🇹 Italiano | 29_action_plans_it ]] | [[ 🇪🇸 Español | 29_action_plans_es ]]

---

# 📋 30. Multimodal Action Plans y Seguimiento de Progresión

El sistema **Multimodal Action Plans** (`ACTION_PLANS`) es el motor central compartido de Hecos para **diseñar, revisar, supervisar, reanudar, exportar y ejecutar planes multipaso** en cualquier dominio: desarrollo de software, storyboards y sesiones fotográficas secuenciales, itinerarios de viaje, investigaciones, eventos y flujos operativos.

> [!NOTE]
> **Núcleo Agnóstico + Global Presets Dedicados:** El núcleo de Action Plans no limita las herramientas ni impone programación. Para lograr máxima velocidad y precisión (especialmente en modelos locales), combínelo con un **Global Preset dedicado** ([[🎚️ 25. Global Presets / Preset Manager|24_global_presets_es]]) usando Selección Granular de herramientas: p. ej. `Hecos Coder` para código, `Hecos Storyboard & Photo Director` para secuencias visuales (`IMAGE_GEN`) o `Hecos Action Planner` para viajes, investigación y listas operativas (`NETSEARCH`).

---

## 🔄 Ciclo de Vida de un Action Plan

1. **Diseño (`Plan First` o `/plan`):**
   - Active el botón **`Plan First`** en la barra de chat (o envíe `/plan <solicitud>`).
   - El modelo genera un **Blueprint en Markdown estructurado** (`title`, `goal`, secciones detalladas, `steps` numerados y criterios de verificación) **sin ejecutar todavía los pasos**.
2. **Revisión Interactiva (`Revise` / `/plan revise` / `View Plan`):**
   - Use **`Revise`** (o `/plan revise <cambios>`) para refinar el plan con IA conservando el historial de versiones (`v1`, `v2`, `v3`...).
   - Use **`View Plan`** para leer el blueprint completo o cambiar a **`Edit Markdown`** y guardarlo manualmente.
3. **Ejecución Flexible (`Execute Plan`, `Next Step`, Marcado Manual):**
   - Elija el perfil en **`Run with Preset`** (o mantenga *Current Chat Model*).
   - **`Execute Plan` / `Continue Plan`**: ejecuta todos los pasos pendientes en secuencia con progreso en vivo.
   - **`Next Step`**: ejecuta **un solo paso cada vez** y se detiene para revisión — ideal para **storyboards y sesiones fotográficas** (`IMAGE_GEN`).
   - **Marcado Manual (`○` / `✓`)**: haga clic en el icono de cualquier paso para marcarlo como completado o pendiente manualmente (perfecto para viajes o checklists personales).
4. **Checkpointing y Reanudación (`AgentResume`):**
   - Si una ejecución larga se interrumpe por timeout o reinicio, Hecos conserva el progreso de los pasos completados y permite reanudar exactamente donde se quedó.

---

## 🪟 Controles de Ventana: Resize, Float y Pop-out

- **Controles estilo Presenter (`Rows` · `Adapt` · `Save UI`):** elija cuántas filas mostrar, ajuste con **`Adapt`** y active **`Save UI`** para recordar tamaño y posición entre sesiones.
- **Barra Inferior (`ns-resize`):** arrastre para ajustar la altura hasta `70vh` o haga **doble clic** para encajar todos los pasos.
- **Float y Pop-out (`/action-plan-viewer`):** desprenda el plan en una ventana flotante dentro de la página o en una **ventana externa / nueva pestaña** (ideal para segundo monitor) con vista dividida (*Split*), sincronización bidireccional mediante `BroadcastChannel`, barra compacta en el chat y reacoplamiento automático al cerrar.

---

## 💾 Guardado Automático en `media/action_plans` y Exportación/Importación

- **Guardado Automático (`hecos/media/action_plans/`):** cada plan creado, revisado o completado se guarda y actualiza automáticamente en formato Markdown legible (`.md`) dentro de `hecos/media/action_plans/`.
- **Dónde Recuperar Planes Terminados:** al completarse, el plan permanece en el chat colapsado en una barra compacta desplegable, y también puede abrirse en `/action-plan-viewer`, descargarse o explorarse desde **Central Hub -> SISTEMA -> Action Plans** o desde el botón **`Media`**.
- **Exportar (4 formatos reimportables)** desde la tarjeta, la modal *View Plan* o la ventana Pop-out: **`.md` Markdown** (predeterminado, legible y editable con frontmatter YAML y checklist), **`.html` Reporte Standalone** (`Shift+Click`, abrible offline e imprimible a PDF con carga sin pérdidas incrustada), **`.yaml` / `.yml`** multilínea sin pérdidas, y **`.hecos-plan.json` / `.json`**.
- **Importar Plan** desde la cabecera superior de la tarjeta del plan o desde el Pop-out: detecta automáticamente `.md`, `.html`/`.htm`, `.yaml`/`.yml` y `.hecos-plan.json`/`.json` (incluidos archivos Markdown externos).
