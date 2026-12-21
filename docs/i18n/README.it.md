<div align="center">

<img src="../images/bots.webp" width="380" alt="Bot IA di Deloist: sfere di vetro con occhi luminosi che sorridono, pensano, cercano e dormono">

# Deloist

**Team di agenti IA local-first e harness universale per agenti IA — costruito in Rust con interfaccia Liquid Glass.**<br>
App native per **Windows 10/11, Linux (beta), Android e Cloud 24/7** — l'alternativa a **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork** e **Muse**.

Esegui un team persistente di agenti IA con **i tuoi modelli e abbonamenti** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP e ACP) — con **primi turni 3× più leggeri**, **schede di approvazione imposte dall'app**, **51 regole per i messenger**, **controllo dedicato del browser**, **autoapprendimento quotidiano**, **voce offline** e **memoria Markdown compatibile con Obsidian**.

[![Ultima versione](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Download](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![Piattaforme](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#avvio-rapido-windows-linux-android-e-web)
[![Scritto in Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#architettura-e-privacy-dei-dati)
[![App gratuita](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#prezzi-app-gratuita-porta-i-tuoi-modelli)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Scarica per Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Prova online (senza installazione)](https://my.deloist.com/cloud)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Sito web](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[Changelog](../../CHANGELOG.en.md) ·
[Confronto](../COMPARISON.md) ·
[Architettura](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Perché Deloist](#perché-deloist) · [Confronto](#confronto) · [Avvio rapido](#avvio-rapido-windows-linux-android-e-web) · [Funzionalità](#funzionalità-principali) · [Casi d'uso](#casi-duso) · [Architettura](#architettura-e-privacy-dei-dati) · [Prezzi](#prezzi-app-gratuita-porta-i-tuoi-modelli) · [Roadmap](#roadmap) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="App desktop Deloist 0.6.9 Liquid Glass: barra laterale del team multi-agente, registro di lavoro espanso, risposta Markdown con reazioni emoji e compositore pulito">
</picture>

## Perché Deloist

La maggior parte degli strumenti per agenti IA impone un compromesso scomodo: **i bot cloud chiusi** ti vincolano a un solo fornitore e conservano i tuoi dati sui loro server, mentre **le piattaforme self-hosted** richiedono Docker, Postgres, Node 24 e configurazioni fragili da terminale.

**Deloist** è un'**unica applicazione nativa in Rust** con un'interfaccia moderna **Liquid Glass UI** (WebView2 su Windows, WebKitGTK su Linux, modalità headless `--server`, PWA mobile e app Android) che esegue un **team multi-agente persistente sul tuo PC — oppure 24/7 nel cloud**:

- **Zero costi di infrastruttura** — installa un solo `.exe` firmato (niente Docker, niente zavorra Electron, niente Postgres) oppure apri subito la prova nel browser senza installare nulla.
- **Harness universale per agenti IA (primo turno 3× più leggero)** — il caricamento pigro degli strumenti (lazy tool loading) recupera gli strumenti rari su richiesta invece di appesantire ogni prompt, e le statistiche in tempo reale della prompt cache mantengono le esecuzioni lunghe veloci ed economiche.
- **Qualsiasi modello e agente di coding in un solo team** — combina ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio insieme a **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** tramite **MCP** e **ACP** con monitoraggio in tempo reale delle quote 5h/settimanali e failover automatico.
- **Sicurezza human-in-the-loop imposta dall'app** — il runtime Rust (mai il prompt) mette in pausa eliminazioni, pagamenti, messaggi in uscita e comandi shell dietro **schede di approvazione** con anteprime esatte dei dati grezzi.
- **Ibrido PC + Cloud Runner 24/7** — tieni in locale file privati e voce offline, oppure sposta qualsiasi bot su un server cloud 24/7 con un clic quando il computer è spento.
- **Autoapprendimento quotidiano e memoria pronta per Obsidian** — i bot rivedono le conversazioni giornaliere per aggiornare la memoria in semplici file `.md` e salvare cartelle di skill riutilizzabili (con script e riferimenti), ognuna dotata di **Annulla** con un clic.

---

## Confronto

> Analisi completa funzione per funzione: **[docs/COMPARISON.md](../COMPARISON.md)**

| Funzionalità | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw e piattaforme self-hosted** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Installazione e runtime** | **Rust nativo + Liquid Glass** (`.exe`, Linux beta, Android, PWA; senza Docker) | SaaS cloud | Docker + Postgres / Electron + Node 24 |
| **24/7 e prova online** | **Prova web istantanea + Cloud Runner 24/7 in 1 clic** | SaaS cloud | VPS / container autogestito |
| **Modelli e piani personali (BYO)** | **30+ provider, Ollama/LM Studio, piani ChatGPT/Claude/Gemini propri + failover** | Vincolato a 1 fornitore | Multi-modello / agenti CLI |
| **Efficienza dell'harness** | **Lazy tool loading (primo turno 3× più leggero)** + statistiche cache hit | Gestito dal fornitore | Spesso invia tutti gli schemi a ogni turno |
| **Agenti di coding (ACP / MCP)** | **Integrati** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Limitato / solo un fornitore | Varia in base al progetto |
| **Schede di approvazione (HITL)** | **Gate imposto da Rust** (comando/URL/e-mail esatti; routine notturne solo a regole) | Base o assente | Varia (spesso senza restrizioni nel container) |
| **Protezioni per i messenger** | **51 messenger × 6 regole per azione** (`Mai / Chiedi / Consenti`) | Limitato | Pochi canali, permessi grossolani |
| **Browser dedicato** | **Chrome/Obscura/Moli visibile + Prendi il controllo + estensione MIT** | Browser cloud | Browser in container / VNC |
| **Voce offline e ritaglio schermo** | **STT locale offline**, TTS vivavoce + barge-in, ritaglio schermo | Solo cloud | Principalmente solo testo |
| **Memoria e apprendimento** | **Markdown semplice (Obsidian) + autoapprendimento quotidiano e cartelle skill** | Memoria cloud opaca | DB o file misti |
| **Prezzo** | **App gratuita** (personale e aziendale) + BYOM o **Credits** a consumo | Abbonamenti a pagamento del fornitore | OSS gratuito / hosting a pagamento |

---

## Avvio rapido (Windows, Linux, Android e Web)

### Windows 10 / 11 (consigliato)
1. Scarica il programma di installazione firmato: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 è incluso in Windows 11).
2. Collega qualsiasi modello: **piani gratuiti** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **Ollama / LM Studio locale**, **il tuo abbonamento o chiave API ChatGPT / Claude / Gemini** oppure **Deloist Credits** prepagati.
3. Installa un team, un bot o una skill già pronti dal **Catalogo** con un clic e assegna la tua prima attività tramite testo o voce.

### Prova online (senza installazione)
- Avvia lo spazio di lavoro Liquid Glass direttamente nel browser: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (russo: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (beta) e Android
- **Linux Desktop** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Server Headless Linux** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Checksum:** pubblicati in `SHA256SUMS-linux.txt` ad ogni rilascio.
- **Android e PWA:** installa l'app Android tramite RuStore oppure installa Deloist come PWA su iPhone, Android e desktop per ricevere notifiche push in tempo reale.

Gli aggiornamenti sono firmati digitalmente e si installano con un clic dall'interno dell'app.

---

## Funzionalità principali

### Interfaccia Liquid Glass ovunque (Desktop, Bot Dock e Mobile)

L'intera app condivide un'unica interfaccia unificata **Liquid Glass** costruita con React 19 e Tailwind v4 — **vista Semplice** per il lavoro quotidiano sereno, **vista Completa** per utenti avanzati, temi Scuro e Chiaro, interfaccia in inglese e russo, un **Desktop Bot Dock** laterale con 20 avatar animati a sfera di vetro e una **PWA mobile / app Android** installabile che ti avvisa ogni volta che un bot richiede approvazione o completa un'attività.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Vista PWA mobile Deloist 0.6.9 Liquid Glass accanto al dock flottante desktop dei bot con badge di approvazione in attesa">
</picture>

### Team multi-agente, chat avanzata e spazi di lavoro Markdown

Raggruppa bot specializzati (Vendite, Editor, Ricercatore, Assistente, Sviluppatore) in team con memoria condivisa e passaggi di consegne tramite menzione `@`. Dalla versione **0.6.9**, le chat includono **schede di anteprima dei link**, **copertine YouTube**, **riproduzione video inline**, **reazioni emoji** (`👍`/`👎` alimentano il turno successivo), **riavvolgimento della conversazione** (mantiene intatti file e memoria), **messaggi in coda modificabili** (Freccia su riporta l'ultimo nel compositore) e una nota di intento su una riga prima dei flussi in più fasi.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Passaggio di consegne multi-agente: l'Analista trasferisce un'attività all'assistente Store all'interno di un unico thread">
</picture>

<details>
<summary><b>Anteprima: visualizzatore Markdown integrato e spazio di lavoro pronto per Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Anteprima file Markdown Deloist 0.6.9 con selettore Anteprima/Sorgente, Copia, Apri in VS Code e Scarica">
</picture>
</details>

### Harness universale per agenti IA (30+ modelli, abbonamenti, MCP e ACP)

Assegna un modello diverso a ogni bot — modelli veloci per il monitoraggio, modelli di frontiera per il ragionamento, modelli locali per i file privati. Il caricamento pigro degli strumenti riduce di **~3×** il peso del primo turno aprendo gli strumenti rari solo su richiesta, mentre i misuratori di quota in tempo reale tracciano **limiti di 5 ore e settimanali** per i piani ChatGPT, Claude e Gemini con failover automatico su un modello di riserva.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Rete di agenti multi-modello che supporta OpenAI, Anthropic, Google, DeepSeek, Ollama e agenti di coding">
</picture>

| Categoria | Provider e agenti supportati |
|---|---|
| **LLM Cloud** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **API veloci e router** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Inferenza locale** | Ollama, LM Studio, qualsiasi endpoint compatibile con OpenAI |
| **Agenti di coding (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Protocolli per strumenti** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Anteprima: tracker in tempo reale delle quote di abbonamento e fallback automatico</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Monitoraggio in tempo reale delle quote di 5 ore e settimanali per abbonamenti ChatGPT, Claude e Gemini">
</picture>
</details>

### Schede di approvazione imposte dall'app (Casella «Richiede te»)

Un bot non elimina mai silenziosamente file fuori dal proprio spazio di lavoro, non spende denaro, non pubblica post né invia e-mail alle persone. Le chiamate a strumenti rischiosi si fermano nel codice Rust e mostrano una **scheda di approvazione** con l'esatto comando grezzo, l'URL, i destinatari o il testo dell'e-mail — nessuna prompt injection può aggirare il blocco. Le schede in sospeso compaiono nella casella **Richiede te** e resistono ai riavvii.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Scheda di approvazione Deloist 0.6.9 Liquid Glass per l'invio di un'e-mail con indicatore Rischio alto e pulsanti Rifiuta e Consenti una volta">
</picture>

### Regole per 51 messenger e browser dedicato per bot

I bot interagiscono con **51 messenger** (Telegram, WhatsApp, VK, MAX e altri 47) secondo 6 permessi indipendenti (`leggere`, `unirsi ai gruppi`, `pubblicare nei gruppi`, `inviare DM`, `inviare file`, `eliminare messaggi`) impostabili su `Mai`, `Chiedi` o `Consenti`. Cerca **canali Telegram pubblici per parola chiave senza browser**. Per i siti web scegli **Chrome, Obscura o Moli** come browser visibile del bot con **Prendi il controllo** in un clic — i domini bancari e governativi sono bloccati in modo rigoroso per impostazione predefinita. L'[estensione open-source MIT per Chrome/Edge](../../extension/) opzionale concede accesso controllato al tuo browser personale.

<details>
<summary><b>Anteprima: matrice delle policy per ogni messenger</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Regole di sicurezza per azione per Telegram e 51 messenger">
</picture>
</details>

<details>
<summary><b>Anteprima: browser dedicato del bot con Prendi il controllo</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Finestra del browser del bot con pulsante attivo Prendi il controllo">
</picture>
</details>

### Flussi di lavoro durevoli, canvas visivo, attività e abitudini

Descrivi una sola volta i lavori ricorrenti ed esegui catene multi-bot (`Trigger → Bot → Bot → Approvazione → Risultato`) secondo pianificazione o su canvas visivo. I registri di esecuzione durevoli sopravvivono ai riavvii e alle pause per limiti di frequenza senza ripetere ciecamente gli effetti collaterali esterni. **Attività, promemoria e abitudini** integrati analizzano i promemoria semplici in locale a **zero token**.

<details>
<summary><b>Anteprima: schermata Workflows di Deloist 0.6.9 e catena di bot espandibile</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Schermata Workflows di Deloist 0.6.9 che mostra una catena multi-bot pianificata con trigger, bot, approvazione e risultato">
</picture>
</details>

### Autoapprendimento quotidiano, Catalogo e Tool Store aperto

Una volta al giorno i bot rivedono le proprie conversazioni per trasformare le correzioni in memoria Markdown semplice e impacchettare i flussi ripetuti in **cartelle skill** (con `scripts/` e `references/`), mostrando sempre una discreta riga `Imparato oggi` con **Annulla** in un clic. Installa **team, skill, agenti, app, strumenti e bot Grok** pronti all'uso dal Catalogo integrato — supportato dal pubblico e costantemente aggiornato **[`toolstore/`](../../toolstore/)**, firmato crittograficamente.

<details>
<summary><b>Anteprima: Catalogo di Deloist 0.6.9 (Team pronti, Skill, Agenti, App, Strumenti e bot Grok)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Catalogo di Deloist 0.6.9 con schede Team pronti, Skill, Agenti, App, Strumenti e bot Grok">
</picture>
</details>

### Cloud Runner ibrido 24/7, voce offline e ritaglio schermo

- **Ibrido PC + Cloud Runner 24/7** — sposta qualsiasi bot tra il tuo PC e un server cloud Deloist (o il runner gratuito Instabox) con un clic; istruzioni, regole, memoria e routine si trasferiscono insieme, mentre le funzioni solo-PC sono chiaramente contrassegnate.
- **STT locale offline** — tieni premuto un tasto di scelta rapida per dettare; il riconoscimento vocale gira in locale (~0,5 GB EN / ~0,6 GB RU download una tantum, zero internet, zero costi API).
- **Chat vocale vivavoce** — i bot rispondono ad alta voce e supportano l'interruzione immediata (barge-in).
- **Ritaglio schermo e correzione testo** — seleziona qualsiasi area per chiedere informazioni a un bot oppure correggi il testo selezionato in qualsiasi app Windows tramite scorciatoia.

<details>
<summary><b>Anteprima: conversazione vocale, ritaglio schermo e 20 avatar a sfera di vetro</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Conversazione vocale offline e ritaglio schermo con un bot Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Venti avatar animati a sfera di vetro che mostrano gli stati in tempo reale dei bot">
</p>
</details>

---

## Casi d'uso

| Caso d'uso | Come aiuta Deloist |
|---|---|
| **Assistente IA personale su Windows** | Ordina e-mail, riassume documenti, traccia attività/abitudini a zero token, controlla tutto con voce offline e ritaglio schermo |
| **Harness universale per agenti IA** | Esegui DeepSeek, Claude, ChatGPT, Gemini o Ollama locale con primi turni 3× più leggeri, statistiche cache hit e failover delle quote |
| **Cabina di regia multi-agente per sviluppatori** | Coordina Claude Code, Codex, Gemini CLI, OpenCode e strumenti MCP su workspace condivisi con approvazioni sui comandi grezzi |
| **Team per venditori e-commerce e marketplace** | Monitora scorte, prezzi dei concorrenti, recensioni e riepiloghi settimanali delle vendite con skill dedicate di [`toolstore/`](../../toolstore/) |
| **Ricerca e monitoraggio automatizzati 24/7** | Sposta i bot su un cloud runner, esegui flussi multi-bot pianificati, cerca nei canali Telegram pubblici e ricevi avvisi push sul telefono |

---

## Architettura e privacy dei dati

> Panoramica tecnica dettagliata: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Policy di sicurezza: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Tu: testo, voce,<br/>ritaglio schermo, mobile"]) --> team

    subgraph pc ["Il tuo PC o Cloud 24/7 (Rust + Liquid Glass)"]
        team["Team di bot<br/>ruoli · memoria Markdown · cartelle skill"]
        routines["Workflow e autoapprendimento quotidiano<br/>log di esecuzione durevole"] --> team
        team --> tools["File · browser visibile ·<br/>51 messenger · MCP / ACP"]
        tools --> gate{"Gate di policy<br/>imposto da Rust"}
        gate -- "consentito" --> done(["Risultato"])
        gate -- "chiedi" --> card["Scheda di approvazione<br/>(Richiede te)"]
        card -- "Consenti una volta" --> done
    end

    team <--> models[("Lazy harness → Modello / agente CLI:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Isolamento dello spazio di lavoro** — ogni bot opera liberamente solo nella propria cartella; scritture esterne, comandi shell e azioni verso l'esterno passano attraverso regole di policy e schede di approvazione.
- **Uscita dati minima** — il testo della richiesta viene inviato solo al provider scelto per quel bot. Le chiavi API sono cifrate a riposo tramite **Windows DPAPI**.
- **Tray in background + sincronizzazione mobile** — chiudendo la finestra Deloist si riduce nell'area di notifica mentre i flussi continuano a girare; i dispositivi associati restano sincronizzati con notifiche push.

---

## Prezzi: app gratuita, porta i tuoi modelli

L'app Deloist è **gratuita per sempre per uso sia personale che aziendale** — nessun timer di prova, nessuna funzione locale bloccata a pagamento.

| Modalità | Costo | Dettagli |
|---|---|---|
| **Modelli gratuiti e locali** | **$0** | **Ollama / LM Studio** locali sul tuo PC, più piani gratuiti di NVIDIA NIM, Groq, Google AI Studio, OpenRouter e Z.ai |
| **La tua chiave o abbonamento** | **Tariffa del provider** | Collega direttamente il tuo abbonamento o chiave API **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** |
| **Deloist Credits** | **A consumo** | Saldo prepagato opzionale senza canone mensile, crediti di benvenuto all'accesso e pacchetti scontati fino al **15%** |

---

## Roadmap

| Stato | Traguardo |
|---|---|
| **Rilasciato (0.6.x)** | Interfaccia Liquid Glass (desktop, dock, PWA mobile), app Android (RuStore), prova online istantanea, Cloud Runner 24/7 in 1 clic, lazy tool loading 3× più leggero, autoapprendimento quotidiano e cartelle skill, schede link, reazioni emoji e riavvolgimento, matrice regole 51 messenger, voce offline, estensione Chrome/Edge MIT, Tool Store pubblico firmato |
| **Pianificato** | **Pubblicazione e valutazioni nel catalogo della community** — condividi e valuta bot e skill personalizzati |
| **Pianificato** | **Trigger da eventi esterni** — avvia workflow da eventi GitHub, e-mail e webhook |
| **Pianificato** | **Build macOS** — supporto desktop nativo oltre a Windows e Linux |

---

## FAQ

> FAQ estesa con 15 domande: **[docs/FAQ.md](../FAQ.md)**

**In che modo Deloist impedisce agli agenti autonomi di eliminare file, spendere denaro o scrivere ai contatti?**
Ogni chiamata rischiosa a uno strumento viene intercettata nel codice Rust prima dell'esecuzione. Nella propria cartella il bot lavora liberamente; eliminazioni all'esterno, pagamenti, messaggi in uscita, pubblicazioni e comandi shell si fermano dietro una scheda di approvazione che mostra il comando esatto, l'URL o il corpo dell'e-mail. Nessuna istruzione nel prompt può aggirare questo controllo.

**Dove vengono archiviati i miei dati?**
Tutti i bot, la memoria Markdown, gli spazi di lavoro e le impostazioni restano in locale sul tuo PC, a meno che tu non scelga di spostare un bot su un server cloud. Solo il prompt inviato al provider selezionato per quel bot lascia il tuo computer. Le chiavi API sono cifrate tramite Windows DPAPI.

**Posso usare il mio abbonamento ChatGPT, Claude o Gemini esistente?**
Sì. Deloist si collega ai piani esistenti di ChatGPT, Claude e Gemini (oltre a Claude Code, Codex, Gemini CLI, OpenCode, Cursor e Copilot), mostra le quote di 5 ore e settimanali in tempo reale e passa automaticamente a un modello di riserva quando si raggiunge un limite.

**Posso far girare i bot mentre il mio PC è spento?**
Sì. Sposta qualsiasi bot su un server cloud Deloist 24/7 con un clic (istruzioni, regole, memoria e routine si trasferiscono automaticamente) oppure collega l'opzione gratuita Instabox. Gli avvisi di approvazione e completamento arrivano sul telefono via Android o Telegram.

**In che modo il lazy tool loading riduce il consumo di token?**
Invece di inviare tutte le definizioni degli strumenti a ogni messaggio, Deloist carica gli strumenti rari (workflow, telefono, abitudini, obiettivi, media, devtools del browser) su richiesta. Questo rende il primo turno del bot circa **3× più leggero** e preserva più a lungo la tua quota o i tuoi crediti.

**Servono Docker, Node.js o competenze di programmazione?**
No. Gli utenti Windows 10/11 installano un solo file firmato `Deloist-Setup.exe`; gli utenti Linux estraggono un unico archivio. Team, bot e skill già pronti si installano dal Catalogo integrato con un clic.

**Quali piattaforme sono supportate?**
Windows 10/11 (principale), Linux x86_64 (desktop beta e headless `--server`), Android (RuStore), PWA installabile per mobile/desktop e prova istantanea nel browser. macOS non è ancora supportato.

**Deloist è open source?**
L'estensione browser per Chrome/Edge in [`extension/`](../../extension/) è open source sotto **licenza MIT**. L'app desktop in Releases è software proprietario, gratuito per sempre sia per uso personale che commerciale.

---

## Documentazione e crawler IA

- **[llms.txt](../../llms.txt)** — panoramica sintetica leggibile dalle macchine per assistenti IA e motori di ricerca
- **[llms-full.txt](../../llms-full.txt)** — dossier completo e autonomo per sistemi RAG e motori di risposta IA
- **[docs/COMPARISON.md](../COMPARISON.md)** — confronto dettagliato con OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent e strumenti self-hosted
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — architettura Rust, UI Liquid Glass, lazy tool loading, policy gate e Cloud Runner 24/7
- **[docs/FAQ.md](../FAQ.md)** — 15 risposte dirette e sintetiche
- **[CITATION.cff](../../CITATION.cff)** — metadati strutturati per la citazione
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — cronologia completa delle versioni
- **[SECURITY.md](../../SECURITY.md)** — segnalazione delle vulnerabilità e confini di fiducia

## Feedback e community

- [Segnala un bug](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Richiedi una funzionalità](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- Community e supporto: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Le issue sono pubbliche — rimuovi chiavi API, password e dati personali prima di pubblicare. Segnala le vulnerabilità di sicurezza in privato a support@deloist.com (vedi [SECURITY.md](../../SECURITY.md)).

## Licenza ed estensione browser open source

- L'**estensione browser per Chrome / Edge** in [`extension/`](../../extension/) è **open source sotto [licenza MIT](../../extension/LICENSE)**.
- L'**app desktop Deloist** in [Releases](https://github.com/deloist/deloist/releases) è software proprietario, **gratuito per qualsiasi uso, incluso quello commerciale e aziendale**, secondo i [termini d'uso di Deloist](https://deloist.com/terms) (vedi [LICENSE](../../LICENSE)).
- Attribuzioni di terze parti: [NOTICE](../../NOTICE) e [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Andamento delle stelle

Se Deloist ti fa risparmiare tempo, valuta di lasciare una ⭐ — aiuta altri utenti Windows, Linux e Android a scoprire un'alternativa nativa e local-first.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · I loghi dei provider appartengono ai rispettivi proprietari e sono mostrati esclusivamente per identificare le integrazioni supportate</sub>
</div>
