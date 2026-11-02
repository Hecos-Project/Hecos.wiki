[[ 🇬🇧 English | 24_global_presets_en ]] | [[ 🇮🇹 Italiano | 24_global_presets_it ]] | [[ 🇪🇸 Español | 24_global_presets_es ]]

---

# 🎚️ 25. Global Presets (Ajustes Globales)

Los **Global Presets** y sus **Overrides** constituyen una arquitectura fundamental de Hecos que permite gestionar y alternar configuraciones completas del sistema, diferenciando claramente entre los **valores predeterminados globales** y las **anulaciones temporales de sesión**.

---

## ¿Qué son los Global Presets?

Un Global Preset es una "instantánea" unificada de todos los parámetros clave del sistema (modelos de IA predeterminados, lógica del AI Router, instrucciones del sistema, motores de audio/TTS y reglas de sandbox).

En lugar de reconfigurar manualmente los ajustes módulo por módulo, Hecos ofrece dos paneles complementarios dedicados:

---

## 🎛️ Los Dos Niveles de Configuración

### 1. Panel de Global Defaults (Barra Lateral – Tecla `F3`)
- **Función:** Administra los **valores predeterminados globales** del sistema.
- **Integración con el Central Hub:** Este panel lateral se conecta directamente a la configuración del **Central Hub**. Permite modificar al vuelo los parámetros más importantes del sistema (modelo principal, persona por defecto, voz, enrutamiento) sin necesidad de navegar por las diferentes pestañas del Central Hub.
- **Exportación y Respaldo:** Permite guardar el estado completo en un perfil reutilizable y exportable (`.global_preset.json`).


### 3. Payload & Tools Control (Gestión de Tokens y Esquemas)
Ambos paneles integran la sección dedicada **Payload & Tools Control**, que permite configurar con precisión qué componentes se envían al modelo LLM:
- **Function Calling Tools (JSON Schemas):** Activa o desactiva el envío de los esquemas de herramientas de plugins (ahorrando hasta ~25.000 tokens). Al desactivarlos, se maximiza la velocidad de respuesta.
- **Soul & Personality Directives:** Inyecta u omite las directivas de carácter y estilo del persona activo (permite operar en modo "Pure LLM").
- **Memory Vault & History:** Controla si se envía el historial de la conversación y la memoria a largo plazo, facilitando consultas aisladas de turno único.

### 2. Panel de Chat Overrides (Session Overrides – Tecla `F2`)
- **Función:** Gestiona las **anulaciones de sesión** aplicadas exclusivamente al chat activo.
- **Experimentación Dinámica:** Permite apartarse temporalmente de la configuración global para probar otro modelo, una temperatura distinta o una personalidad concreta en una conversación específica, con la garantía de que el ajuste predeterminado no se verá alterado.
- **Restablecimiento Inmediato:** En cualquier momento puede revertir el chat a los valores predeterminados globales con un solo clic.

---

## ⌨️ Atajos de Teclado y Acceso Rápido

| Función | Atajo | Método Alternativo |
| :--- | :---: | :--- |
| **Panel de Global Defaults** | `F3` | Clic en el botón Global Defaults de la barra lateral |
| **Panel de Chat Overrides** | `F2` | Clic en el botón de ajustes en la barra superior del Chat |

---

## 🚀 Cómo Usarlos

1. **Configurar o modificar los valores predeterminados (`F3`):**
   - Presione `F3` (o haga clic en el botón de la barra lateral) para abrir el panel **Global Defaults**.
   - Ajuste al vuelo los parámetros clave o importe/exporte un perfil completo de ajustes.
2. **Experimentar en un chat específico (`F2`):**
   - Durante una conversación, presione `F2` para abrir el panel **Chat Overrides**.
   - Seleccione un modelo alternativo o personalice las directivas para una prueba puntual.
3. **Restablecer la sesión:**
   - Haga clic en el botón de restablecimiento en la barra de overrides para eliminar las modificaciones temporales y volver a los valores globales.
