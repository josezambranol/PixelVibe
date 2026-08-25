# 👾 PixelVibe — 8-Bit Retro Spotify Player & Companion

<div align="center">

```
  ██████╗ ██╗██╗  ██╗███████╗██╗     ██╗   ██╗██╗██████╗ ███████╗
  ██╔══██╗██║╚██╗██╔╝██╔════╝██║     ██║   ██║██║██╔══██╗██╔════╝
  ██████╔╝██║ ╚███╔╝ █████╗  ██║     ██║   ██║██║██████╔╝█████╗  
  ██╔═══╝ ██║ ██╔██╗ ██╔══╝  ██║     ╚██╗ ██╔╝██║██╔══██╗██╔══╝  
  ██║     ██║██╔╝ ██╗███████╗███████╗ ╚████╔╝ ██║██████╔╝███████╗
  ╚═╝     ╚═╝╚═╝  ╚═╝╚══════╝╚══════╝  ╚═══╝  ╚═╝╚═════╝ ╚══════╝
```

**Reproductor de escritorio para Spotify con estética Retro 8-Bit, Karaoke Sincronizado en Tiempo Real, Companion Flotante con Superpoderes, Ecualizador DSP y Buscador Universal.**

[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Electron](https://img.shields.io/badge/Electron-34.2-47848F?logo=electron&logoColor=white)](https://www.electronjs.org/)
[![Vite](https://img.shields.io/badge/Vite-6.1-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Spotify API](https://img.shields.io/badge/Spotify-Web_API-1DB954?logo=spotify&logoColor=white)](https://developer.spotify.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

</div>

---

## 📖 Reseña de la Aplicación

**PixelVibe** nace con la idea de fusionar la nostalgia visual de las consolas de los años 80 y 90 (Game Boy, NES, Arcade CRT) con la potencia del streaming musical moderno de Spotify. 

A diferencia de clientes tradicionales, PixelVibe no solo reproduce música: transforma tu experiencia visual con letras sincronizadas palabra por palabra (*Karaoke Engine*), un personaje interactivo (*Companion*) que vive en tu pantalla o barra de tareas reaccionando rítmicamente a cada compás, un visualizador de espectro interactivo y soporte de iluminación RGB para teclados físicos de PC.

---

## ✨ Características Principales

### 1. 🔍 Buscador Universal Instantáneo (Lupa Inteligente)
* **Búsqueda en Tiempo Real**: Escribe cualquier título de canción, artista o álbum y obtén hasta 25 resultados instantáneos con carátulas en alta definición y duraciones.
* **Motor Híbrido Dual**: Si tu cuenta de Spotify está conectada, consulta directamente los catálogos oficiales de Spotify; si navegas sin conexión o Spotify Connect está en reposo, recurre al catálogo musical universal instantáneo.
* **Reproducción Directa con un Clic (`▶ PLAY`)**: Al seleccionar una canción encontrada, se envía directamente al reproductor de Spotify para iniciar la reproducción al instante.

### 2. 📜 Motor de Letras Sincronizadas (Karaoke Engine)
* **Sincronización Milimétrica**: Integración con [LRCLIB](https://lrclib.net) con parser matemático de alta resolución para etiquetas LRC (`[mm:ss.xx]`, `[mm:ss.xxx]`).
* **Compensación de Latencia de Red**: Algoritmo de medición de ida y vuelta (RTT) y anticipación fonética de +180ms para que la letra coincida con la voz del cantante al milisegundo exacto.
* **Scroll Automático Inteligente**: La línea activa se desplaza al centro con tipografía retro *Silkscreen* y efecto glow neón.

### 3. 🥷 Companion Interactivo en Pantalla (Héroes con Superpoderes)
* Ventana flotante secundaria transparente, sin marco (`frame: false`), anclada con precisión sobre la barra de tareas de Windows.
* **Selector de Personajes**: Escoge entre **Ninja Shinobi**, **Superman**, **Spider-Man**, **Cyborg DC** e **Iron Man**.
* **Burbuja de Voz con Letras**: Tu personaje canta las letras de la canción en vivo en una burbuja de diálogo pixelada.
* **Máquina de Estados de Ánimo**:
  * 💃 `dancing`: Salto rítmico sincronizado con el tempo musical.
  * 👋 `greeting`: Saludo amigable con brazos y ojos `(^_^)`.
  * 💤 `sleeping`: Se duerme plácidamente tras 3 minutos de pausa con partículas "Z z z".
  * 💢 `scolding`: Alerta visual cuando se pierde la conexión.

### 4. 🎚️ Ecualizador 8-Bit & Control de Volumen Dual
* **Visualizador de Espectro en Canvas**: Modos de renderizado en Barras Pixel, Onda Retro (*Wave*) y Puntos Neón (*Dots*).
* **Presets de Audio Clásicos**: *Chiptune, Bass Boost, Vocal Pro, Synthwave, Rock Arcade y Flat*.
* **Control Dual de Volumen**:
  * Slider de Volumen Interno de Spotify.
  * Slider de Volumen Maestro del Sistema Operativo Windows mediante interop nativo.

### 5. 🎨 Paletas de Color & Sincronización RGB de Hardware
* **Tema Dinámico (Quantizer de Portada)**: Algoritmo de 12 buckets en Canvas que analiza la carátula del álbum en tiempo real y adapta los colores de toda la interfaz y del teclado RGB al color dominante del disco.
* **Temas Predefinidos**: *Cyberpurple, Synthwave Neon, Game Boy Matrix, Vampire Arcade, Tokyo Midnight y Cyberpunk 2077*.
* **Efectos Climáticos en Fondo**: Generador de Lluvia digital, Nieve pixelada, Burbujas y Hojas en Canvas.

---

## 🛠️ Tecnologías y Herramientas Utilizadas

| Categoría | Herramienta / Tecnología | Propósito |
| :--- | :--- | :--- |
| **Runtime & Shell** | **Electron 34.2** | Contenedor de escritorio multiplataforma con aislamiento de procesos. |
| **Lenguaje** | **TypeScript 5.7** | Tipado estricto, interfaces compartidas y validación estática de IPC. |
| **Compilación & Bundle** | **ESBuild 0.25** & **Vite 6.1** | Empaquetado ultra rápido de renderers, HMR y minificación de código. |
| **API de Música** | **Spotify Web API & PKCE OAuth** | Control de reproducción, colas, búsqueda y telemetría de audio. |
| **Base de Datos de Letras** | **LRCLIB API** | Obtención de letras sincronizadas abiertas en formato LRC estándar. |
| **Gráficos & Render** | **HTML5 Canvas 2D API** | Dithering de portada, visualizador de ecualizador y partículas climáticas. |
| **Seguridad** | **Electron safeStorage (DPAPI)** | Cifrado a nivel de sistema operativo para almacenar tokens de sesión. |
| **Interop de Sistema** | **PowerShell Core Interop** | Consulta y ajuste del volumen maestro de Windows sin DLLs externas. |
| **Iluminación** | **OpenRGB SDK & Chroma SDK** | Protocolos de red locales para sincronizar iluminación de periféricos. |

---

## 🛡️ Bitácora de Ingeniería: Retos, Errores y Soluciones

Durante el desarrollo de PixelVibe se resolvieron importantes desafíos técnicos de arquitectura, concurrencia y audio:

### 1. Desincronización y Retraso en las Letras (*Lyrics Latency & Drift*)
* **Problema**: Las letras se adelantaban o atrasaban varios segundos respecto al audio real que salía por los altavoces de la PC.
* **Causa**: 
  1. Spotify API devuelve el tiempo transcurrido en el servidor al momento de recibir la petición HTTP, ignorando el tiempo de viaje de ida y vuelta (*Round-Trip Time*).
  2. Los parsers LRC tradicionales interpretaban incorrectamente milisegundos de 2 dígitos como centésimas en lugar de multiplicar por 10.
  3. Los navegadores congelan los `setInterval` cuando la ventana pasa a segundo plano (*Background Throttling*).
* **Solución**:
  * Se implementó cálculo de RTT: `progressMs = data.progress_ms + Math.round(roundTripMs / 2)`.
  * Se añadió un avance perceptivo vocal de **+180ms** para alinear el inicio fonético de la voz con la lectura visual.
  * Se desactivó el throttling en Electron (`backgroundThrottling: false`) y se configuró un ticker a 40 FPS (25ms).

### 2. Error de Búsqueda y Fallo en Reproducción (*Offset Out of Bounds*)
* **Problema**: Al buscar una canción nueva e intentar reproducirla, los servidores de Spotify arrojaban un error `400 Bad Request`.
* **Causa**: Al enviar la petición `PUT /v1/me/player/play`, la app adjuntaba el `context_uri` de la playlist anterior. Como la canción buscada no pertenecía a esa playlist, la API rechazaba el *offset*.
* **Solución**: Se independizó la acción `play-uri` para enviar un array de URIs limpio `uris: [uri]` sin contexto forzado. Además, si el reproductor de Spotify Connect está en reposo (*404 Not Found*), la app lanza automáticamente el protocolo nativo `spotify:track:ID` para abrirlo en Windows.

### 3. Cierre Involuntario y Restauración en Doble Clic (*Single-Instance Lock*)
* **Problema**: Al presionar la `X` de la ventana, la ventana se destruía pero el personaje (*Companion*) seguía en segundo plano. Al volver a hacer doble clic en el acceso directo del escritorio, la app detectaba la instancia activa pero no abría la ventana.
* **Causa**: La referencia de `mainWindow` quedaba nula y el listener de `second-instance` no estaba registrado a nivel raíz en el arranque.
* **Solución**: Se convirtió la acción de cierre en ocultamiento inteligente (`mainWindow.hide()`), se registró `app.on('second-instance')` inmediatamente junto a `requestSingleInstanceLock()`, y se enlazó el acceso directo de Windows de forma nativa al ejecutable.

### 4. Detección Precisa de Bordes de Pantalla (Monitores Únicos)
* **Problema**: El personaje flotante a veces se salía de la pantalla o flotaba sobre áreas invisibles.
* **Solución**: Se integró `screen.getPrimaryDisplay().workArea` en Electron para calcular la altura utilizable descontando la barra de tareas de Windows y anclar el personaje con margen de seguridad.

---

## 🔒 Arquitectura de Seguridad y Privacidad

1. **Aislamiento de Procesos**: Todas las ventanas operan con `contextIsolation: true`, `nodeIntegration: false` y `sandbox: true`. Ningún script de la interfaz gráfica tiene acceso directo al sistema de archivos ni al runtime de Node.js.
2. **Tokens Cifrados**: Las credenciales de acceso se cifran con la clave maestra del usuario de Windows mediante `safeStorage.encryptString()` (DPAPI). Jamás se guardan tokens en texto plano.
3. **Flujo OAuth Seguro (PKCE)**: La autenticación utiliza generadores criptográficos `crypto.randomBytes()` con servidor temporal efímero en `127.0.0.1` que se destruye tras recibir el callback.

---

## 📦 Instalación y Uso

### Requisitos Previos
* Windows 10 / 11 (64-bit).
* Cuenta de Spotify (Free o Premium) y la app de Spotify instalada en la PC.
* Node.js v20+ (solo para desarrolladores que compilen desde código fuente).

### 🚀 Guía de Instalación y Uso Paso a Paso (Para Usuarios)

#### 1. Descarga la Aplicación
1. Ve a la sección de **[Releases Oficiales](https://github.com/josezambranol/PixelVibe/releases)**.
2. Descarga el archivo comprimido **`PixelVibe-Windows-v1.0.0.zip`**.
3. Haz clic derecho sobre el archivo descargado y selecciona **Extraer todo**.

#### 2. Cómo Abrir la Aplicación en Windows
* **Opción A (Recomendada)**: Haz doble clic en **`Desbloquear_Y_Ejecutar.bat`** (este archivo retira automáticamente el filtro preventivo de Windows SmartScreen y abre la app).
* **Opción B**: Haz doble clic en **`PixelVibe.exe`**. Si Windows muestra la pantalla azul preventiva de SmartScreen:
  1. Haz clic en **Más información** (*More info*).
  2. Presiona **Ejecutar de todas formas** (*Run anyway*).

#### 3. Cómo Conectar tu Cuenta de Spotify
1. Abre tu aplicación normal de Spotify en tu PC y pon a sonar cualquier canción.
2. En PixelVibe, presiona el botón rosa **`CONNECT SPOTIFY (PKCE)`**.
3. Se abrirá automáticamente la ventana oficial de Spotify en tu navegador:
   * Si eres el creador o estás en la lista de desarrollo, haz clic en **`Aceptar`** y se vinculará de inmediato.
   * Si deseas usar tu propia app de desarrollo de Spotify gratuita en 1 minuto:
     1. Entra a [Spotify Developer Dashboard](https://developer.spotify.com/dashboard).
     2. Haz clic en **Create App** (Nombre: *PixelVibe* | Redirect URI: `http://127.0.0.1:8888/callback` | APIs: *Web API*).
     3. Abre el archivo `.env` en la carpeta de la app y coloca tu `SPOTIFY_CLIENT_ID=tu_client_id_aqui`.
4. ¡Listo! Verás el indicador verde **`SPOTIFY SYNCED`**, la cola de reproducción en tiempo real, las letras de karaoke y tu personaje bailando en pantalla.

---

### 💻 Compilar desde Código Fuente (Para Desarrolladores)
```bash
git clone https://github.com/josezambranol/pixelvibe-source.git
cd pixelvibe
npm install
npm run build
npm start
```

---

## 👨‍💻 Autor y Licencia

Desarrollado con ❤️ y estética retro para los amantes del pixel-art y la música.  
Distribuido bajo la Licencia **MIT**. Consulta el archivo `LICENSE` para más información.
