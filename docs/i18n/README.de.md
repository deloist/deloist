<div align="center">

<img src="../images/bots.webp" width="380" alt="Deloist-KI-Bots: Glaskugeln mit leuchtenden Augen, die lächeln, nachdenken, suchen und schlafen">

# Deloist

**Local-first KI-Agententeam & universeller KI-Agenten-Harness — entwickelt in Rust mit Liquid Glass UI.**<br>
Native Apps für **Windows 10/11, Linux (Beta), Android & 24/7-Cloud** — die Alternative zu **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork** und **Muse**.

Betreiben Sie ein dauerhaftes Team aus KI-Agenten mit **Ihren eigenen Modellen und Abonnements** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP & ACP) — mit **3× leichteren ersten Zügen**, **app-erzwungenen Freigabekarten**, **51 Messenger-Regeln**, **dedizierter Browser-Steuerung**, **täglichem Selbstlernen**, **Offline-Spracheingabe** und **Obsidian-kompatiblem Markdown-Speicher**.

[![Neueste Version](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![Plattformen](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#schnellstart-windows-linux-android--web)
[![Entwickelt mit Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#architektur--datenschutz)
[![Kostenlose App](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#preise-kostenlose-app-eigene-modelle)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Für Windows herunterladen](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Online testen (ohne Installation)](https://my.deloist.com/cloud)** ·
**[Linux (Beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Website](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[Changelog](../../CHANGELOG.en.md) ·
[Vergleich](../COMPARISON.md) ·
[Architektur](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Warum Deloist](#warum-deloist) · [Vergleich](#vergleich) · [Schnellstart](#schnellstart-windows-linux-android--web) · [Funktionen](#wichtigste-funktionen) · [Anwendungsfälle](#anwendungsfälle) · [Architektur](#architektur--datenschutz) · [Preise](#preise-kostenlose-app-eigene-modelle) · [Roadmap](#roadmap) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Deloist 0.6.9 Liquid Glass Desktop-App: Seitenleiste für das Multi-Agenten-Team, erweitertes Arbeitsprotokoll, Markdown-Antwort mit Emoji-Reaktionen und aufgeräumtes Eingabefeld">
</picture>

## Warum Deloist

Die meisten KI-Agenten-Tools erzwingen einen schlechten Kompromiss: **geschlossene Cloud-Bots** binden Sie an einen Anbieter und speichern Ihre Daten auf dessen Servern, während **Self-Hosted-Plattformen** Docker, Postgres, Node 24 und fragile Terminal-Setups voraussetzen.

**Deloist** ist eine **einzige native Rust-Anwendung** mit moderner **Liquid Glass UI** (WebView2 unter Windows, WebKitGTK unter Linux, Headless `--server`, mobile PWA und Android-App), die ein **dauerhaftes Multi-Agenten-Team auf Ihrem PC — oder rund um die Uhr in der Cloud** betreibt:

- **Kein Infrastruktur-Overhead** — installieren Sie eine einzige signierte `.exe` (kein Docker, kein Electron-Ballast, kein Postgres) oder öffnen Sie die sofortige Browser-Testversion ganz ohne Installation.
- **Universeller KI-Agenten-Harness (3× leichterer erster Zug)** — Lazy Tool Loading lädt seltene Werkzeuge erst bei Bedarf, statt jeden Prompt aufzublähen, und Live-Statistiken zum Prompt-Cache halten lange Läufe schnell und günstig.
- **Jedes Modell & jeder Coding-Agent in einem Team** — kombinieren Sie ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio sowie **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** über **MCP** und **ACP** mit Live-Tracking der 5h-/Wochenlimits und automatischem Failover.
- **App-erzwungene Human-in-the-Loop-Sicherheit** — die Rust-Laufzeitumgebung (niemals der Prompt) pausiert Löschvorgänge, Zahlungen, ausgehende Nachrichten und Shell-Befehle hinter **Freigabekarten** mit exakter Rohvorschau.
- **Hybrid-PC + 24/7 Cloud Runner** — behalten Sie private Dateien und Offline-Spracheingabe lokal oder verschieben Sie jeden Bot per Klick auf einen 24/7-Cloud-Server, wenn Ihr Computer ausgeschaltet ist.
- **Tägliches Selbstlernen & Obsidian-fähiger Speicher** — Bots werten tägliche Gespräche aus, aktualisieren einfachen `.md`-Speicher und speichern wiederverwendbare Skill-Ordner (mit Skripten & Referenzen), jeweils mit Ein-Klick-**Rückgängig**.

---

## Vergleich

> Vollständiger Funktionsvergleich: **[docs/COMPARISON.md](../COMPARISON.md)**

| Funktion | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw & Self-Hosted-Plattformen** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Setup & Laufzeit** | **Natives Rust + Liquid Glass** (`.exe`, Linux Beta, Android, PWA; ohne Docker) | Cloud-SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 & Online-Test** | **Sofortiger Web-Test + 1-Klick 24/7 Cloud Runner** | Cloud-SaaS | Selbst verwalteter VPS / Container |
| **Modelle & BYO-Tarife** | **30+ Anbieter, Ollama/LM Studio, eigene ChatGPT-/Claude-/Gemini-Tarife + Failover** | An 1 Anbieter gebunden | Multi-Modell / CLI-Agenten |
| **Harness-Effizienz** | **Lazy Tool Loading (3× leichterer erster Zug)** + Cache-Hit-Statistik | Anbieterverwaltet | Sendet oft bei jedem Zug alle Schemas |
| **Coding-Agenten (ACP / MCP)** | **Integriert** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Eingeschränkt / nur ein Anbieter | Je nach Projekt unterschiedlich |
| **Freigabekarten (HITL)** | **Von Rust erzwungenes Gate** (exakter Befehl/URL/E-Mail; Nachtroutinen nur nach Regeln) | Einfach oder nicht vorhanden | Unterschiedlich (im Container oft uneingeschränkt) |
| **Messenger-Schutzregeln** | **51 Messenger × 6 Regeln pro Aktion** (`Nie / Fragen / Erlauben`) | Eingeschränkt | Wenige Kanäle, grobe Berechtigungen |
| **Dedizierter Browser** | **Sichtbarer Chrome/Obscura/Moli + Kontrolle übernehmen + MIT-Erweiterung** | Cloud-Browser | Container- / VNC-Browser |
| **Offline-Sprache & Snip** | **Lokales Offline-STT**, Freisprech-TTS + Barge-in, Bildschirmausschnitt | Nur Cloud | Meist nur Text |
| **Speicher & Lernen** | **Reines Markdown (Obsidian) + tägliches Selbstlernen & Skill-Ordner** | Intransparenter Cloud-Speicher | DB oder gemischte Dateien |
| **Preis** | **Kostenlose App** (privat & geschäftlich) + BYOM oder nutzungsbasierte **Credits** | Bezahlte Anbieter-Abos | Kostenlose OSS / bezahltes Hosting |

---

## Schnellstart (Windows, Linux, Android & Web)

### Windows 10 / 11 (empfohlen)
1. Signierten Installer herunterladen: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 ist in Windows 11 enthalten).
2. Beliebiges Modell verbinden: **kostenlose Kontingente** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **lokales Ollama / LM Studio**, **Ihr eigenes ChatGPT- / Claude- / Gemini-Abo bzw. API-Schlüssel** oder vorab aufgeladene **Deloist Credits**.
3. Installieren Sie ein fertiges Team, einen Bot oder einen Skill per Klick aus dem **Katalog** und geben Sie Ihre erste Aufgabe per Text oder Sprache auf.

### Online testen (ohne Installation)
- Starten Sie den Liquid Glass-Arbeitsbereich direkt im Browser: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (Russisch: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (Beta) & Android
- **Linux Desktop** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux Headless-Server** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Prüfsummen:** werden bei jedem Release in `SHA256SUMS-linux.txt` veröffentlicht.
- **Android & PWA:** installieren Sie die Android-App über RuStore oder installieren Sie Deloist als PWA auf iPhone, Android und Desktop für Live-Push-Benachrichtigungen.

Updates sind digital signiert und werden mit einem Klick direkt in der App installiert.

---

## Wichtigste Funktionen

### Liquid Glass UI überall (Desktop, Bot-Dock & Mobil)

Die gesamte App nutzt eine einheitliche **Liquid Glass**-Oberfläche auf Basis von React 19 und Tailwind v4 — **Simple-Ansicht** für ruhiges tägliches Arbeiten, **Full-Ansicht** für Power-User, Dark- & Light-Themes, englische & russische UI, ein seitliches **Desktop Bot-Dock** mit 20 lebendigen Glaskugel-Avataren und eine installierbare **mobile PWA / Android-App**, die Sie benachrichtigt, sobald ein Bot eine Freigabe benötigt oder eine Aufgabe beendet hat.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Deloist 0.6.9 Liquid Glass mobile PWA-Ansicht neben dem schwebenden Desktop-Bot-Dock mit Hinweis auf ausstehende Freigabe">
</picture>

### Multi-Agenten-Team, Rich Chat & Markdown-Arbeitsbereiche

Gruppieren Sie spezialisierte Bots (Vertrieb, Redaktion, Recherche, Assistenz, Programmierung) in Teams mit gemeinsamem Speicher und `@`-Erwähnungs-Übergaben. Seit **0.6.9** bieten Chats **Link-Vorschaukarten**, **YouTube-Cover**, **Inline-Videowiedergabe**, **Emoji-Reaktionen** (`👍`/`👎` fließen in den nächsten Zug ein), **Gesprächs-Rückspulen** (Dateien und Speicher bleiben erhalten), **bearbeitbare Nachrichten in der Warteschlange** (Pfeil nach oben holt die letzte zurück ins Eingabefeld) sowie eine einzeilige Absichtsnotiz vor mehrstufigen Aufgaben.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Multi-Agenten-Übergabe: Der Analyst übergibt eine Aufgabe im selben Thread an den Store-Assistenten">
</picture>

<details>
<summary><b>Vorschau: integrierter Markdown-Dateibetrachter & Obsidian-fähiger Arbeitsbereich</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Deloist 0.6.9 Markdown-Dateivorschau mit Umschalter Vorschau/Quelltext, Kopieren, In VS Code öffnen und Herunterladen">
</picture>
</details>

### Universeller KI-Agenten-Harness (30+ Modelle, Abonnements, MCP & ACP)

Weisen Sie jedem Bot ein eigenes Modell zu — schnelle Modelle für Monitoring, Frontier-Modelle für komplexes Denken, lokale Modelle für private Dateien. Lazy Tool Loading reduziert den Overhead des ersten Zugs um **~3×**, indem seltene Werkzeuge erst bei Bedarf geöffnet werden, und Live-Kontingentanzeigen überwachen **5-Stunden- und Wochenlimits** für ChatGPT-, Claude- und Gemini-Tarife mit automatischem Failover auf ein Backup-Modell.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Multi-Modell-Agentennetzwerk mit Unterstützung für OpenAI, Anthropic, Google, DeepSeek, Ollama und Coding-Agenten">
</picture>

| Kategorie | Unterstützte Anbieter & Agenten |
|---|---|
| **Cloud-LLMs** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **Schnelle APIs & Router** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Lokale Inferenz** | Ollama, LM Studio, jeder OpenAI-kompatible Endpunkt |
| **Coding-Agenten (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Tool-Protokolle** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Vorschau: Live-Tracking der Abo-Kontingente & automatischer Fallback</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Live-Tracking von 5-Stunden- und Wochenkontingenten für ChatGPT-, Claude- und Gemini-Abonnements">
</picture>
</details>

### App-erzwungene Freigabekarten (Posteingang „Braucht dich“)

Ein Bot löscht niemals stillschweigend Dateien außerhalb seines Arbeitsbereichs, gibt kein Geld aus, veröffentlicht keine Beiträge und sendet keine E-Mails ohne Freigabe. Riskante Tool-Aufrufe pausieren im Rust-Code und zeigen eine **Freigabekarte** mit dem exakten Rohbefehl, der URL, den Empfängern oder dem E-Mail-Text — Prompt-Injection kann diese Schranke nicht überwinden. Ausstehende Karten erscheinen im Posteingang **Braucht dich** und bleiben auch nach Neustarts erhalten.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Deloist 0.6.9 Liquid Glass Freigabekarte zum Senden einer E-Mail mit Hinweis Hohes Risiko sowie den Schaltflächen Ablehnen und Einmal erlauben">
</picture>

### 51-Messenger-Regeln & dedizierter Bot-Browser

Bots interagieren mit **51 Messengern** (Telegram, WhatsApp, VK, MAX & 47 weitere) unter 6 unabhängigen Berechtigungen (`Lesen`, `Gruppen beitreten`, `In Gruppen posten`, `Direktnachrichten senden`, `Dateien senden`, `Nachrichten löschen`), einstellbar auf `Nie`, `Fragen` oder `Erlauben`. Durchsuchen Sie **öffentliche Telegram-Kanäle nach Stichwörtern ganz ohne Browser**. Für Websites wählen Sie **Chrome, Obscura oder Moli** als sichtbaren Bot-Browser mit Ein-Klick-**Kontrolle übernehmen** — Bank- und Behördendomains sind standardmäßig fest blockiert. Eine optionale Open-Source-[MIT-Chrome/Edge-Erweiterung](../../extension/) gewährt freigegebenen Zugriff auf Ihren eigenen Browser.

<details>
<summary><b>Vorschau: Regelmatrix pro Messenger</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Sicherheitsregeln pro Aktion für Telegram und 51 Messenger">
</picture>
</details>

<details>
<summary><b>Vorschau: dedizierter Bot-Browser mit Kontrolle übernehmen</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Bot-Browser-Fenster mit Live-Schaltfläche Kontrolle übernehmen">
</picture>
</details>

### Robuste Workflows, visueller Canvas, Aufgaben & Gewohnheiten

Beschreiben Sie wiederkehrende Aufgaben einmalig und führen Sie Multi-Bot-Ketten (`Auslöser → Bot → Bot → Freigabe → Ausgabe`) zeitgesteuert oder über einen visuellen Canvas aus. Robuste Ausführungsprotokolle überstehen Neustarts und Rate-Limit-Pausen, ohne externe Nebeneffekte blind zu wiederholen. Integrierte **Aufgaben, Erinnerungen und Gewohnheiten** erkennen einfache Erinnerungen lokal bei **null Token-Kosten**.

<details>
<summary><b>Vorschau: Deloist 0.6.9 Workflows-Ansicht & erweiterbare Bot-Kette</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Deloist 0.6.9 Workflows-Ansicht mit geplanter Multi-Bot-Kette samt Auslöser, Bots, Freigabe und Ausgabe">
</picture>
</details>

### Tägliches Selbstlernen, Katalog & offener Tool Store

Einmal täglich werten Bots ihre Gespräche aus, verwandeln Korrekturen in einfachen Markdown-Speicher und verpacken wiederkehrende Abläufe in **Skill-Ordner** (mit `scripts/` und `references/`), wobei stets eine dezente Zeile `Heute gelernt` mit Ein-Klick-**Rückgängig** angezeigt wird. Installieren Sie fertige **Teams, Skills, Agenten, Apps, Tools und Grok-Bots** aus dem integrierten Katalog — gestützt auf den laufend aktualisierten, kryptografisch signierten öffentlichen **[`toolstore/`](../../toolstore/)**.

<details>
<summary><b>Vorschau: Deloist 0.6.9 Katalog (Fertige Teams, Skills, Agenten, Apps, Tools & Grok-Bots)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Deloist 0.6.9 Katalog mit Tabs für Fertige Teams, Skills, Agenten, Apps, Tools und Grok-Bots">
</picture>
</details>

### Hybrider 24/7 Cloud Runner, Offline-Sprache & Bildschirmausschnitt

- **Hybrid-PC + 24/7 Cloud Runner** — verschieben Sie jeden Bot per Klick zwischen Ihrem PC und einem Deloist-Cloud-Server (oder dem kostenlosen Instabox-Runner); Anweisungen, Regeln, Speicher und Routinen wandern mit, während reine PC-Funktionen klar gekennzeichnet sind.
- **Lokales Offline-STT** — halten Sie einen Hotkey gedrückt, um zu diktieren; die Spracherkennung läuft lokal (~0,5 GB EN / ~0,6 GB RU einmaliger Download, kein Internet, keine API-Gebühr).
- **Freisprech-Sprachchat** — Bots antworten laut und unterstützen Barge-in-Unterbrechungen.
- **Bildschirmausschnitt & Textkorrektur** — umrahmen Sie einen beliebigen Bereich, um einen Bot dazu zu befragen, oder korrigieren Sie markierten Text per Tastenkürzel in jeder Windows-App.

<details>
<summary><b>Vorschau: Sprachgespräch, Bildschirmausschnitt & 20 lebendige Glaskugel-Avatare</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Offline-Sprachgespräch und Bildschirmausschnitt mit einem Deloist-Bot">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Zwanzig animierte Glaskugel-Avatare mit Live-Bot-Zuständen">
</p>
</details>

---

## Anwendungsfälle

| Anwendungsfall | Wie Deloist hilft |
|---|---|
| **Persönlicher KI-Assistent unter Windows** | E-Mails sortieren, Dokumente zusammenfassen, Aufgaben/Gewohnheiten ohne Token verwalten, per Offline-Sprache & Bildschirmausschnitt steuern |
| **Universeller KI-Agenten-Harness** | DeepSeek, Claude, ChatGPT, Gemini oder lokales Ollama mit 3× leichteren ersten Zügen, Cache-Hit-Statistik & Kontingent-Failover nutzen |
| **Multi-Agenten-Cockpit für Entwickler** | Claude Code, Codex, Gemini CLI, OpenCode & MCP-Tools über gemeinsame Arbeitsbereiche mit Freigaben für Rohbefehle orchestrieren |
| **E-Commerce- & Marktplatz-Verkäuferteam** | Lagerbestände, Wettbewerbspreise, Bewertungen und wöchentliche Umsatzberichte mit dedizierten [`toolstore/`](../../toolstore/)-Skills überwachen |
| **Automatisierte 24/7-Recherche & Monitoring** | Bots auf einen Cloud-Runner verlagern, geplante Multi-Bot-Workflows ausführen, öffentliche Telegram-Kanäle durchsuchen und mobile Push-Alerts erhalten |

---

## Architektur & Datenschutz

> Detaillierte technische Übersicht: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Sicherheitsrichtlinie: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Sie: Text, Sprache,<br/>Bildschirmausschnitt, Mobil"]) --> team

    subgraph pc ["Ihr PC oder 24/7-Cloud (Rust + Liquid Glass)"]
        team["Bot-Team<br/>Rollen · Markdown-Speicher · Skill-Ordner"]
        routines["Workflows & tägliches Selbstlernen<br/>robustes Ausführungsprotokoll"] --> team
        team --> tools["Dateien · sichtbarer Browser ·<br/>51 Messenger · MCP / ACP"]
        tools --> gate{"Von Rust erzwungenes<br/>Richtlinien-Gate"}
        gate -- "erlaubt" --> done(["Ergebnis"])
        gate -- "fragen" --> card["Freigabekarte<br/>(Braucht dich)"]
        card -- "Einmal erlauben" --> done
    end

    team <--> models[("Lazy Harness → Modell / CLI-Agent:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Arbeitsbereichs-Isolation** — jeder Bot arbeitet frei nur innerhalb seines eigenen Ordners; externe Schreibvorgänge, Shell-Befehle und ausgehende Aktionen durchlaufen Richtlinienregeln und Freigabekarten.
- **Minimaler Datenabfluss** — Anfragetexte gehen ausschließlich an den für diesen Bot gewählten Anbieter. API-Schlüssel werden im Ruhezustand über **Windows DPAPI** verschlüsselt.
- **Hintergrund-Tray + Mobil-Sync** — beim Schließen des Fensters wird Deloist in das System-Tray minimiert, während Workflows weiterlaufen; gekoppelte Geräte bleiben per Push-Benachrichtigungen synchron.

---

## Preise: Kostenlose App, eigene Modelle

Die Deloist-App ist **dauerhaft kostenlos für die private und geschäftliche Nutzung** — kein Testzeitlimit, keine kostenpflichtig gesperrten lokalen Funktionen.

| Modus | Kosten | Details |
|---|---|---|
| **Kostenlose & lokale Modelle** | **$0** | Lokales **Ollama / LM Studio** auf Ihrem PC sowie kostenlose Kontingente von NVIDIA NIM, Groq, Google AI Studio, OpenRouter und Z.ai |
| **Eigener Schlüssel oder Abo** | **Tarif des Anbieters** | Verbinden Sie Ihr bestehendes **ChatGPT-, Claude-, Gemini-, DeepSeek-, Grok- oder GigaChat**-Abo bzw. Ihren API-Schlüssel direkt |
| **Deloist Credits** | **Pay-as-you-go** | Optionales Prepaid-Guthaben ohne monatliche Gebühr, Startguthaben bei Anmeldung und Pakete mit bis zu **15 % Rabatt** |

---

## Roadmap

| Status | Meilenstein |
|---|---|
| **Veröffentlicht (0.6.x)** | Liquid Glass UI (Desktop, Dock, mobile PWA), Android-App (RuStore), sofortiger Online-Test, 1-Klick 24/7 Cloud Runner, 3× leichteres Lazy Tool Loading, tägliches Selbstlernen & Skill-Ordner, Link-Karten & Emoji-Reaktionen & Rückspulen, 51-Messenger-Regelmatrix, Offline-Sprache, MIT-Chrome/Edge-Erweiterung, signierter öffentlicher Tool Store |
| **Geplant** | **Veröffentlichung & Bewertung im Community-Katalog** — eigene Bots und Skills teilen und bewerten |
| **Geplant** | **Externe Ereignis-Auslöser** — Workflows über GitHub-, E-Mail- und Webhook-Ereignisse starten |
| **Geplant** | **macOS-Build** — native Desktop-Unterstützung über Windows & Linux hinaus |

---

## FAQ

> Ausführliche FAQ mit 15 Fragen: **[docs/FAQ.md](../FAQ.md)**

**Wie verhindert Deloist, dass autonome Agenten Dateien löschen, Geld ausgeben oder Kontakten schreiben?**
Jeder riskante Tool-Aufruf wird vor der Ausführung im Rust-Code abgefangen. Innerhalb seines eigenen Ordners arbeitet ein Bot frei; Löschungen außerhalb davon, Zahlungen, ausgehende Nachrichten, Veröffentlichungen und Shell-Befehle pausieren hinter einer Freigabekarte, die den exakten Befehl, die URL oder den E-Mail-Text anzeigt. Formulierungen im Prompt können diese Schranke nicht umgehen.

**Wo werden meine Daten gespeichert?**
Alle Bots, der Markdown-Speicher, die Arbeitsbereiche und Einstellungen bleiben lokal auf Ihrem PC, sofern Sie einen Bot nicht aktiv auf einen Cloud-Server verschieben. Nur der an den gewählten Anbieter eines Bots gesendete Prompt verlässt Ihren Rechner. API-Schlüssel sind über Windows DPAPI verschlüsselt.

**Kann ich mein bestehendes ChatGPT-, Claude- oder Gemini-Abonnement nutzen?**
Ja. Deloist verbindet sich mit bestehenden ChatGPT-, Claude- und Gemini-Tarifen (sowie Claude Code, Codex, Gemini CLI, OpenCode, Cursor und Copilot), zeigt Live-5-Stunden- und Wochenkontingente an und wechselt bei Erreichen eines Limits automatisch auf ein Backup-Modell.

**Kann ich Bots ausführen, während mein PC ausgeschaltet ist?**
Ja. Verschieben Sie jeden Bot mit einem Klick auf einen 24/7 Deloist Cloud Server (Anweisungen, Regeln, Speicher und Routinen werden automatisch übertragen) oder verbinden Sie die kostenlose Instabox-Option. Freigabe- und Abschlussbenachrichtigungen erreichen Ihr Smartphone über Android oder Telegram.

**Wie reduziert Lazy Tool Loading den Token-Verbrauch?**
Statt bei jeder Nachricht alle Tool-Definitionen mitzusenden, lädt Deloist seltene Werkzeuge (Workflows, Telefon, Gewohnheiten, Ziele, Medien, Browser-Devtools) erst bei Bedarf. Dadurch wird der erste Zug eines Bots rund **3× leichter** und Ihr Kontingent bzw. Guthaben hält länger.

**Brauche ich Docker, Node.js oder Programmierkenntnisse?**
Nein. Windows 10/11-Nutzer installieren eine einzige signierte `Deloist-Setup.exe`; Linux-Nutzer entpacken ein einzelnes Archiv. Fertige Teams, Bots und Skills lassen sich mit einem Klick aus dem integrierten Katalog installieren.

**Welche Plattformen werden unterstützt?**
Windows 10/11 (primär), Linux x86_64 (Beta-Desktop & Headless `--server`), Android (RuStore), installierbare mobile/Desktop-PWA sowie sofortige Browser-Testversion. macOS wird noch nicht unterstützt.

**Ist Deloist Open Source?**
Die Chrome/Edge-Browser-Erweiterung in [`extension/`](../../extension/) ist Open Source unter der **MIT-Lizenz**. Die Desktop-App unter Releases ist proprietäre Software, dauerhaft kostenlos sowohl für den privaten als auch den kommerziellen Einsatz.

---

## Dokumentation & KI-Crawler

- **[llms.txt](../../llms.txt)** — kompakte maschinenlesbare Übersicht für KI-Assistenten und Suchmaschinen
- **[llms-full.txt](../../llms-full.txt)** — vollständiges, eigenständiges Dossier für RAG- und KI-Antwortsysteme
- **[docs/COMPARISON.md](../COMPARISON.md)** — detaillierter Vergleich mit OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent & Self-Hosted-Tools
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — Rust-Architektur, Liquid Glass UI, Lazy Tool Loading, Richtlinien-Gate & 24/7 Cloud Runner
- **[docs/FAQ.md](../FAQ.md)** — 15 prägnante direkte Antworten
- **[CITATION.cff](../../CITATION.cff)** — strukturierte Zitationsmetadaten
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — vollständige Versionshistorie
- **[SECURITY.md](../../SECURITY.md)** — Meldung von Sicherheitslücken und Vertrauensgrenzen

## Feedback & Community

- [Fehler melden](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Funktion vorschlagen](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- Community & Support: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Issues sind öffentlich — entfernen Sie vor dem Posten API-Schlüssel, Passwörter und personenbezogene Daten. Melden Sie Sicherheitslücken vertraulich an support@deloist.com (siehe [SECURITY.md](../../SECURITY.md)).

## Lizenz & Open-Source-Browser-Erweiterung

- Die **Chrome-/Edge-Browser-Erweiterung** in [`extension/`](../../extension/) ist **Open Source unter der [MIT-Lizenz](../../extension/LICENSE)**.
- Die **Deloist Desktop-App** unter [Releases](https://github.com/deloist/deloist/releases) ist proprietäre Software, **kostenlos für jede Nutzung einschließlich kommerzieller und geschäftlicher Zwecke** gemäß den [Deloist-Nutzungsbedingungen](https://deloist.com/terms) (siehe [LICENSE](../../LICENSE)).
- Hinweise zu Drittanbietern: [NOTICE](../../NOTICE) und [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Star-Verlauf

Wenn Ihnen Deloist Zeit spart, freuen wir uns über einen ⭐ — so entdecken noch mehr Windows-, Linux- und Android-Nutzer eine native Local-first-Alternative.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Anbieterlogos gehören ihren jeweiligen Eigentümern und dienen ausschließlich der Kennzeichnung unterstützter Integrationen</sub>
</div>
