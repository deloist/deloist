<div align="center">

<img src="../images/bots.webp" width="380" alt="Deloist AI 智能体：会微笑、思考、搜索和休眠的发光玻璃球体">

# Deloist

**基于 Rust 与 Liquid Glass UI 构建的本地优先 AI 代理团队与通用 AI 代理引擎。**<br>
原生支持 **Windows 10/11、Linux（Beta）、Android 与 24/7 云端** —— **OpenClaw**、**Grok Bot**、**Claude Duet**、**OpenAI dots**、**Claude Cowork** 与 **Muse** 的本地替代方案。

使用**你自己的模型与订阅**（ChatGPT、Claude、Gemini、DeepSeek、Ollama、Claude Code、Codex、MCP 与 ACP）运行持久化多智能体团队 —— 具备**首轮体积轻量 3 倍**、**应用层强制人工审批卡片**、**51 个即时通讯工具权限规则**、**专用浏览器控制**、**每日自我学习**、**离线语音**以及**兼容 Obsidian 的 Markdown 记忆**。

[![最新版本](https://img.shields.io/github/v/release/deloist/deloist?label=%E5%8F%91%E5%B8%83%E7%89%88%E6%9C%AC&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![下载量](https://img.shields.io/github/downloads/deloist/deloist/total?label=%E4%B8%8B%E8%BD%BD%E9%87%8F&color=f97316)](https://github.com/deloist/deloist/releases)
[![支持平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#快速开始windowslinuxandroid-与网页版)
[![Rust 构建](https://img.shields.io/badge/%E6%8A%80%E6%9C%AF%E6%A0%88-Rust-dea584?logo=rust&logoColor=white)](#架构与数据隐私)
[![免费应用](https://img.shields.io/badge/%E8%B4%B9%E7%94%A8-%E4%B8%AA%E4%BA%BA%E4%B8%8E%E5%95%86%E7%94%A8%E5%85%8D%E8%B4%B9-22c55e)](#定价应用永久免费自带模型)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ 下载 Windows 桌面端](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 在线试用（免安装）](https://my.deloist.com/cloud)** ·
**[Linux（Beta）](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[官网](https://deloist.com) ·
[工具商店](../../toolstore/) ·
[更新日志](../../CHANGELOG.en.md) ·
[方案对比](../COMPARISON.md) ·
[技术架构](../ARCHITECTURE.md) ·
[常见问题](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[为什么选择 Deloist](#为什么选择-deloist) · [方案对比](#方案对比) · [快速开始](#快速开始windowslinuxandroid-与网页版) · [核心能力](#核心能力) · [应用场景](#应用场景) · [架构与隐私](#架构与数据隐私) · [定价方案](#定价应用永久免费自带模型) · [路线图](#路线图) · [常见问题](#常见问题)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Deloist 0.6.9 Liquid Glass 桌面端界面：多智能体团队侧边栏、可展开的工作日志、支持表情反馈的 Markdown 回复以及简洁输入框">
</picture>

## 为什么选择 Deloist

大多数 AI 代理工具都会迫使你做出糟糕的权衡：**封闭式云端机器人**将你锁定在单一厂商并把数据留在对方服务器上，而**自托管平台**又要求部署 Docker、Postgres、Node 24 以及脆弱的终端环境。

**Deloist** 是一款**单文件原生 Rust 应用**，配备现代化的 **Liquid Glass UI**（Windows 上基于 WebView2，Linux 上基于 WebKitGTK，支持无头 `--server`、移动端 PWA 和 Android 应用），让你可以在**自己的电脑上——或 24/7 云端——运行持久化的多智能体团队**：

- **零基础设施开销** —— 安装一个已签名的 `.exe` 桌面端（无需 Docker、无 Electron 臃肿体积、无需 Postgres），或直接打开浏览器免安装即时试用。
- **通用 AI 代理引擎（首轮轻量化 3 倍）** —— 延迟加载（Lazy Tool Loading）仅在需要时按需获取冷门工具，不再撑爆每轮提示词，配合实时 Prompt 缓存命中统计让长任务既快又省钱。
- **同一团队混用任意模型与编程代理** —— 通过 **MCP** 和 **ACP** 自由组合 ChatGPT、Claude、Gemini、DeepSeek、Grok、Ollama、LM Studio 以及 **Claude Code、Codex、Gemini CLI、Cursor、OpenCode**，提供实时 5 小时 / 每周额度追踪与自动故障转移。
- **应用层强制人工审批（HITL）** —— 由 Rust 运行时（而非提示词）在代码层拦截文件删除、资金支付、对外发信和 Shell 命令，弹出显示精确原始参数的**审批卡片**。
- **PC 本地 + 24/7 云端混合运行** —— 私密文件与离线语音留在本地处理，也可以在关机前一键将任意代理迁移至 24/7 云端服务器持续执行。
- **每日自我学习与 Obsidian 就绪记忆** —— 代理每天复盘对话并更新纯文本 `.md` 记忆文件，将重复流程沉淀为可复用的技能文件夹（含脚本与参考资料），每次学习均支持一键**撤销**。

---

## 方案对比

> 逐项功能完整对比：**[docs/COMPARISON.md](../COMPARISON.md)**

| 能力维度 | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw 与自托管平台** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **安装与运行时** | **原生 Rust + Liquid Glass**（`.exe`、Linux Beta、Android、PWA；无需 Docker） | 云端 SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 与在线试用** | **即时网页试用 + 一键 24/7 云端运行器** | 云端 SaaS | 自建 VPS / 容器 |
| **模型与自有订阅** | **30+ 模型服务商、Ollama/LM Studio、自带 ChatGPT/Claude/Gemini 订阅 + 自动切换** | 锁定单一厂商 | 多模型 / CLI 代理 |
| **代理引擎效率** | **工具延迟加载（首轮轻 3 倍）** + 缓存命中统计 | 厂商托管 | 通常每轮发送完整工具 Schema |
| **编程代理（ACP / MCP）** | **原生内置**（Claude Code、Codex、Gemini CLI、OpenCode、Cursor、Copilot、MCP） | 受限 / 仅限自家生态 | 因项目而异 |
| **人工审批卡片（HITL）** | **Rust 强制拦截门禁**（精确展示命令/URL/邮件；夜间任务仅按规则放行） | 基础或无 | 因项目而异（容器内常无限制） |
| **即时通讯安全规则** | **51 个通讯软件 × 6 项独立操作规则**（`从不 / 询问 / 允许`） | 受限 | 渠道少，权限粒度粗 |
| **专用浏览器** | **可视化 Chrome/Obscura/Moli + 一键接管 + MIT 开源扩展** | 云端浏览器 | 容器 / VNC 浏览器 |
| **离线语音与截屏** | **本地离线语音转文字（STT）**、免提 TTS 播报 + 语音打断、屏幕截图提问 | 仅限云端 | 大多仅支持文字 |
| **记忆与自我学习** | **纯 Markdown（兼容 Obsidian）+ 每日自我学习与技能文件夹** | 不透明的云端记忆 | 数据库或混合文件 |
| **价格** | **应用永久免费**（个人与商用）+ 自带模型或按量付费 **Credits** | 付费厂商订阅 | 开源免费 / 托管付费 |

---

## 快速开始：Windows、Linux、Android 与网页版

### Windows 10 / 11（推荐）
1. 下载已签名安装包：**[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)**（Windows 11 已内置 WebView2）。
2. 接入任意模型：**免费额度**（NVIDIA、Groq、Google AI Studio、OpenRouter、Z.ai）、**本地 Ollama / LM Studio**、**你自己的 ChatGPT / Claude / Gemini 订阅或 API Key**，或预充 **Deloist Credits**。
3. 从内置**目录（Catalog）**一键安装现成团队、智能体或技能，通过文字或语音下达第一个任务。

### 在线试用（免安装）
- 直接在浏览器启动 Liquid Glass 工作台：**[my.deloist.com/cloud](https://my.deloist.com/cloud)**（俄语入口：[my.deloist.ru/cloud](https://my.deloist.ru/cloud)）。

### Linux（Beta）与 Android
- **Linux 桌面端**（WebKitGTK 4.1）：[Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux 无头服务器**（`deloist --server`）：[deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **校验和：** 每次发布均随附 `SHA256SUMS-linux.txt`。
- **Android 与 PWA：** 通过 RuStore 安装 Android 应用，或在 iPhone、Android 和桌面端将 Deloist 安装为 PWA 以接收实时推送通知。

所有版本更新均带数字签名，并可在应用内一键安装。

---

## 核心能力

### 全端统一的 Liquid Glass UI（桌面端、桌面悬浮坞与移动端）

全平台共享一套基于 React 19 与 Tailwind v4 打造的 **Liquid Glass** 界面——包含日常轻办公的**简洁视图（Simple view）**、面向高阶用户的**完整视图（Full view）**、深色与浅色主题、中/英/俄界面语言适配、带有 20 个动态玻璃球头像的边缘**桌面悬浮坞（Desktop Bot Dock）**，以及可随时接收审批与完成提醒的**移动端 PWA / Android 应用**。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Deloist 0.6.9 Liquid Glass 移动端 PWA 视图与桌面悬浮坞（含待审批角标）">
</picture>

### 多智能体团队、富媒体对话与 Markdown 工作区

将不同分工的智能体（销售、编辑、研究员、助理、程序员）编组为团队，共享记忆并通过 `@` 提及实现任务交接。自 **0.6.9** 起，对话支持**链接预览卡片**、**YouTube 视频封面**、**内联视频播放**、**表情反馈**（`👍`/`👎` 将直接回传至下一轮上下文）、**对话回溯**（完整保留文件与记忆）、**可编辑排队消息**（按方向键上将最新消息拉回输入框重新编辑）以及多步任务前的单行意图说明。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="多智能体协作交接：分析师在同一会话线程内将任务转交给商店助理">
</picture>

<details>
<summary><b>预览：内置 Markdown 文件查看器与 Obsidian 就绪工作区</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Deloist 0.6.9 Markdown 文件预览：支持预览/源码切换、复制、在 VS Code 中打开和下载">
</picture>
</details>

### 通用 AI 代理引擎（30+ 模型、订阅直连、MCP 与 ACP）

为每个智能体按需分配最合适的模型——轻量快速模型负责监控，前沿大模型负责深度推理，本地模型处理私密文件。延迟加载工具将首轮上下文开销降低约 **3 倍**，仅在触发时加载低频工具；实时额度仪表盘持续追踪 ChatGPT、Claude 与 Gemini 订阅的 **5 小时与每周限额**，并在触及上限时自动切换至备用模型。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="支持 OpenAI、Anthropic、Google、DeepSeek、Ollama 及编程代理的多模型智能体网络">
</picture>

| 类别 | 支持的服务商与代理 |
|---|---|
| **云端大语言模型** | ChatGPT (OpenAI)、Claude (Anthropic)、Gemini (Google)、Grok (xAI)、DeepSeek、Mistral、Qwen、Kimi、YandexGPT、GigaChat、Z.ai、Perplexity、Cohere |
| **高速 API 与聚合路由** | OpenRouter、Groq、Cerebras、NVIDIA NIM、Together、Fireworks、Hugging Face |
| **本地推理** | Ollama、LM Studio 及任意兼容 OpenAI 接口的端点 |
| **编程代理（ACP / CLI）** | Claude Code、Codex、Gemini CLI、OpenCode、Cursor、GitHub Copilot、Cline、Kilo Code、Goose、Amp、Qoder |
| **工具协议** | MCP (Model Context Protocol)、ACP (Agent Client Protocol) |

<details>
<summary><b>预览：实时订阅额度追踪器与自动降级切换</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="实时追踪 ChatGPT、Claude 和 Gemini 订阅的 5 小时及每周额度">
</picture>
</details>

### 应用层强制人工审批卡片（`Needs you` 收件箱）

智能体永远不会在后台偷偷删除工作区外的文件、花钱、发布内容或给他人发邮件。高风险工具调用会在 Rust 代码层被硬性拦截并渲染出**审批卡片**，完整展示原始命令行、URL、收件人或邮件正文——提示词注入无法绕过该门禁。所有待处理卡片均汇聚在 **Needs you** 收件箱中，重启应用也不会丢失。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Deloist 0.6.9 Liquid Glass 审批卡片：请求发送邮件，附带高风险提示以及拒绝和单次允许按钮">
</picture>

### 51 个即时通讯规则矩阵与专用浏览器

智能体可通过 6 项独立权限（`读取`、`加入群组`、`群内发言`、`私信联系人`、`发送文件`、`删除消息`）与 **51 款即时通讯工具**（Telegram、WhatsApp、VK、MAX 及另外 47 款）交互，每项均可设为 `从不（Never）`、`询问（Ask）` 或 `允许（Allow）`。支持**无需浏览器直接按关键词检索公开 Telegram 频道**。访问网页时，可选择 **Chrome、Obscura 或 Moli** 作为智能体的可视化专用浏览器，并支持一键**接管控制（Take Control）**——银行与政务域名默认硬性屏蔽。另有开源 [MIT Chrome/Edge 浏览器扩展](../../extension/) 可按白名单授权访问你自己的浏览器。

<details>
<summary><b>预览：逐平台即时通讯安全策略矩阵</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="针对 Telegram 及 51 款即时通讯软件的精细化操作安全规则">
</picture>
</details>

<details>
<summary><b>预览：带一键接管按钮的专用代理浏览器</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="带有实时一键接管按钮的代理专用浏览器窗口">
</picture>
</details>

### 持久化工作流、可视化画布、任务与习惯追踪

只需描述一次周期性任务，即可按计划或通过可视化画布运行多智能体编排链（`触发器 → 代理 → 代理 → 人工审批 → 输出`）。持久化运行日志可在应用重启与限流暂停后无缝恢复，避免盲目重复外部副作用。内置的**任务、提醒与习惯**模块支持在本地以**零 Token 消耗**解析日常提醒。

<details>
<summary><b>预览：Deloist 0.6.9 工作流界面与可展开的多代理任务链</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Deloist 0.6.9 工作流界面，展示包含触发器、智能体、审批与输出的定时多代理链路">
</picture>
</details>

### 每日自我学习、内置目录与开放工具商店

每天一次，智能体会复盘当天对话，将你的纠正转化为纯 Markdown 记忆，并把高频工作流封装为**技能文件夹**（含 `scripts/` 与 `references/`），同时在界面展示低调的 `Learned today` 提示行并支持一键**撤销**。你还可以从内置目录一键安装开箱即用的**团队、技能、代理、应用、工具和 Grok 机器人**——底层由持续更新且经过加密签名的公开仓库 **[`toolstore/`](../../toolstore/)** 提供支持。

<details>
<summary><b>预览：Deloist 0.6.9 目录（现成团队、技能、代理、应用、工具与 Grok 机器人）</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Deloist 0.6.9 目录页面，展示现成团队、技能、代理、应用、工具和 Grok 机器人标签页">
</picture>
</details>

### 混合 24/7 云端运行器、离线语音与屏幕截图提问

- **PC + 24/7 云端混合运行** —— 一键将任意智能体在本地电脑与 Deloist 云端服务器（或免费 Instabox 运行器）之间迁移；指令、安全规则、记忆与定时任务同步转移，仅限 PC 本地的能力会清晰标注。
- **本地离线语音识别（STT）** —— 按住快捷键即可语音输入；识别完全在本地运行（一次性下载约 0.5 GB 英文 / 0.6 GB 俄文模型，零联网、零 API 费用）。
- **免提语音对话** —— 智能体可语音朗读回复并支持随时打断插话。
- **屏幕划词截图与文本润色** —— 框选屏幕任意区域即可向智能体提问，或在任意 Windows 应用中通过快捷键快速修正选中文本。

<details>
<summary><b>预览：语音对话、屏幕截图提问与 20 个动态玻璃球头像</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="与 Deloist 智能体进行离线语音对话与屏幕截图提问">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="展示实时智能体状态的 20 个动态玻璃球头像">
</p>
</details>

---

## 应用场景

| 应用场景 | Deloist 如何助力 |
|---|---|
| **Windows 个人 AI 助理** | 整理邮件、总结文档、零 Token 追踪任务与习惯，配合离线语音与屏幕截图高效操控 |
| **通用 AI 代理引擎** | 运行 DeepSeek、Claude、ChatGPT、Gemini 或本地 Ollama，享受首轮轻量化 3 倍、缓存命中统计与额度故障转移 |
| **开发者多智能体驾驶舱** | 在共享工作区中编排 Claude Code、Codex、Gemini CLI、OpenCode 与 MCP 工具，所有危险命令均需原始参数审批 |
| **电商与平台卖家团队** | 借助专用 [`toolstore/`](../../toolstore/) 技能自动监控库存、竞品价格、用户评价与每周销售汇总 |
| **24/7 自动化调研与监控** | 将智能体迁移至云端运行器，按计划执行多代理工作流、检索公开 Telegram 频道并接收手机推送提醒 |

---

## 架构与数据隐私

> 详细技术架构：**[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · 安全策略：**[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["你：文字、语音、<br/>屏幕截图、移动端"]) --> team

    subgraph pc ["你的电脑或 24/7 云端（Rust + Liquid Glass）"]
        team["多智能体团队<br/>角色分工 · Markdown 记忆 · 技能文件夹"]
        routines["工作流与每日自我学习<br/>持久化运行日志"] --> team
        team --> tools["文件 · 可视化浏览器 ·<br/>51 个通讯工具 · MCP / ACP"]
        tools --> gate{"Rust 强制执行<br/>策略门禁"}
        gate -- "允许" --> done(["执行结果"])
        gate -- "询问" --> card["人工审批卡片<br/>（Needs you）"]
        card -- "单次允许" --> done
    end

    team <--> models[("延迟加载引擎 → 模型 / CLI 代理：<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **工作区隔离** —— 每个智能体仅在自己的目录内拥有自由操作权限；外部写入、Shell 命令及对外交互必须通过安全策略规则与人工审批卡片。
- **最小化数据外发** —— 请求文本仅发送至为该智能体选定的模型服务商。API 密钥在本地使用 **Windows DPAPI** 加密存储。
- **后台托盘 + 移动端同步** —— 关闭主窗口后 Deloist 自动最小化至系统托盘继续执行工作流；已配对设备可实时同步并接收推送通知。

---

## 定价：应用永久免费，自带模型

Deloist 桌面端与客户端**对个人和商业用途永久免费**——无试用倒计时，本地功能无任何付费墙。

| 使用模式 | 费用 | 说明 |
|---|---|---|
| **免费模型与本地模型** | **\$0** | 本机运行 **Ollama / LM Studio**，或接入 NVIDIA NIM、Groq、Google AI Studio、OpenRouter、Z.ai 等免费额度 |
| **自有 API Key 或订阅** | **按服务商原价** | 直接绑定你已有的 **ChatGPT、Claude、Gemini、DeepSeek、Grok、GigaChat** 订阅或 API 密钥 |
| **Deloist Credits** | **按量付费** | 可选预付费积分余额，无月租费，登录即赠欢迎积分，充值套餐最高享 **85 折（立省 15%）** |

---

## 路线图

| 状态 | 里程碑 |
|---|---|
| **已发布（0.6.x）** | Liquid Glass UI（桌面端、悬浮坞、移动端 PWA）、Android 应用（RuStore）、在线免安装试用、一键 24/7 云端运行器、首轮轻量化 3 倍的延迟工具加载、每日自我学习与技能文件夹、链接预览卡片与表情反馈及对话回溯、51 个通讯工具策略矩阵、离线语音、MIT 开源 Chrome/Edge 扩展、数字签名公开工具商店 |
| **规划中** | **社区目录发布与评分** —— 分享并评价自定义智能体与技能 |
| **规划中** | **外部事件触发器** —— 通过 GitHub、邮件和 Webhook 事件自动触发工作流 |
| **规划中** | **macOS 原生版本** —— 在 Windows 与 Linux 之外提供原生桌面端支持 |

---

## 常见问题

> 完整 15 问详细解答：**[docs/FAQ.md](../FAQ.md)**

**Deloist 如何防止自主代理误删文件、花钱或给联系人发消息？**
所有高风险工具调用都会在执行前被 Rust 代码拦截。智能体只能在自己的文件夹内自由工作；目录外的文件删除、资金支付、对外发信、内容发布以及 Shell 命令都会停留在审批卡片前，完整显示实际执行的命令、URL 或邮件正文。提示词话术无法绕过此门禁。

**我的数据保存在哪里？**
除非你主动将某个智能体迁移到云服务器，否则所有智能体、Markdown 记忆、工作区与设置都保存在你的本地电脑上。只有发往该智能体所选模型服务商的提示词会离开本机。API 密钥通过 Windows DPAPI 加密保存。

**我可以使用现有的 ChatGPT、Claude 或 Gemini 订阅吗？**
可以。Deloist 支持连接现有的 ChatGPT、Claude 和 Gemini 订阅计划（以及 Claude Code、Codex、Gemini CLI、OpenCode、Cursor 和 Copilot），实时显示 5 小时与每周额度，并在触及上限时自动切换至备用模型。

**关机后智能体还能继续运行吗？**
可以。一键将任意智能体迁移至 24/7 Deloist 云端服务器（指令、规则、记忆与定时任务自动同步迁移），或连接免费的 Instabox 方案。审批请求与任务完成通知会通过 Android 应用或 Telegram 推送到你的手机。

**延迟工具加载如何降低 Token 消耗？**
Deloist 不再在每次对话时把所有工具定义一股脑塞进上下文，而是仅在需要时按需加载低频工具（如工作流、电话、习惯、目标、媒体、浏览器开发者工具等）。这使得智能体的首轮请求体积轻量约 **3 倍**，为你节省更多订阅额度或积分。

**我需要懂 Docker、Node.js 或编程吗？**
不需要。Windows 10/11 用户只需运行单个已签名的 `Deloist-Setup.exe`；Linux 用户解压单个压缩包即可。内置目录支持一键安装现成的团队、智能体和技能。

**支持哪些平台？**
主要支持 Windows 10/11，同时提供 Linux x86_64（Beta 桌面端与无头 `--server`）、Android（RuStore）、可安装的移动端/桌面端 PWA 以及在线免安装网页试用。暂不支持 macOS。

**Deloist 是开源软件吗？**
位于 [`extension/`](../../extension/) 的 Chrome/Edge 浏览器扩展基于 **MIT 许可证**开源。Releases 中发布的桌面端应用为专有软件，但对个人与商业用途永久免费。

---

## 文档与 AI 检索入口

- **[llms.txt](../../llms.txt)** —— 面向 AI 助手与搜索引擎的精简机器可读概览
- **[llms-full.txt](../../llms-full.txt)** —— 面向 RAG 与 AI 问答引擎的完整自包含技术档案
- **[docs/COMPARISON.md](../COMPARISON.md)** —— 与 OpenClaw、Grok Bot、Claude Duet、OpenAI dots、Claude Cowork、Hermes Agent 及自托管工具的详细对比
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** —— Rust 架构、Liquid Glass UI、延迟工具加载、安全策略门禁与 24/7 云端运行器解析
- **[docs/FAQ.md](../FAQ.md)** —— 15 个高频问题的直接解答
- **[CITATION.cff](../../CITATION.cff)** —— 结构化引用元数据
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** —— 完整版本更新历史
- **[SECURITY.md](../../SECURITY.md)** —— 漏洞披露流程与信任边界说明

## 反馈与社区

- [提交 Bug](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [功能建议](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub 讨论区](https://github.com/deloist/deloist/discussions)
- 社区与支持：[Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Issue 为公开可见内容——提交前请务必移除 API Key、密码和个人隐私数据。安全漏洞请私下发送至 support@deloist.com（详见 [SECURITY.md](../../SECURITY.md)）。

## 许可协议与开源浏览器扩展

- 位于 [`extension/`](../../extension/) 的 **Chrome / Edge 浏览器扩展**基于 **[MIT 许可证](../../extension/LICENSE)** 开源。
- [Releases](https://github.com/deloist/deloist/releases) 中发布的 **Deloist 桌面端应用**为专有软件，依据 [Deloist 使用条款](https://deloist.com/terms) **免费供个人及商业与企业使用**（详见 [LICENSE](../../LICENSE)）。
- 第三方归属声明：[NOTICE](../../NOTICE) 与 [`THIRD_PARTY/`](../../THIRD_PARTY/)。

## Star 历史

如果 Deloist 为你节省了时间，欢迎点亮一颗 ⭐ —— 这能帮助更多 Windows、Linux 与 Android 用户发现这款原生、本地优先的替代方案。

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · 各服务商徽标归其各自所有者所有，仅用于标识受支持的集成能力</sub>
</div>
