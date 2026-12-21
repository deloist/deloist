<div align="center">

<img src="../images/bots.webp" width="380" alt="Mga AI bot ng Deloist: mga bolang salamin na may kumikinang na mga mata na ngumingiti, nag-iisip, naghahanap, at natutulog">

# Deloist

**Local-first na koponan ng AI agent at unibersal na AI agent harness — binuo sa Rust na may Liquid Glass UI.**<br>
Mga katutubong app para sa **Windows 10/11, Linux (beta), Android at 24/7 Cloud** — ang alternatibo sa **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork**, at **Muse**.

Magpatakbo ng tuloy-tuloy na koponan ng mga AI agent sa **sarili mong mga modelo at subscription** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP at ACP) — may **3× mas magaan na unang turn**, **mga Approval Card na ipinapatupad ng app**, **51 panuntunan sa messenger**, **nakalaang kontrol sa browser**, **araw-araw na pagkatuto sa sarili**, **offline na boses**, at **Markdown memory na tugma sa Obsidian**.

[![Pinakabagong release](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Mga Download](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![Mga Platform](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#mabilisang-pagsisimula-windows-linux-android-at-web)
[![Binuo gamit ang Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#arkitektura-at-pribasiya-ng-data)
[![Libreng App](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#pagpepresyo-libreng-app-dalhin-ang-sarili-mong-mga-modelo)
[![Mga GitHub Star](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ I-download para sa Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Subukan Online (Walang Install)](https://my.deloist.com/cloud)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Website](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[Talaan ng Pagbabago](../../CHANGELOG.en.md) ·
[Paghahambing](../COMPARISON.md) ·
[Arkitektura](../ARCHITECTURE.md) ·
[Mga Madalas Itanong](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Bakit Deloist](#bakit-deloist) · [Paghahambing](#paghahambing) · [Mabilisang Pagsisimula](#mabilisang-pagsisimula-windows-linux-android-at-web) · [Mga Pangunahing Kakayahan](#mga-pangunahing-kakayahan) · [Mga Gamit](#mga-gamit) · [Arkitektura](#arkitektura-at-pribasiya-ng-data) · [Pagpepresyo](#pagpepresyo-libreng-app-dalhin-ang-sarili-mong-mga-modelo) · [Roadmap](#roadmap) · [Mga Madalas Itanong](#mga-madalas-itanong)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Deloist 0.6.9 Liquid Glass desktop app: sidebar ng multi-agent na koponan, pinalawak na talaan ng trabaho, sagot sa Markdown na may mga emoji reaction, at malinis na composer">
</picture>

## Bakit Deloist

Karamihan sa mga AI agent tool ay nagtutulak ng masamang kompromiso: ikinukulong ka ng mga **saradong cloud bot** sa iisang vendor at itinatago ang data mo sa kanilang mga server, habang ang mga **self-hosted na platform** ay nangangailangan ng Docker, Postgres, Node 24, at marurupok na terminal setup.

Ang **Deloist** ay isang **nag-iisang katutubong Rust application** na may modernong **Liquid Glass UI** (WebView2 sa Windows, WebKitGTK sa Linux, headless `--server`, mobile PWA, at Android app) na nagpapatakbo ng **tuloy-tuloy na multi-agent na koponan sa iyong PC — o 24/7 sa cloud**:

- **Walang dagdag na imprastraktura** — mag-install ng isang naka-sign na `.exe` (walang Docker, walang mabigat na Electron, walang Postgres) o buksan ang agarang pagsubok sa browser nang walang anumang pag-install.
- **Unibersal na AI agent harness (3× mas magaan na unang turn)** — kinukuha ng lazy tool loading ang mga bihirang tool kapag kailangan lamang sa halip na palakihin ang bawat prompt, at pinapanatili ng live prompt-cache stats na mabilis at abot-kaya ang mahahabang pagtakbo.
- **Kahit anong modelo at coding agent sa isang koponan** — pagsamahin ang ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio, pati na rin ang **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** sa pamamagitan ng **MCP** at **ACP** na may live na pagsubaybay ng 5-oras/lingguhang quota at awtomatikong failover.
- **Kaligtasang may tao sa proseso na ipinapatupad ng app** — pinipigil ng Rust runtime (hindi kailanman ng prompt) ang mga pagtanggal, pagbabayad, palabas na mensahe, at shell command sa likod ng mga **Approval Card** na may eksaktong hilaw na preview.
- **Hybrid na PC + 24/7 Cloud Runner** — panatilihing lokal ang mga pribadong file at offline na boses, o ilipat ang anumang bot sa isang 24/7 cloud server sa isang click kapag nakapatay ang iyong computer.
- **Araw-araw na pagkatuto sa sarili at memoryang handa sa Obsidian** — sinusuri ng mga bot ang araw-araw na pag-uusap upang i-update ang simpleng `.md` memory at i-save ang mga magagamit muling folder ng kasanayan (kasama ang mga script at sanggunian), bawat isa ay may isang-click na **I-undo (Undo)**.

---

## Paghahambing

> Buong detalyadong paghahambing bawat tampok: **[docs/COMPARISON.md](../COMPARISON.md)**

| Kakayahan | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw at mga Self-Hosted na Platform** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Setup at runtime** | **Katutubong Rust + Liquid Glass** (`.exe`, Linux beta, Android, PWA; walang Docker) | Cloud SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 at online na pagsubok** | **Agarang web trial + 1-click 24/7 Cloud Runner** | Cloud SaaS | Sariling-pinapamahalang VPS / container |
| **Mga modelo at sariling plano (BYO)** | **30+ provider, Ollama/LM Studio, sariling plano ng ChatGPT/Claude/Gemini + failover** | Nakakulong sa 1 vendor | Multi-model / mga CLI agent |
| **Kahusayan ng harness** | **Lazy tool loading (3× mas magaan na unang turn)** + cache hit stats | Pinamamahalaan ng vendor | Madalas nagpapadala ng buong schema bawat turn |
| **Mga coding agent (ACP / MCP)** | **Built-in** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Limitado / para sa vendor lang | Nag-iiba ayon sa proyekto |
| **Mga Approval Card (HITL)** | **Gate na ipinapatupad ng Rust** (eksaktong command/URL/email; pang-gabing gawain ayon sa panuntunan lang) | Basic o wala | Nag-iiba (madalas walang limitasyon sa container) |
| **Mga bantay sa messenger** | **51 messenger × 6 panuntunan bawat aksyon** (`Never / Ask / Allow`) | Limitado | Kaunting channel, magaspang na pahintulot |
| **Nakalaang browser** | **Nakikitang Chrome/Obscura/Moli + Take Control + MIT extension** | Cloud browser | Container / VNC browser |
| **Offline na boses at screen snip** | **Lokal na offline STT**, hands-free TTS + pagsingit, screen snip | Cloud lang | Kadalasang text lang |
| **Memorya at pagkatuto** | **Simpleng Markdown (Obsidian) + araw-araw na pagkatuto sa sarili at mga skill folder** | Malabong cloud memory | DB o magkahalong file |
| **Presyo** | **Libreng app** (personal at negosyo) + BYOM o pay-as-you-go **Credits** | Bayad na subscription ng vendor | Libreng OSS / bayad na hosting |

---

## Mabilisang Pagsisimula (Windows, Linux, Android at Web)

### Windows 10 / 11 (inirerekomenda)
1. I-download ang naka-sign na installer: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (kasama na ang WebView2 sa Windows 11).
2. Ikonekta ang anumang modelo: **mga libreng tier** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **lokal na Ollama / LM Studio**, **sarili mong subscription o API key ng ChatGPT / Claude / Gemini**, o prepaid na **Deloist Credits**.
3. Mag-install ng handang koponan, bot, o kasanayan mula sa **Catalog** sa isang click at ibigay ang una mong gawain sa pamamagitan ng text o boses.

### Subukan Online (Walang Install)
- Ilunsad ang workspace na Liquid Glass direkta sa iyong browser: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (Russian: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (beta) at Android
- **Linux Desktop** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux Headless Server** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Mga Checksum:** inilalathala sa `SHA256SUMS-linux.txt` kasama ng bawat release.
- **Android at PWA:** i-install ang Android app sa pamamagitan ng RuStore, o i-install ang Deloist bilang PWA sa iPhone, Android, at desktop para sa mga live na push alert.

Ang mga update ay may digital signature at ini-install sa isang click sa loob ng app.

---

## Mga Pangunahing Kakayahan

### Liquid Glass UI Kahit Saan (Desktop, Bot Dock at Mobile)

Pinagsasaluhan ng buong app ang isang pinag-isang **Liquid Glass** interface na binuo gamit ang React 19 at Tailwind v4 — **Simpleng view** para sa kalmadong pang-araw-araw na trabaho, **Buong view** para sa mga power user, Dark at Light theme, Ingles at Ruso na UI, isang **Desktop Bot Dock** sa gilid na may 20 buhay na glass-orb avatar, at isang mai-install na **mobile PWA / Android app** na nag-aabiso sa iyo tuwing kailangan ng bot ng pag-apruba o nakatapos ng gawain.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Viewport ng mobile PWA ng Deloist 0.6.9 Liquid Glass katabi ng lumulutang na desktop bot dock na may badge ng naghihintay na pag-apruba">
</picture>

### Multi-Agent na Koponan, Mayamang Chat at mga Markdown Workspace

Pangkatin ang mga espesyalistang bot (Sales, Editor, Researcher, Assistant, Coder) sa mga koponan na may nakabahaging memorya at mga `@`-mention handoff. Mula **0.6.9**, kasama sa mga chat ang **mga link preview card**, **mga cover ng YouTube**, **inline na pag-play ng video**, **mga emoji reaction** (bumabalik ang `👍`/`👎` bilang feedback sa susunod na turn), **pag-rewind ng pag-uusap** (pinapanatiling buo ang mga file at memorya), **mga nae-edit na nakapilang mensahe** (ibinabalik ng Up arrow ang pinakahuli sa composer), at isang linyang tala ng layunin bago ang maraming-hakbang na trabaho.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Multi-agent handoff: ipinapasa ng Analyst ang isang gawain sa Store assistant sa loob ng iisang thread">
</picture>

<details>
<summary><b>Preview: built-in na Markdown file viewer at workspace na handa sa Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Preview ng Markdown file sa Deloist 0.6.9 na may Preview/Source toggle, Kopyahin, Buksan sa VS Code, at I-download">
</picture>
</details>

### Unibersal na AI Agent Harness (30+ Modelo, Mga Subscription, MCP at ACP)

Magtalaga ng ibang modelo sa bawat bot — mabibilis na modelo para sa pagsubaybay, mga frontier na modelo para sa pangangatwiran, mga lokal na modelo para sa mga pribadong file. Binabawasan ng lazy tool loading ang bigat ng unang turn nang humigit-kumulang **3×** sa pamamagitan ng pagbukas ng mga bihirang tool kapag hiniling lang, at sinusubaybayan ng mga live quota meter ang **5-oras at lingguhang limitasyon** para sa mga plano ng ChatGPT, Claude, at Gemini na may awtomatikong failover sa backup na modelo.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Multi-model na network ng mga agent na sumusuporta sa OpenAI, Anthropic, Google, DeepSeek, Ollama, at mga coding agent">
</picture>

| Kategorya | Mga Suportadong Provider at Agent |
|---|---|
| **Mga Cloud LLM** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **Mabibilis na API at Router** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Lokal na Inference** | Ollama, LM Studio, anumang endpoint na tugma sa OpenAI |
| **Mga Coding Agent (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Mga Tool Protocol** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Preview: live na tagasubaybay ng subscription quota at awtomatikong fallback</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Live na pagsubaybay ng 5-oras at lingguhang quota para sa mga subscription ng ChatGPT, Claude, at Gemini">
</picture>
</details>

### Mga Approval Card na Ipinapatupad ng App (`Needs you` Inbox)

Hindi kailanman tahimik na nagtatanggal ang bot ng mga file sa labas ng workspace nito, gumagastos ng pera, naglalathala ng mga post, o nagpapadala ng email sa mga tao. Humihinto ang mga mapanganib na tool call sa loob ng Rust code at nagpapakita ng **Approval Card** na nagpapakita ng eksaktong hilaw na command, URL, mga tatanggap, o nilalaman ng email — hindi makakalusot ang prompt injection sa gate na ito. Lumalabas ang mga nakabinbing card sa **Needs you** inbox at nananatili kahit mag-restart.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Deloist 0.6.9 Liquid Glass approval card na humihingi ng pahintulot magpadala ng email na may indikasyon ng mataas na panganib at mga button na Tanggihan at Payagan nang isang beses">
</picture>

### Mga Panuntunan sa 51 Messenger at Nakalaang Bot Browser

Nakikipag-ugnayan ang mga bot sa **51 messenger** (Telegram, WhatsApp, VK, MAX at 47 pa) sa ilalim ng 6 na independiyenteng pahintulot (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) na nakatakda sa `Never`, `Ask`, o `Allow`. Maghanap ng **mga pampublikong channel sa Telegram ayon sa keyword nang walang browser**. Para sa mga website, piliin ang **Chrome, Obscura, o Moli** bilang nakikitang browser ng bot na may isang-click na **Take Control** — mahigpit na naka-block bilang default ang mga domain ng bangko at gobyerno. Ang opsyonal na open-source na [MIT Chrome/Edge extension](../../extension/) ay nagbibigay ng naka-allowlist na access sa sarili mong browser.

<details>
<summary><b>Preview: matrix ng patakaran bawat messenger</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Mga panuntunan sa seguridad bawat aksyon para sa Telegram at 51 messenger">
</picture>
</details>

<details>
<summary><b>Preview: nakalaang bot browser na may Take Control</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Window ng bot browser na may live na button na Take control">
</picture>
</details>

### Matitibay na Workflow, Visual Canvas, Mga Gawain at Gawi

Ilarawan nang isang beses ang mga paulit-ulit na trabaho at magpatakbo ng mga multi-bot chain (`Trigger → Bot → Bot → Approval → Output`) ayon sa iskedyul o sa pamamagitan ng visual canvas. Ang matitibay na run log ay nananatili kahit mag-restart at mag-pause dahil sa rate-limit nang hindi bulag na inuulit ang mga panlabas na epekto. Ang built-in na **Mga Gawain, Paalala, at Gawi** ay lokal na nagsusuri ng mga simpleng paalala sa **walang gastos sa token**.

<details>
<summary><b>Preview: screen ng Mga Workflow ng Deloist 0.6.9 at napapalawak na bot chain</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Screen ng Mga Workflow ng Deloist 0.6.9 na nagpapakita ng nakaiskedyul na multi-bot chain na may trigger, mga bot, pag-apruba, at output">
</picture>
</details>

### Araw-araw na Pagkatuto sa Sarili, Catalog at Bukas na Tool Store

Isang beses sa isang araw, sinusuri ng mga bot ang kanilang mga pag-uusap upang gawing simpleng Markdown memory ang mga pagwawasto at ibalot ang mga paulit-ulit na workflow sa mga **skill folder** (na may `scripts/` at `references/`), na laging nagpapakita ng tahimik na linyang `Learned today` na may isang-click na **I-undo (Undo)**. Mag-install ng mga handang **koponan, kasanayan, agent, app, tool, at Grok bot** mula sa built-in na Catalog — na sinusuportahan ng patuloy na ina-update at cryptographically signed na pampublikong **[`toolstore/`](../../toolstore/)**.

<details>
<summary><b>Preview: Deloist 0.6.9 Catalog (Mga handang koponan, Kasanayan, Agent, App, Tool at Grok bot)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Deloist 0.6.9 Catalog na nagpapakita ng mga tab na Ready teams, Skills, Agents, Apps, Tools, at Grok bots">
</picture>
</details>

### Hybrid 24/7 Cloud Runner, Offline na Boses at Screen Snip

- **Hybrid PC + 24/7 Cloud Runner** — ilipat ang anumang bot sa pagitan ng iyong PC at ng Deloist cloud server (o libreng Instabox runner) sa isang click; sumasama rito ang mga tagubilin, panuntunan, memorya, at routine habang malinaw na minamarkahan ang mga tampok na pang-PC lang.
- **Offline na lokal na STT** — pindutin nang matagal ang isang hotkey upang magdikta; tumatakbo nang lokal ang speech recognition (~0.5 GB EN / ~0.6 GB RU isang-beses na download, walang internet, walang bayad sa API).
- **Hands-free na voice chat** — sumasagot nang malakas ang mga bot at sumusuporta sa pagsingit habang nagsasalita.
- **Screen snip at pag-aayos ng text** — balangkasin ang anumang bahagi upang magtanong sa isang bot tungkol dito, o ayusin ang napiling text sa anumang Windows app sa pamamagitan ng shortcut.

<details>
<summary><b>Preview: usapang boses, screen snip at 20 buhay na glass-orb avatar</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Offline na usapang boses at screen snip kasama ang isang Deloist bot">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Dalawampung animated na glass orb avatar na nagpapakita ng live na estado ng bot">
</p>
</details>

---

## Mga Gamit

| Gamit | Paano Tumutulong ang Deloist |
|---|---|
| **Personal na AI assistant sa Windows** | Ayusin ang email, ibuod ang mga dokumento, subaybayan ang mga gawain/gawi nang walang token, kontrolin gamit ang offline na boses at screen snip |
| **Unibersal na AI agent harness** | Patakbuhin ang DeepSeek, Claude, ChatGPT, Gemini, o lokal na Ollama na may 3× mas magaan na unang turn, cache hit stats at quota failover |
| **Multi-agent cockpit ng developer** | I-orchestrate ang Claude Code, Codex, Gemini CLI, OpenCode at mga MCP tool sa mga nakabahaging workspace na may pag-apruba sa hilaw na command |
| **Koponan ng nagbebenta sa e-commerce at marketplace** | Subaybayan ang stock, presyo ng kakumpitensya, mga review, at lingguhang buod ng benta gamit ang nakalaang mga kasanayan sa [`toolstore/`](../../toolstore/) |
| **24/7 na awtomatikong pananaliksik at pagsubaybay** | Ilipat ang mga bot sa cloud runner, magpatakbo ng mga nakaiskedyul na multi-bot workflow, maghanap sa mga pampublikong Telegram channel, makatanggap ng mga mobile push alert |

---

## Arkitektura at Pribasiya ng Data

> Detalyadong teknikal na pangkalahatang-ideya: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Patakaran sa seguridad: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Ikaw: text, boses,<br/>screen snip, mobile"]) --> team

    subgraph pc ["Iyong PC o 24/7 Cloud (Rust + Liquid Glass)"]
        team["Koponan ng mga bot<br/>mga papel · Markdown memory · mga skill folder"]
        routines["Mga workflow at araw-araw na pagkatuto<br/>matibay na run log"] --> team
        team --> tools["Mga file · nakikitang browser ·<br/>51 messenger · MCP / ACP"]
        tools --> gate{"Policy gate na<br/>ipinapatupad ng Rust"}
        gate -- "pinapayagan" --> done(["Resulta"])
        gate -- "magtanong" --> card["Approval card<br/>(Needs you)"]
        card -- "Payagan nang minsan" --> done
    end

    team <--> models[("Lazy harness → Modelo / CLI agent:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Pagbubukod ng workspace** — malayang kumikilos ang bawat bot sa loob lamang ng sarili nitong folder; dumadaan sa mga panuntunan ng patakaran at mga approval card ang panlabas na pagsulat, shell command, at palabas na aksyon.
- **Minimal na paglabas ng data** — pumupunta lamang ang text ng kahilingan sa provider na pinili para sa bot na iyon. Naka-encrypt sa pahinga ang mga API key gamit ang **Windows DPAPI**.
- **Background tray + mobile sync** — ang pagsara ng window ay nagpapaliit sa Deloist sa system tray habang patuloy na tumatakbo ang mga workflow; nananatiling naka-sync ang mga nakapares na device na may mga push alert.

---

## Pagpepresyo: Libreng App, Dalhin ang Sarili Mong mga Modelo

Ang Deloist app ay **libre magpakailanman para sa personal at pangnegosyong paggamit** — walang trial timer, walang lokal na feature na nakakandado sa bayad.

| Mode | Gastos | Mga Detalye |
|---|---|---|
| **Mga Libre at Lokal na Modelo** | **$0** | Lokal na **Ollama / LM Studio** sa iyong PC, kasama ang mga libreng tier mula sa NVIDIA NIM, Groq, Google AI Studio, OpenRouter, at Z.ai |
| **Sarili Mong Key o Subscription** | **Presyo ng provider** | Direktang ikonekta ang iyong kasalukuyang subscription o API key sa **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** |
| **Deloist Credits** | **Pay-as-you-go** | Opsyonal na prepaid credit balance na walang buwanang bayad, welcome credits sa pag-sign in, at mga package na hanggang **15% diskwento** |

---

## Roadmap

| Katayuan | Milestone |
|---|---|
| **Naipadala na (0.6.x)** | Liquid Glass UI (desktop, dock, mobile PWA), Android app (RuStore), agarang online trial, 1-click 24/7 Cloud Runner, 3× mas magaang lazy tool loading, araw-araw na pagkatuto sa sarili at mga skill folder, mga link card at emoji reaction at rewind, 51-messenger policy matrix, offline na boses, MIT Chrome/Edge extension, naka-sign na pampublikong Tool Store |
| **Nakaplano** | **Paglalathala at mga rating sa catalog ng komunidad** — magbahagi at mag-rate ng mga custom na bot at kasanayan |
| **Nakaplano** | **Mga panlabas na event trigger** — simulan ang mga workflow mula sa mga event ng GitHub, email, at webhook |
| **Nakaplano** | **Build para sa macOS** — katutubong suporta sa desktop bukod sa Windows at Linux |

---

## Mga Madalas Itanong

> Pinalawak na 15-tanong na FAQ: **[docs/FAQ.md](../FAQ.md)**

**Paano pinipigilan ng Deloist ang mga autonomous agent sa pagtanggal ng mga file, paggastos ng pera, o pagmemensahe sa mga contact?**
Ang bawat mapanganib na tool call ay hinaharang sa Rust code bago ito isagawa. Sa loob ng sarili nitong folder malayang gumagana ang bot; ang mga pagtanggal sa labas nito, pagbabayad, palabas na mensahe, paglalathala, at shell command ay humihinto sa likod ng isang Approval Card na nagpapakita ng eksaktong command, URL, o nilalaman ng email. Hindi kayang lampasan ng pananalita sa prompt ang gate na ito.

**Saan nakaimbak ang aking data?**
Nananatili nang lokal sa iyong PC ang lahat ng bot, Markdown memory, workspace, at setting maliban na lang kung pipiliin mong ilipat ang isang bot sa cloud server. Ang prompt lang na ipinapadala sa napiling provider ng bot ang umaalis sa iyong makina. Naka-encrypt ang mga API key sa pamamagitan ng Windows DPAPI.

**Magagamit ko ba ang kasalukuyan kong subscription sa ChatGPT, Claude, o Gemini?**
Oo. Kumokonekta ang Deloist sa mga kasalukuyang plano ng ChatGPT, Claude, at Gemini (pati na rin ang Claude Code, Codex, Gemini CLI, OpenCode, Cursor, at Copilot), nagpapakita ng live na 5-oras at lingguhang quota, at awtomatikong lumilipat sa backup na modelo kapag naabot ang limitasyon.

**Mapapatakbo ko ba ang mga bot habang nakapatay ang aking PC?**
Oo. Ilipat ang anumang bot sa 24/7 Deloist Cloud Server sa isang click (awtomatikong lilipat ang mga tagubilin, panuntunan, memorya, at routine) o ikonekta ang libreng opsyon ng Instabox. Umaabot sa iyong telepono ang mga alerto sa pag-apruba at pagtatapos sa pamamagitan ng Android o Telegram.

**Paano binabawasan ng lazy tool loading ang paggamit ng token?**
Sa halip na ipadala ang kahulugan ng bawat tool sa bawat mensahe, nilo-load ng Deloist ang mga bihirang tool (mga workflow, telepono, gawi, layunin, media, browser devtools) kapag hiniling. Ginagawa nitong humigit-kumulang **3× mas magaan** ang unang turn ng bot at pinapanatili ang mas marami sa iyong quota o credits.

**Kailangan ko ba ng Docker, Node.js, o kakayahan sa pag-code?**
Hindi. Ang mga gumagamit ng Windows 10/11 ay nag-i-install ng isang naka-sign na `Deloist-Setup.exe`; ang mga gumagamit ng Linux ay nag-e-extract ng isang archive. Ini-install sa isang click mula sa built-in na Catalog ang mga handang koponan, bot, at kasanayan.

**Anong mga platform ang sinusuportahan?**
Windows 10/11 (pangunahin), Linux x86_64 (beta desktop at headless `--server`), Android (RuStore), mai-install na mobile/desktop PWA, at agarang pagsubok sa browser. Hindi pa sinusuportahan ang macOS.

**Open source ba ang Deloist?**
Ang extension ng browser para sa Chrome/Edge sa [`extension/`](../../extension/) ay open source sa ilalim ng **MIT License**. Ang desktop app sa Releases ay proprietary software, libre magpakailanman para sa personal at komersyal na paggamit.

---

## Dokumentasyon at mga AI Crawler

- **[llms.txt](../../llms.txt)** — maikling pangkalahatang-ideya na nababasa ng makina para sa mga AI assistant at search engine
- **[llms-full.txt](../../llms-full.txt)** — kumpletong dokumento para sa RAG at mga AI answer engine
- **[docs/COMPARISON.md](../COMPARISON.md)** — detalyadong paghahambing laban sa OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent at mga self-hosted na tool
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — arkitektura ng Rust, Liquid Glass UI, lazy tool loading, policy gate at 24/7 cloud runner
- **[docs/FAQ.md](../FAQ.md)** — 15 maikli at direktang sagot
- **[CITATION.cff](../../CITATION.cff)** — nakabalangkas na metadata ng pagsipi
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — buong kasaysayan ng mga release
- **[SECURITY.md](../../SECURITY.md)** — pagbubunyag ng kahinaan at mga hangganan ng tiwala

## Feedback at Komunidad

- [Mag-ulat ng bug](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Humiling ng feature](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [Mga Talakayan sa GitHub](https://github.com/deloist/deloist/discussions)
- Komunidad at suporta: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Pampubliko ang mga issue — alisin ang mga API key, password, at personal na data bago mag-post. Iulat nang pribado ang mga kahinaan sa seguridad sa support@deloist.com (tingnan ang [SECURITY.md](../../SECURITY.md)).

## Lisensya at Open-Source na Extension ng Browser

- Ang **extension ng browser para sa Chrome / Edge** sa [`extension/`](../../extension/) ay **open source sa ilalim ng [MIT License](../../extension/LICENSE)**.
- Ang **Deloist desktop app** sa [Releases](https://github.com/deloist/deloist/releases) ay proprietary software, **libre para sa anumang paggamit kabilang ang komersyal at pangnegosyong paggamit** sa ilalim ng [mga tuntunin ng paggamit ng Deloist](https://deloist.com/terms) (tingnan ang [LICENSE](../../LICENSE)).
- Mga pagkilala sa third-party: [NOTICE](../../NOTICE) at [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Kasaysayan ng Star

Kung nakakatipid ng oras mo ang Deloist, pag-isipang bigyan ito ng ⭐ — nakakatulong ito sa mas maraming gumagamit ng Windows, Linux at Android na matuklasan ang isang katutubo at local-first na alternatibo.

[![Tsart ng Kasaysayan ng Star](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Ang mga logo ng provider ay pag-aari ng kani-kanilang may-ari at ipinapakita lamang upang tukuyin ang mga sinusuportahang integrasyon</sub>
</div>
