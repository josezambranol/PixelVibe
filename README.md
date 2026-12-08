# 👾 PixelVibe `v3.0.0` — Consola Musical Retro 8-Bit & Companion

![Version](https://img.shields.io/badge/Release-v3.0.0-ff6fa5?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D6?style=flat-square&logo=windows&logoColor=white)
![Distribution](https://img.shields.io/badge/Distribution-Installer%20Only%20(Closed%20Source)-1a1b26?style=flat-square)
![Electron](https://img.shields.io/badge/Electron-45.6.1-47848F?style=flat-square&logo=electron&logoColor=white)

**Consola musical de escritorio retro 8-bit para Windows** con conexión en 1 clic a **Spotify**, **YouTube Music**, **Deezer** y **detección automática del sistema (SMTC)**, letras karaoke sincronizadas en tiempo real, **4 packs de fuentes pixel seleccionables**, paleta dinámica calibrada y *Companion* animado en pantalla.

> 📦 **Descarga Directa (Solo Instalador Oficial):** Ve a **[Releases `v3.0.0`](https://github.com/josezambranol/PixelVibe/releases/tag/v3.0.0)** para descargar **`PixelVibe Setup 3.0.0.exe`** (instalador completo con acceso directo) o **`PixelVibe 3.0.0.exe`** (versión portable). El código fuente se mantiene privado.

---

## ✨ Novedades Destacadas (`v3.0.0`)

- **🕹️ Estética 100% 8-Bit Auténtica:** Interfaz de consola retro con bordes pixel nítidos, sombras duras escalonadas, barra LED segmentada y cero ruido innecesario en la barra superior.
- **🔠 4 Packs de Fuentes Pixel Seleccionables:** Alterna desde *Ajustes* entre **Arcade NES (`Press Start 2P`)**, **CRT Terminal (`VT323`)**, **Game Boy Pocket (`Pixelify Sans`)** y **16-Bit Synth (`DotGothic16`)**.
- **🔗 Cuentas Conectadas en 1 Clic:** Vincula Spotify, YouTube Music o Deezer sin configurar credenciales ni `Client ID`.
- **🎬 Video Coherente por Plataforma:** Si escuchas en Spotify, abre directamente en Spotify; si escuchas en Deezer, en Deezer; y en YouTube habilita el Modo Cine sin pausar ni alterar tu música.
- **🌈 Fondos Dinámicos Calibrados:** Nuevo motor HSL que evita fondos fangosos o ilegibles al adaptar la interfaz a la carátula del álbum.
- **🎮 Mini-Reproductor Game Boy (`MINI`):** Widget compacto siempre visible con carátula pixel, controles y línea de karaoke en vivo.

---

## 🗂️ Clasificación de Versiones (`v1.0` → `v3.0`)

| Versión | Enfoque | Estado |
| :--- | :--- | :--- |
| **`v1.x`** | Reproductor inicial para Spotify + Companion + letras LRC | Histórica |
| **`v2.0` – `v2.2`** | Multi-servicio (Spotify / YouTube / Deezer / SMTC), Modo Cine y daemon de volumen 0% CPU | Histórica |
| **`v3.0.0`** | **Rediseño 100% 8-Bit**, 4 packs de fuentes, Cuentas en 1 clic, corrección de fondos HSL y **distribución cerrada mediante instalador `.exe`** | **Actual** |

---

## 🐛 Resumen de Errores Corregidos en `v3.0.0`

- Corrección de fondos dinámicos de bajo contraste en portadas cálidas mediante clamping HSL.
- Eliminación de reconstrucción de letras cada 2.5s y *race conditions* al saltar de canción.
- Coherencia por plataforma (sin desvíos automáticos de Spotify hacia YouTube ni pausas involuntarias).
- Aislamiento estricto al cambiar entre motores de audio (`Auto`, `Spotify`, `YouTube`, `Deezer`).
- Actualización de núcleo a Electron `45.6.1` resolviendo `46` vulnerabilidades heredadas.

Consulta el registro detallado por versión en **[`CHANGELOG.md`](CHANGELOG.md)**.

---

## 🚀 Instalación en Windows (Usuarios Finales)

1. Descarga **`PixelVibe Setup 3.0.0.exe`** desde la sección **[Releases](https://github.com/josezambranol/PixelVibe/releases/tag/v3.0.0)**.
2. Ejecuta el instalador y elige la carpeta de destino (crea automáticamente accesos directos en Escritorio y Menú Inicio).
3. Abre **PixelVibe**, conecta tu cuenta favorita en **🔗 CUENTAS** (o simplemente reproduce música en tu PC) y disfruta.
