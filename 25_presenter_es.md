[[ 🇬🇧 English | 25_presenter_en ]] | [[ 🇮🇹 Italiano | 25_presenter_it ]] | [[ 🇪🇸 Español | 25_presenter_es ]]

---

# 🎙️ 26. Hecos Presenter

**Hecos Presenter** es un módulo nativo de Hecos que combina un **comentarista y presentador en tiempo real para el chat** con un **sistema unificado de notificaciones y registro dinámico**.

---

## 🎙️ ¿Por qué se llama "Presenter"? (El Comentarista del Chat)

El nombre **Presenter** proviene de la función principal que este componente desempeña en la experiencia del usuario: **un auténtico presentador y comentarista en directo**.

Cuando el Presenter está activo, el modelo de IA asignado (que puede configurarse mediante su propio **Global Preset** dedicado) no responde como el asistente habitual, sino que actúa como un **observador en tiempo real que retransmite y comenta todo lo que sucede en la sesión**:

1. **Comentarios sobre el mensaje del usuario:** Tan pronto como el usuario envía un mensaje o comando, el Presenter puede intervenir analizando la solicitud, añadiendo observaciones contextuales o aportando detalles sobre el razonamiento.
2. **Comentarios sobre la respuesta del modelo:** Cuando el modelo principal genera su respuesta o ejecuta una herramienta, el Presenter realiza la crónica del resultado, resaltando aspectos clave o matices lógicos.
3. **Sinergia con los Playbooks:** El Presenter es el motor narrativo fundamental que da vida a los **Playbooks** de Hecos. En simulaciones operativas, módulos de entrenamiento interactivo, aprendizaje de idiomas o sesiones de coaching y roleplay, el Presenter actúa como maestro de ceremonias, árbitro o tutor que guía la sesión paso a paso.

---

## 📰 Panel de Notificaciones y Registro de Eventos

Junto a su función como comentarista, el Presenter ofrece una barra visual interactiva situada justo encima de la caja de texto del chat:

- **Teletipo de Noticias en Tiempo Real:** Registra instantáneamente eventos en segundo plano (instalación/desinstalación de paquetes `.hpkg`, cambios de personalidad o ejecuciones de herramientas).
- **Toasts Unificados ("Flash & Archive"):** Notificaciones flotantes temporales en el centro de la pantalla informan sobre interacciones rápidas (p. ej., atajos de teclado o activación del micrófono) antes de desvanecerse y archivarse en el registro del Presenter.
- **Desacoplamiento de Modelos:** El Presenter puede ejecutarse en un modelo ligero o en un endpoint independiente, ofreciendo comentarios inmediatos sin interferir en la memoria de la conversación principal.

---

## 🎛️ Características de la Interfaz

- **Redimensionamiento Dinámico:** Puede arrastrar el tirador superior para ajustar libremente la altura de la ventana de registro, o seleccionar tamaños predefinidos de líneas (4, 20, 100 líneas).
- **Memoria de Sesión:** La interfaz recuerda automáticamente la altura elegida al recargar o reiniciar la sesión.
- **Directivas Personalizadas:** En el panel de configuración puede activar o desactivar los comentarios en vivo, personalizar las instrucciones del presentador y autorizar o restringir la ejecución de comandos directos.

---

## 🚀 Cómo Usarlo

1. **Visualización:** El panel del Presenter se encuentra ubicado directamente sobre el cuadro de entrada de mensajes del Chat.
2. **Ajuste de Altura:** Arrastre el borde superior hacia arriba para examinar el historial de registros y comentarios, o utilice los controles arriba/abajo.
3. **Configuración:** Abra el **Central Hub** → pestaña **Presenter** para vincular un Global Preset, ajustar las directivas de comportamiento y activar o desactivar el comentario en vivo.
