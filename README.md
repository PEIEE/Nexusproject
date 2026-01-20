# Nexora Launcher

Tu biblioteca de juegos **unificada, rápida y con estilo**  
Organiza todos tus juegos (Steam, Epic, GOG, manuales…), trackea tus horas jugadas y descarga carátulas automáticas en alta resolución gracias a **SteamGridDB**.

![Vista principal de Nexus Launcher](https://i.imgur.com/TU_SCREENSHOT_AQUI.png)
*(Pon aquí tu screenshot favorito del launcher en acción)*

## ¿Por qué Nexus Launcher?

- 🎮 **Todo en uno** — Escanea carpetas automáticamente o añade juegos manualmente. Olvídate de abrir 3 launchers distintos.
- 🖼️ **Carátulas espectaculares** — Usa la API de SteamGridDB para descargar portadas verticales en alta calidad (600×900 y más).
- ⏱️ **Contador de horas real** — Registra exactamente cuánto tiempo pasas en cada juego (con tracking en segundo plano).
- 🖥️ **Interfaz moderna y oscura** — Hecho con CustomTkinter, diseño limpio, tarjetas con hover, splash screen animado y barra lateral elegante.
- ⚡ **Rápido y ligero** — No consume recursos como los grandes launchers. Perfecto para PCs de cualquier potencia.
- 🔧 **100% personalizable** — Filtrado inteligente de .exe (ignora instaladores, helpers y archivos basura), datos guardados en LOCALAPPDATA.

## Características principales

- Escaneo inteligente de carpetas (Steam, Epic, GOG, carpetas personalizadas)
- Añadir juegos manualmente con selector de .exe
- Tarjetas visuales con portada, título y horas jugadas
- Botón "JUGAR AHORA" que lanza el juego y trackea el tiempo automáticamente
- Splash screen con barra de progreso y logo animado
- Tema oscuro premium + acentos cyan
- Guardado automático de progreso y portadas en `%LOCALAPPDATA%\NexusLauncher`

## Instalación / Uso

1. Descarga el ejecutable desde [Releases](https://github.com/TU_USUARIO/nexus-launcher/releases)
2. Ejecuta `NexusLauncher.exe`
3. Ve a **Escanear Carpeta** → selecciona tu carpeta de juegos (ej: `C:\Program Files (x86)\Steam\steamapps\common`)
4. ¡Disfruta! Las carátulas se descargan solas (necesitas conexión la primera vez).

**Opcional:** Si quieres compilarlo tú mismo:
```bash
pip install customtkinter pillow requests
pyinstaller --onefile --windowed --name NexusLauncher --icon=icono.ico nexus_launcher.py
