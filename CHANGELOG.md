# 📜 Registro de Cambios (Changelog) — PixelVibe

Todos los cambios notables, nuevas características, correcciones de errores y mejoras arquitectónicas de **PixelVibe** se encuentran documentados en este archivo.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/) y este proyecto se adhiere a [Semantic Versioning](https://semver.org/lang/es/).

## [3.4.0] - 2026-12-11

### 🎨 Rediseño Completo Stitch Hardware Console & Cohesión Visual
- **Barra de Progreso Física LED de 16 Segmentos:** Indicador táctil de 16 celdas LED con cabezal ámbar en reproducción, timestamps tabulares (`VT323`) y salto/arrastre continuo en una sola fila limpia.
- **Bahía `SLOT-A` Optimizada & Cohesión Cromática Dinámica:** Las 8 pestañas quedan visibles sin scroll lateral a `740px`, el espectrómetro DSP de 20 barras, las tarjetas secundarias y la burbuja del Companion adoptan fielmente la paleta dinámica de la carátula, y se preservan todos los iconos SVG pixel-art (`Repeat-1`, maximizar, `MINI`, cuentas).
- **Canales CRT Dinámicos (`[CH-01]` → `[CH-08]`) y Ajustes Unificados:** Etiqueta de canal contextual por vista y 3 paneles consolidados en Ajustes (`Tema & Fuentes`, `Companion & CRT`, `Sistema & RPG`).

### 🐛 Corrección de Errores y Mejoras
- **Búsqueda en Spotify Paginada:** Consultas paralelas paginadas con deduplicación para máxima compatibilidad con Spotify API.
- **Aislamiento de Teclado en Ritmo DDR y Modo Cine:** Pulsar `[F]` o flechas dentro de Ritmo DDR ya no dispara Modo Focus, ni adelanta la pista ±10 s, ni modifica el volumen.
- **Memoria de Mute (`[M]`), Volumen Multi-Fuente y Sleep Timer:** `[M]` recuerda tu nivel previo antes de silenciar, las flechas `↑/↓` controlan volumen de PC cuando la fuente no es Spotify y el Sleep Timer restaura tu volumen tras pausar la música.
- **Estabilidad y Seguridad Windows:** Redimensionado limpio de **Mini Mode** incluso desde ventana maximizada, ahorro de sondeo en bandeja, validación estricta de enlaces externos y cierre limpio de procesos en segundo plano.

---

## [3.3.1] - 2026-12-07

### ⚡ Optimización de Rendimiento y Consumo
- **Bucles `requestAnimationFrame` bajo demanda:** EQ (`#eq-canvas`), arena DDR, partículas de clima y sondeo de mando USB/Bluetooth dejan de correr a 60 FPS cuando están ocultos, inactivos o la ventana está minimizada.
- **Karaoke `O(log n)` & Caché DOM:** Búsqueda binaria de versos, caché en memoria de `.lyric-line`, pausa automática del ticker cuando no está reproduciendo y mutación selectiva en reloj/barra de progreso.

---

## [3.3.0] - 2026-12-07

### 🎨 Rediseño Stitch Hardware Console System
- **Chasis y Biseles Físicos (`hw-panel`, `hw-switch`, `hw-key-lime`):** Textura micro-cepillada (`.chassis-texture`), bordes biselados en 3D con sombras sólidas de pixel e interruptores táctiles animados con las variables dinámicas de la carátula.
- **Cartucho `SLOT-A` Mejorado:** Relieve superior de agarre e interfaz inferior de 16 pines metálicos dorados (`.pcb-pin`).
- **Pozo CRT Empotrado & Iconografía SVG `crispEdges`:** Monitor CRT hundido con scanlines, barra activa de karaoke con brillo LED, cursor parpadeante `▸` en barra lateral e iconos SVG pixel-art nítidos en barra de título, navegación y dock inferior.

---

## [3.2.0] - 2026-12-07

### 🎨 Rediseño "Cartridge Deck 8/16-Bit" & Reorganización Anti-Aglomeración
- **Ranura Física de Cartucho (`SLOT-A`) y Chasis Hardware 3D:** Carátula `1:1` completa sin recortes (`172×172`), pines dorados PCB, LED `● LIVE`, chasis con bisel escalonado y escenario CRT empotrado.
- **Pantalla Despejada:** Selector compacto `[⚡ AUTO ▾]` y botón `🔠 FUENTE` en barra superior, cabecera única sin barra duplicada en Letras, `❤️` junto al título y **Ajustes dividido en 3 sub-pestañas**.
- **Nuevas Funciones:** **Modo Focus (`⛶ FOCUS` / `[F]`)** para karaoke a pantalla completa y **Volumen Rápido (`🔊`)** emergente directo en el dock inferior.

---

## [3.1.2] - 2026-12-07

### 🐛 Auditoría de Coherencia Funcional y Correcciones (Fixed)
- **Prioridad inteligente en Modo Auto (`music-manager.ts`):** Evita que una pista pausada de Spotify interrumpa la reproducción activa en YouTube Music, Deezer o SMTC.
- **Sincronización de botón `❤️` al iniciar:** Recalcula visibilidad y estado guardado en `syncLikeButtonForCurrentTrack()` al completarse la autenticación inicial.
- **Espectrómetro DSP fiel y `↺ RESET` limpio:** El modo `[SÍNTESIS]` interpola las 6 bandas (`60Hz`–`12kHz`), respeta `⚡ DSP: OFF` / `FLAT` y `RESET` ya no altera el volumen de Spotify.
- **Guardado seguro al salir (`flushSync`):** Garantiza que las últimas reproducciones de Stats queden persistidas antes de cerrar la app.

---

## [3.1.1] - 2026-12-07

### 🐛 Corregido y Mejorado (Fixed & Improved)
- **Fondo dinámico fiel a la portada (`theme-engine.ts` + `renderer.ts`):** Eliminado el giro de tono que convertía portadas verde neón o doradas en fondos morados; activado el modo dinámico por defecto.
- **Contraste adaptativo en botones activos:** Texto oscuro legible automático sobre botones activos cuando la portada genera acentos brillantes (`AUTO-SCROLL: ON`), y variables `STATS`/`DSP` sincronizadas con el tema.
- **Caché de cuenta, permisos (`scope`) y Likes locales:** `auth.enc` guarda y preserva los permisos OAuth cifrados sin requerir reinicios, ofrece botón directo **🔄 AUTORIZAR LIKES / STATS** si proviene de `v3.0`, y persiste corazones `❤️` al instante en `pixelvibe_likes.json`.

---

## [3.1.0] - 2026-12-07

### 🚀 Nuevas Características (Added)
- **Sound Engine DSP de 6 Bandas (Inspiración funcional original + Equalizer APO Bridge)**:
  - Cadena paramétrica Web Audio de 6 bandas (`60Hz`, `170Hz`, `400Hz`, `1kHz`, `3.5kHz`, `12kHz`), `Bass Boost`, `Clarity`, compresor/limitador dinámico (`Dynamic Boost`), bypass instantáneo y bucle de audición chiptune 8-bit integrado (`🔊 PROBAR DSP`).
  - Captura FFT real del audio del sistema Windows (`🎧 FFT WINDOWS`) conectada al espectrómetro retro sin retorno acústico (*zero echo*).
  - Puente automático con **Equalizer APO** (`pixelvibe_eq.txt` + preamp de seguridad) para ecualización global sobre Spotify y Windows cuando Equalizer APO está instalado en el sistema.
- **Hub de Estadísticas "Pixel Wrapped 8-Bit" (`📊 STATS`)**:
  - Estadísticas locales continuas multi-servicio: minutos hoy, acumulado total, reproducciones, racha diaria, gráfica de barras por hora (24h) y rankings Top Pistas / Top Artistas en Spotify, YouTube Music, Deezer y Sistema.
  - Estadísticas oficiales de Spotify Wrapped (`4 SEM`, `6 MESES`, `HISTÓRICO`) más las últimas 30 reproducciones.
- **Likes (`❤️`), Playlists y Dispositivos Spotify Connect (`📱`)**:
  - Guardado rápido de favoritos en Spotify desde el dock inferior, cuadrícula de playlists en Explorar y selector emergente de dispositivos para transferir la reproducción.

### 🐛 Verificación del Ecualizador y Mejoras Aplicadas (Verified & Fixed)
- **Corrección crítica de arranque IPC (`main.ts`):** Eliminado un registro duplicado interno de canales IPC que bloqueaba botones, polling y controles tras la inicialización, garantizando el registro completo antes de abrir las ventanas principales y de Companion.
- **Auditoría del ecualizador previo (`v3.0`):** Se comprobó que los sliders anteriores operaban únicamente de forma visual. Dado que Windows/Chromium no permite interceptar acústicamente procesos externos como `Spotify.exe` sin un driver APO, `v3.1.0` implementa DSP real interno + Loopback FFT real de Windows + puente Equalizer APO con insignia transparente de estado activo (`🎛️ DSP INTERNO + FFT` vs `🟢 APO SYSTEM-WIDE`).
- **Permisos OAuth ampliados:** Soporte de lectura/escritura de biblioteca, playlists y tops de Spotify tras reconexión.

---

## [3.0.0] - 2026-12-07

### 🚀 Nuevas Características y Rediseño 8-Bit (Added)
- **Consola Musical 100% 8-Bit Auténtica**:
  - Rediseño integral de 3 zonas (*Barra Lateral de Cartucho + Escenario Principal + Dock Inferior de Transporte*) eliminando bordes redondeados genéricos y *blur* difuso por bordes pixel nítidos (`0px radius`), sombras duras escalonadas y barra de progreso LED segmentada.
  - Limpieza radical de ruido visual: se retiraron batería del PC, reloj, barra RPG `LVL` y etiquetas redundantes de la cabecera principal.
- **4 Packs Seleccionables de Fuentes 8-Bit (`theme-engine.ts`)**:
  - `arcade` (**Arcade NES 8-Bit**: `Press Start 2P` + `Silkscreen`).
  - `terminal` (**CRT Terminal DOS**: `VT323` + `Silkscreen` para máxima legibilidad en letras largas).
  - `handheld` (**Game Boy Pocket**: `Pixelify Sans` + `Press Start 2P`).
  - `cyber` (**16-Bit Synth Pixel**: `DotGothic16` + `Silkscreen`).
- **Centro de Cuentas Conectadas en 1 Clic (`AccountService` + `AccountsPanel`)**:
  - Conexión unificada para **Spotify (PKCE)**, **YouTube Music (sesión persistente)**, **Deezer (sesión + catálogo público)** y **Windows SMTC (Auto)** sin exponer campos de `Client ID` (relegados a un acordeón oculto para desarrolladores).
- **Mini-Reproductor Game Boy con Karaoke en Vivo (`🎮 MINI`)**:
  - Muestra carátula pixelada, controles compactos y la línea de letra sincronizada en tiempo real.
- **Empaquetado Cerrado para Distribución (`electron-builder`)**:
  - Generación de instalador Windows NSIS (`PixelVibe Setup 3.0.0.exe`) y versión portable con archivo `app.asar` compilado (sin código fuente TypeScript ni tests) y `asarUnpack` para `scripts/media_manager.ps1`.

### 🐛 Errores Encontrados y Corregidos (Fixed)
- **Fondos dinámicos turbios o ilegibles en `extractAndApplyCoverTheme`**:
  - *Error:* Las portadas amarillas, cafés u olivas generaban fondos marrones fangosos y textos de bajo contraste.
  - *Solución:* Conversión RGB→HSL con clamp estricto de luminosidad (`5%–15%`) y saturación en superficies oscuras, desplazando tonos fangosos (`35°–85°`) y garantizando alto contraste en acentos.
- **Reconstrucción continua de letras cada 2.5s y *race condition* en `main.ts`**:
  - *Error:* `track-changed` se emitía periódicamente para sincronizar progreso, provocando que `LYRICS_CHANGED` reconstruyera el DOM cada 2.5s y que respuestas lentas de LRCLIB de una canción anterior sobrescribieran la nueva.
  - *Solución:* Se memorizó la identidad real de la pista (`id::title::artist`) y se validó contra la pista vigente antes de emitir letras.
- **Desvíos de plataforma en Video / Modo Cine y mutación involuntaria del estado de reproducción**:
  - *Error:* Escuchar en Spotify disparaba búsquedas en YouTube, mostraba botones hacia YouTube y pausaba/reanudaba Spotify automáticamente al abrir/cerrar Modo Cine.
  - *Solución:* Video/Cine solo se habilitan para pistas de YouTube; Spotify y Deezer muestran botones coherentes hacia su propia plataforma (`resolvePlatformExternalUrl`), y Modo Cine nunca altera el estado de reproducción principal.
- **Etiquetado incompleto de `source` en `SpotifyService` y fuga de estado en `MusicManager`**:
  - *Error:* `SpotifyService` omitía `source: 'spotify'` y `externalUrl` en `TrackInfo`, y cambiar al modo `youtube`/`deezer` dejaba pegada la canción anterior de Spotify si no había nada en SMTC.
  - *Solución:* Etiquetado consistente en `SpotifyService`/`MusicManager` y aislamiento estricto de fuentes en `setActiveMode`/`checkPlayback`.
- **Doble clic en barra superior roto y texto obsoleto de reconexión**:
  - *Error:* Faltaba `id="titlebar"` en `<header>` y el flujo de reautenticación mostraba un `alert()` con botones obsoletos.
  - *Solución:* `id="titlebar"` restaurado y redirección limpia mediante toast a la vista **Cuentas**.
- **Vulnerabilidades de Electron 34 (`46` advisories)**:
  - *Solución:* Actualización de `electron` a `45.6.1`, `typecheck` estricto, suite **Vitest** (11 tests unitarios de lógica, temas e integridad DOM) y workflows CI/Release en GitHub Actions.

---

## [2.2.0] - 2026-10-27

### 🚀 Nuevas Características (Added)
- **Experiencia de Video & Modo Cine Profesional (Cinema Mode Pro)**:
  - **Selector Inteligente de Audio en Modo Cine**:
    - `[🔊 AUDIO VIDEO]`: Permite escuchar el sonido original del videoclip de YouTube, pausando automáticamente Spotify / música de fondo para evitar ecos o cacofonías desincronizadas. Al cerrar el cine, reanuda la música de fondo.
    - `[🎵 SPOTIFY]`: Silencia el reproductor de YouTube y mantiene el audio de Spotify sincronizado.
  - **Ajuste Fino de Desfase de Video (`⏪ -2s` / `⏩ +2s`)**: Permite compensar las introducciones habladas o créditos iniciales de los videoclips oficiales.
  - **Botón `🌐 YOUTUBE ↗`**: Abre directamente el video en el navegador predeterminado para ver en 4K o cuando el video tiene bloqueos de inserción de discográficas (VEVO/Sony/UMG).
  - **Modo Pantalla Completa (`⛶`)**: Expansión a pantalla completa pulsando el botón o la tecla `[F]`.
  - **Resolución de Bloqueos de Embed de YouTube**: Migración de `youtube-nocookie.com` a `www.youtube.com/embed` con headers alineados para eliminar errores de reproducción y bloqueos de origen cruzado.
  - **Ahorro de GPU en Segundo Plano**: Al abrir el Modo Cine, se suspende el video ambiental difuminado para no forzar la decodificación simultánea de dos videos.
  - **Detección Instantánea de Pistas de YouTube**: Extracción directa de ID de video desde pistas reproducidas en YouTube Music sin necesidad de scraping de búsqueda.
- **Soporte Nativo de Mandos de Juegos Retro (Gamepad API)**:
  - Control de reproducción total desde cualquier gamepad o arcade stick USB / Bluetooth (Xbox, PlayStation DualShock/DualSense, SNES retro controller, Nintendo Switch Pro).
  - Mapeo ergonómico:
    - `[A / ✕]`: Play / Pausa.
    - `[B / ◯]`: Salir de Modo Cine o alternar panel de letras.
    - `[X / ▢]`: Cambiar modo de visualizador en Canvas (Barras ⇄ Onda Retro ⇄ Puntos Neón).
    - `[Y / △]`: Alternar Video Oficial en Modo Cine.
    - `[LB / L1]` y `[RB / R1]`: Pista anterior y siguiente.
    - `[D-Pad ↑ / ↓]`: Control de volumen maestro del sistema.
    - `[D-Pad ← / →]`: Rebobinar / Avanzar 10 segundos.
    - `[Select / Share]`: Alternar visibilidad del Companion flotante.
    - `[Start / Menu]`: Abrir pestaña de Ajustes.
  - **Arcade Toast HUD**: Notificaciones retro en pantalla estilo recreativa de los 90s al conectar un mando o pulsar botones.
- **Configuración Avanzada de Pantalla Retro CRT**:
  - Nuevo panel en Ajustes para personalizar la experiencia analógica visual:
    - **CRT Scanlines ON/OFF**: Alternar líneas de escaneo horizontales.
    - **Curvatura Trinitron**: Efecto de pantalla abombada vintage con viñeteado en las esquinas.
    - **Micro-Parpadeo de Fósforo (Flicker)**: Simulación electromagnética de tubos de rayos catódicos.

### ⚡ Rendimiento & Optimización Crítica (Performance & Fixed)
- **Eliminación Total de Sobrecarga de CPU por Polling de Volumen**:
  - Se eliminó la ejecución de `execFile('powershell.exe')` cada 2 segundos y la recompilación continua en runtime de C# (`Add-Type`).
  - La interfaz de Windows CoreAudio COM (`IAudioEndpointVolume`) ahora se compila una sola vez al inicio dentro del daemon persistente de `media_manager.ps1`.
  - Las consultas y ajustes de volumen ahora se resuelven en ~1ms a través de pipes IPC `stdin/stdout` sin generar ningún subproceso nuevo en el sistema operativo (reducción de 10-18% a prácticamente 0% de uso de CPU).
- **Persistencia Asíncrona No Bloqueante en `LyricsService`**:
  - Migración de `fs.writeFileSync` síncrono a `fs.promises.writeFile` con temporizador de debounce (1.2s), eliminando micro-congelamientos (*stutters*) en el renderizado y en las animaciones del companion al almacenar letras nuevas en disco.

## [2.1.0] - 2026-09-18

### 🚀 Nuevas Características (Added)
- **Arquitectura Multi-Proveedor Desacoplada (`MusicManager`)**:
  - PixelVibe ya no es dependiente exclusivamente de Spotify. Ahora admite múltiples fuentes de música: **Spotify Connect**, **YouTube / YouTube Music**, **Deezer** y **Windows SMTC Global (Sistema)**.
  - **Modo Automático Inteligente (`auto`)**: Detecta automáticamente si suena música en Spotify, YouTube o navegadores (Chrome, Edge, Brave, Firefox) y cambia la fuente en tiempo real.
  - **Selector Rápido de Fuentes**: Barra de alternancia de fuente en cabecera (`⚡ AUTO`, `🟢 SPOTIFY`, `🔴 YOUTUBE`, `🟣 DEEZER`, `🌐 GLOBAL`) e indicador dinámico del servicio en reproducción.
  - **Búsqueda Multi-Servicio Universal**: Pestaña de búsqueda con filtros por plataforma (`[TODOS]`, `[SPOTIFY]`, `[DEEZER]`, `[YOUTUBE]`). Ya no bloquea las búsquedas si el usuario no tiene una cuenta de Spotify conectada.
  - **Pantalla de Bienvenida Retro con Animación de Carga & 3 Cuadros Gigantes de Selección**:
    - **Animación de Inicio (Boot Phase)**: Barra de carga 8-bit que recorre de 0% a 100% con mensajes de diagnóstico retro (`Windows SMTC`, `Puentes YouTube & Deezer`, `Spotify PKCE`) y botón para saltar la intro.
    - **3 Cuadros de Servicios en Grande**:
      - **Spotify Connect**: Logo SVG oficial verde, badge de estado dinámico en vivo (`CONECTADO` / `DESCONECTADO`), botón directo para vincular con PKCE y guía explicativa paso a paso.
      - **YouTube & YouTube Music**: Logo SVG oficial rojo, detección automática universal sin requerir inicio de sesión desde cualquier navegador o app de Windows.
      - **Deezer Music**: Logo SVG oficial morado, acceso libre al catálogo global y reproducción de previews de audio en vivo con ecualizador.
    - **Modo Automático y Recordar Preferencia**: Botón de detección automática universal, checkbox con persistencia en `localStorage` para no volver a mostrar al inicio, y botón `ENTRAR AL REPRODUCTOR ▶`.
    - **Acceso Permanente desde Titlebar**: Botón `🎵 SERVICIOS` en la barra superior y tecla `Escape` para reabrir las opciones y cambiar de servicio en cualquier momento.
  - **Reproductor de Previews de Audio HTML5**: Capacidad de escuchar previews de 30 segundos de canciones de Deezer directamente dentro de PixelVibe con animación y ecualizador en vivo.
  - **Apertura Directa de YouTube**: Botón de apertura rápida de canciones y vídeos de YouTube, activando de inmediato la detección del reproductor a través de SMTC.
  - **Control Multimedia Universal en Windows**: El teclado multimedia, barra de progreso y botones de reproducción ahora controlan cualquier reproductor detectado en Windows (navegadores web, reproductores de escritorio, VLC, Deezer, etc.).

### 🛠️ Correcciones y Mejoras (Fixed & Changed)
- **Corrección Crítica en Detección y Eventos de YouTube en `MusicManager`**:
  - Se corrigió un bug donde al seleccionar el modo `youtube` o `deezer` como fuente activa, el gestor ignoraba las notificaciones de cambio de pista (`track-changed`) provenientes de Windows SMTC, dejando la app en silencio visual.
  - Ahora `setActiveMode`, `getCurrentTrack` y `checkPlayback` enrutan adecuadamente los modos `youtube` y `deezer` al subsistema SMTC y actualizan la fuente resuelta.
- **Extracción de Carátulas (Thumbnails) de YouTube Music en SMTC**:
  - Se resolvió un fallo en `scripts/media_manager.ps1` donde el flujo COM `IRandomAccessStream` no exponía la propiedad `.Size`, provocando que las carátulas de canciones de YouTube Music y navegadores llegaran vacías. Se implementó la invocación reflectiva de `AsStream()` de `System.IO.WindowsRuntimeStreamExtensions`, extrayendo la carátula JPEG original en base64 de alta resolución.
- **Identificación de la Aplicación YouTube Music Desktop**:
  - `media_manager.ps1` ahora reconoce el `appId` `com.github.th-ch.youtube-music` asignando el nombre `YouTube Music` y propagando el `source: 'youtube'` al frontend para desplegar el ícono rojo `🔴 YOUTUBE` en vez de `🌐 SISTEMA`.
- **Mejora en Búsqueda de Letras con Múltiples Artistas**:
  - Soporte de separación de colaboraciones con conectores en español e inglés (`" y "`, `" and "`, `" with "`, `" x "`) en `LyricsService`, permitiendo que canciones como `"Tiffany"` de `"Eladio Carrion y Peso Pluma"` encuentren sus letras de inmediato en LRCLIB.
- **Robustez del Buscador de YouTube (`YouTubeService`)**:
  - Se añadió la bandera `s` (`dotAll`) a la expresión regular de `ytInitialData` para evitar fallos con saltos de línea y se implementó un recorrido exhaustivo por todas las secciones `sectionListRenderer` para no perder resultados si el primer elemento es un anuncio o estante promocional.
- **Corrección de Content Security Policy (CSP)**:
  - Se extendieron los encabezados CSP tanto en el proceso principal (`main.ts`) como en el renderer (`index.html`) para permitir carátulas y recursos de YouTube (`*.ytimg.com`, `*.googleusercontent.com`), Deezer (`*.dzcdn.net`, `api.deezer.com`), y streams de audio preview.
- **Optimización de Reconocimiento de Letras en YouTube & SMTC**:
  - Filtros de limpieza en `LyricsService` para remover sufijos comunes de vídeos (`[Official Music Video]`, `(Visualizer)`, `[Lyric Video]`, `| 4K`, etc.).
  - Algoritmo de división fallback `"Artista - Título"` para temas transmitidos desde navegadores donde el canal es el artista o el título incluye ambos metadatos.
- **Sincronización de Versión en Interfaz**: Actualización de etiquetas y pie de página de `v1.5` a `v2.0` / `v2.1`.

---

## [2.0.0] - 2026-08-26

### 🚀 Nuevas Características (Added)
- **Detección Nativa de Spotify Desktop (`Spotify.exe`)**: Verificación en tiempo real del proceso del sistema operativo para evitar aperturas no deseadas de pestañas en el navegador web cuando la aplicación nativa de Spotify se encuentra activa.
- **Auto-Despertador en Inicio en Frío (Cold Start Auto-Wake)**: Capacidad de despertar y reanudar la última canción escuchada en Spotify automáticamente al pulsar `▶ PLAY` o alternar pausa cuando no hay dispositivos activos.
- **Atajos Globales de Teclado (Media Keys)**: Registro a nivel de sistema operativo de las teclas multimedia `MediaPlayPause`, `MediaNextTrack` y `MediaPreviousTrack` para controlar la música desde cualquier juego o ventana.
- **Panel de Configuración de Spotify Client ID**: Nueva sección interactiva en la pestaña de Ajustes de la interfaz para introducir, guardar y restablecer un Client ID personalizado de Spotify Developer sin necesidad de editar archivos `.env` a mano.
- **Polling Adaptativo de Batería y CPU**: Reducción automática de la tasa de muestreo de la API de Spotify (de 1000ms a 2500ms) cuando la ventana principal se minimiza o se oculta al área de notificación (tray).

### 🛠️ Correcciones y Mejoras de Experiencia (Fixed & Changed)
- **Retención de Contexto de Playlist en Cola de Reproducción**: Se corrigió el error donde al seleccionar una canción intermedia en una lista de reproducción (ej. pista #12) se aislaba la pista y se borraba la cola. Ahora se transmite el `context_uri` y `offset.uri` para mantener la secuencia continua.
- **Ampliación de la Burbuja del Companion y Letras Largas**:
  - Aumento de las dimensiones de la ventana flotante del personaje a `220x180 px` y de la burbuja a `200px`.
  - Soporte de tipografía dinámica `.text-long` (7px/8px) y ampliación del búfer de corte de 140 a 200 caracteres para evitar recortes de texto en versos extensos.
- **Aislamiento de Clics vs Arrastre en el Companion**: Inclusión de `-webkit-app-region: no-drag` en el contenedor del personaje para garantizar que los clics para activar superpoderes y el modo *Rage/Supernova* respondan de forma instantánea en Windows.
- **Prevención de Trampas de Caché en Letras**: Corrección en `LyricsService` para no almacenar respuestas `null` permanentes en disco provocadas por micro-desconexiones temporales a internet.
- **Soporte Táctil Mejorado**: Integración de listeners `touchend` en la barra de progreso y deslizadores de volumen para evitar bloqueos de arrastre en pantallas touch.

### 🔒 Seguridad y Arquitectura (Security)
- **Mutex de Refresco de Tokens (OAuth Single-Flight)**: Implementación de `refreshPromise` compartida en `SpotifyAuth` para eliminar peticiones concurrentes duplicadas al momento de expiración de sesión.
- **Ejecución Segura de Subprocesos**: Migración de `exec` con interpolación de strings a `execFile` con argumentos separados para scripts PowerShell de volumen y batería.

---

## [1.5.0] - 2026-08-15

### 🚀 Nuevas Características (Added)
- **Héroes con Superpoderes en Pantalla**: Inclusión de 5 personajes icónicos en pixel-art con animaciones exclusivas:
  - 🥷 **Ninja Shinobi**: Clones Jutsu (*Kage Bunshin*) y shurikens.
  - 🦸 **Superman**: Visión térmica, capa ondeante y vuelo.
  - 🕷️ **Spider-Man**: Telarañas colgantes y giro acrobático invertido.
  - 🦾 **Cyborg DC**: Cañón de ondas sónicas y núcleo pulsante.
  - 🤖 **Iron Man**: Rayo Arc Unibeam en el pecho y propulsores de fuego en los pies.
- **Cuantizador de Color Dinámico (12-Bucket Color Engine)**: Algoritmo en Canvas que extrae la tonalidad predominante de la carátula del álbum en vivo y recolorea toda la interfaz y el teclado físico.
- **Efectos Atmosféricos en Fondo (Pixel Weather FX)**: Generador de lluvia digital, ascuas ardientes y estrellas synthwave en Canvas.
- **Buscador Universal Dual**: Búsqueda en tiempo real con integración a Spotify Web API y catálogo musical universal instantáneo.

---

## [1.0.0] - 2026-08-01

### 🚀 Lanzamiento Inicial (Initial Release)
- Reproductor de escritorio para Spotify con estética 8-Bit y visualizador CRT.
- Motor de letras sincronizadas palabra por palabra (*Karaoke Engine*) conectado a LRCLIB.
- Companion Ninja flotante básico con animaciones de baile y sueño.
- Ecualizador DSP nativo con visualizador de espectro en Canvas y presets clásicos (*Chiptune, Bass Boost, Synthwave*).
- Control dual de volumen (Spotify + Volumen Maestro del Sistema Operativo Windows).
- Autenticación segura mediante protocolo OAuth 2.0 PKCE y almacenamiento cifrado con Windows DPAPI (`safeStorage`).
