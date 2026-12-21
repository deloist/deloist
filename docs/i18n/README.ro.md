<div align="center">

<img src="../images/bots.webp" width="380" alt="Boții AI Deloist: sfere de sticlă cu ochi luminoși care zâmbesc, gândesc, caută și dorm">

# Deloist

**Echipă de agenți AI local-first și harness universal pentru agenți AI — construit în Rust cu interfață Liquid Glass.**<br>
Aplicații native pentru **Windows 10/11, Linux (beta), Android și Cloud 24/7** — alternativa la **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork** și **Muse**.

Rulează o echipă persistentă de agenți AI pe **propriile tale modele și abonamente** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP și ACP) — cu **prime runde de 3× mai ușoare**, **carduri de aprobare impuse de aplicație**, **51 de reguli pentru mesagerie**, **control dedicat al browserului**, **auto-învățare zilnică**, **voce offline** și **memorie Markdown compatibilă cu Obsidian**.

[![Ultima versiune](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Descărcări](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![Platforme](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#pornire-rapidă-windows-linux-android-și-web)
[![Construit în Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#arhitectură-și-confidențialitatea-datelor)
[![Aplicație gratuită](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#prețuri-aplicație-gratuită-propriile-tale-modele)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Descarcă pentru Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Încearcă online (fără instalare)](https://my.deloist.com/cloud)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Site web](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[Jurnal modificări](../../CHANGELOG.en.md) ·
[Comparație](../COMPARISON.md) ·
[Arhitectură](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[De ce Deloist](#de-ce-deloist) · [Comparație](#comparație) · [Pornire rapidă](#pornire-rapidă-windows-linux-android-și-web) · [Capabilități](#capabilități-cheie) · [Cazuri de utilizare](#cazuri-de-utilizare) · [Arhitectură](#arhitectură-și-confidențialitatea-datelor) · [Prețuri](#prețuri-aplicație-gratuită-propriile-tale-modele) · [Plan](#plan-de-dezvoltare) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Aplicația desktop Deloist 0.6.9 Liquid Glass: bară laterală cu echipa multi-agent, jurnal de lucru extins, răspuns Markdown cu reacții emoji și câmp de compunere curat">
</picture>

## De ce Deloist

Majoritatea instrumentelor pentru agenți AI impun un compromis prost: **boții cloud închiși** te blochează la un singur furnizor și îți păstrează datele pe serverele lor, în timp ce **platformele self-hosted** cer Docker, Postgres, Node 24 și configurări fragile în terminal.

**Deloist** este o **singură aplicație nativă în Rust** cu interfață modernă **Liquid Glass UI** (WebView2 pe Windows, WebKitGTK pe Linux, mod headless `--server`, PWA mobil și aplicație Android) care rulează o **echipă multi-agent persistentă pe PC-ul tău — sau 24/7 în cloud**:

- **Zero costuri de infrastructură** — instalează un singur fișier `.exe` semnat (fără Docker, fără Electron greoi, fără Postgres) sau deschide instantaneu versiunea de probă în browser, fără nicio instalare.
- **Harness universal pentru agenți AI (prima rundă de 3× mai ușoară)** — încărcarea leneșă a instrumentelor (lazy tool loading) aduce instrumentele rare doar la cerere în loc să încarce inutil fiecare prompt, iar statisticile live pentru prompt cache mențin rulările lungi rapide și accesibile.
- **Orice model și agent de coding într-o singură echipă** — combină ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio alături de **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** prin **MCP** și **ACP**, cu urmărire în timp real a cotelor la 5 ore/săptămânale și failover automat.
- **Siguranță human-in-the-loop impusă de aplicație** — runtime-ul Rust (niciodată promptul) oprește ștergerile, plățile, mesajele trimise în exterior și comenzile shell în spatele **cardurilor de aprobare** cu previzualizări brute exacte.
- **Hibrid PC + Cloud Runner 24/7** — păstrează fișierele private și vocea offline local, sau mută orice bot pe un server cloud 24/7 cu un singur clic când calculatorul este oprit.
- **Auto-învățare zilnică și memorie pregătită pentru Obsidian** — boții își revizuiesc zilnic conversațiile pentru a actualiza memoria simplă `.md` și a salva foldere reutilizabile de skill-uri (cu scripturi și referințe), fiecare având **Anulare** cu un clic.

---

## Comparație

> Analiză completă funcție cu funcție: **[docs/COMPARISON.md](../COMPARISON.md)**

| Capabilitate | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw și platforme self-hosted** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Instalare și runtime** | **Rust nativ + Liquid Glass** (`.exe`, Linux beta, Android, PWA; fără Docker) | Cloud SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 și probă online** | **Probă web instantanee + Cloud Runner 24/7 cu 1 clic** | Cloud SaaS | VPS / container autogestionat |
| **Modele și abonamente proprii** | **30+ furnizori, Ollama/LM Studio, abonamente ChatGPT/Claude/Gemini proprii + failover** | Blocat la 1 furnizor | Multi-model / agenți CLI |
| **Eficiența harness-ului** | **Lazy tool loading (prima rundă de 3× mai ușoară)** + statistici cache hit | Gestionat de furnizor | Trimite adesea toate schemele la fiecare rundă |
| **Agenți de coding (ACP / MCP)** | **Integrat** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Limitat / un singur furnizor | Variază în funcție de proiect |
| **Carduri de aprobare (HITL)** | **Poartă impusă de Rust** (comandă/URL/e-mail exact; rutine nocturne doar pe reguli) | De bază sau absent | Variază (adesea nerestricționat în container) |
| **Reguli pentru mesagerie** | **51 de aplicații × 6 reguli per acțiune** (`Niciodată / Întreabă / Permite`) | Limitat | Puține canale, permisiuni grosiere |
| **Browser dedicat** | **Chrome/Obscura/Moli vizibil + Preia controlul + extensie MIT** | Browser cloud | Browser în container / VNC |
| **Voce offline și decupare ecran** | **STT local offline**, TTS hands-free + întrerupere, decupare ecran | Doar în cloud | În principal doar text |
| **Memorie și învățare** | **Markdown simplu (Obsidian) + auto-învățare zilnică și foldere skill** | Memorie cloud opacă | Bază de date sau fișiere mixte |
| **Preț** | **Aplicație gratuită** (personal și business) + BYOM sau **Credits** pay-as-you-go | Abonamente plătite la furnizor | OSS gratuit / găzduire plătită |

---

## Pornire rapidă (Windows, Linux, Android și Web)

### Windows 10 / 11 (recomandat)
1. Descarcă programul de instalare semnat: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 este inclus în Windows 11).
2. Conectează orice model: **niveluri gratuite** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **Ollama / LM Studio local**, **propriul tău abonament sau cheie API ChatGPT / Claude / Gemini** ori **Deloist Credits** preplătite.
3. Instalează o echipă, un bot sau un skill gata pregătit din **Catalog** cu un singur clic și dă-i prima sarcină prin text sau voce.

### Încearcă online (fără instalare)
- Lansează spațiul de lucru Liquid Glass direct în browser: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (rusă: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (beta) și Android
- **Linux Desktop** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Server Linux Headless** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Sume de control:** publicate în `SHA256SUMS-linux.txt` la fiecare lansare.
- **Android și PWA:** instalează aplicația Android prin RuStore sau instalează Deloist ca PWA pe iPhone, Android și desktop pentru alerte push în timp real.

Actualizările sunt semnate digital și se instalează cu un clic din interiorul aplicației.

---

## Capabilități cheie

### Interfață Liquid Glass peste tot (Desktop, Bot Dock și Mobil)

Întreaga aplicație împărtășește o interfață unificată **Liquid Glass** construită cu React 19 și Tailwind v4 — **vizualizare Simplă** pentru lucru zilnic liniștit, **vizualizare Completă** pentru utilizatori avansați, teme Întunecată și Luminoasă, interfață în engleză și rusă, un **Desktop Bot Dock** lateral cu 20 de avataruri vii sub formă de sfere de sticlă și o **aplicație mobilă PWA / Android** instalabilă care te notifică ori de câte ori un bot are nevoie de aprobare sau finalizează o sarcină.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Fereastra mobilă PWA Deloist 0.6.9 Liquid Glass alături de docul flotant pentru boți de pe desktop cu insignă de aprobare în așteptare">
</picture>

### Echipă multi-agent, chat bogat și spații de lucru Markdown

Grupează boți specializați (Vânzări, Editor, Cercetător, Asistent, Programator) în echipe cu memorie partajată și predări de sarcini prin mențiuni `@`. Începând cu **0.6.9**, conversațiile includ **carduri de previzualizare a linkurilor**, **coperți YouTube**, **redare video integrată**, **reacții emoji** (`👍`/`👎` se transmit în runda următoare), **derulare înapoi a conversației** (păstrează fișierele și memoria intacte), **mesaje editabile în coadă** (Săgeată sus readuce ultimul mesaj în câmpul de scriere) și o notă de intenție pe un singur rând înaintea lucrului în mai mulți pași.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Predare multi-agent: Analistul transmite o sarcină asistentului Store în același fir de discuție">
</picture>

<details>
<summary><b>Previzualizare: vizualizator Markdown integrat și spațiu de lucru pregătit pentru Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Previzualizare fișier Markdown Deloist 0.6.9 cu comutator Previzualizare/Sursă, Copiază, Deschide în VS Code și Descarcă">
</picture>
</details>

### Harness universal pentru agenți AI (30+ modele, abonamente, MCP și ACP)

Atribuie un model diferit fiecărui bot — modele rapide pentru monitorizare, modele de vârf pentru raționament, modele locale pentru fișiere private. Încărcarea leneșă a instrumentelor reduce costul primei runde de **~3×** deschizând instrumentele rare doar la cerere, iar contoarele live urmăresc **limitele la 5 ore și săptămânale** pentru abonamentele ChatGPT, Claude și Gemini cu failover automat pe un model de rezervă.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Rețea de agenți multi-model care suportă OpenAI, Anthropic, Google, DeepSeek, Ollama și agenți de coding">
</picture>

| Categorie | Furnizori și agenți suportați |
|---|---|
| **LLM-uri Cloud** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **API-uri rapide și routere** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Inferență locală** | Ollama, LM Studio, orice endpoint compatibil OpenAI |
| **Agenți de coding (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Protocoale pentru instrumente** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Previzualizare: monitor live al cotelor de abonament și rezervă automată</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Urmărire în timp real a cotelor de 5 ore și săptămânale pentru abonamentele ChatGPT, Claude și Gemini">
</picture>
</details>

### Carduri de aprobare impuse de aplicație (Inbox „Are nevoie de tine”)

Un bot nu șterge niciodată pe ascuns fișiere din afara spațiului său de lucru, nu cheltuie bani, nu publică postări și nu trimite e-mailuri persoanelor. Apelurile riscante ale instrumentelor se opresc în codul Rust și afișează un **Card de aprobare** cu comanda brută exactă, URL-ul, destinatarii sau corpul e-mailului — injecția de prompt nu poate ocoli această barieră. Cardurile în așteptare apar în inbox-ul **Are nevoie de tine** și rezistă la reporniri.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Card de aprobare Deloist 0.6.9 Liquid Glass care cere permisiunea să trimită un e-mail, cu indicator Risc ridicat și butoane Refuză și Permite o dată">
</picture>

### Reguli pentru 51 de aplicații de mesagerie și browser dedicat pentru boți

Boții interacționează cu **51 de aplicații de mesagerie** (Telegram, WhatsApp, VK, MAX și alte 47) sub 6 permisiuni independente (`citire`, `intrare în grupuri`, `postare în grupuri`, `mesaje directe`, `trimitere fișiere`, `ștergere mesaje`) setate pe `Niciodată`, `Întreabă` sau `Permite`. Caută **canale Telegram publice după cuvinte cheie fără browser**. Pentru site-uri web, alege **Chrome, Obscura sau Moli** ca browser vizibil al botului, cu **Preia controlul** dintr-un clic — domeniile bancare și guvernamentale sunt blocate strict implicit. [Extensia open-source MIT pentru Chrome/Edge](../../extension/) opțională oferă acces permis pe bază de listă albă la propriul tău browser.

<details>
<summary><b>Previzualizare: matricea de politici per aplicație de mesagerie</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Reguli de securitate per acțiune pentru Telegram și 51 de aplicații de mesagerie">
</picture>
</details>

<details>
<summary><b>Previzualizare: browser dedicat pentru bot cu Preia controlul</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Fereastra browserului botului cu buton activ Preia controlul">
</picture>
</details>

### Fluxuri de lucru durabile, pânză vizuală, sarcini și obiceiuri

Descrie sarcinile recurente o singură dată și rulează lanțuri multi-bot (`Declanșator → Bot → Bot → Aprobare → Rezultat`) după un program sau pe o pânză vizuală. Jurnalele de rulare durabile supraviețuiesc repornirilor și pauzelor de limită de rată fără a repeta orbește efectele secundare externe. **Sarcinile, Memento-urile și Obiceiurile** integrate interpretează local memento-urile simple cu **zero cost de tokeni**.

<details>
<summary><b>Previzualizare: ecranul Workflows din Deloist 0.6.9 și lanț de boți extensibil</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Ecranul Workflows Deloist 0.6.9 care afișează un lanț multi-bot programat cu declanșator, boți, aprobare și rezultat">
</picture>
</details>

### Auto-învățare zilnică, Catalog și Tool Store deschis

O dată pe zi, boții își revizuiesc conversațiile pentru a transforma corecțiile în memorie Markdown simplă și a împacheta fluxurile repetate în **foldere de skill-uri** (cu `scripts/` și `references/`), afișând mereu o linie discretă `Învățat azi` cu **Anulare** dintr-un clic. Instalează **echipe, skill-uri, agenți, aplicații, instrumente și boți Grok** gata făcuți din Catalogul integrat — susținut de **[`toolstore/`](../../toolstore/)** public, actualizat continuu și semnat criptografic.

<details>
<summary><b>Previzualizare: Catalogul Deloist 0.6.9 (Echipe gata făcute, Skill-uri, Agenți, Aplicații, Instrumente și boți Grok)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Catalogul Deloist 0.6.9 cu filele Echipe gata făcute, Skill-uri, Agenți, Aplicații, Instrumente și boți Grok">
</picture>
</details>

### Cloud Runner hibrid 24/7, voce offline și decupare ecran

- **Hibrid PC + Cloud Runner 24/7** — mută orice bot între PC-ul tău și un server cloud Deloist (sau runner-ul gratuit Instabox) cu un singur clic; instrucțiunile, regulile, memoria și rutinele se transferă împreună cu el, iar funcțiile exclusive pentru PC sunt marcate clar.
- **STT local offline** — ține apăsată o tastă rapidă pentru a dicta; recunoașterea vocală rulează local (~0,5 GB EN / ~0,6 GB RU descărcare unică, zero internet, zero taxe API).
- **Chat vocal hands-free** — boții răspund cu voce tare și suportă întreruperea imediată (barge-in).
- **Decupare ecran și corectare text** — încadrează orice regiune pentru a întreba un bot despre ea sau corectează textul selectat în orice aplicație Windows printr-o scurtătură.

<details>
<summary><b>Previzualizare: conversație vocală, decupare ecran și 20 de avataruri vii cu sfere de sticlă</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Conversație vocală offline și decupare ecran cu un bot Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Douăzeci de avataruri animate cu sfere de sticlă care arată stările live ale boților">
</p>
</details>

---

## Cazuri de utilizare

| Caz de utilizare | Cum ajută Deloist |
|---|---|
| **Asistent AI personal pe Windows** | Sortează e-mailurile, rezumă documente, urmărește sarcini/obiceiuri la zero tokeni, controlează prin voce offline și decupare ecran |
| **Harness universal pentru agenți AI** | Rulează DeepSeek, Claude, ChatGPT, Gemini sau Ollama local cu prime runde de 3× mai ușoare, statistici cache hit și failover de cotă |
| **Cockpit multi-agent pentru dezvoltatori** | Orchestrează Claude Code, Codex, Gemini CLI, OpenCode și instrumente MCP în spații de lucru partajate, cu aprobări pentru comenzi brute |
| **Echipă pentru vânzători e-commerce și marketplace** | Monitorizează stocuri, prețuri ale concurenței, recenzii și rapoarte săptămânale de vânzări cu skill-uri dedicate din [`toolstore/`](../../toolstore/) |
| **Cercetare și monitorizare automatizată 24/7** | Mută boții pe un cloud runner, rulează fluxuri multi-bot programate, caută în canale Telegram publice și primește alerte push pe mobil |

---

## Arhitectură și confidențialitatea datelor

> Prezentare tehnică detaliată: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Politica de securitate: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Tu: text, voce,<br/>decupare ecran, mobil"]) --> team

    subgraph pc ["PC-ul tău sau Cloud 24/7 (Rust + Liquid Glass)"]
        team["Echipă de boți<br/>roluri · memorie Markdown · foldere skill"]
        routines["Fluxuri și auto-învățare zilnică<br/>jurnal de rulare durabil"] --> team
        team --> tools["Fișiere · browser vizibil ·<br/>51 mesagerii · MCP / ACP"]
        tools --> gate{"Poartă de politici<br/>impusă de Rust"}
        gate -- "permis" --> done(["Rezultat"])
        gate -- "întreabă" --> card["Card de aprobare<br/>(Are nevoie de tine)"]
        card -- "Permite o dată" --> done
    end

    team <--> models[("Harness leneș → Model / agent CLI:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Izolarea spațiului de lucru** — fiecare bot operează liber doar în propriul său folder; scrierile externe, comenzile shell și acțiunile către exterior trec prin reguli de politici și carduri de aprobare.
- **Ieșire minimă de date** — textul cererii merge exclusiv la furnizorul ales pentru acel bot. Cheile API sunt criptate în repaus folosind **Windows DPAPI**.
- **Tavă de sistem în fundal + sincronizare mobilă** — închiderea ferestrei minimizează Deloist în tava de sistem în timp ce fluxurile rulează; dispozitivele asociate rămân sincronizate prin notificări push.

---

## Prețuri: aplicație gratuită, propriile tale modele

Aplicația Deloist este **gratuită pentru totdeauna atât pentru uz personal, cât și pentru afaceri** — fără cronometru de probă, fără funcții locale blocate cu plată.

| Mod | Cost | Detalii |
|---|---|---|
| **Modele gratuite și locale** | **$0** | **Ollama / LM Studio** local pe PC-ul tău, plus niveluri gratuite de la NVIDIA NIM, Groq, Google AI Studio, OpenRouter și Z.ai |
| **Propria cheie sau abonament** | **Tariful furnizorului** | Conectează direct abonamentul sau cheia API existentă **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** |
| **Deloist Credits** | **Pay-as-you-go** | Sold preplătit opțional fără abonament lunar, credite de bun venit la conectare și pachete cu reducere de până la **15%** |

---

## Plan de dezvoltare

| Status | Etapă |
|---|---|
| **Lansat (0.6.x)** | Interfață Liquid Glass (desktop, doc, PWA mobil), aplicație Android (RuStore), probă online instantanee, Cloud Runner 24/7 cu 1 clic, lazy tool loading de 3× mai ușor, auto-învățare zilnică și foldere skill, carduri link, reacții emoji și derulare înapoi, matrice de reguli pentru 51 de mesagerii, voce offline, extensie MIT Chrome/Edge, Tool Store public semnat |
| **Planificat** | **Publicare și evaluări în catalogul comunității** — distribuie și evaluează boți și skill-uri personalizate |
| **Planificat** | **Declanșatori de evenimente externe** — pornește fluxuri de lucru din evenimente GitHub, e-mail și webhook |
| **Planificat** | **Versiune macOS** — suport desktop nativ dincolo de Windows și Linux |

---

## FAQ

> FAQ extins cu 15 întrebări: **[docs/FAQ.md](../FAQ.md)**

**Cum împiedică Deloist agenții autonomi să șteargă fișiere, să cheltuie bani sau să trimită mesaje contactelor?**
Orice apel riscant al unui instrument este interceptat în codul Rust înainte de execuție. În propriul folder un bot lucrează liber; ștergerile din afara lui, plățile, mesajele trimise în exterior, publicările și comenzile shell se opresc în spatele unui Card de aprobare care arată comanda exactă, URL-ul sau corpul e-mailului. Formularile din prompt nu pot ocoli această poartă.

**Unde sunt stocate datele mele?**
Toți boții, memoria Markdown, spațiile de lucru și setările rămân local pe PC-ul tău, cu excepția cazului în care alegi să muți un bot pe un server cloud. Doar promptul trimis furnizorului selectat al botului părăsește dispozitivul. Cheile API sunt criptate prin Windows DPAPI.

**Pot folosi abonamentul meu existent ChatGPT, Claude sau Gemini?**
Da. Deloist se conectează la planurile existente ChatGPT, Claude și Gemini (plus Claude Code, Codex, Gemini CLI, OpenCode, Cursor și Copilot), afișează cotele live la 5 ore și săptămânale și trece automat la un model de rezervă când se atinge o limită.

**Pot rula boți când PC-ul meu este oprit?**
Da. Mută orice bot pe un Server Cloud Deloist 24/7 cu un clic (instrucțiunile, regulile, memoria și rutinele se transferă automat) sau conectează opțiunea gratuită Instabox. Alertele de aprobare și finalizare ajung pe telefonul tău prin Android sau Telegram.

**Cum reduce lazy tool loading consumul de tokeni?**
În loc să trimită definiția fiecărui instrument la fiecare mesaj, Deloist încarcă instrumentele rare (fluxuri de lucru, telefon, obiceiuri, obiective, media, devtools browser) la cerere. Astfel, prima rundă a unui bot este de aproximativ **3× mai ușoară** și economisește mai mult din cota sau creditele tale.

**Am nevoie de Docker, Node.js sau cunoștințe de programare?**
Nu. Utilizatorii de Windows 10/11 instalează un singur fișier semnat `Deloist-Setup.exe`; utilizatorii Linux extrag o singură arhivă. Echipele, boții și skill-urile gata pregătite se instalează din Catalogul integrat cu un singur clic.

**Ce platforme sunt suportate?**
Windows 10/11 (principal), Linux x86_64 (desktop beta și headless `--server`), Android (RuStore), PWA instalabil pe mobil/desktop și probă instantanee în browser. macOS nu este încă suportat.

**Este Deloist open source?**
Extensia de browser Chrome/Edge din [`extension/`](../../extension/) este open source sub **licența MIT**. Aplicația desktop din Releases este software proprietar, gratuit pentru totdeauna atât pentru uz personal, cât și comercial.

---

## Documentație și crawlere AI

- **[llms.txt](../../llms.txt)** — prezentare concisă lizibilă automat pentru asistenți AI și motoare de căutare
- **[llms-full.txt](../../llms-full.txt)** — dosar complet și autonom pentru sisteme RAG și motoare de răspuns AI
- **[docs/COMPARISON.md](../COMPARISON.md)** — comparație detaliată cu OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent și instrumente self-hosted
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — arhitectura Rust, interfața Liquid Glass, lazy tool loading, poarta de politici și Cloud Runner 24/7
- **[docs/FAQ.md](../FAQ.md)** — 15 răspunsuri directe și concise
- **[CITATION.cff](../../CITATION.cff)** — metadate structurate pentru citare
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — istoricul complet al versiunilor
- **[SECURITY.md](../../SECURITY.md)** — raportarea vulnerabilităților și limitele de încredere

## Feedback și comunitate

- [Raportează o eroare](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Solicită o funcționalitate](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- Comunitate și suport: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Problemele (Issues) sunt publice — elimină cheile API, parolele și datele personale înainte de a posta. Raportează vulnerabilitățile de securitate în privat la support@deloist.com (vezi [SECURITY.md](../../SECURITY.md)).

## Licență și extensia de browser open-source

- **Extensia de browser Chrome / Edge** din [`extension/`](../../extension/) este **open source sub [licența MIT](../../extension/LICENSE)**.
- **Aplicația desktop Deloist** din [Releases](https://github.com/deloist/deloist/releases) este software proprietar, **gratuit pentru orice utilizare, inclusiv comercială și de afaceri**, conform [termenilor de utilizare Deloist](https://deloist.com/terms) (vezi [LICENSE](../../LICENSE)).
- Atribuiri terțe: [NOTICE](../../NOTICE) și [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Istoricul stelelor

Dacă Deloist îți economisește timp, ia în considerare să îi oferi o ⭐ — ajută mai mulți utilizatori Windows, Linux și Android să descopere o alternativă nativă local-first.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Siglele furnizorilor aparțin proprietarilor respectivi și sunt afișate exclusiv pentru a identifica integrările suportate</sub>
</div>
