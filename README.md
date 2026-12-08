# 👾 PixelVibe `v3.1.0` — Consola Musical Retro 8-Bit & Companion

![Version](https://img.shields.io/badge/Release-v3.1.0-ff6fa5?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D6?style=flat-square&logo=windows&logoColor=white)
![Distribution](https://img.shields.io/badge/Distribution-Installer%20Only%20(Closed%20Source)-1a1b26?style=flat-square)
![Electron](https://img.shields.io/badge/Electron-45.6.1-47848F?style=flat-square&logo=electron&logoColor=white)

**Consola musical de escritorio retro 8-bit para Windows** con conexión en 1 clic a **Spotify**, **YouTube Music**, **Deezer** y **detección automática del sistema (SMTC)**, **Sound Engine DSP de 6 bandas** con captura FFT real de Windows y puente Equalizer APO, estadísticas **Pixel Wrapped 8-Bit**, letras karaoke sincronizadas, **4 packs de fuentes pixel seleccionables**, paleta dinámica calibrada y *Companion* animado.

> 📦 **Descarga Directa (Solo Instalador Oficial):** Ve a **[Releases `v3.1.0`](https://github.com/josezambranol/PixelVibe/releases/tag/v3.1.0)** para descargar **`PixelVibe Setup 3.1.0.exe`** (instalador completo con acceso directo) o **`PixelVibe 3.1.0.exe`** (versión portable). El código fuente se mantiene privado.

---

## ✨ Novedades Destacadas (`v3.1.0`)

- **🎛️ Sound Studio DSP de 6 Bandas + Windows Loopback FFT:**
  - Motor DSP propio de 6 bandas (`60Hz`, `170Hz`, `400Hz`, `1kHz`, `3.5kHz`, `12kHz`) con *Bass Boost*, *Clarity*, compresor/limitador dinámico (*Dynamic Boost*), presets retro y sintetizador de prueba chiptune 8-bit (`🔊 PROBAR DSP`).
  - Modo **`🎧 FFT WINDOWS`**: analiza el audio real del sistema en vivo para mover el espectrómetro 8-bit sin eco.
  - Puente automático con **Equalizer APO** (si está instalado en Windows) para aplicar tu curva de 6 bandas globalmente sobre Spotify y el sistema.
- **📊 Pixel Wrapped 8-Bit (`STATS`):** Estadísticas locales continuas multi-servicio (minutos hoy, acumulado total, racha de días, gráfica por hora 24h y top artistas/pistas) más tus **Top Tracks / Artists** oficiales de Spotify (`4 SEM`, `6 MESES`, `HISTÓRICO`) y 30 recientes.
- **❤️ Likes, Playlists y Dispositivos (`📱`):** Marca favoritos en Spotify directo desde el dock (`❤️`), explora tus playlists personales y transfiere la reproducción entre PC, móvil o altavoces con Spotify Connect.
- **🕹️ Estética 100% 8-Bit + 4 Packs de Fuentes + Mini-Player Game Boy:** Todo lo introducido en `v3.0.0` intacto y refinado.

---

## 🗂️ Clasificación de Versiones (`v1.0` → `v3.1`)

| Versión | Enfoque | Estado |
| :--- | :--- | :--- |
| **`v1.x`** | Reproductor inicial para Spotify + Companion + letras LRC | Histórica |
| **`v2.0` – `v2.2`** | Multi-servicio (Spotify / YouTube / Deezer / SMTC), Modo Cine y daemon de volumen 0% CPU | Histórica |
| **`v3.0.0`** | Rediseño 100% 8-Bit, 4 packs de fuentes, Cuentas en 1 clic, corrección HSL y distribuidor `.exe` | Histórica |
| **`v3.1.0`** | **Sound Engine DSP de 6 bandas + Loopback FFT Windows + Equalizer APO Bridge, Pixel Wrapped 8-Bit, Likes (`❤️`), Playlists y Spotify Connect (`📱`)** | **Actual** |

---

## 🐛 Auditoría del Ecualizador y Mejoras Aplicadas en `v3.1.0`

- **Reemplazo del ecualizador visual por Sound Studio DSP real:** El ecualizador de `v3.0` operaba únicamente sobre la altura visual de las barras; ahora integra una cadena paramétrica de 6 bandas Web Audio, captura FFT real del audio del sistema Windows y sincronización con Equalizer APO para ecualización global cuando está instalado en el equipo (con indicador transparente del modo activo).
- **Estadísticas locales + Spotify Wrapped:** Seguimiento continuo multi-servicio en segundo plano con rachas diarias, gráfica de actividad por horas y rankings oficiales de Spotify.
- **Likes, Playlists y Transferencia de Dispositivos:** Control directo de biblioteca y dispositivos Spotify Connect sin salir de PixelVibe.

Consulta el registro detallado por versión en **[`CHANGELOG.md`](CHANGELOG.md)**.

---

## 🚀 Instalación en Windows (Usuarios Finales)

1. Descarga **`PixelVibe Setup 3.1.0.exe`** desde la sección **[Releases](https://github.com/josezambranol/PixelVibe/releases/tag/v3.1.0)**.
2. Ejecuta el instalador y elige la carpeta de destino (crea automáticamente accesos directos en Escritorio y Menú Inicio).
3. Abre **PixelVibe**, reconecta tu cuenta de Spotify en **🔗 CUENTAS** (para activar los nuevos permisos de Estadísticas, Likes y Playlists) y disfruta.
