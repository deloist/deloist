<div align="center">

<img src="../images/bots.webp" width="380" alt="Deloist AI-botar: glassfärer med lysande ögon som ler, tänker, söker och sover">

# Deloist

**Lokalt först-team av AI-agenter & universell AI-agentharness — byggd i Rust med Liquid Glass-gränssnitt.**<br>
Inbyggda appar för **Windows 10/11, Linux (beta), Android & 24/7 Cloud** — alternativet till **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork** och **Muse**.

Kör ett beständigt team av AI-agenter på **dina egna modeller och prenumerationer** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP & ACP) — med **3× lättare första turer**, **app-framtvingade godkännandekort**, **51 regler för meddelandetjänster**, **dedikerad webbläsarkontroll**, **daglig självinlärning**, **offline-röst** och **Obsidian-kompatibelt Markdown-minne**.

[![Senaste version](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Nedladdningar](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![Plattformar](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#snabbstart-windows-linux-android--webb)
[![Byggd med Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#arkitektur--datasekretess)
[![Gratis app](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#prissättning-gratis-app-ta-med-dina-egna-modeller)
[![GitHub-stjärnor](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Ladda ner för Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Testa online (utan installation)](https://my.deloist.com/cloud)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Webbplats](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[Ändringslogg](../../CHANGELOG.en.md) ·
[Jämförelse](../COMPARISON.md) ·
[Arkitektur](../ARCHITECTURE.md) ·
[Vanliga frågor](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Varför Deloist](#varför-deloist) · [Jämförelse](#jämförelse) · [Snabbstart](#snabbstart-windows-linux-android--webb) · [Nyckelfunktioner](#nyckelfunktioner) · [Användningsområden](#användningsområden) · [Arkitektur](#arkitektur--datasekretess) · [Prissättning](#prissättning-gratis-app-ta-med-dina-egna-modeller) · [Färdplan](#färdplan) · [Vanliga frågor](#vanliga-frågor)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Deloist 0.6.9 Liquid Glass-skrivbordsapp: sidofält för multi-agentteam, expanderad arbetslogg, Markdown-svar med emojireaktioner och ren textredigerare">
</picture>

## Varför Deloist

De flesta verktyg för AI-agenter tvingar fram en dålig kompromiss: **stängda molnbotar** låser in dig hos en enda leverantör och behåller din data på deras servrar, medan **självhostade plattformar** kräver Docker, Postgres, Node 24 och ömtåliga terminalinställningar.

**Deloist** är en **enda inbyggd Rust-applikation** med ett modernt **Liquid Glass-gränssnitt** (WebView2 på Windows, WebKitGTK på Linux, huvudlös `--server`, mobil PWA och Android-app) som kör ett **beständigt multi-agentteam på din PC — eller 24/7 i molnet**:

- **Noll infrastrukturkrångel** — installera en enda signerad `.exe` (inget Docker, ingen tung Electron, inget Postgres) eller öppna den omedelbara webbläsarprovningen utan någon installation alls.
- **Universell AI-agentharness (3× lättare första tur)** — lat verktygsinläsning hämtar sällsynta verktyg vid behov istället för att blåsa upp varje prompt, och statistik för prompt-cache i realtid håller långa körningar snabba och prisvärda.
- **Valfri modell och kodningsagent i ett team** — blanda ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio, plus **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** via **MCP** och **ACP** med realtidsspårning av 5-timmars- och veckokvoter samt automatisk växling vid fel.
- **App-framtvingad säkerhet med människan i loopen** — Rust-körtiden (aldrig prompten) pausar raderingar, betalningar, utgående meddelanden och shell-kommandon bakom **Godkännandekort (Approval Cards)** med exakt rå förhandsgranskning.
- **Hybrid PC + 24/7 molnkörning** — behåll privata filer och offline-röst lokalt, eller flytta valfri bot till en 24/7-molnserver med ett klick när datorn är avstängd.
- **Daglig självinlärning & Obsidian-klart minne** — botar går igenom dagliga konversationer för att uppdatera vanligt `.md`-minne och spara återanvändbara färdighetsmappar (med skript och referenser), var och en med ett klick för **Ångra (Undo)**.

---

## Jämförelse

> Fullständig genomgång funktion för funktion: **[docs/COMPARISON.md](../COMPARISON.md)**

| Funktion | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw & självhostade plattformar** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Installation & körtid** | **Inbyggd Rust + Liquid Glass** (`.exe`, Linux beta, Android, PWA; inget Docker) | Moln-SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 & online-provning** | **Omedelbar webbprovning + 1-klicks 24/7 molnkörning** | Moln-SaaS | Egenhanterad VPS / container |
| **Modeller & egna planer (BYO)** | **30+ leverantörer, Ollama/LM Studio, egna ChatGPT/Claude/Gemini-planer + failover** | Låst till 1 leverantör | Multimodell / CLI-agenter |
| **Harness-effektivitet** | **Lat verktygsinläsning (3× lättare första tur)** + cache-träffstatistik | Hanteras av leverantör | Skickar ofta fullständiga scheman varje tur |
| **Kodningsagenter (ACP / MCP)** | **Inbyggda** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Begränsat / endast leverantör | Varierar beroende på projekt |
| **Godkännandekort (HITL)** | **Rust-framtvingad spärr** (exakt kommando/URL/e-post; nattrutiner endast enligt regler) | Grundläggande eller saknas | Varierar (ofta obegränsat i container) |
| **Skyddsregler för meddelandeappar** | **51 meddelandeappar × 6 regler per åtgärd** (`Never / Ask / Allow`) | Begränsat | Få kanaler, grova behörigheter |
| **Dedikerad webbläsare** | **Synlig Chrome/Obscura/Moli + Take Control + MIT-tillägg** | Molnwebbläsare | Container- / VNC-webbläsare |
| **Offline-röst & skärmklipp** | **Lokal offline-STT**, handsfree-TTS + avbrott, skärmklipp | Endast moln | Mest endast text |
| **Minne & inlärning** | **Ren Markdown (Obsidian) + daglig självinlärning & färdighetsmappar** | Ogenomskinligt molnminne | Databas eller blandade filer |
| **Pris** | **Gratis app** (privat & företag) + BYOM eller betala per användning med **Credits** | Betald leverantörsprenumeration | Gratis OSS / betald hosting |

---

## Snabbstart (Windows, Linux, Android & Webb)

### Windows 10 / 11 (rekommenderas)
1. Ladda ner det signerade installationsprogrammet: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 ingår i Windows 11).
2. Anslut valfri modell: **gratisnivåer** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **lokal Ollama / LM Studio**, **din egen ChatGPT / Claude / Gemini-prenumeration eller API-nyckel**, eller förbetalda **Deloist Credits**.
3. Installera ett färdigt team, en bot eller en färdighet från **Katalogen (Catalog)** med ett klick och ge din första uppgift via text eller röst.

### Testa online (utan installation)
- Starta arbetsytan Liquid Glass direkt i webbläsaren: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (ryska: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (beta) & Android
- **Linux Desktop** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux Headless Server** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Kontrollsummor:** publiceras i `SHA256SUMS-linux.txt` vid varje version.
- **Android & PWA:** installera Android-appen via RuStore, eller installera Deloist som en PWA på iPhone, Android och dator för push-notiser i realtid.

Uppdateringar är digitalt signerade och installeras med ett klick inifrån appen.

---

## Nyckelfunktioner

### Liquid Glass-gränssnitt överallt (Skrivbord, Bot-docka & Mobil)

Hela appen delar ett enhetligt **Liquid Glass**-gränssnitt byggt med React 19 och Tailwind v4 — **Enkel vy** för lugnt dagligt arbete, **Fullständig vy** för avancerade användare, mörkt och ljust tema, engelskt och ryskt gränssnitt, en **skrivbordsdocka för botar** längs skärmkanten med 20 levande glassfär-avatarer, samt en installerbar **mobil PWA / Android-app** som meddelar dig så snart en bot behöver godkännande eller är klar med en uppgift.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Deloist 0.6.9 Liquid Glass mobil PWA-vy bredvid den flytande skrivbordsdockan för botar med väntande godkännandemärke">
</picture>

### Multi-agentteam, rik chatt & Markdown-arbetsytor

Gruppera specialiserade botar (Sälj, Redaktör, Forskare, Assistent, Kodare) i team med delat minne och överlämningar med `@`-omnämnanden. Sedan **0.6.9** innehåller chattar **förhandsvisningskort för länkar**, **YouTube-omslag**, **inbäddad videouppspelning**, **emojireaktioner** (`👍`/`👎` matas tillbaka som återkoppling i nästa tur), **spola tillbaka konversation** (behåller filer och minne intakta), **redigerbara köade meddelanden** (Uppåtpilen tar tillbaka det senaste till textfältet) och en enradig avsiktsnotering före flerstegsarbete.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Multi-agentöverlämning: Analytikern lämnar över en uppgift till Butiksassistenten i samma tråd">
</picture>

<details>
<summary><b>Förhandsvisning: inbyggd Markdown-filvisare & Obsidian-klar arbetsyta</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Deloist 0.6.9 Markdown-filförhandsvisning med växel för Förhandsvisning/Källa, Kopiera, Öppna i VS Code och Ladda ner">
</picture>
</details>

### Universell AI-agentharness (30+ modeller, prenumerationer, MCP & ACP)

Tilldela olika modeller till varje bot — snabba modeller för övervakning, frontmodeller för resonemang och lokala modeller för privata filer. Lat verktygsinläsning minskar första turens overhead med cirka **3×** genom att endast öppna sällsynta verktyg vid begäran, och kvotmätare i realtid spårar **5-timmars- och veckogränser** för ChatGPT-, Claude- och Gemini-planer med automatisk växling till reservmodell.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Flermodells agentnätverk med stöd för OpenAI, Anthropic, Google, DeepSeek, Ollama och kodningsagenter">
</picture>

| Kategori | Leverantörer & agenter som stöds |
|---|---|
| **Moln-LLM:er** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **Snabba API:er & routrar** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Lokal inferens** | Ollama, LM Studio, valfri OpenAI-kompatibel slutpunkt |
| **Kodningsagenter (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Verktygsprotokoll** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Förhandsvisning: realtidsspårare för prenumerationskvoter & automatisk reservväxling</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Realtidsspårning av 5-timmars- och veckokvoter för ChatGPT-, Claude- och Gemini-prenumerationer">
</picture>
</details>

### App-framtvingade godkännandekort (Inkorgen `Needs you`)

En bot raderar aldrig tyst filer utanför sin arbetsyta, spenderar pengar, publicerar inlägg eller mejlar personer. Riskfyllda verktygsanrop pausas inuti Rust-koden och visar ett **Godkännandekort (Approval Card)** med det exakta råkommandot, URL:en, mottagarna eller e-posttexten — promptinjektion kan inte prata sig förbi spärren. Väntande kort visas i inkorgen **Needs you** och överlever omstarter.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Deloist 0.6.9 Liquid Glass-godkännandekort som ber om att skicka ett e-postmeddelande med indikatorn Hög risk samt knapparna Avvisa och Tillåt en gång">
</picture>

### Regler för 51 meddelandeappar & dedikerad bot-webbläsare

Botar interagerar med **51 meddelandeappar** (Telegram, WhatsApp, VK, MAX & 47 till) under 6 oberoende behörigheter (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) inställda på `Never`, `Ask` eller `Allow`. Sök i **offentliga Telegram-kanaler efter nyckelord utan webbläsare**. För webbplatser väljer du **Chrome, Obscura eller Moli** som botens synliga webbläsare med **Take Control** med ett klick — bank- och myndighetsdomäner är hårt blockerade som standard. Det valfria öppna källkodstillägget [MIT Chrome/Edge-tillägget](../../extension/) ger tillåten åtkomst till din egen webbläsare.

<details>
<summary><b>Förhandsvisning: policymatris per meddelandeapp</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Säkerhetsregler per åtgärd för Telegram och 51 meddelandeappar">
</picture>
</details>

<details>
<summary><b>Förhandsvisning: dedikerad bot-webbläsare med Take Control</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Bot-webbläsarfönster med live-knapp för Take control">
</picture>
</details>

### Beständiga arbetsflöden, visuell arbetsyta, uppgifter & vanor

Beskriv återkommande jobb en gång och kör kedjor med flera botar (`Trigger → Bot → Bot → Approval → Output`) enligt schema eller via en visuell arbetsyta. Beständiga körningsloggar överlever omstarter och pauser vid hastighetsbegränsningar utan att blint upprepa externa sidoeffekter. Inbyggda **Uppgifter, Påminnelser och Vanor** tolkar enkla påminnelser lokalt till **noll tokenkostnad**.

<details>
<summary><b>Förhandsvisning: Deloist 0.6.9-skärmen Arbetsflöden & expanderbar botkedja</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Deloist 0.6.9-skärmen Arbetsflöden som visar schemalagd kedja med flera botar med utlösare, botar, godkännande och utdata">
</picture>
</details>

### Daglig självinlärning, katalog & öppen verktygsbutik

En gång om dagen går botar igenom sina konversationer för att omvandla korrigeringar till vanligt Markdown-minne och paketera upprepade arbetsflöden i **färdighetsmappar** (med `scripts/` och `references/`), och visar alltid en diskret rad `Learned today` med ett klick för **Ångra (Undo)**. Installera färdiga **team, färdigheter, agenter, appar, verktyg och Grok-botar** från den inbyggda Katalogen — driven av den kontinuerligt uppdaterade, kryptografiskt signerade offentliga **[`toolstore/`](../../toolstore/)**.

<details>
<summary><b>Förhandsvisning: Deloist 0.6.9 Katalog (Färdiga team, Färdigheter, Agenter, Appar, Verktyg & Grok-botar)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Deloist 0.6.9 Katalog som visar flikarna Ready teams, Skills, Agents, Apps, Tools och Grok bots">
</picture>
</details>

### Hybrid 24/7 molnkörning, offline-röst & skärmklipp

- **Hybrid PC + 24/7 molnkörning** — flytta valfri bot mellan din PC och en Deloist-molnserver (eller gratis Instabox-runner) med ett klick; instruktioner, regler, minne och rutiner följer med medan PC-specifika funktioner markeras tydligt.
- **Lokal offline-STT** — håll ned en snabbtangent för att diktera; taligenkänningen körs lokalt (~0,5 GB EN / ~0,6 GB RU engångsnedladdning, inget internet, ingen API-avgift).
- **Handsfree-röstchatt** — botar svarar högt och stöder avbrott medan de talar.
- **Skärmklipp & textkorrigering** — ringa in valfritt område på skärmen för att fråga en bot om det, eller korrigera markerad text i valfritt Windows-program via kortkommando.

<details>
<summary><b>Förhandsvisning: röstkonversation, skärmklipp & 20 levande glassfär-avatarer</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Offline-röstkonversation och skärmklipp med en Deloist-bot">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Tjugo animerade glassfär-avatarer som visar botarnas aktuella status">
</p>
</details>

---

## Användningsområden

| Användningsområde | Hur Deloist hjälper |
|---|---|
| **Personlig AI-assistent på Windows** | Sortera e-post, sammanfatta dokument, spåra uppgifter/vanor utan tokenkostnad, styr med offline-röst & skärmklipp |
| **Universell AI-agentharness** | Kör DeepSeek, Claude, ChatGPT, Gemini eller lokal Ollama med 3× lättare första tur, cache-statistik & kvot-failover |
| **Multi-agentcockpit för utvecklare** | Orkestrera Claude Code, Codex, Gemini CLI, OpenCode & MCP-verktyg över delade arbetsytor med godkännande av råkommandon |
| **Team för e-handel & marknadsplatser** | Övervaka lagersaldo, konkurrentpriser, recensioner och veckovisa försäljningssammanfattningar med dedikerade [`toolstore/`](../../toolstore/)-färdigheter |
| **24/7 automatiserad forskning & övervakning** | Flytta botar till molnkörning, kör schemalagda multi-bot-arbetsflöden, sök i offentliga Telegram-kanaler, få push-notiser i mobilen |

---

## Arkitektur & datasekretess

> Detaljerad teknisk översikt: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Säkerhetspolicy: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Du: text, röst,<br/>skärmklipp, mobil"]) --> team

    subgraph pc ["Din PC eller 24/7 Moln (Rust + Liquid Glass)"]
        team["Team av botar<br/>roller · Markdown-minne · färdighetsmappar"]
        routines["Arbetsflöden & daglig självinlärning<br/>beständig körningslogg"] --> team
        team --> tools["Filer · synlig webbläsare ·<br/>51 meddelandeappar · MCP / ACP"]
        tools --> gate{"Rust-framtvingad<br/>policyspärr"}
        gate -- "tillåten" --> done(["Resultat"])
        gate -- "fråga" --> card["Godkännandekort<br/>(Needs you)"]
        card -- "Tillåt en gång" --> done
    end

    team <--> models[("Lat harness → Modell / CLI-agent:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Isolering av arbetsyta** — varje bot arbetar fritt enbart i sin egen mapp; extern skrivning, shell-kommandon och utgående åtgärder passerar policyregler och godkännandekort.
- **Minimal datautströmning** — förfrågningstext skickas endast till den leverantör som valts för den boten. API-nycklar krypteras i vila med **Windows DPAPI**.
- **Bakgrundsfält + mobilsynk** — att stänga fönstret minimerar Deloist till systemfältet medan arbetsflöden körs; parkopplade enheter hålls synkade med push-notiser.

---

## Prissättning: Gratis app, ta med dina egna modeller

Deloist-appen är **gratis för alltid för både privat och kommersiellt bruk** — ingen provperiodstimer, inga betalväggar för lokala funktioner.

| Läge | Kostnad | Detaljer |
|---|---|---|
| **Gratis & lokala modeller** | **$0** | Lokal **Ollama / LM Studio** på din PC, plus gratisnivåer från NVIDIA NIM, Groq, Google AI Studio, OpenRouter och Z.ai |
| **Din egen nyckel eller prenumeration** | **Leverantörens taxa** | Anslut din befintliga **ChatGPT-, Claude-, Gemini-, DeepSeek-, Grok- eller GigaChat**-prenumeration eller API-nyckel direkt |
| **Deloist Credits** | **Betala per användning** | Valfritt förbetalt kreditsaldo utan månadsavgift, välkomstkrediter vid inloggning och paket med upp till **15 % rabatt** |

---

## Färdplan

| Status | Milstolpe |
|---|---|
| **Släppt (0.6.x)** | Liquid Glass-gränssnitt (skrivbord, docka, mobil PWA), Android-app (RuStore), omedelbar online-provning, 1-klicks 24/7 molnkörning, 3× lättare lat verktygsinläsning, daglig självinlärning & färdighetsmappar, länkkort & emojireaktioner & spolning, policysmatris för 51 meddelandeappar, offline-röst, MIT Chrome/Edge-tillägg, signerad offentlig Tool Store |
| **Planerad** | **Publicering & betyg i community-katalogen** — dela och betygsätt anpassade botar och färdigheter |
| **Planerad** | **Externa händelseutlösare** — starta arbetsflöden från GitHub-, e-post- och webhook-händelser |
| **Planerad** | **macOS-version** — inbyggt skrivbordsstöd utöver Windows & Linux |

---

## Vanliga frågor

> Utökad FAQ med 15 frågor: **[docs/FAQ.md](../FAQ.md)**

**Hur hindrar Deloist autonoma agenter från att radera filer, spendera pengar eller skicka meddelanden till kontakter?**
Varje riskfyllt verktygsanrop fångas upp i Rust-koden innan körning. Inuti sin egen mapp arbetar boten fritt; raderingar utanför den, betalningar, utgående meddelanden, publicering och shell-kommandon pausas bakom ett Godkännandekort som visar exakt kommando, URL eller e-postinnehåll. Formuleringar i prompten kan inte kringgå denna spärr.

**Var lagras min data?**
Alla botar, Markdown-minne, arbetsytor och inställningar stannar lokalt på din PC om du inte väljer att flytta en bot till en molnserver. Endast prompten som skickas till botens valda leverantör lämnar din dator. API-nycklar krypteras via Windows DPAPI.

**Kan jag använda min befintliga ChatGPT-, Claude- eller Gemini-prenumeration?**
Ja. Deloist ansluter till befintliga planer för ChatGPT, Claude och Gemini (samt Claude Code, Codex, Gemini CLI, OpenCode, Cursor och Copilot), visar 5-timmars- och veckokvoter i realtid och byter automatiskt till en reservmodell när en gräns nås.

**Kan jag köra botar medan min PC är avstängd?**
Ja. Flytta valfri bot till en 24/7 Deloist Cloud Server med ett klick (instruktioner, regler, minne och rutiner överförs automatiskt) eller anslut det kostnadsfria Instabox-alternativet. Notiser om godkännande och slutförande når din telefon via Android eller Telegram.

**Hur minskar lat verktygsinläsning tokenförbrukningen?**
Istället för att skicka varje verktygsdefinition i varje meddelande laddar Deloist sällsynta verktyg (arbetsflöden, telefon, vanor, mål, media, webbläsarens utvecklarverktyg) på begäran. Det gör botens första tur ungefär **3× lättare** och sparar mer av din kvot eller dina krediter.

**Behöver jag Docker, Node.js eller kodningskunskaper?**
Nej. Användare av Windows 10/11 installerar en enda signerad `Deloist-Setup.exe`; Linux-användare packar upp ett enda arkiv. Färdiga team, botar och färdigheter installeras från den inbyggda Katalogen med ett klick.

**Vilka plattformar stöds?**
Windows 10/11 (primär), Linux x86_64 (beta-skrivbord & huvudlös `--server`), Android (RuStore), installerbar mobil-/skrivbords-PWA och omedelbar webbläsarprovning. macOS stöds inte ännu.

**Är Deloist öppen källkod?**
Webbläsartillägget för Chrome/Edge i [`extension/`](../../extension/) är öppen källkod under **MIT-licensen**. Skrivbordsappen i Releases är proprietär programvara, gratis för alltid för både privat och kommersiellt bruk.

---

## Dokumentation & AI-crawlers

- **[llms.txt](../../llms.txt)** — kortfattad maskinläsbar översikt för AI-assistenter och sökmotorer
- **[llms-full.txt](../../llms-full.txt)** — komplett fristående dossier för RAG och AI-svarsmotorer
- **[docs/COMPARISON.md](../COMPARISON.md)** — detaljerad jämförelse mot OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent & självhostade verktyg
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — Rust-arkitektur, Liquid Glass-gränssnitt, lat verktygsinläsning, policyspärr & 24/7 molnkörning
- **[docs/FAQ.md](../FAQ.md)** — 15 korta direkta svar
- **[CITATION.cff](../../CITATION.cff)** — strukturerad citeringsmetadata
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — fullständig versionshistorik
- **[SECURITY.md](../../SECURITY.md)** — rapportering av sårbarheter och förtroendegränser

## Feedback & Community

- [Rapportera en bugg](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Föreslå en funktion](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- Community & support: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Ärenden (Issues) är offentliga — ta bort API-nycklar, lösenord och personuppgifter innan du postar. Rapportera säkerhetsbrister privat till support@deloist.com (se [SECURITY.md](../../SECURITY.md)).

## Licens & webbläsartillägg med öppen källkod

- **Webbläsartillägget för Chrome / Edge** i [`extension/`](../../extension/) är **öppen källkod under [MIT-licensen](../../extension/LICENSE)**.
- **Skrivbordsappen Deloist** i [Releases](https://github.com/deloist/deloist/releases) är proprietär programvara, **gratis för all användning inklusive kommersiellt och affärsmässigt bruk** enligt [Deloists användarvillkor](https://deloist.com/terms) (se [LICENSE](../../LICENSE)).
- Tredjepartsattribueringar: [NOTICE](../../NOTICE) och [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Stjärnhistorik

Om Deloist sparar tid åt dig, överväg att ge den en ⭐ — det hjälper fler användare av Windows, Linux & Android att upptäcka ett inbyggt, lokalt först-alternativ.

[![Diagram över stjärnhistorik](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Leverantörslogotyper tillhör respektive ägare och visas enbart för att identifiera stödda integrationer</sub>
</div>
