[[ 🇬🇧 English | 23_troubleshooting_en ]] | [[ 🇮🇹 Italiano | 23_troubleshooting_it ]] | [[ 🇪🇸 Español | 23_troubleshooting_es ]]

---

# 🛠️ 24. Resolución de Problemas y Diagnóstico

Si encuentras dificultades con el inicio, las rutas o las dependencias, sigue estos pasos rápidos para restaurar Hecos.

### 🩺 Diagnóstico Automático (`Doctor`) y Reparación Rápida
Hecos incluye una herramienta de diagnóstico que verifica Core, seguridad de la ruta, Python/tkinter, el registro compartido `install.toml`, Tray, paquetes esenciales/opcionales, Piper TTS e inicio automático:
- **Desde el Instalador Gráfico:** abre `INSTALL_HECOS_WINDOWS.bat` (o `INSTALL_HECOS_LINUX.sh`) y haz clic en **System Diagnostics** en la barra lateral inferior izquierda.
- **Desde el Global Launcher:** abre `HECOS GLOBAL LAUNCHER.bat` (o `.sh`) y selecciona **System Diagnostics (Doctor)**.
- **Desde la Línea de Comandos:** ejecuta `scripts\windows\setup\HECOS_SETUP_WIZARD.bat --doctor` (Linux: `bash scripts/linux/setup/HECOS_SETUP_WIZARD.sh --doctor`).
- **Reparación Rápida (`Quick Repair`):** abre `HECOS_SETUP_WIZARD` → opción **4 (Quick Repair)**, o marca *Force full dependency verification / repair* en el Instalador Gráfico.

### 🔧 Problemas Comunes de Hardware y Runtime
- **Reinicio de Consola**: Si la interfaz de terminal parece congelada, presiona `CTRL+C` para forzar la parada y reiniciar el programa.
- **Problemas de Audio**: Verifica que el micrófono esté seleccionado correctamente en el panel **F7** bajo `AUDIO`. Si usas la WebUI, asegúrate de haber aceptado los certificados Hecos PKI.
- **Errores de Backend de IA**: Asegúrate de que Ollama o tu proveedor en la nube estén activos y accesibles.
- **Bucle de Activación de Audio:** Ajusta el `Energy Threshold` en **F7 → Listening** para calibrar el ruido de fondo.
- **Audio en Linux:** si `PyAudio` muestra un aviso en Linux, instala PortAudio (`sudo apt install portaudio19-dev` en Debian/Ubuntu, `sudo dnf install portaudio-devel` en Fedora, `sudo pacman -S portaudio` en Arch).

### 🆘 Panel de Mantenimiento en la WebUI
1. Abre el **Panel de Control de Hecos** (F7 o `/hecos/config/ui`).
2. Ve a la pestaña **Ayuda**.
3. Localiza la sección **🔧 MANTENIMIENTO Y REPARACIÓN** para revisar rutas o gestionar el servicio.

### 📄 Logs del Sistema y Setup
- **Logs de ejecución:** carpeta `logs/` dentro de Hecos.
- **Log del Setup Core:** `logs/setup_wizard.log`
- **Logs de Tray:** `Hecos-Tray/logs/wizard.log` y `Hecos-Tray/logs/tray_crash.log`
