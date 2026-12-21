<div align="center">

<img src="../images/bots.webp" width="380" alt="AI boti Deloist: skleněné koule se zářícíma očima, které se usmívají, přemýšlejí, hledají a spí">

# Deloist

**Local-first tým AI agentů a univerzální harness pro AI agenty — postavený v Rustu s rozhraním Liquid Glass.**<br>
Nativní aplikace pro **Windows 10/11, Linux (beta), Android a Cloud 24/7** — alternativa k **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork** a **Muse**.

Provozujte trvalý tým AI agentů na **svých vlastních modelech a předplatných** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP a ACP) — s **3× lehčími prvními tahy**, **schvalovacími kartami vynucenými aplikací**, **51 pravidly pro messengery**, **vyhrazeným ovládáním prohlížeče**, **každodenním samoučením**, **offline hlasem** a **Markdown pamětí kompatibilní s Obsidianem**.

[![Nejnovější vydání](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Stažení](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![Platformy](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#rychlý-start-windows-linux-android-a-web)
[![Vytvořeno v Rustu](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#architektura-a-soukromí-dat)
[![Aplikace zdarma](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#ceník-bezplatná-aplikace-vlastní-modely)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Stáhnout pro Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Vyzkoušet online (bez instalace)](https://my.deloist.com/cloud)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Web](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[Seznam změn](../../CHANGELOG.en.md) ·
[Srovnání](../COMPARISON.md) ·
[Architektura](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Proč Deloist](#proč-deloist) · [Srovnání](#srovnání) · [Rychlý start](#rychlý-start-windows-linux-android-a-web) · [Funkce](#klíčové-funkce) · [Využití](#případy-použití) · [Architektura](#architektura-a-soukromí-dat) · [Ceník](#ceník-bezplatná-aplikace-vlastní-modely) · [Plán rozvoje](#plán-rozvoje) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Desktopová aplikace Deloist 0.6.9 Liquid Glass: postranní panel týmu více agentů, rozbalený pracovní protokol, Markdown odpověď s emoji reakcemi a přehledné pole pro zadávání">
</picture>

## Proč Deloist

Většina nástrojů pro AI agenty vás nutí ke špatnému kompromisu: **uzavření cloudoví boti** vás připoutají k jednomu dodavateli a drží vaše data na svých serverech, zatímco **self-hosted platformy** vyžadují Docker, Postgres, Node 24 a křehké konfigurace v terminálu.

**Deloist** je **jediná nativní aplikace v Rustu** s moderním rozhraním **Liquid Glass UI** (WebView2 na Windows, WebKitGTK na Linuxu, headless `--server`, mobilní PWA a aplikace pro Android), která provozuje **trvalý tým více agentů na vašem PC — nebo 24/7 v cloudu**:

- **Nulová režie infrastruktury** — nainstalujte jediný podepsaný `.exe` (žádný Docker, žádný těžkopádný Electron, žádný Postgres) nebo rovnou otevřete okamžitou zkoušku v prohlížeči bez jakékoli instalace.
- **Univerzální harness pro AI agenty (3× lehčí první tah)** — líné načítání nástrojů (lazy tool loading) stahuje vzácné nástroje až na vyžádání, místo aby nafukovalo každý prompt, a živé statistiky mezipaměti promptů udržují dlouhé běhy rychlé a cenově dostupné.
- **Jakýkoli model a programovací agent v jednom týmu** — kombinujte ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio spolu s **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** přes **MCP** a **ACP** se živým sledováním 5hodinových/týdenních kvót a automatickým přepnutím při výpadku.
- **Bezpečnost human-in-the-loop vynucená aplikací** — běhové prostředí Rustu (nikdy samotný prompt) pozastaví mazání, platby, odchozí zprávy a příkazy shellu za **schvalovacími kartami** s přesným náhledem surových dat.
- **Hybridní PC + 24/7 Cloud Runner** — ponechte soukromé soubory a offline hlas lokálně, nebo jedním kliknutím přesuňte libovolného bota na nepřetržitý cloudový server, když je váš počítač vypnutý.
- **Každodenní samoučení a paměť připravená pro Obsidian** — boti denně vyhodnocují konverzace, aktualizují prostou `.md` paměť a ukládají znovupoužitelné složky dovedností (se skripty a referencemi), přičemž každou změnu lze jedním kliknutím **vrátit zpět**.

---

## Srovnání

> Kompletní srovnání funkce po funkci: **[docs/COMPARISON.md](../COMPARISON.md)**

| Funkce | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw a self-hosted platformy** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Instalace a běhové prostředí** | **Nativní Rust + Liquid Glass** (`.exe`, Linux beta, Android, PWA; bez Dockeru) | Cloud SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 a online zkouška** | **Okamžitý webový test + 1-klik 24/7 Cloud Runner** | Cloud SaaS | Vlastní spravovaný VPS / kontejner |
| **Modely a vlastní tarify** | **30+ poskytovatelů, Ollama/LM Studio, vlastní tarify ChatGPT/Claude/Gemini + failover** | Závislost na 1 dodavateli | Více modelů / CLI agenti |
| **Efektivita harnessu** | **Lazy tool loading (3× lehčí první tah)** + statistiky cache hit | Spravováno dodavatelem | Často posílá všechna schémata v každém tahu |
| **Programovací agenti (ACP / MCP)** | **Vestavěno** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Omezeno / jen jeden dodavatel | Liší se podle projektu |
| **Schvalovací karty (HITL)** | **Brána vynucená v Rustu** (přesný příkaz/URL/e-mail; noční rutiny jen podle pravidel) | Základní nebo žádné | Různé (v kontejneru často neomezené) |
| **Ochrana messengerů** | **51 messengerů × 6 pravidel na akci** (`Nikdy / Ptát se / Povolit`) | Omezeno | Málo kanálů, hrubá oprávnění |
| **Vyhrazený prohlížeč** | **Viditelný Chrome/Obscura/Moli + Převzít ovládání + rozšíření MIT** | Cloudový prohlížeč | Prohlížeč v kontejneru / VNC |
| **Offline hlas a výstřižek** | **Lokální offline STT**, hands-free TTS + přerušení, výstřižek obrazovky | Pouze v cloudu | Většinou jen text |
| **Paměť a učení** | **Prostý Markdown (Obsidian) + denní samoučení a složky dovedností** | Neprůhledná cloudová paměť | Databáze nebo smíšené soubory |
| **Cena** | **Bezplatná aplikace** (osobní i firemní) + BYOM nebo **Credits** dle spotřeby | Placené předplatné dodavatele | Zdarma OSS / placený hosting |

---

## Rychlý start (Windows, Linux, Android a Web)

### Windows 10 / 11 (doporučeno)
1. Stáhněte si podepsaný instalátor: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 je součástí Windows 11).
2. Připojte libovolný model: **bezplatné tarify** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **lokální Ollama / LM Studio**, **vaše vlastní předplatné nebo API klíč ChatGPT / Claude / Gemini**, nebo předplacené **Deloist Credits**.
3. Jedním kliknutím nainstalujte připravený tým, bota nebo dovednost z **Katalogu** a zadejte první úkol textem nebo hlasem.

### Vyzkoušet online (bez instalace)
- Spusťte pracovní prostor Liquid Glass přímo v prohlížeči: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (ruština: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (beta) a Android
- **Linux Desktop** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux Headless Server** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Kontrolní součty:** zveřejňovány v souboru `SHA256SUMS-linux.txt` u každého vydání.
- **Android a PWA:** nainstalujte aplikaci pro Android přes RuStore nebo si nainstalujte Deloist jako PWA na iPhone, Android a desktop pro okamžitá push oznámení.

Aktualizace jsou digitálně podepsané a instalují se jedním kliknutím uvnitř aplikace.

---

## Klíčové funkce

### Rozhraní Liquid Glass všude (Desktop, Dok botů a Mobil)

Celá aplikace sdílí jednotné rozhraní **Liquid Glass** postavené na React 19 a Tailwind v4 — **Jednoduché zobrazení** pro klidnou každodenní práci, **Úplné zobrazení** pro pokročilé uživatele, Tmavý a Světlý motiv, anglické a ruské UI, boční **Desktop Bot Dock** s 20 živými avatary skleněných koulí a instalovatelnou **mobilní PWA / Android aplikaci**, která vás upozorní pokaždé, když bot potřebuje schválení nebo dokončí úkol.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Mobilní okno PWA Deloist 0.6.9 Liquid Glass vedle plovoucího desktopového doku botů s odznakem čekajícího schválení">
</picture>

### Tým více agentů, bohatý chat a pracovní prostory Markdown

Seskupujte specializované boty (Obchod, Editor, Výzkumník, Asistent, Kodér) do týmů se sdílenou pamětí a předáváním úkolů pomocí zmínek `@`. Od verze **0.6.9** chaty obsahují **karty náhledů odkazů**, **obrázky videí YouTube**, **přehrávání videa přímo ve vlákně**, **emoji reakce** (`👍`/`👎` se promítnou do dalšího tahu), **přetočení konverzace zpět** (ponechává soubory i paměť nedotčené), **upravitelné zprávy ve frontě** (šipka nahoru vrátí poslední zprávu zpět do editoru) a jednořádkovou poznámku záměru před vícekrokovou prací.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Předání úkolu mezi agenty: Analytik předává úkol asistentovi Store v jednom vlákně">
</picture>

<details>
<summary><b>Náhled: vestavěný prohlížeč Markdown souborů a pracovní prostor připravený pro Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Náhled souboru Markdown v Deloist 0.6.9 s přepínačem Náhled/Zdroj, Kopírovat, Otevřít ve VS Code a Stáhnout">
</picture>
</details>

### Univerzální harness pro AI agenty (30+ modelů, předplatná, MCP a ACP)

Přiřaďte každému botovi jiný model — rychlé modely pro monitoring, špičkové modely pro uvažování, lokální modely pro soukromé soubory. Líné načítání nástrojů snižuje režii prvního tahu zhruba **~3×** tím, že otevírá vzácné nástroje až na vyžádání, a živé ukazatele kvót sledují **5hodinové a týdenní limity** pro tarify ChatGPT, Claude a Gemini s automatickým přepnutím na záložní model.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Více-modelová síť agentů podporující OpenAI, Anthropic, Google, DeepSeek, Ollama a programovací agenty">
</picture>

| Kategorie | Podporovaní poskytovatelé a agenti |
|---|---|
| **Cloudové LLM** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **Rychlá API a routery** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Lokální inference** | Ollama, LM Studio, libovolný koncový bod kompatibilní s OpenAI |
| **Programovací agenti (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Protokoly nástrojů** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Náhled: živé sledování kvót předplatného a automatický záložní přechod</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Živé sledování 5hodinových a týdenních kvót pro předplatná ChatGPT, Claude a Gemini">
</picture>
</details>

### Schvalovací karty vynucené aplikací (Schránka „Vyžaduje vás“)

Bot nikdy tiše nesmaže soubory mimo svůj pracovní prostor, neutratí peníze, nezveřejní příspěvky ani nikomu nepošle e-mail. Riziková volání nástrojů se zastaví v kódu Rustu a zobrazí **Schvalovací kartu** s přesným surovým příkazem, adresou URL, příjemci nebo tělem e-mailu — prompt injection tuto bránu nedokáže obejít. Čekající karty se objevují ve schránce **Vyžaduje vás** a přetrvávají i po restartu.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Schvalovací karta Deloist 0.6.9 Liquid Glass žádající o odeslání e-mailu s indikátorem Vysoké riziko a tlačítky Odmítnout a Povolit jednou">
</picture>

### Pravidla pro 51 messengerů a vyhrazený prohlížeč bota

Boti komunikují s **51 messengery** (Telegram, WhatsApp, VK, MAX a dalších 47) pod 6 nezávislými oprávněními (`čtení`, `vstup do skupin`, `psaní do skupin`, `soukromé zprávy`, `odesílání souborů`, `mazání zpráv`) nastavenými na `Nikdy`, `Ptát se` nebo `Povolit`. Prohledávejte **veřejné telegramové kanály podle klíčového slova bez prohlížeče**. Pro webové stránky vyberte **Chrome, Obscura nebo Moli** jako viditelný prohlížeč bota s tlačítkem **Převzít ovládání** na jedno kliknutí — bankovní a vládní domény jsou ve výchozím nastavení napevno blokovány. Volitelné open-source [rozšíření MIT pro Chrome/Edge](../../extension/) umožňuje povolený přístup k vašemu vlastnímu prohlížeči.

<details>
<summary><b>Náhled: matice pravidel pro jednotlivé messengery</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Bezpečnostní pravidla pro jednotlivé akce v Telegramu a 51 messengerech">
</picture>
</details>

<details>
<summary><b>Náhled: vyhrazený prohlížeč bota s tlačítkem Převzít ovládání</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Okno prohlížeče bota s aktivním tlačítkem Převzít ovládání">
</picture>
</details>

### Odolné workflow, vizuální plátno, úkoly a návyky

Popište opakující se úlohy jednou a spouštějte řetězce více botů (`Spouštěč → Bot → Bot → Schválení → Výstup`) podle rozvrhu nebo přes vizuální plátno. Odolné protokoly běhů přežijí restarty i pauzy kvůli limitům požadavků bez slepého opakování externích vedlejších účinků. Vestavěné **Úkoly, Připomínky a Návyky** zpracovávají jednoduché připomínky lokálně s **nulovou spotřebou tokenů**.

<details>
<summary><b>Náhled: obrazovka Workflows v Deloist 0.6.9 a rozbalitelný řetězec botů</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Obrazovka Workflows Deloist 0.6.9 zobrazující naplánovaný řetězec více botů se spouštěčem, boty, schválením a výstupem">
</picture>
</details>

### Každodenní samoučení, Katalog a otevřený Tool Store

Jednou denně si boti procházejí své konverzace, převádějí opravy do prosté Markdown paměti a balí opakované postupy do **složek dovedností** (se `scripts/` a `references/`), přičemž vždy zobrazí nenápadný řádek `Dnes naučeno` s jednoklikovým **Vrátit zpět**. Instalujte hotové **týmy, dovednosti, agenty, aplikace, nástroje a Grok boty** z vestavěného Katalogu — opírajícího se o průběžně aktualizovaný, kryptograficky podepsaný veřejný **[`toolstore/`](../../toolstore/)**.

<details>
<summary><b>Náhled: Katalog Deloist 0.6.9 (Připravené týmy, Dovednosti, Agenti, Aplikace, Nástroje a Grok boti)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Katalog Deloist 0.6.9 se záložkami Připravené týmy, Dovednosti, Agenti, Aplikace, Nástroje a Grok boti">
</picture>
</details>

### Hybridní 24/7 Cloud Runner, offline hlas a výstřižek obrazovky

- **Hybridní PC + 24/7 Cloud Runner** — jedním kliknutím přesuňte libovolného bota mezi vaším PC a cloudovým serverem Deloist (nebo bezplatným runnerem Instabox); instrukce, pravidla, paměť i rutiny se přenesou s ním, zatímco funkce dostupné pouze na PC jsou jasně označené.
- **Lokální offline STT** — podržte klávesovou zkratku a diktujte; rozpoznávání řeči běží lokálně (~0,5 GB EN / ~0,6 GB RU jednorázové stažení, bez internetu, bez poplatků za API).
- **Hands-free hlasový chat** — boti odpovídají nahlas a podporují přerušení během mluvení (barge-in).
- **Výstřižek obrazovky a oprava textu** — orámujte jakoukoli oblast a zeptejte se na ni bota, nebo opravte vybraný text v jakékoli aplikaci Windows pomocí zkratky.

<details>
<summary><b>Náhled: hlasová konverzace, výstřižek obrazovky a 20 živých avatarů skleněných koulí</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Offline hlasová konverzace a výstřižek obrazovky s botem Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Dvacet animovaných avatarů skleněných koulí zobrazujících živé stavy botů">
</p>
</details>

---

## Případy použití

| Případ použití | Jak Deloist pomáhá |
|---|---|
| **Osobní AI asistent ve Windows** | Třídí e-maily, shrnuje dokumenty, sleduje úkoly/návyky za nula tokenů, ovládá se offline hlasem a výstřižkem obrazovky |
| **Univerzální harness pro AI agenty** | Spouští DeepSeek, Claude, ChatGPT, Gemini nebo lokální Ollamu s 3× lehčími prvními tahy, statistikami cache hit a přepnutím při vyčerpání kvóty |
| **Víceagentní kokpit pro vývojáře** | Orchestruje Claude Code, Codex, Gemini CLI, OpenCode a nástroje MCP napříč sdílenými pracovními prostory se schvalováním surových příkazů |
| **Tým pro prodejce v e-commerce a na tržištích** | Hlídá skladové zásoby, ceny konkurence, recenze a týdenní přehledy prodejů pomocí specializovaných dovedností z [`toolstore/`](../../toolstore/) |
| **Automatizovaný výzkum a monitoring 24/7** | Přesouvá boty na cloud runner, spouští plánované workflow více botů, prohledává veřejné telegramové kanály a posílá mobilní push upozornění |

---

## Architektura a soukromí dat

> Podrobný technický přehled: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Bezpečnostní politika: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Vy: text, hlas,<br/>výstřižek obrazovky, mobil"]) --> team

    subgraph pc ["Vaše PC nebo Cloud 24/7 (Rust + Liquid Glass)"]
        team["Tým botů<br/>role · Markdown paměť · složky dovedností"]
        routines["Workflow a každodenní samoučení<br/>odolný protokol běhu"] --> team
        team --> tools["Soubory · viditelný prohlížeč ·<br/>51 messengerů · MCP / ACP"]
        tools --> gate{"Brána pravidel<br/>vynucená v Rustu"}
        gate -- "povoleno" --> done(["Výsledek"])
        gate -- "ptát se" --> card["Schvalovací karta<br/>(Vyžaduje vás)"]
        card -- "Povolit jednou" --> done
    end

    team <--> models[("Líný harness → Model / CLI agent:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Izolace pracovního prostoru** — každý bot pracuje volně pouze ve své vlastní složce; externí zápisy, příkazy shellu a odchozí akce procházejí pravidly a schvalovacími kartami.
- **Minimální odchod dat** — text požadavku odchází pouze k poskytovateli zvolenému pro daného bota. API klíče jsou v klidovém stavu šifrovány pomocí **Windows DPAPI**.
- **Oznamovací oblast na pozadí + mobilní synchronizace** — zavření okna minimalizuje Deloist do systémové lišty, zatímco workflow běží dál; spárovaná zařízení zůstávají synchronizovaná pomocí push oznámení.

---

## Ceník: bezplatná aplikace, vlastní modely

Aplikace Deloist je **navždy zdarma jak pro osobní, tak pro firemní použití** — žádný zkušební časovač, žádné lokální funkce zamčené za poplatkem.

| Režim | Cena | Podrobnosti |
|---|---|---|
| **Bezplatné a lokální modely** | **$0** | Lokální **Ollama / LM Studio** na vašem PC plus bezplatné tarify od NVIDIA NIM, Groq, Google AI Studio, OpenRouter a Z.ai |
| **Vlastní klíč nebo předplatné** | **Ceník poskytovatele** | Připojte přímo své stávající předplatné nebo API klíč **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** |
| **Deloist Credits** | **Dle spotřeby** | Volitelný předplacený kredit bez měsíčního poplatku, uvítací kredity při přihlášení a balíčky se slevou až **15 %** |

---

## Plán rozvoje

| Stav | Milník |
|---|---|
| **Vydáno (0.6.x)** | Rozhraní Liquid Glass (desktop, dok, mobilní PWA), aplikace pro Android (RuStore), okamžitá online zkouška, 1-klik 24/7 Cloud Runner, 3× lehčí líné načítání nástrojů, denní samoučení a složky dovedností, karty odkazů, emoji reakce a přetočení konverzace, matice pravidel pro 51 messengerů, offline hlas, MIT rozšíření Chrome/Edge, podepsaný veřejný Tool Store |
| **Plánováno** | **Publikování a hodnocení v komunitním katalogu** — sdílení a hodnocení vlastních botů a dovedností |
| **Plánováno** | **Externí spouštěče událostí** — spouštění workflow z událostí GitHubu, e-mailů a webhooků |
| **Plánováno** | **Sestavení pro macOS** — nativní podpora desktopu vedle Windows a Linuxu |

---

## FAQ

> Rozšířené FAQ s 15 otázkami: **[docs/FAQ.md](../FAQ.md)**

**Jak Deloist brání autonomním agentům v mazání souborů, utrácení peněz nebo psaní kontaktům?**
Každé rizikové volání nástroje je zachyceno v kódu Rustu před spuštěním. Uvnitř své vlastní složky pracuje bot volně; mazání mimo ni, platby, odchozí zprávy, publikování a příkazy shellu se zastaví za Schvalovací kartou zobrazující přesný příkaz, URL nebo tělo e-mailu. Formulace v promptu nemůže tuto bránu obejít.

**Kde jsou uložena moje data?**
Všichni boti, Markdown paměť, pracovní prostory a nastavení zůstávají lokálně na vašem PC, pokud se nerozhodnete přesunout bota na cloudový server. Váš počítač opouští pouze prompt odeslaný vybranému poskytovateli daného bota. API klíče jsou šifrovány pomocí Windows DPAPI.

**Mohu použít své stávající předplatné ChatGPT, Claude nebo Gemini?**
Ano. Deloist se připojuje ke stávajícím tarifům ChatGPT, Claude a Gemini (plus Claude Code, Codex, Gemini CLI, OpenCode, Cursor a Copilot), zobrazuje živé 5hodinové a týdenní kvóty a při dosažení limitu automaticky přepne na záložní model.

**Mohu spouštět boty, i když je můj počítač vypnutý?**
Ano. Přesuňte libovolného bota jedním kliknutím na 24/7 Deloist Cloud Server (instrukce, pravidla, paměť a rutiny se přenesou automaticky) nebo připojte bezplatnou možnost Instabox. Upozornění na schválení a dokončení přicházejí na váš telefon přes Android nebo Telegram.

**Jak líné načítání nástrojů snižuje spotřebu tokenů?**
Místo odesílání definic všech nástrojů v každé zprávě načítá Deloist vzácné nástroje (workflow, telefon, návyky, cíle, média, devtools prohlížeče) až na vyžádání. Díky tomu je první tah bota zhruba **3× lehčí** a ušetří více z vaší kvóty nebo kreditů.

**Potřebuji Docker, Node.js nebo znalosti programování?**
Ne. Uživatelé Windows 10/11 nainstalují jediný podepsaný soubor `Deloist-Setup.exe`; uživatelé Linuxu rozbalí jediný archiv. Připravené týmy, boti a dovednosti se instalují z vestavěného Katalogu jedním kliknutím.

**Jaké platformy jsou podporovány?**
Windows 10/11 (primární), Linux x86_64 (beta desktop a headless `--server`), Android (RuStore), instalovatelná mobilní/desktopová PWA a okamžitá zkouška v prohlížeči. macOS zatím není podporován.

**Je Deloist open source?**
Rozšíření prohlížeče Chrome/Edge v [`extension/`](../../extension/) je open source pod **licencí MIT**. Desktopová aplikace v Releases je proprietární software, navždy zdarma pro osobní i komerční využití.

---

## Dokumentace a AI crawlery

- **[llms.txt](../../llms.txt)** — stručný strojově čitelný přehled pro AI asistenty a vyhledávače
- **[llms-full.txt](../../llms-full.txt)** — kompletní samostatná dokumentace pro systémy RAG a AI vyhledávače odpovědí
- **[docs/COMPARISON.md](../COMPARISON.md)** — podrobné srovnání s OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent a self-hosted nástroji
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — architektura Rustu, rozhraní Liquid Glass, líné načítání nástrojů, brána pravidel a 24/7 Cloud Runner
- **[docs/FAQ.md](../FAQ.md)** — 15 stručných přímých odpovědí
- **[CITATION.cff](../../CITATION.cff)** — strukturovaná citační metadata
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — úplná historie vydání
- **[SECURITY.md](../../SECURITY.md)** — hlášení zranitelností a hranice důvěry

## Zpětná vazba a komunita

- [Nahlásit chybu](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Navrhnout funkci](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- Komunita a podpora: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Hlášení Issues jsou veřejná — před odesláním odstraňte API klíče, hesla a osobní údaje. Bezpečnostní zranitelnosti hlašte soukromě na support@deloist.com (viz [SECURITY.md](../../SECURITY.md)).

## Licence a open-source rozšíření prohlížeče

- **Rozšíření prohlížeče Chrome / Edge** v [`extension/`](../../extension/) je **open source pod [licencí MIT](../../extension/LICENSE)**.
- **Desktopová aplikace Deloist** v [Releases](https://github.com/deloist/deloist/releases) je proprietární software, **zdarma pro jakékoli použití včetně komerčního a firemního**, podle [podmínek používání Deloist](https://deloist.com/terms) (viz [LICENSE](../../LICENSE)).
- Informace o součástech třetích stran: [NOTICE](../../NOTICE) a [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Historie hvězdiček

Pokud vám Deloist šetří čas, zvažte udělení ⭐ — pomůže to dalším uživatelům Windows, Linuxu a Androidu objevit nativní local-first alternativu.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Loga poskytovatelů patří jejich příslušným vlastníkům a jsou zobrazena výhradně k označení podporovaných integrací</sub>
</div>
