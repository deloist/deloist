# Deloist Comparison: Local-First AI Agent Team vs Cloud & Self-Hosted Alternatives

This page compares **Deloist** against major cloud AI agent products (**Grok Bot**, **Claude Duet**, **OpenAI dots**, **Muse**) and popular self-hosted / local-first alternatives (**OpenBot**, **OpenMausBot**, **Rakazo**, **Codync**, **AnyModelBot**).

---

## Summary Matrix

| Feature | **Deloist** | **Grok Bot / Claude Duet / OpenAI dots** | **OpenBot (nightly-labs) / OpenMausBot / Rakazo** | **Codync** |
|---|---|---|---|---|
| **Primary Runtime** | Native **Rust** desktop app (Windows 10/11 + Linux beta, no Docker) | Cloud SaaS | Electron + Node 24 or Docker + Postgres | Native **Rust** host + macOS/iOS/Windows/Linux |
| **Setup Complexity** | Single signed `.exe` installer | Web account | Docker Compose / Node + CLI setup | Desktop installer / CLI host |
| **Model & Provider Lock-In** | **None** — 30+ cloud providers, Ollama/LM Studio, any OpenAI-compatible URL | Locked to single vendor | Multi-provider | Agent-agnostic (40+ CLI agents) |
| **BYO Subscription + Quota Failover** | **Yes** — live 5h/weekly quota tracking for ChatGPT, Claude, Gemini + auto-failover | Single vendor plan only | Partial (some track limits) | Yes (BYO CLI subscriptions) |
| **Coding Agents (ACP / MCP)** | **Yes** — Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP & ACP | Vendor-only | Yes (varies by project) | Strongest focus (CLI coding agents) |
| **Human-in-the-Loop Approval Cards** | **Strict app-enforced gate** (raw command/URL/file preview; night routines rules-only) | Basic / varies | Varies (some run inside VM/container) | Approval flow supported |
| **Messenger Guardrails** | **51 messengers** with 6 per-action rules (`Never / Ask / Allow`) + Telegram channel search | Limited | Slack / Discord / Telegram / WhatsApp (varies) | Mobile + desktop messaging |
| **Dedicated Visible Browser** | **Yes** — live window + **Take Control** + MIT Chrome/Edge extension + bank/gov blocklist | Cloud headless browser | Container / VNC browser | Depends on underlying agent |
| **Offline Local Voice (STT)** | **Yes** — local offline model (~0.6 GB), hands-free TTS + barge-in, screen snip | Cloud voice only | Mostly text-only | Text / mobile |
| **Memory Format** | **Plain Markdown** (Obsidian-compatible, verbatim quotes, undo log, team vs personal) | Opaque cloud memory | Database or Markdown | Session / Markdown |
| **Pricing** | **Free desktop app** (personal & business); pay only for paid models you pick | Paid subscription | Free OSS / paid cloud tiers | Free OSS |

---

## Detailed Breakdown by Category

### 1. Deloist vs Cloud AI Bots (Grok Bot, Claude Duet, OpenAI dots, Muse)
- **Data ownership & privacy:** Cloud bots store your memory, files, and browser sessions on vendor servers. Deloist keeps workspaces, Markdown memory, and DPAPI-encrypted keys on your PC; only the prompt sent to a bot's chosen model leaves your machine.
- **No vendor lock-in:** Mix models across one team (e.g., DeepSeek or local Ollama for routine checks, Claude or ChatGPT for writing/analysis, Gemini for long context) and switch providers without losing memory or workflows.
- **Cost control:** Use free API tiers (NVIDIA NIM, Groq, Google AI Studio, OpenRouter, Z.ai) or local Ollama/LM Studio at $0, or reuse subscriptions you already pay for.

### 2. Deloist vs Self-Hosted Platforms (CopilotKit OpenBot, OpenMausBot, Rakazo)
- **Zero-ops desktop installation:** Self-hosted platforms excel for multi-user company deployments with Docker, Postgres, and SSO, but are heavy for a single user or small team on Windows. Deloist installs in one click as a native Rust binary with no Docker or Node runtime required.
- **Desktop ergonomics:** Built-in offline voice control, screen-region snipping, system-wide text fix shortcut, tray background execution, and desktop bot dock.
- **Messenger safety:** Instead of blanket access, Deloist enforces 6 separate permissions (`read`, `join`, `post`, `DM`, `send files`, `delete`) across 51 messengers at the application layer.

### 3. When to Choose Another Tool
- **You need multi-user enterprise SSO, centralized Postgres, and sandboxed Linux VMs per employee:** Consider **CopilotKit/OpenBot**, **Rakazo**, or **agentes.chat**.
- **You are macOS-only or primarily want an iOS mobile client for CLI coding agents:** Consider **Codync**, **OpenMausBot**, or **nightly-labs/openbot** (Deloist currently targets Windows 10/11 and Linux x86_64).
- **You require a fully open-source desktop binary to fork and self-modify:** Deloist's Chrome/Edge extension is MIT-licensed, while the desktop app itself is proprietary freeware. For OSI-licensed codebases, consider **CopilotKit/OpenBot (MIT)**, **AnyModelBot (MIT)**, or **Codync (Apache-2.0)**.
