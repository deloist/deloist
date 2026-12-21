<div align="center">

<img src="../images/bots.webp" width="380" alt="Deloist AI 代理機器人：會微笑、思考、搜尋與休眠的發光玻璃球體">

# Deloist

**以 Rust 與 Liquid Glass UI 打造的本地優先 AI 代理團隊與通用 AI 代理引擎。**<br>
原生支援 **Windows 10/11、Linux（Beta）、Android 與 24/7 雲端** —— **OpenClaw**、**Grok Bot**、**Claude Duet**、**OpenAI dots**、**Claude Cowork** 與 **Muse** 的本地替代方案。

使用**你自己的模型與訂閱**（ChatGPT、Claude、Gemini、DeepSeek、Ollama、Claude Code、Codex、MCP 與 ACP）運行持久化的多代理團隊 —— 具備**首輪輕量 3 倍**、**程式層強制人工審批卡片**、**51 款即時通訊軟體規則**、**專用瀏覽器控制**、**每日自我學習**、**離線語音**以及**相容 Obsidian 的 Markdown 記憶**。

[![最新版本](https://img.shields.io/github/v/release/deloist/deloist?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![下載次數](https://img.shields.io/github/downloads/deloist/deloist/total?label=%E4%B8%8B%E8%BC%89%E6%AC%A1%E6%95%B8&color=f97316)](https://github.com/deloist/deloist/releases)
[![支援平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#快速開始windowslinuxandroid-與網頁版)
[![Rust 建置](https://img.shields.io/badge/%E6%8A%80%E8%A1%93%E6%A3%A7-Rust-dea584?logo=rust&logoColor=white)](#架構與資料隱私)
[![免費應用程式](https://img.shields.io/badge/%E8%B2%BB%E7%94%A8-%E5%80%8B%E4%BA%BA%E8%88%87%E5%95%86%E7%94%A8%E5%85%8D%E8%B2%BB-22c55e)](#定價程式永久免費自帶模型)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ 下載 Windows 桌面版](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 線上試用（免安裝）](https://my.deloist.com/cloud)** ·
**[Linux（Beta）](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[官方網站](https://deloist.com) ·
[工具商店](../../toolstore/) ·
[更新日誌](../../CHANGELOG.en.md) ·
[方案比較](../COMPARISON.md) ·
[技術架構](../ARCHITECTURE.md) ·
[常見問題](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[為何選擇 Deloist](#為何選擇-deloist) · [方案比較](#方案比較) · [快速開始](#快速開始windowslinuxandroid-與網頁版) · [核心功能](#核心功能) · [應用場景](#應用場景) · [架構與隱私](#架構與資料隱私) · [定價方案](#定價程式永久免費自帶模型) · [開發路線圖](#開發路線圖) · [常見問題](#常見問題)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Deloist 0.6.9 Liquid Glass 桌面版介面：多代理團隊側邊欄、可展開的工作紀錄、支援表情符號回應的 Markdown 回答與簡潔輸入框">
</picture>

## 為何選擇 Deloist

多數 AI 代理工具都迫使你做出兩難的妥協：**封閉式雲端機器人**將你綁定在單一廠商並把資料留在對方伺服器上，而**自架平台**則要求繁瑣的 Docker、Postgres、Node 24 與脆弱的終端機環境設定。

**Deloist** 是一款**單一原生 Rust 應用程式**，搭載現代化的 **Liquid Glass UI**（Windows 採用 WebView2、Linux 採用 WebKitGTK，支援無頭 `--server`、行動端 PWA 與 Android 應用程式），讓你在**自己的電腦上——或 24/7 雲端——運行持久化的多代理團隊**：

- **零基礎架構負擔** —— 只需安裝一個已簽章的 `.exe` 桌面版程式（無須 Docker、無 Electron 肥大體積、無須 Postgres），或直接開啟免安裝的瀏覽器即時試用。
- **通用 AI 代理引擎（首輪輕量 3 倍）** —— 延遲工具載入僅在需要時按需取得冷門工具，不再讓每輪提示詞膨脹，搭配即時 Prompt 快取命中統計，讓長任務兼顧速度與成本。
- **同一團隊混搭任意模型與程式設計代理** —— 透過 **MCP** 與 **ACP** 自由組合 ChatGPT、Claude、Gemini、DeepSeek、Grok、Ollama、LM Studio 以及 **Claude Code、Codex、Gemini CLI、Cursor、OpenCode**，提供即時 5 小時 / 每週額度追蹤與自動容錯切換。
- **程式層強制人工審批安全機制（HITL）** —— 由 Rust 執行階段（而非提示詞）在程式碼層暫停檔案刪除、付款、對外訊息與 Shell 指令，彈出顯示精確原始參數的**審批卡片**。
- **PC 本地 + 24/7 雲端混合執行** —— 將隱私檔案與離線語音保留在本地，也能在關機前將任意機器人一鍵移轉至 24/7 雲端伺服器持續執行。
- **每日自我學習與 Obsidian 就緒記憶** —— 機器人每天回顧對話並更新純文字 `.md` 記憶檔案，將重複流程封裝為可重用的技能資料夾（含腳本與參考資料），每次學習皆支援一鍵**復原**。

---

## 方案比較

> 完整逐項功能對照表：**[docs/COMPARISON.md](../COMPARISON.md)**

| 功能項目 | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw 與自架平台** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **安裝與執行環境** | **原生 Rust + Liquid Glass**（`.exe`、Linux Beta、Android、PWA；免 Docker） | 雲端 SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 與線上試用** | **即時網頁試用 + 一鍵 24/7 雲端執行器** | 雲端 SaaS | 自管 VPS / 容器 |
| **模型與自有訂閱** | **30+ 供應商、Ollama/LM Studio、自帶 ChatGPT/Claude/Gemini 訂閱 + 容錯切換** | 綁定單一廠商 | 多模型 / CLI 代理 |
| **代理引擎效率** | **延遲工具載入（首輪輕 3 倍）** + 快取命中統計 | 廠商託管 | 通常每輪傳送完整工具 Schema |
| **程式設計代理（ACP / MCP）** | **原生內建**（Claude Code、Codex、Gemini CLI、OpenCode、Cursor、Copilot、MCP） | 受限 / 僅限自家生態 | 視專案而定 |
| **人工審批卡片（HITL）** | **Rust 強制閘門**（精確顯示指令/URL/郵件；夜間排程僅依規則放行） | 基本或無 | 視專案而定（容器內常無限制） |
| **即時通訊防護規則** | **51 款通訊軟體 × 6 項獨立操作規則**（`永不 / 詢問 / 允許`） | 受限 | 管道少、權限顆粒度粗 |
| **專用瀏覽器** | **可視化 Chrome/Obscura/Moli + 接管控制 + MIT 開源擴充功能** | 雲端瀏覽器 | 容器 / VNC 瀏覽器 |
| **離線語音與截圖** | **本地離線語音轉文字（STT）**、免持 TTS 語音 + 插話打斷、螢幕截圖提問 | 僅限雲端 | 多半僅支援文字 |
| **記憶與學習** | **純 Markdown（Obsidian）+ 每日自我學習與技能資料夾** | 不透明的雲端記憶 | 資料庫或混合檔案 |
| **價格** | **程式免費**（個人與商用）+ 自帶模型或按量計費 **Credits** | 付費廠商訂閱 | 開源免費 / 付費託管 |

---

## 快速開始：Windows、Linux、Android 與網頁版

### Windows 10 / 11（推薦）
1. 下載已簽章的安裝程式：**[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)**（Windows 11 已內建 WebView2）。
2. 連接任意模型：**免費額度**（NVIDIA、Groq、Google AI Studio、OpenRouter、Z.ai）、**本地 Ollama / LM Studio**、**你自己的 ChatGPT / Claude / Gemini 訂閱或 API Key**，或預付 **Deloist Credits**。
3. 從內建**目錄（Catalog）**一鍵安裝現成團隊、機器人或技能，透過文字或語音指派第一個任務。

### 線上試用（免安裝）
- 直接在瀏覽器啟動 Liquid Glass 工作區：**[my.deloist.com/cloud](https://my.deloist.com/cloud)**（俄語入口：[my.deloist.ru/cloud](https://my.deloist.ru/cloud)）。

### Linux（Beta）與 Android
- **Linux 桌面版**（WebKitGTK 4.1）：[Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux 無頭伺服器**（`deloist --server`）：[deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **校驗碼：** 每次發佈皆隨附 `SHA256SUMS-linux.txt`。
- **Android 與 PWA：** 透過 RuStore 安裝 Android 應用程式，或在 iPhone、Android 與桌面端將 Deloist 安裝為 PWA 以接收即時推播通知。

更新檔均附有數位簽章，並可在應用程式內一鍵完成更新。

---

## 核心功能

### 跨平台 Liquid Glass UI（桌面版、桌面懸浮塢與行動端）

整個應用程式共享一套基於 React 19 與 Tailwind v4 建構的統一 **Liquid Glass** 介面——提供適合日常專注的**簡潔檢視（Simple view）**、專為進階使用者設計的**完整檢視（Full view）**、深色與淺色主題、英語與俄語介面、配備 20 個動態玻璃球頭像的螢幕邊緣**桌面機器人塢（Desktop Bot Dock）**，以及當機器人需要審批或完成任務時即時通知你的**行動端 PWA / Android 應用程式**。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Deloist 0.6.9 Liquid Glass 行動端 PWA 畫面與附帶待審批徽章的桌面懸浮機器人塢">
</picture>

### 多代理團隊、富媒體對話與 Markdown 工作區

將不同專長的機器人（銷售、編輯、研究員、助理、工程師）組成團隊，共享記憶並透過 `@` 提及完成任務交接。自 **0.6.9** 版起，對話支援**連結預覽卡片**、**YouTube 封面**、**內嵌影片播放**、**表情符號回應**（`👍`/`👎` 會直接回饋至下一輪對話）、**對話回溯**（完整保留檔案與記憶）、**可編輯排隊訊息**（按方向鍵上可將最新訊息拉回輸入框）以及多步驟任務前的單行意圖說明。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="多代理任務交接：分析師在同一對話串中將任務交給商店助理">
</picture>

<details>
<summary><b>預覽：內建 Markdown 檔案檢視器與 Obsidian 就緒工作區</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Deloist 0.6.9 Markdown 檔案預覽，支援預覽/原始碼切換、複製、在 VS Code 中開啟與下載">
</picture>
</details>

### 通用 AI 代理引擎（30+ 模型、訂閱直連、MCP 與 ACP）

為每個機器人指派不同的模型——監控任務用快速模型、複雜推理用前沿模型、機密檔案交給本地模型。延遲工具載入僅在請求時開啟冷門工具，使首輪開銷減少約 **3 倍**；即時額度計量表可追蹤 ChatGPT、Claude 與 Gemini 方案的 **5 小時與每週限額**，並在觸頂時自動容錯切換至備用模型。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="支援 OpenAI、Anthropic、Google、DeepSeek、Ollama 與程式設計代理的多模型代理網路">
</picture>

| 類別 | 支援的供應商與代理 |
|---|---|
| **雲端 LLM** | ChatGPT (OpenAI)、Claude (Anthropic)、Gemini (Google)、Grok (xAI)、DeepSeek、Mistral、Qwen、Kimi、YandexGPT、GigaChat、Z.ai、Perplexity、Cohere |
| **高速 API 與路由器** | OpenRouter、Groq、Cerebras、NVIDIA NIM、Together、Fireworks、Hugging Face |
| **本地推論** | Ollama、LM Studio 及任何相容 OpenAI 的端點 |
| **程式設計代理（ACP / CLI）** | Claude Code、Codex、Gemini CLI、OpenCode、Cursor、GitHub Copilot、Cline、Kilo Code、Goose、Amp、Qoder |
| **工具協定** | MCP (Model Context Protocol)、ACP (Agent Client Protocol) |

<details>
<summary><b>預覽：即時訂閱額度追蹤器與自動備援切換</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="即時追蹤 ChatGPT、Claude 與 Gemini 訂閱的 5 小時與每週額度">
</picture>
</details>

### 程式層強制人工審批卡片（`Needs you` 收件匣）

機器人永遠不會在背景擅自刪除工作區外的檔案、花費金錢、發佈貼文或寄信給他人。高風險工具呼叫會在 Rust 程式碼層暫停，並顯示包含確切原始指令、URL、收件人或郵件內文的**審批卡片**——提示詞注入無法說服程式繞過這道閘門。待處理卡片會集中於 **Needs you** 收件匣，且在重啟程式後依然保留。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Deloist 0.6.9 Liquid Glass 審批卡片：請求寄送電子郵件，顯示高風險標記、拒絕與允許一次按鈕">
</picture>

### 51 款即時通訊規則與專用機器人瀏覽器

機器人可依據 6 項獨立權限（`讀取`、`加入群組`、`在群組發文`、`私訊聯絡人`、`傳送檔案`、`刪除訊息`）與 **51 款即時通訊軟體**（Telegram、WhatsApp、VK、MAX 及另外 47 款）互動，每項皆可設定為 `永不（Never）`、`詢問（Ask）` 或 `允許（Allow）`。支援**免瀏覽器依關鍵字搜尋公開 Telegram 頻道**。針對網頁操作，可選擇 **Chrome、Obscura 或 Moli** 作為機器人的可視化瀏覽器，並支援一鍵**接管控制（Take Control）**——銀行與政府網域預設強制封鎖。選用的開源 [MIT Chrome/Edge 擴充功能](../../extension/) 可透過白名單授予對你個人瀏覽器的存取權限。

<details>
<summary><b>預覽：各通訊軟體細粒度安全策略矩陣</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Telegram 與 51 款通訊軟體的逐項操作安全規則">
</picture>
</details>

<details>
<summary><b>預覽：具備一鍵接管功能的專用機器人瀏覽器</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="附帶即時接管控制按鈕的機器人瀏覽器視窗">
</picture>
</details>

### 持久化工作流、視覺化畫布、任務與習慣

只需描述一次週期性工作，即可依排程或透過視覺化畫布執行多代理鏈（`觸發器 → 機器人 → 機器人 → 審批 → 輸出`）。持久化執行紀錄可在程式重啟與速率限制暫停後接續運行，不會盲目重複外部副作用。內建的**任務、提醒與習慣**模組可在本地以**零 Token 成本**解析簡易提醒。

<details>
<summary><b>預覽：Deloist 0.6.9 工作流畫面與可展開的機器人鏈</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Deloist 0.6.9 工作流畫面，顯示包含觸發器、機器人、審批與輸出的排程多機器人鏈">
</picture>
</details>

### 每日自我學習、目錄與開放工具商店

每天一次，機器人會檢視當天對話，將你的糾正轉化為純 Markdown 記憶，並將重複的工作流程打包成**技能資料夾**（含 `scripts/` 與 `references/`），始終顯示簡潔的 `Learned today` 提示列並支援一鍵**復原**。從內建目錄一鍵安裝現成的**團隊、技能、代理、應用、工具與 Grok 機器人**——背後由持續更新且經過密碼學簽章的公開 **[`toolstore/`](../../toolstore/)** 提供支援。

<details>
<summary><b>預覽：Deloist 0.6.9 目錄（現成團隊、技能、代理、應用、工具與 Grok 機器人）</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Deloist 0.6.9 目錄，顯示現成團隊、技能、代理、應用、工具與 Grok 機器人分頁">
</picture>
</details>

### 混合 24/7 雲端執行器、離線語音與螢幕截圖

- **PC + 24/7 雲端混合執行** —— 一鍵在你的電腦與 Deloist 雲端伺服器（或免費 Instabox 執行器）之間移動任何機器人；指令、規則、記憶與常駐流程會隨之移轉，而僅限 PC 本地的能力會有明確標示。
- **本地離線 STT 語音辨識** —— 按住熱鍵即可語音聽寫；語音辨識完全在本地運行（一次性下載約 0.5 GB 英文 / 0.6 GB 俄文模型，免網路、零 API 費用）。
- **免持語音對話** —— 機器人可朗讀回覆並支援隨時語音插話打斷。
- **螢幕截圖與文字修正** —— 框選螢幕任意區域向機器人提問，或在任何 Windows 應用程式中透過快捷鍵修正選取文字。

<details>
<summary><b>預覽：語音對話、螢幕截圖與 20 個動態玻璃球頭像</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="與 Deloist 機器人進行離線語音對話與螢幕截圖提問">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="展示即時機器人狀態的二十個動態玻璃球頭像">
</p>
</details>

---

## 應用場景

| 應用場景 | Deloist 如何協助 |
|---|---|
| **Windows 個人 AI 助理** | 整理郵件、摘要文件、零 Token 追蹤任務與習慣，並透過離線語音與螢幕截圖操作 |
| **通用 AI 代理引擎** | 運行 DeepSeek、Claude、ChatGPT、Gemini 或本地 Ollama，享有首輪輕量 3 倍、快取命中統計與額度備援切換 |
| **開發者多代理駕駛艙** | 在共用工作區協同調度 Claude Code、Codex、Gemini CLI、OpenCode 與 MCP 工具，所有高風險指令皆需原始參數審批 |
| **電商與平台賣家團隊** | 使用專用 [`toolstore/`](../../toolstore/) 技能監控庫存、競品價格、評論與每週銷售摘要 |
| **24/7 自動化研究與監控** | 將機器人移轉至雲端執行器，運行排程多代理工作流、搜尋公開 Telegram 頻道並接收手機推播通知 |

---

## 架構與資料隱私

> 詳細技術架構：**[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · 資安政策：**[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["你：文字、語音、<br/>螢幕截圖、行動端"]) --> team

    subgraph pc ["你的電腦或 24/7 雲端（Rust + Liquid Glass）"]
        team["機器人團隊<br/>角色分工 · Markdown 記憶 · 技能資料夾"]
        routines["工作流與每日自我學習<br/>持久化執行紀錄"] --> team
        team --> tools["檔案 · 可視化瀏覽器 ·<br/>51 款通訊軟體 · MCP / ACP"]
        tools --> gate{"Rust 強制執行<br/>策略閘門"}
        gate -- "允許" --> done(["執行結果"])
        gate -- "詢問" --> card["人工審批卡片<br/>（Needs you）"]
        card -- "允許一次" --> done
    end

    team <--> models[("延遲載入引擎 → 模型 / CLI 代理：<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **工作區隔離** —— 每個機器人僅在自己的資料夾內自由運作；外部寫入、Shell 指令與對外動作均須通過策略規則與人工審批卡片。
- **最小化資料外傳** —— 請求文字僅傳送給該機器人選定的供應商。API 金鑰在本地使用 **Windows DPAPI** 加密儲存。
- **背景系統匣 + 行動端同步** —— 關閉視窗會將 Deloist 最小化至系統匣繼續執行工作流；已配對裝置可保持同步並接收推播提醒。

---

## 定價：程式永久免費，自帶模型

Deloist 應用程式**對個人與商業用途永久免費**——無試用期限，本地功能無任何付費牆。

| 模式 | 費用 | 說明 |
|---|---|---|
| **免費與本地模型** | **\$0** | 電腦本地運行 **Ollama / LM Studio**，搭配 NVIDIA NIM、Groq、Google AI Studio、OpenRouter 與 Z.ai 的免費額度 |
| **自有金鑰或訂閱** | **依供應商費率** | 直接連結你現有的 **ChatGPT、Claude、Gemini、DeepSeek、Grok、GigaChat** 訂閱或 API 金鑰 |
| **Deloist Credits** | **按量計費** | 選用的預付點數餘額，無月費，登入即贈歡迎點數，方案儲值最高享 **85 折（省 15%）** |

---

## 開發路線圖

| 狀態 | 里程碑 |
|---|---|
| **已發佈（0.6.x）** | Liquid Glass UI（桌面版、懸浮塢、行動端 PWA）、Android 應用（RuStore）、線上即時試用、一鍵 24/7 雲端執行器、首輪輕量 3 倍的延遲工具載入、每日自我學習與技能資料夾、連結卡片與表情符號回應及對話回溯、51 款通訊軟體策略矩陣、離線語音、MIT 開源 Chrome/Edge 擴充功能、數位簽章公開工具商店 |
| **規劃中** | **社群目錄發佈與評分** —— 分享並評分自訂機器人與技能 |
| **規劃中** | **外部事件觸發器** —— 透過 GitHub、電子郵件與 Webhook 事件啟動工作流 |
| **規劃中** | **macOS 原生版本** —— 延伸至 Windows 與 Linux 之外的原生桌面版支援 |

---

## 常見問題

> 完整 15 題詳細解答：**[docs/FAQ.md](../FAQ.md)**

**Deloist 如何防止自主代理刪除檔案、花錢或傳訊給聯絡人？**
所有高風險工具呼叫都會在執行前於 Rust 程式碼層被攔截。機器人僅可在自己的資料夾內自由作業；資料夾外的刪除、付款、對外訊息、發佈內容與 Shell 指令都會停留在審批卡片前，並顯示確切的指令、URL 或郵件內文。提示詞語句無法繞過此閘門。

**我的資料儲存在哪裡？**
除非你選擇將機器人移轉至雲端伺服器，否則所有機器人、Markdown 記憶、工作區與設定都會保留在你的本地電腦上。只有傳送給該機器人選定供應商的提示詞會離開你的機器。API 金鑰透過 Windows DPAPI 加密保護。

**我可以使用現有的 ChatGPT、Claude 或 Gemini 訂閱嗎？**
可以。Deloist 可連接現有的 ChatGPT、Claude 與 Gemini 方案（以及 Claude Code、Codex、Gemini CLI、OpenCode、Cursor 與 Copilot），即時顯示 5 小時與每週額度，並在達到上限時自動切換至備用模型。

**電腦關機時機器人也能運作嗎？**
可以。一鍵將任何機器人移轉至 24/7 Deloist 雲端伺服器（指令、規則、記憶與常駐流程會自動移轉），或連接免費的 Instabox 方案。審批與完成通知會透過 Android 或 Telegram 傳送至你的手機。

**延遲工具載入如何減少 Token 用量？**
Deloist 不會在每則訊息都傳送全部工具定義，而是依請求動態載入冷門工具（工作流、電話、習慣、目標、媒體、瀏覽器開發者工具）。這讓機器人的首輪請求輕量約 **3 倍**，替你保留更多額度或點數。

**我需要 Docker、Node.js 或程式設計技能嗎？**
不需要。Windows 10/11 使用者只需安裝單一已簽章的 `Deloist-Setup.exe`；Linux 使用者解壓單一封裝檔即可。內建目錄支援一鍵安裝現成的團隊、機器人與技能。

**支援哪些平台？**
主要支援 Windows 10/11，並支援 Linux x86_64（Beta 桌面版與無頭 `--server`）、Android（RuStore）、可安裝的行動/桌面 PWA 以及即時瀏覽器試用。目前尚未支援 macOS。

**Deloist 是開源軟體嗎？**
位於 [`extension/`](../../extension/) 的 Chrome/Edge 瀏覽器擴充功能採用 **MIT 授權條款**開源。Releases 中的桌面版應用程式為專有軟體，但對個人與商業用途永久免費。

---

## 文件與 AI 爬蟲資源

- **[llms.txt](../../llms.txt)** —— 供 AI 助理與搜尋引擎讀取的精簡機器可讀概覽
- **[llms-full.txt](../../llms-full.txt)** —— 供 RAG 與 AI 問答引擎使用的完整獨立技術檔案
- **[docs/COMPARISON.md](../COMPARISON.md)** —— 與 OpenClaw、Grok Bot、Claude Duet、OpenAI dots、Claude Cowork、Hermes Agent 及自架工具的詳細比較
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** —— Rust 架構、Liquid Glass UI、延遲工具載入、策略閘門與 24/7 雲端執行器
- **[docs/FAQ.md](../FAQ.md)** —— 15 個簡潔直接的常見問題解答
- **[CITATION.cff](../../CITATION.cff)** —— 結構化引用中繼資料
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** —— 完整版本更新紀錄
- **[SECURITY.md](../../SECURITY.md)** —— 漏洞通報機制與信任邊界

## 回饋與社群

- [回報錯誤](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [功能許願](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub 討論區](https://github.com/deloist/deloist/discussions)
- 社群與支援：[Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Issue 內容皆為公開——張貼前請移除 API 金鑰、密碼與個人資料。若發現安全漏洞，請私下寄信至 support@deloist.com（詳見 [SECURITY.md](../../SECURITY.md)）。

## 授權條款與開源瀏覽器擴充功能

- 位於 [`extension/`](../../extension/) 的 **Chrome / Edge 瀏覽器擴充功能**採用 **[MIT 授權條款](../../extension/LICENSE)** 開源。
- [Releases](https://github.com/deloist/deloist/releases) 中的 **Deloist 桌面版程式**為專有軟體，依據 [Deloist 使用條款](https://deloist.com/terms) **免費供包含商業與企業在內的任何用途使用**（詳見 [LICENSE](../../LICENSE)）。
- 第三方聲明：[NOTICE](../../NOTICE) 與 [`THIRD_PARTY/`](../../THIRD_PARTY/)。

## Star 歷史

如果 Deloist 替你節省了時間，歡迎點亮一顆 ⭐ —— 這能幫助更多 Windows、Linux 與 Android 使用者發現這個原生、本地優先的替代方案。

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · 各供應商標誌歸其各自所有者所有，僅用於識別支援的整合項目</sub>
</div>
