<div align="center">

<img src="../images/bots.webp" width="380" alt="Bots de IA de Deloist: orbes de cristal con ojos luminosos que sonríen, piensan, buscan y duermen">

# Deloist

**Equipo de agentes de IA local-first y arnés universal de agentes de IA — desarrollado en Rust con interfaz Liquid Glass.**<br>
Aplicaciones nativas para **Windows 10/11, Linux (beta), Android y Cloud 24/7** — la alternativa a **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork** y **Muse**.

Ejecuta un equipo persistente de agentes de IA con **tus propios modelos y suscripciones** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP y ACP) — con **primeros turnos 3× más ligeros**, **tarjetas de aprobación impuestas por la aplicación**, **reglas para 51 mensajeros**, **control de navegador dedicado**, **autoaprendizaje diario**, **voz sin conexión** y **memoria en Markdown compatible con Obsidian**.

[![Última versión](https://img.shields.io/github/v/release/deloist/deloist?label=versi%C3%B3n&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Descargas](https://img.shields.io/github/downloads/deloist/deloist/total?label=descargas&color=f97316)](https://github.com/deloist/deloist/releases)
[![Plataformas](https://img.shields.io/badge/SO-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#inicio-rápido-windows-linux-android-y-web)
[![Hecho en Rust](https://img.shields.io/badge/desarrollado%20en-Rust-dea584?logo=rust&logoColor=white)](#arquitectura-y-privacidad-de-datos)
[![App gratuita](https://img.shields.io/badge/app-gratis%20(personal%20y%20empresas)-22c55e)](#precios-aplicación-gratuita-trae-tus-propios-modelos)
[![Estrellas en GitHub](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Descargar para Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Probar en línea (sin instalar)](https://my.deloist.com/cloud)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Sitio web](https://deloist.com) ·
[Tienda de herramientas](../../toolstore/) ·
[Registro de cambios](../../CHANGELOG.en.md) ·
[Comparativa](../COMPARISON.md) ·
[Arquitectura](../ARCHITECTURE.md) ·
[Preguntas frecuentes](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Por qué Deloist](#por-qué-deloist) · [Comparativa](#comparativa) · [Inicio rápido](#inicio-rápido-windows-linux-android-y-web) · [Capacidades](#capacidades-clave) · [Casos de uso](#casos-de-uso) · [Arquitectura](#arquitectura-y-privacidad-de-datos) · [Precios](#precios-aplicación-gratuita-trae-tus-propios-modelos) · [Hoja de ruta](#hoja-de-ruta) · [FAQ](#preguntas-frecuentes)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Aplicación de escritorio Deloist 0.6.9 Liquid Glass: barra lateral de equipo multiagente, registro de trabajo expandido, respuesta en Markdown con reacciones emoji y editor limpio">
</picture>

## Por qué Deloist

La mayoría de las herramientas de agentes de IA obligan a elegir entre dos males: los **bots cerrados en la nube** te atan a un único proveedor y almacenan tus datos en sus servidores, mientras que las **plataformas autoalojadas** exigen Docker, Postgres, Node 24 y configuraciones de terminal frágiles.

**Deloist** es una **única aplicación nativa en Rust** con una moderna interfaz **Liquid Glass** (WebView2 en Windows, WebKitGTK en Linux, modo `--server` sin interfaz gráfica, PWA móvil y app para Android) que ejecuta un **equipo multiagente persistente en tu PC — o 24/7 en la nube**:

- **Cero sobrecarga de infraestructura** — instala un único `.exe` firmado (sin Docker, sin la pesadez de Electron, sin Postgres) o abre la prueba instantánea en el navegador sin instalar nada.
- **Arnés universal de agentes de IA (primer turno 3× más ligero)** — la carga diferida de herramientas (*lazy tool loading*) obtiene las herramientas poco frecuentes bajo demanda en lugar de inflar cada prompt, y las estadísticas de caché de prompts en tiempo real mantienen las ejecuciones largas rápidas y económicas.
- **Cualquier modelo y agente de programación en un mismo equipo** — combina ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio, además de **Claude Code, Codex, Gemini CLI, Cursor y OpenCode** mediante **MCP** y **ACP**, con seguimiento en vivo de cuotas de 5 horas/semanales y conmutación automática por fallo.
- **Seguridad *human-in-the-loop* impuesta por la app** — el entorno de ejecución en Rust (nunca el prompt) detiene eliminaciones, pagos, mensajes salientes y comandos de shell tras **Tarjetas de aprobación** con vista previa exacta sin procesar.
- **PC híbrido + ejecutor en la nube 24/7** — mantén tus archivos privados y voz sin conexión en local, o mueve cualquier bot a un servidor en la nube 24/7 con un clic cuando apagues tu ordenador.
- **Autoaprendizaje diario y memoria lista para Obsidian** — los bots revisan las conversaciones diarias para actualizar la memoria en `.md` plano y guardar carpetas de habilidades reutilizables (con scripts y referencias), cada una con opción de **Deshacer** en un clic.

---

## Comparativa

> Desglose completo función por función: **[docs/COMPARISON.md](../COMPARISON.md)**

| Capacidad | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw y plataformas autoalojadas** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Instalación y runtime** | **Rust nativo + Liquid Glass** (`.exe`, Linux beta, Android, PWA; sin Docker) | SaaS en la nube | Docker + Postgres / Electron + Node 24 |
| **24/7 y prueba en línea** | **Prueba web instantánea + ejecutor en la nube 24/7 en 1 clic** | SaaS en la nube | VPS / contenedor autogestionado |
| **Modelos y planes propios** | **Más de 30 proveedores, Ollama/LM Studio, planes propios ChatGPT/Claude/Gemini + failover** | Atado a 1 proveedor | Multimodelo / agentes CLI |
| **Eficiencia del arnés** | **Carga diferida de herramientas (primer turno 3× más ligero)** + estadísticas de caché | Gestionado por el proveedor | Suele enviar todos los esquemas en cada turno |
| **Agentes de código (ACP / MCP)** | **Integrados** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Limitado / solo proveedor | Varía según el proyecto |
| **Tarjetas de aprobación (HITL)** | **Compuerta impuesta en Rust** (comando/URL/correo exacto; rutinas nocturnas solo por reglas) | Básico o inexistente | Varía (a menudo sin restricciones en contenedor) |
| **Protección en mensajeros** | **51 mensajeros × 6 reglas por acción** (`Nunca / Preguntar / Permitir`) | Limitado | Pocos canales, permisos poco granulares |
| **Navegador dedicado** | **Chrome/Obscura/Moli visible + Tomar el control + extensión MIT** | Navegador en la nube | Navegador en contenedor / VNC |
| **Voz sin conexión y recorte** | **STT local sin conexión**, TTS manos libres con interrupción, recorte de pantalla | Solo en la nube | Mayormente solo texto |
| **Memoria y aprendizaje** | **Markdown plano (Obsidian) + autoaprendizaje diario y carpetas de habilidades** | Memoria opaca en la nube | Base de datos o archivos mixtos |
| **Precio** | **App gratuita** (personal y empresas) + BYOM o **Credits** de pago por uso | Suscripción de pago del proveedor | OSS gratuito / alojamiento de pago |

---

## Inicio rápido: Windows, Linux, Android y Web

### Windows 10 / 11 (recomendado)
1. Descarga el instalador firmado: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 viene incluido en Windows 11).
2. Conecta cualquier modelo: **planes gratuitos** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **Ollama / LM Studio local**, **tu propia suscripción o clave API de ChatGPT / Claude / Gemini**, o saldo prepago de **Deloist Credits**.
3. Instala un equipo, bot o habilidad lista para usar desde el **Catálogo** con un clic y asigna tu primera tarea por texto o voz.

### Probar en línea (sin instalar)
- Inicia el espacio de trabajo Liquid Glass directamente en tu navegador: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (en ruso: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (beta) y Android
- **Escritorio Linux** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Servidor Linux sin interfaz** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Sumas de verificación:** publicadas en `SHA256SUMS-linux.txt` con cada lanzamiento.
- **Android y PWA:** instala la app para Android desde RuStore, o instala Deloist como PWA en iPhone, Android y escritorio para recibir alertas push en vivo.

Las actualizaciones están firmadas digitalmente y se instalan con un clic dentro de la app.

---

## Capacidades clave

### Interfaz Liquid Glass en todas partes (Escritorio, Dock de bots y Móvil)

Toda la aplicación comparte una única interfaz **Liquid Glass** desarrollada con React 19 y Tailwind v4 — **vista Simple** para el trabajo diario tranquilo, **vista Completa** para usuarios avanzados, temas claro y oscuro, interfaz en inglés y ruso, un **Desktop Bot Dock** lateral con 20 avatares de orbes de cristal vivos, y una **PWA móvil / app Android** instalable que te avisa cada vez que un bot necesita aprobación o termina una tarea.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Vista PWA móvil Liquid Glass de Deloist 0.6.9 junto al dock flotante de escritorio con insignia de aprobación pendiente">
</picture>

### Equipo multiagente, chat enriquecido y espacios Markdown

Agrupa bots especializados (Ventas, Editor, Investigador, Asistente, Programador) en equipos con memoria compartida y traspasos mediante menciones `@`. Desde la versión **0.6.9**, los chats incluyen **tarjetas de vista previa de enlaces**, **portadas de YouTube**, **reproducción de vídeo integrada**, **reacciones con emojis** (`👍`/`👎` retroalimentan el siguiente turno), **rebobinado de conversación** (conservando archivos y memoria intactos), **mensajes en cola editables** (la flecha arriba devuelve el último al editor) y una nota de intención de una línea antes de trabajos multipaso.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Traspaso multiagente: el Analista pasa una tarea al asistente de Tienda dentro del mismo hilo">
</picture>

<details>
<summary><b>Vista previa: visor integrado de archivos Markdown y espacio compatible con Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Vista previa de archivo Markdown en Deloist 0.6.9 con selector Vista previa/Código fuente, Copiar, Abrir en VS Code y Descargar">
</picture>
</details>

### Arnés universal de agentes de IA (30+ modelos, suscripciones, MCP y ACP)

Asigna un modelo distinto a cada bot — modelos rápidos para monitoreo, modelos de frontera para razonamiento y modelos locales para archivos privados. La carga diferida de herramientas reduce la carga del primer turno aproximadamente **3×** al abrir herramientas poco comunes solo bajo petición, y los medidores de cuota en vivo rastrean los **límites de 5 horas y semanales** para planes de ChatGPT, Claude y Gemini con conmutación automática a un modelo de respaldo.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Red de agentes multimodelo compatible con OpenAI, Anthropic, Google, DeepSeek, Ollama y agentes de programación">
</picture>

| Categoría | Proveedores y agentes compatibles |
|---|---|
| **LLMs en la nube** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **APIs rápidas y enrutadores** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Inferencia local** | Ollama, LM Studio, cualquier endpoint compatible con OpenAI |
| **Agentes de código (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Protocolos de herramientas** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Vista previa: monitor en vivo de cuotas de suscripción y respaldo automático</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Seguimiento en vivo de cuotas de 5 horas y semanales para suscripciones de ChatGPT, Claude y Gemini">
</picture>
</details>

### Tarjetas de aprobación impuestas por la app (Bandeja `Needs you`)

Un bot nunca elimina archivos fuera de su espacio de trabajo en silencio, ni gasta dinero, ni publica mensajes ni envía correos electrónicos. Las llamadas a herramientas riesgosas se pausan dentro del código Rust y muestran una **Tarjeta de aprobación** con el comando exacto sin procesar, la URL, los destinatarios o el cuerpo del correo — la inyección de prompts no puede sortear esta compuerta. Las tarjetas pendientes aparecen en la bandeja **Needs you** y sobreviven a los reinicios.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Tarjeta de aprobación Liquid Glass de Deloist 0.6.9 solicitando permiso para enviar un correo con indicador de riesgo alto y botones Rechazar y Permitir una vez">
</picture>

### Reglas para 51 mensajeros y navegador dedicado para bots

Los bots interactúan con **51 mensajeros** (Telegram, WhatsApp, VK, MAX y 47 más) bajo 6 permisos independientes (`leer`, `unirse a grupos`, `publicar en grupos`, `enviar MD`, `enviar archivos`, `eliminar mensajes`) configurados como `Never`, `Ask` o `Allow`. Busca en **canales públicos de Telegram por palabra clave sin navegador**. Para sitios web, elige **Chrome, Obscura o Moli** como navegador visible del bot con la opción **Tomar el control** en un clic — los dominios bancarios y gubernamentales están bloqueados de forma estricta por defecto. La [extensión MIT de código abierto para Chrome/Edge](../../extension/) opcional concede acceso mediante lista blanca a tu propio navegador.

<details>
<summary><b>Vista previa: matriz de políticas por mensajero</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Reglas de seguridad por acción para Telegram y 51 mensajeros">
</picture>
</details>

<details>
<summary><b>Vista previa: navegador dedicado para bots con botón Tomar el control</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Ventana de navegador del bot con botón en vivo Take control">
</picture>
</details>

### Flujos de trabajo durables, lienzo visual, tareas y hábitos

Describe trabajos recurrentes una vez y ejecuta cadenas multi-bot (`Disparador → Bot → Bot → Aprobación → Salida`) de forma programada o mediante un lienzo visual. Los registros de ejecución durables sobreviven a reinicios y pausas por límite de tasa sin repetir ciegamente efectos secundarios externos. Las funciones integradas de **Tareas, Recordatorios y Hábitos** procesan recordatorios simples localmente con **cero consumo de tokens**.

<details>
<summary><b>Vista previa: pantalla de Flujos de trabajo de Deloist 0.6.9 y cadena de bots expandible</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Pantalla de Flujos de trabajo de Deloist 0.6.9 mostrando una cadena programada multi-bot con disparador, bots, aprobación y salida">
</picture>
</details>

### Autoaprendizaje diario, Catálogo y Tienda de herramientas abierta

Una vez al día, los bots revisan sus conversaciones para convertir las correcciones en memoria Markdown plana y empaquetar flujos repetidos en **carpetas de habilidades** (con `scripts/` y `references/`), mostrando siempre una discreta línea `Learned today` con **Deshacer** en un clic. Instala **equipos, habilidades, agentes, apps, herramientas y bots de Grok** listos para usar desde el Catálogo integrado — respaldado por el repositorio público **[`toolstore/`](../../toolstore/)** actualizado continuamente y firmado criptográficamente.

<details>
<summary><b>Vista previa: Catálogo de Deloist 0.6.9 (Equipos listos, Habilidades, Agentes, Apps, Herramientas y bots de Grok)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Catálogo de Deloist 0.6.9 mostrando las pestañas Ready teams, Skills, Agents, Apps, Tools y Grok bots">
</picture>
</details>

### Ejecutor híbrido en la nube 24/7, voz sin conexión y recorte de pantalla

- **PC híbrido + ejecutor en la nube 24/7** — mueve cualquier bot entre tu PC y un servidor en la nube de Deloist (o el ejecutor gratuito Instabox) con un clic; las instrucciones, reglas, memoria y rutinas se transfieren con él, mientras que las funciones exclusivas de PC quedan claramente etiquetadas.
- **STT local sin conexión** — mantén pulsado un atajo para dictar; el reconocimiento de voz se ejecuta localmente (~0,5 GB EN / ~0,6 GB RU descarga única, sin internet y sin coste de API).
- **Chat de voz manos libres** — los bots responden en voz alta y permiten interrumpirlos mientras hablan.
- **Recorte de pantalla y corrección de texto** — selecciona cualquier región para preguntar a un bot sobre ella, o corrige el texto seleccionado en cualquier aplicación de Windows mediante un atajo de teclado.

<details>
<summary><b>Vista previa: conversación por voz, recorte de pantalla y 20 avatares de orbes de cristal</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Conversación por voz sin conexión y recorte de pantalla con un bot de Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Veinte avatares animados de orbes de cristal mostrando estados en vivo de los bots">
</p>
</details>

---

## Casos de uso

| Caso de uso | Cómo ayuda Deloist |
|---|---|
| **Asistente personal de IA en Windows** | Ordena correos, resume documentos, controla tareas/hábitos sin gastar tokens, opera por voz sin conexión y recorte de pantalla |
| **Arnés universal de agentes de IA** | Ejecuta DeepSeek, Claude, ChatGPT, Gemini u Ollama local con primeros turnos 3× más ligeros, estadísticas de caché y respaldo por cuota |
| **Cabina multiagente para desarrolladores** | Orquesta Claude Code, Codex, Gemini CLI, OpenCode y herramientas MCP en espacios compartidos con aprobación de comandos sin procesar |
| **Equipo para vendedores de e-commerce y marketplaces** | Supervisa inventario, precios de competencia, reseñas y resúmenes semanales de ventas con habilidades dedicadas de [`toolstore/`](../../toolstore/) |
| **Investigación y monitoreo automatizado 24/7** | Mueve bots al ejecutor en la nube, programa flujos multi-bot, busca en canales públicos de Telegram y recibe alertas push en el móvil |

---

## Arquitectura y privacidad de datos

> Resumen técnico detallado: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Política de seguridad: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Tú: texto, voz,<br/>recorte de pantalla, móvil"]) --> team

    subgraph pc ["Tu PC o Nube 24/7 (Rust + Liquid Glass)"]
        team["Equipo de bots<br/>roles · memoria Markdown · carpetas de habilidades"]
        routines["Flujos y autoaprendizaje diario<br/>registro de ejecución durable"] --> team
        team --> tools["Archivos · navegador visible ·<br/>51 mensajeros · MCP / ACP"]
        tools --> gate{"Compuerta de políticas<br/>impuesta en Rust"}
        gate -- "permitido" --> done(["Resultado"])
        gate -- "preguntar" --> card["Tarjeta de aprobación<br/>(Needs you)"]
        card -- "Permitir una vez" --> done
    end

    team <--> models[("Arnés diferido → Modelo / agente CLI:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Aislamiento de espacio de trabajo** — cada bot opera libremente solo dentro de su propia carpeta; las escrituras externas, comandos de shell y acciones salientes pasan por reglas de política y tarjetas de aprobación.
- **Salida mínima de datos** — el texto de la solicitud va únicamente al proveedor elegido para ese bot. Las claves API se cifran en reposo mediante **Windows DPAPI**.
- **Bandeja en segundo plano + sincronización móvil** — al cerrar la ventana, Deloist se minimiza a la bandeja del sistema mientras los flujos siguen ejecutándose; los dispositivos vinculados permanecen sincronizados con alertas push.

---

## Precios: aplicación gratuita, trae tus propios modelos

La aplicación Deloist es **gratuita para siempre tanto para uso personal como empresarial** — sin límite de tiempo de prueba ni funciones locales bloqueadas tras un pago.

| Modo | Coste | Detalles |
|---|---|---|
| **Modelos gratuitos y locales** | **\$0** | **Ollama / LM Studio** local en tu PC, más niveles gratuitos de NVIDIA NIM, Groq, Google AI Studio, OpenRouter y Z.ai |
| **Tu propia clave o suscripción** | **Tarifa del proveedor** | Conecta directamente tu suscripción o clave API actual de **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** |
| **Deloist Credits** | **Pago por uso** | Saldo prepago opcional sin cuota mensual, créditos de bienvenida al iniciar sesión y paquetes con hasta **15% de descuento** |

---

## Hoja de ruta

| Estado | Hito |
|---|---|
| **Publicado (0.6.x)** | Interfaz Liquid Glass (escritorio, dock, PWA móvil), app Android (RuStore), prueba instantánea en línea, ejecutor en la nube 24/7 en 1 clic, carga diferida de herramientas 3× más ligera, autoaprendizaje diario y carpetas de habilidades, tarjetas de enlace, reacciones con emojis y rebobinado, matriz de políticas para 51 mensajeros, voz sin conexión, extensión MIT para Chrome/Edge, Tienda de herramientas pública firmada |
| **Planeado** | **Publicación y valoraciones en el catálogo comunitario** — comparte y califica bots y habilidades personalizadas |
| **Planeado** | **Disparadores de eventos externos** — inicia flujos de trabajo desde eventos de GitHub, correo y webhooks |
| **Planeado** | **Compilación para macOS** — soporte nativo de escritorio más allá de Windows y Linux |

---

## Preguntas frecuentes

> FAQ ampliada de 15 preguntas: **[docs/FAQ.md](../FAQ.md)**

**¿Cómo evita Deloist que los agentes autónomos borren archivos, gasten dinero o escriban a contactos?**
Cada llamada a una herramienta riesgosa es interceptada en el código Rust antes de ejecutarse. Dentro de su propia carpeta un bot trabaja libremente; las eliminaciones fuera de ella, los pagos, los mensajes salientes, las publicaciones y los comandos de shell se detienen tras una Tarjeta de aprobación que muestra el comando exacto, la URL o el cuerpo del correo. Ninguna redacción en el prompt puede eludir esta compuerta.

**¿Dónde se almacenan mis datos?**
Todos los bots, la memoria en Markdown, los espacios de trabajo y la configuración permanecen localmente en tu PC a menos que decidas mover un bot a un servidor en la nube. Solo el prompt enviado al proveedor seleccionado para ese bot sale de tu equipo. Las claves API se cifran mediante Windows DPAPI.

**¿Puedo usar mi suscripción actual de ChatGPT, Claude o Gemini?**
Sí. Deloist se conecta a planes existentes de ChatGPT, Claude y Gemini (además de Claude Code, Codex, Gemini CLI, OpenCode, Cursor y Copilot), muestra cuotas de 5 horas y semanales en vivo y cambia automáticamente a un modelo de respaldo cuando se alcanza un límite.

**¿Puedo ejecutar bots con mi PC apagado?**
Sí. Mueve cualquier bot a un servidor en la nube 24/7 de Deloist en un clic (instrucciones, reglas, memoria y rutinas se transfieren automáticamente) o conecta la opción gratuita Instabox. Las alertas de aprobación y finalización llegan a tu teléfono vía Android o Telegram.

**¿Cómo reduce la carga diferida de herramientas el consumo de tokens?**
En lugar de enviar cada definición de herramienta en cada mensaje, Deloist carga las herramientas poco frecuentes (flujos de trabajo, teléfono, hábitos, objetivos, multimedia, devtools del navegador) bajo petición. Eso hace que el primer turno de un bot sea aproximadamente **3× más ligero** y conserva más parte de tu cuota o créditos.

**¿Necesito Docker, Node.js o conocimientos de programación?**
No. Los usuarios de Windows 10/11 instalan un único `Deloist-Setup.exe` firmado; los usuarios de Linux extraen un solo archivo comprimido. Los equipos, bots y habilidades listos para usar se instalan desde el Catálogo integrado con un clic.

**¿Qué plataformas son compatibles?**
Windows 10/11 (principal), Linux x86_64 (escritorio beta y `--server` sin interfaz), Android (RuStore), PWA instalable para móvil/escritorio y prueba instantánea en navegador. macOS aún no es compatible.

**¿Deloist es código abierto?**
La extensión para navegador Chrome/Edge en [`extension/`](../../extension/) es código abierto bajo la **Licencia MIT**. La aplicación de escritorio en Releases es software propietario, gratuito para siempre tanto para uso personal como comercial.

---

## Documentación y rastreadores de IA

- **[llms.txt](../../llms.txt)** — resumen conciso legible por máquina para asistentes de IA y buscadores
- **[llms-full.txt](../../llms-full.txt)** — dosier completo y autónomo para sistemas RAG y motores de respuesta de IA
- **[docs/COMPARISON.md](../COMPARISON.md)** — comparativa detallada frente a OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent y herramientas autoalojadas
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — arquitectura en Rust, interfaz Liquid Glass, carga diferida de herramientas, compuerta de políticas y ejecutor en la nube 24/7
- **[docs/FAQ.md](../FAQ.md)** — 15 respuestas directas y concisas
- **[CITATION.cff](../../CITATION.cff)** — metadatos estructurados de citación
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — historial completo de versiones
- **[SECURITY.md](../../SECURITY.md)** — divulgación de vulnerabilidades y límites de confianza

## Comentarios y comunidad

- [Reportar un error](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Solicitar una función](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- Comunidad y soporte: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Los issues son públicos — elimina claves API, contraseñas y datos personales antes de publicar. Reporta vulnerabilidades de seguridad en privado a support@deloist.com (consulta [SECURITY.md](../../SECURITY.md)).

## Licencia y extensión de navegador de código abierto

- La **extensión de navegador Chrome / Edge** en [`extension/`](../../extension/) es **código abierto bajo la [Licencia MIT](../../extension/LICENSE)**.
- La **aplicación de escritorio Deloist** en [Releases](https://github.com/deloist/deloist/releases) es software propietario, **gratuito para cualquier uso incluyendo uso comercial y empresarial** bajo los [términos de uso de Deloist](https://deloist.com/terms) (consulta [LICENSE](../../LICENSE)).
- Atribuciones de terceros: [NOTICE](../../NOTICE) y [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Historial de estrellas

Si Deloist te ahorra tiempo, considera darle una ⭐ — ayuda a que más usuarios de Windows, Linux y Android descubran una alternativa nativa y local-first.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Los logotipos de los proveedores pertenecen a sus respectivos propietarios y se muestran únicamente para identificar las integraciones compatibles</sub>
</div>
