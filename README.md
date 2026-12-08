# 👾 PixelVibe `v3.1.2` — Consola Musical Retro 8-Bit & Companion

![Version](https://img.shields.io/badge/Release-v3.1.2-ff6fa5?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D6?style=flat-square&logo=windows&logoColor=white)
![Distribution](https://img.shields.io/badge/Distribution-Installer%20Only%20(Closed%20Source)-1a1b26?style=flat-square)
![Electron](https://img.shields.io/badge/Electron-45.6.1-47848F?style=flat-square&logo=electron&logoColor=white)

**Consola musical de escritorio retro 8-bit para Windows** con conexión en 1 clic a **Spotify**, **YouTube Music**, **Deezer** y **detección automática del sistema (SMTC)**, **Sound Engine DSP de 6 bandas** con captura FFT real de Windows y puente Equalizer APO, estadísticas **Pixel Wrapped 8-Bit**, letras karaoke sincronizadas, **4 packs de fuentes pixel seleccionables**, paleta dinámica fiel a la portada y *Companion* animado.

> 📦 **Descarga Directa (Solo Instalador Oficial):** Ve a **[Releases `v3.1.2`](https://github.com/josezambranol/PixelVibe/releases/tag/v3.1.2)** para descargar **`PixelVibe Setup 3.1.2.exe`** (instalador completo con acceso directo) o **`PixelVibe 3.1.2.exe`** (versión portable). El código fuente se mantiene privado.

---

## ✨ Novedades Destacadas (`v3.1.1`)

- **🌈 Fondo Dinámico Fiel a la Portada (Por Defecto):** Portadas verde neón, doradas o cyan tiñen la consola de forma fiel sin desviarse a fondos morados, ajustando contraste legible en botones activos (`AUTO-SCROLL: ON`).
- **🔐 Caché Persistente de Cuenta, Permisos y Likes Locales:** Guarda permanentemente permisos OAuth (`scope`) en `auth.enc`, permite actualizar permisos en 1 clic si vienes de `v3.0` sin reiniciar la app y almacena tus `❤️` al instante en caché local + Spotify.
- **🎛️ Sound Studio DSP de 6 Bandas + Windows Loopback FFT:** Cadena Web Audio real (`60Hz`–`12kHz`, *Bass Boost*, *Clarity*, *Dynamic Boost* y prueba chiptune 8-bit), espectro **`🎧 FFT WINDOWS`** y puente automático con **Equalizer APO**.
- **📊 Pixel Wrapped 8-Bit (`STATS`), Playlists y Dispositivos (`📱`):** Métricas continuas multi-servicio, Top Tracks/Artists oficiales de Spotify (`4 SEM`, `6 MESES`, `HISTÓRICO`), playlists y Spotify Connect.

---

## 🗂️ Clasificación de Versiones (`v1.0` → `v3.1.1`)

| Versión | Enfoque | Estado |
| :--- | :--- | :--- |
| **`v1.x`** | Reproductor inicial para Spotify + Companion + letras LRC | Histórica |
| **`v2.0` – `v2.2`** | Multi-servicio (Spotify / YouTube / Deezer / SMTC), Modo Cine y daemon de volumen 0% CPU | Histórica |
| **`v3.0.0`** | Rediseño 100% 8-Bit, 4 packs de fuentes, Cuentas en 1 clic, corrección HSL y distribuidor `.exe` | Histórica |
| **`v3.1.0`** | Sound Engine DSP de 6 bandas + Loopback FFT Windows + Equalizer APO Bridge, Pixel Wrapped 8-Bit, Likes (`❤️`), Playlists y Spotify Connect (`📱`) | Histórica |
| **`v3.1.1`** | Tema dinámico por portada activado por defecto (verde/dorado fiel sin desvío a morado), contraste en botones activos, caché persistente de permisos y Likes locales | Histórica |
| **`v3.1.2`** | **Auditoría integral de coherencia: prioridad inteligente en Modo Auto, sincronización de `❤️` al iniciar, espectrómetro DSP de 6 bandas fiel, `RESET` sin alterar volumen y `flushSync` en Stats** | **Actual** |

---

## 🐛 Resumen de Mejoras (`v3.1.1`)

- **Fondo dinámico fiel:** Eliminada la rotación `+210°` que teñía de morado las portadas verdes/doradas y habilitado `'dynamic'` por defecto.
- **Contraste en botones activos:** Texto oscuro automático sobre botones activos con acentos claros.
- **Caché de cuenta y Likes:** Conservación de `scope` en `auth.enc` y almacenamiento local inmediato de `❤️` (`pixelvibe_likes.json`).

Consulta el registro detallado por versión en **[`CHANGELOG.md`](CHANGELOG.md)**.

---

## 🚀 Instalación en Windows (Usuarios Finales)

1. Descarga **`PixelVibe Setup 3.1.2.exe`** desde la sección **[Releases](https://github.com/josezambranol/PixelVibe/releases/tag/v3.1.2)**.
2. Ejecuta el instalador y elige la carpeta de destino (crea automáticamente accesos directos en Escritorio y Menú Inicio).
3. Abre **PixelVibe**, actualiza permisos 1 vez en **🔗 CUENTAS** si vienes de `v3.0` para sincronizar Likes/Stats en Spotify y disfruta.
