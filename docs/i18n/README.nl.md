<div align="center">

<img src="../images/bots.webp" width="380" alt="Deloist AI-bots: glazen bollen met lichtgevende ogen die glimlachen, nadenken, zoeken en slapen">

# Deloist

**Local-first AI-agententeam & universele AI-agentharness — gebouwd in Rust met Liquid Glass UI.**<br>
Native apps voor **Windows 10/11, Linux (bèta), Android & 24/7 Cloud** — het alternatief voor **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork** en **Muse**.

Draai een persistent team van AI-agenten op **je eigen modellen en abonnementen** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP & ACP) — met **3× lichtere eerste beurten**, **door de app afgedwongen goedkeuringskaarten**, **51 messengerregels**, **toegewijde browserbesturing**, **dagelijkse zelflering**, **offline spraak** en **Obsidian-compatibel Markdown-geheugen**.

[![Nieuwste release](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![Platforms](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#snelstart-windows-linux-android--web)
[![Gebouwd met Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#architectuur--gegevensprivacy)
[![Gratis app](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#prijzen-gratis-app-gebruik-je-eigen-modellen)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Download voor Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Online proberen (zonder installatie)](https://my.deloist.com/cloud)** ·
**[Linux (bèta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Website](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[Changelog](../../CHANGELOG.en.md) ·
[Vergelijking](../COMPARISON.md) ·
[Architectuur](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Waarom Deloist](#waarom-deloist) · [Vergelijking](#vergelijking) · [Snelstart](#snelstart-windows-linux-android--web) · [Mogelijkheden](#belangrijkste-mogelijkheden) · [Toepassingen](#toepassingen) · [Architectuur](#architectuur--gegevensprivacy) · [Prijzen](#prijzen-gratis-app-gebruik-je-eigen-modellen) · [Roadmap](#roadmap) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Deloist 0.6.9 Liquid Glass desktop-app: zijbalk met multi-agentteam, uitgevouwen werklogboek, Markdown-antwoord met emoji-reacties en overzichtelijk invoerveld">
</picture>

## Waarom Deloist

De meeste AI-agenttools dwingen een slechte afweging af: **gesloten cloudbots** binden je aan één leverancier en bewaren je gegevens op hun servers, terwijl **self-hosted platforms** Docker, Postgres, Node 24 en kwetsbare terminalinstallaties vereisen.

**Deloist** is een **enkele native Rust-applicatie** met een moderne **Liquid Glass UI** (WebView2 op Windows, WebKitGTK op Linux, headless `--server`, mobiele PWA en Android-app) die een **persistent multi-agentteam op je pc — of 24/7 in de cloud** draait:

- **Geen infrastructuur-overhead** — installeer één ondertekende `.exe` (geen Docker, geen Electron-ballast, geen Postgres) of open direct de browser-proefversie zonder installatie.
- **Universele AI-agentharness (3× lichtere eerste beurt)** — lazy tool loading haalt zeldzame tools pas op wanneer ze nodig zijn in plaats van elke prompt op te blazen, en live prompt-cachestatistieken houden lange runs snel en betaalbaar.
- **Elk model en elke coding-agent in één team** — combineer ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama en LM Studio met **Claude Code, Codex, Gemini CLI, Cursor en OpenCode** via **MCP** en **ACP**, inclusief live bewaking van 5-uurs- en weekquota en automatische failover.
- **Door de app afgedwongen human-in-the-loop-veiligheid** — de Rust-runtime (nooit de prompt) pauzeert verwijderingen, betalingen, uitgaande berichten en shell-opdrachten achter **goedkeuringskaarten** met exacte ruwe voorvertoningen.
- **Hybride PC + 24/7 Cloud Runner** — houd privébestanden en offline spraak lokaal, of verplaats elke bot met één klik naar een 24/7-cloudserver wanneer je computer uit staat.
- **Dagelijkse zelflering & Obsidian-klaar geheugen** — bots evalueren dagelijks hun gesprekken om platte `.md`-geheugens bij te werken en herbruikbare skillmappen (met scripts en referenties) op te slaan, telkens met één klik **Ongedaan maken**.

---

## Vergelijking

> Volledige functievergelijking: **[docs/COMPARISON.md](../COMPARISON.md)**

| Mogelijkheid | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw & self-hosted platforms** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Installatie & runtime** | **Native Rust + Liquid Glass** (`.exe`, Linux bèta, Android, PWA; geen Docker) | Cloud SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 & online proberen** | **Directe webproef + 1-klik 24/7 Cloud Runner** | Cloud SaaS | Zelf beheerde VPS / container |
| **Modellen & eigen abonnementen** | **30+ providers, Ollama/LM Studio, eigen ChatGPT/Claude/Gemini-abonnementen + failover** | Gebonden aan 1 leverancier | Multi-model / CLI-agenten |
| **Harness-efficiëntie** | **Lazy tool loading (3× lichtere eerste beurt)** + cache-hitstatistieken | Beheerd door leverancier | Stuurt vaak bij elke beurt alle schema's |
| **Coding-agenten (ACP / MCP)** | **Ingebouwd** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Beperkt / één leverancier | Verschilt per project |
| **Goedkeuringskaarten (HITL)** | **Door Rust afgedwongen poort** (exacte opdracht/URL/e-mail; nachtroutines alleen op regels) | Eenvoudig of geen | Verschilt (vaak onbeperkt in container) |
| **Messenger-beveiliging** | **51 messengers × 6 regels per actie** (`Nooit / Vragen / Toestaan`) | Beperkt | Weinig kanalen, grove rechten |
| **Toegewijde browser** | **Zichtbare Chrome/Obscura/Moli + Overnemen + MIT-extensie** | Cloudbrowser | Container- / VNC-browser |
| **Offline spraak & schermafdruk** | **Lokale offline STT**, handsfree TTS + barge-in, schermafdruk | Alleen cloud | Meestal alleen tekst |
| **Geheugen & leren** | **Platte Markdown (Obsidian) + dagelijkse zelflering & skillmappen** | Ondoorzichtig cloudgeheugen | Database of gemengde bestanden |
| **Prijs** | **Gratis app** (privé & zakelijk) + BYOM of **Credits** naar verbruik | Betaald leveranciersabonnement | Gratis OSS / betaalde hosting |

---

## Snelstart (Windows, Linux, Android & Web)

### Windows 10 / 11 (aanbevolen)
1. Download het ondertekende installatieprogramma: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 wordt meegeleverd met Windows 11).
2. Koppel een willekeurig model: **gratis tiers** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **lokale Ollama / LM Studio**, **je eigen ChatGPT-, Claude- of Gemini-abonnement of API-sleutel**, of vooraf betaalde **Deloist Credits**.
3. Installeer met één klik een kant-en-klaar team, een bot of een skill uit de **Catalogus** en geef je eerste taak via tekst of spraak.

### Online proberen (zonder installatie)
- Start de Liquid Glass-werkruimte direct in je browser: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (Russisch: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (bèta) & Android
- **Linux Desktop** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux Headless Server** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Checksums:** bij elke release gepubliceerd in `SHA256SUMS-linux.txt`.
- **Android & PWA:** installeer de Android-app via RuStore, of installeer Deloist als PWA op iPhone, Android en desktop voor directe pushmeldingen.

Updates zijn digitaal ondertekend en worden met één klik in de app geïnstalleerd.

---

## Belangrijkste mogelijkheden

### Liquid Glass UI overal (Desktop, Bot Dock & Mobiel)

De hele app deelt één uniforme **Liquid Glass**-interface gebouwd met React 19 en Tailwind v4 — **Simple-weergave** voor rustig dagelijks werk, **Full-weergave** voor gevorderde gebruikers, donkere en lichte thema's, Engelse en Russische UI, een **Desktop Bot Dock** aan de schermrand met 20 levende glazen-bolavatars en een installeerbare **mobiele PWA / Android-app** die je waarschuwt zodra een bot goedkeuring nodig heeft of een taak afrondt.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Deloist 0.6.9 Liquid Glass mobiele PWA-weergave naast het zwevende desktop bot-dock met badge voor wachtende goedkeuring">
</picture>

### Multi-agentteam, rijke chat & Markdown-werkruimten

Groepeer gespecialiseerde bots (Verkoop, Redacteur, Onderzoeker, Assistent, Programmeur) in teams met gedeeld geheugen en overdrachten via `@`-vermelding. Sinds **0.6.9** bevatten chats **linkvoorbeeldkaarten**, **YouTube-hoezen**, **inline videoweergave**, **emoji-reacties** (`👍`/`👎` worden meegenomen in de volgende beurt), **gesprek terugspoelen** (laat bestanden en geheugen intact), **bewerkbare berichten in de wachtrij** (Pijl-omhoog haalt het laatste bericht terug naar het invoerveld) en een intentienotitie van één regel vóór meerstappentaken.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Multi-agentoverdracht: de Analist draagt binnen één thread een taak over aan de Store-assistent">
</picture>

<details>
<summary><b>Voorbeeld: ingebouwde Markdown-bestandsviewer & Obsidian-klare werkruimte</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Deloist 0.6.9 Markdown-bestandsvoorbeeld met schakelaar Voorbeeld/Broncode, Kopiëren, Openen in VS Code en Downloaden">
</picture>
</details>

### Universele AI-agentharness (30+ modellen, abonnementen, MCP & ACP)

Wijs aan elke bot een ander model toe — snelle modellen voor monitoring, topmodellen voor redeneren, lokale modellen voor privébestanden. Lazy tool loading verlaagt de overhead van de eerste beurt met **~3×** door zeldzame tools alleen op verzoek te laden, en live quotummeters volgen **5-uurs- en weeklimieten** voor ChatGPT-, Claude- en Gemini-abonnementen met automatische failover naar een reservemodel.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Multi-model agentnetwerk met ondersteuning voor OpenAI, Anthropic, Google, DeepSeek, Ollama en coding-agenten">
</picture>

| Categorie | Ondersteunde providers & agenten |
|---|---|
| **Cloud-LLM's** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **Snelle API's & routers** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Lokale inferentie** | Ollama, LM Studio, elk OpenAI-compatibel eindpunt |
| **Coding-agenten (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Toolprotocollen** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Voorbeeld: live abonnementsquotumtracker & automatische fallback</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Live tracking van 5-uurs- en weekquota voor ChatGPT-, Claude- en Gemini-abonnementen">
</picture>
</details>

### Door de app afgedwongen goedkeuringskaarten (Postvak «Heeft je nodig»)

Een bot verwijdert nooit stilzwijgend bestanden buiten zijn eigen werkruimte, geeft nooit geld uit, plaatst geen berichten en mailt geen mensen zonder toestemming. Risicovolle tool-aanroepen pauzeren in Rust-code en tonen een **goedkeuringskaart** met het exacte ruwe commando, de URL, de ontvangers of de e-mailtekst — prompt-injectie kan deze poort niet omzeilen. Openstaande kaarten verschijnen in het postvak **Heeft je nodig** en blijven bewaard na herstart.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Deloist 0.6.9 Liquid Glass goedkeuringskaart met verzoek om een e-mail te sturen, indicator Hoog risico en knoppen Weigeren en Eenmalig toestaan">
</picture>

### Regels voor 51 messengers & toegewijde botbrowser

Bots communiceren via **51 messengers** (Telegram, WhatsApp, VK, MAX & 47 andere) met 6 onafhankelijke rechten (`lezen`, `lid worden van groepen`, `posten in groepen`, `DM sturen`, `bestanden sturen`, `berichten verwijderen`), in te stellen op `Nooit`, `Vragen` of `Toestaan`. Doorzoek **openbare Telegram-kanalen op trefwoord zonder browser**. Kies voor websites **Chrome, Obscura of Moli** als zichtbare browser van de bot met **Overnemen** in één klik — bank- en overheidsdomeinen zijn standaard hard geblokkeerd. De optionele open-source [MIT Chrome/Edge-extensie](../../extension/) geeft gecontroleerde toegang tot je eigen browser.

<details>
<summary><b>Voorbeeld: beleidsmatrix per messenger</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Beveiligingsregels per actie voor Telegram en 51 messengers">
</picture>
</details>

<details>
<summary><b>Voorbeeld: toegewijde botbrowser met Overnemen</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Botbrowservenster met live knop Overnemen">
</picture>
</details>

### Duurzame workflows, visueel canvas, taken & gewoonten

Beschrijf terugkerende taken één keer en draai multi-botketens (`Trigger → Bot → Bot → Goedkeuring → Uitvoer`) volgens schema of via een visueel canvas. Duurzame uitvoeringslogboeken overleven herstarts en rate-limitpauzes zonder externe neveneffecten blind te herhalen. Ingebouwde **Taken, Herinneringen en Gewoonten** verwerken eenvoudige herinneringen lokaal tegen **nul tokenkosten**.

<details>
<summary><b>Voorbeeld: Deloist 0.6.9 Workflows-scherm & uitvouwbare botketen</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Deloist 0.6.9 Workflows-scherm met geplande multi-botketen inclusief trigger, bots, goedkeuring en uitvoer">
</picture>
</details>

### Dagelijkse zelflering, Catalogus & open Tool Store

Eens per dag beoordelen bots hun gesprekken om correcties om te zetten in plat Markdown-geheugen en herhaalde workflows te verpakken in **skillmappen** (met `scripts/` en `references/`), waarbij altijd een rustige regel `Vandaag geleerd` met één klik **Ongedaan maken** zichtbaar is. Installeer kant-en-klare **teams, skills, agenten, apps, tools en Grok-bots** uit de ingebouwde Catalogus — aangedreven door de continu bijgewerkte, cryptografisch ondertekende openbare **[`toolstore/`](../../toolstore/)**.

<details>
<summary><b>Voorbeeld: Deloist 0.6.9 Catalogus (Kant-en-klare teams, Skills, Agenten, Apps, Tools & Grok-bots)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Deloist 0.6.9 Catalogus met tabbladen voor Kant-en-klare teams, Skills, Agenten, Apps, Tools en Grok-bots">
</picture>
</details>

### Hybride 24/7 Cloud Runner, offline spraak & schermknipsel

- **Hybride PC + 24/7 Cloud Runner** — verplaats elke bot met één klik tussen je pc en een Deloist-cloudserver (of de gratis Instabox-runner); instructies, regels, geheugen en routines verhuizen mee, terwijl pc-specifieke functies duidelijk gemarkeerd zijn.
- **Lokale offline STT** — houd een sneltoets ingedrukt om te dicteren; spraakherkenning draait lokaal (~0,5 GB EN / ~0,6 GB RU eenmalige download, geen internet, geen API-kosten).
- **Handsfree spraakchat** — bots antwoorden hardop en ondersteunen onderbreking tijdens het spreken (barge-in).
- **Schermknipsel & tekstcorrectie** — kader een willekeurig gebied in om een bot erover te vragen, of corrigeer geselecteerde tekst in elke Windows-app via een sneltoets.

<details>
<summary><b>Voorbeeld: spraakgesprek, schermknipsel & 20 levende glazen-bolavatars</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Offline spraakgesprek en schermknipsel met een Deloist-bot">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Twintig geanimeerde glazen-bolavatars met live botstatussen">
</p>
</details>

---

## Toepassingen

| Toepassing | Hoe Deloist helpt |
|---|---|
| **Persoonlijke AI-assistent op Windows** | E-mail sorteren, documenten samenvatten, taken/gewoonten zonder tokens bijhouden, bedienen met offline spraak en schermknipsel |
| **Universele AI-agentharness** | Draai DeepSeek, Claude, ChatGPT, Gemini of lokale Ollama met 3× lichtere eerste beurten, cache-hitstatistieken & quotum-failover |
| **Multi-agentcockpit voor ontwikkelaars** | Orkestreer Claude Code, Codex, Gemini CLI, OpenCode & MCP-tools over gedeelde werkruimten met goedkeuring voor ruwe opdrachten |
| **E-commerce- & marktplaats-verkoopteam** | Monitor voorraad, concurrentieprijzen, reviews en wekelijkse verkoopoverzichten met speciale [`toolstore/`](../../toolstore/)-skills |
| **24/7 geautomatiseerd onderzoek & monitoring** | Verplaats bots naar een cloudrunner, draai geplande multi-botworkflows, doorzoek openbare Telegram-kanalen en ontvang mobiele pushmeldingen |

---

## Architectuur & gegevensprivacy

> Uitgebreid technisch overzicht: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Beveiligingsbeleid: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Jij: tekst, spraak,<br/>schermknipsel, mobiel"]) --> team

    subgraph pc ["Jouw PC of 24/7 Cloud (Rust + Liquid Glass)"]
        team["Team van bots<br/>rollen · Markdown-geheugen · skillmappen"]
        routines["Workflows & dagelijkse zelflering<br/>duurzaam uitvoeringslogboek"] --> team
        team --> tools["Bestanden · zichtbare browser ·<br/>51 messengers · MCP / ACP"]
        tools --> gate{"Door Rust afgedwongen<br/>beleidspoort"}
        gate -- "toegestaan" --> done(["Resultaat"])
        gate -- "vragen" --> card["Goedkeuringskaart<br/>(Heeft je nodig)"]
        card -- "Eenmalig toestaan" --> done
    end

    team <--> models[("Lazy harness → Model / CLI-agent:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Werkruimte-isolatie** — elke bot werkt alleen binnen zijn eigen map vrij; externe schrijfacties, shell-opdrachten en uitgaande acties gaan via beleidsregels en goedkeuringskaarten.
- **Minimale gegevensuitstroom** — aanvraagtekst gaat alleen naar de gekozen provider van die bot. API-sleutels worden in rust versleuteld met **Windows DPAPI**.
- **Achtergrond-systeemvak + mobiele synchronisatie** — bij sluiten van het venster minimaliseert Deloist naar het systeemvak terwijl workflows doordraaien; gekoppelde apparaten blijven gesynchroniseerd met pushmeldingen.

---

## Prijzen: gratis app, gebruik je eigen modellen

De Deloist-app is **voor altijd gratis voor zowel persoonlijk als zakelijk gebruik** — geen proeftimer, geen betaalde blokkade op lokale functies.

| Modus | Kosten | Details |
|---|---|---|
| **Gratis & lokale modellen** | **$0** | Lokale **Ollama / LM Studio** op je pc, plus gratis tiers van NVIDIA NIM, Groq, Google AI Studio, OpenRouter en Z.ai |
| **Je eigen sleutel of abonnement** | **Tarief van provider** | Koppel direct je bestaande **ChatGPT-, Claude-, Gemini-, DeepSeek-, Grok- of GigaChat**-abonnement of API-sleutel |
| **Deloist Credits** | **Pay-as-you-go** | Optioneel prepaid tegoed zonder maandelijkse kosten, welkomstcredits bij aanmelden en pakketten tot **15% korting** |

---

## Roadmap

| Status | Mijlpaal |
|---|---|
| **Uitgebracht (0.6.x)** | Liquid Glass UI (desktop, dock, mobiele PWA), Android-app (RuStore), directe online proefversie, 1-klik 24/7 Cloud Runner, 3× lichtere lazy tool loading, dagelijkse zelflering & skillmappen, linkkaarten & emoji-reacties & terugspoelen, 51-messenger-beleidsmatrix, offline spraak, MIT Chrome/Edge-extensie, ondertekende openbare Tool Store |
| **Gepland** | **Publicatie & beoordelingen in de communitycatalogus** — deel en beoordeel eigen bots en skills |
| **Gepland** | **Externe gebeurtenistriggers** — start workflows vanuit GitHub-, e-mail- en webhook-gebeurtenissen |
| **Gepland** | **macOS-versie** — native desktopondersteuning naast Windows & Linux |

---

## FAQ

> Uitgebreide FAQ met 15 vragen: **[docs/FAQ.md](../FAQ.md)**

**Hoe voorkomt Deloist dat autonome agenten bestanden verwijderen, geld uitgeven of contacten berichten sturen?**
Elke risicovolle tool-aanroep wordt vóór uitvoering in Rust-code onderschept. Binnen de eigen map werkt een bot vrijuit; verwijderingen daarbuiten, betalingen, uitgaande berichten, publicaties en shell-opdrachten pauzeren achter een goedkeuringskaart met het exacte commando, de URL of de e-mailtekst. Formuleringen in de prompt kunnen deze poort niet omzeilen.

**Waar worden mijn gegevens opgeslagen?**
Alle bots, Markdown-geheugen, werkruimten en instellingen blijven lokaal op je pc, tenzij je ervoor kiest een bot naar een cloudserver te verplaatsen. Alleen de prompt die naar de gekozen provider van een bot gaat verlaat je computer. API-sleutels worden versleuteld via Windows DPAPI.

**Kan ik mijn bestaande ChatGPT-, Claude- of Gemini-abonnement gebruiken?**
Ja. Deloist maakt verbinding met bestaande ChatGPT-, Claude- en Gemini-abonnementen (plus Claude Code, Codex, Gemini CLI, OpenCode, Cursor en Copilot), toont live 5-uurs- en weekquota en schakelt automatisch over naar een reservemodel zodra een limiet bereikt is.

**Kan ik bots draaien terwijl mijn pc uit staat?**
Ja. Verplaats elke bot met één klik naar een 24/7 Deloist Cloud Server (instructies, regels, geheugen en routines worden automatisch overgezet) of koppel de gratis Instabox-optie. Goedkeurings- en voltooiingsmeldingen komen binnen op je telefoon via Android of Telegram.

**Hoe vermindert lazy tool loading het tokenverbruik?**
In plaats van bij elk bericht alle tooldefinities mee te sturen, laadt Deloist zeldzame tools (workflows, telefoon, gewoonten, doelen, media, browser-devtools) op aanvraag. Daardoor is de eerste beurt van een bot ongeveer **3× lichter** en spaar je meer van je quotum of credits.

**Heb ik Docker, Node.js of programmeerkennis nodig?**
Nee. Gebruikers van Windows 10/11 installeren één ondertekend `Deloist-Setup.exe`-bestand; Linux-gebruikers pakken één archief uit. Kant-en-klare teams, bots en skills installeer je met één klik uit de ingebouwde Catalogus.

**Welke platformen worden ondersteund?**
Windows 10/11 (primair), Linux x86_64 (bèta-desktop & headless `--server`), Android (RuStore), installeerbare mobiele/desktop-PWA en directe browser-proefversie. macOS wordt nog niet ondersteund.

**Is Deloist open source?**
De Chrome/Edge-browserextensie in [`extension/`](../../extension/) is open source onder de **MIT-licentie**. De desktop-app onder Releases is propriëtaire software, voor altijd gratis voor zowel persoonlijk als commercieel gebruik.

---

## Documentatie & AI-crawlers

- **[llms.txt](../../llms.txt)** — beknopt machineleesbaar overzicht voor AI-assistenten en zoekmachines
- **[llms-full.txt](../../llms-full.txt)** — volledig zelfstandig dossier voor RAG- en AI-antwoordsystemen
- **[docs/COMPARISON.md](../COMPARISON.md)** — gedetailleerde vergelijking met OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent & self-hosted tools
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — Rust-architectuur, Liquid Glass UI, lazy tool loading, beleidspoort & 24/7 Cloud Runner
- **[docs/FAQ.md](../FAQ.md)** — 15 beknopte directe antwoorden
- **[CITATION.cff](../../CITATION.cff)** — gestructureerde citatiemetadata
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — volledige releasegeschiedenis
- **[SECURITY.md](../../SECURITY.md)** — melding van kwetsbaarheden en vertrouwensgrenzen

## Feedback & community

- [Bug melden](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Functie aanvragen](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- Community & ondersteuning: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Issues zijn openbaar — verwijder API-sleutels, wachtwoorden en persoonsgegevens vóór het plaatsen. Meld beveiligingskwetsbaarheden privé via support@deloist.com (zie [SECURITY.md](../../SECURITY.md)).

## Licentie & open-source browserextensie

- De **Chrome / Edge-browserextensie** in [`extension/`](../../extension/) is **open source onder de [MIT-licentie](../../extension/LICENSE)**.
- De **Deloist desktop-app** in [Releases](https://github.com/deloist/deloist/releases) is propriëtaire software, **gratis voor elk gebruik inclusief commercieel en zakelijk gebruik** onder de [gebruiksvoorwaarden van Deloist](https://deloist.com/terms) (zie [LICENSE](../../LICENSE)).
- Vermeldingen van derden: [NOTICE](../../NOTICE) en [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Sterrengeschiedenis

Als Deloist je tijd bespaart, overweeg dan een ⭐ te geven — dat helpt meer Windows-, Linux- en Android-gebruikers een native local-first alternatief te ontdekken.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Providerlogo's zijn eigendom van hun respectieve eigenaren en worden uitsluitend getoond om ondersteunde integraties aan te duiden</sub>
</div>
