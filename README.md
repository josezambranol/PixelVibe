# 👾 PixelVibe `v3.3.1` — Hardware Music Console (Stitch 8/16-Bit Edition)

![Version](https://img.shields.io/badge/Release-v3.3.1-ff6fa5?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D6?style=flat-square&logo=windows&logoColor=white)
![Distribution](https://img.shields.io/badge/Distribution-Installer%20Only%20(Closed%20Source)-1a1b26?style=flat-square)
![Electron](https://img.shields.io/badge/Electron-45.6.1-47848F?style=flat-square&logo=electron&logoColor=white)

**Consola musical de escritorio retro 8/16-bit para Windows** con acabado físico **Hardware Music Console**: chasis texturizado con biseles escalonados de 3 px, ranura de cartucho `SLOT-A` con 16 pines dorados PCB, pozo CRT hundido, iconografía SVG *pixel-art* (`crispEdges`), conexión en 1 clic a **Spotify**, **YouTube Music**, **Deezer** y **detección automática del sistema (SMTC)**, **Sound Engine DSP de 6 bandas** con captura FFT real de Windows y puente Equalizer APO, estadísticas **Pixel Wrapped 8-Bit**, **4 packs de fuentes pixel**, paleta dinámica fiel a la portada y *Companion* animado.

> 📦 **Descarga Directa (Solo Instalador Oficial):** Ve a **[Releases `v3.3.1`](https://github.com/josezambranol/PixelVibe/releases/tag/v3.3.1)** para descargar **`PixelVibe Setup 3.3.1.exe`** (instalador completo con acceso directo) o **`PixelVibe 3.3.1.exe`** (versión portable). El código fuente se mantiene privado.

---

## ✨ Novedades Destacadas (`v3.3.1` — Rendimiento Bajo Demanda + Stitch Console)

- **⚡ Bucles 60 FPS Bajo Demanda (`0%` desperdicio en reposo):** El visualizador DSP/EQ, la arena de Ritmo DDR, el motor de partículas de clima y el sondeo de mandos (`Gamepad API`) se detienen automáticamente fuera de su pestaña o cuando la consola está minimizada.
- **🎤 Karaoke `O(log n)` y Caché DOM:** Búsqueda binaria de versos sincronizados con caché de nodos y actualización selectiva de estilos sin recalcular ni mutar el DOM cuando la pista está pausada.
- **🎛️ Hardware Music Console (`v3.3.0` incluido):** Chasis texturizado con biseles 3D de 3 px, ranura `SLOT-A` con 16 pines dorados PCB, pozo CRT hundido, iconografía SVG *pixel-art* (`crispEdges`), paleta dinámica fiel a la portada y 4 packs de fuentes.

---

## 🗂️ Clasificación de Versiones (`v1.0` → `v3.3.1`)

| Versión | Enfoque | Estado |
| :--- | :--- | :--- |
| **`v1.x`** | Reproductor inicial para Spotify + Companion + letras LRC | Histórica |
| **`v2.0` – `v2.2`** | Multi-servicio (Spotify / YouTube / Deezer / SMTC), Modo Cine y daemon de volumen 0% CPU | Histórica |
| **`v3.0.0`** | Rediseño 8-Bit base, 4 packs de fuentes, Cuentas en 1 clic y distribuidor `.exe` | Histórica |
| **`v3.1.x`** | Sound Engine DSP de 6 bandas, Pixel Wrapped 8-Bit, tema dinámico fiel por portada, Likes cacheados y auditoría funcional | Histórica |
| **`v3.2.0`** | Rediseño Cartridge Deck 8/16-Bit: Ranura `SLOT-A`, chasis hardware 3D, cabecera única despejada, `[⚡ AUTO ▾]`, Modo Focus (`[F]`), volumen en dock (`🔊`) y Ajustes en 3 sub-pestañas | Histórica |
| **`v3.3.0`** | Stitch Hardware Console System: chasis texturizado con biseles físicos de 3 px, pines PCB dorados, pozo CRT hundido, SVGs pixel-art (`crispEdges`) y transporte táctil LED | Histórica |
| **`v3.3.1`** | **Optimización bajo demanda: pausa real de bucles 60 FPS (EQ, DDR, Clima, Gamepad) fuera de vista/pestaña, karaoke `O(log n)` con caché DOM y bajo consumo en segundo plano** | **Actual** |

Consulta el registro detallado por versión en **[`CHANGELOG.md`](CHANGELOG.md)**.

---

## 🚀 Instalación en Windows (Usuarios Finales)

1. Descarga **`PixelVibe Setup 3.3.1.exe`** desde la sección **[Releases](https://github.com/josezambranol/PixelVibe/releases/tag/v3.3.1)**.
2. Ejecuta el instalador y elige la carpeta de destino (crea automáticamente accesos directos en Escritorio y Menú Inicio).
3. Abre **PixelVibe**, vincula tus cuentas en **🔗 CUENTAS** y disfruta.
