# Deloist Comparison: Local-First AI Agent Team & Harness vs Cloud & Self-Hosted Alternatives

This page compares **Deloist 0.6.9** against major cloud AI agent products (**Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork**, **Muse**) and popular self-hosted / local-first alternatives (**OpenClaw**, **OpenBot**, **OpenMausBot**, **Rakazo**, **Hermes Agent**, **Codync**, **AnyModelBot**).

---

## Summary Matrix

| Feature | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw / OpenBot / OpenMausBot / Rakazo / Hermes Agent** | **Codync** |
|---|---|---|---|---|
| **Primary Runtime** | Native **Rust** + **Liquid Glass** (Windows 10/11, Linux beta, Android, PWA; no Docker) | Cloud SaaS | Docker + Postgres or Electron + Node 24 | Native **Rust** host + macOS/iOS/Windows/Linux |
| **Setup & Trial** | Single signed `.exe` + **instant online trial** (no install) | Web account | Docker Compose / Node + CLI setup | Desktop installer / CLI host |
| **24/7 Execution** | **Hybrid:** local PC tray **+ 1-click 24/7 Cloud Runner** (or free Instabox) | Always-on cloud | Self-hosted VPS / always-on container | Host PC / remote relay |
| **Model & Provider Lock-In** | **None** — 30+ providers, Ollama/LM Studio, any OpenAI-compatible URL | Locked to single vendor | Multi-provider | Agent-agnostic (40+ CLI agents) |
| **Harness Efficiency** | **Lazy tool loading (3× lighter first turn)** + cache hit display | Vendor-managed | Often loads full tool schemas every turn | CLI-native |
| **BYO Subscription + Failover** | **Yes** — live 5h/weekly quota tracking (ChatGPT, Claude, Gemini) + auto-failover | Single vendor plan only | Partial (some track limits) | Yes (BYO CLI subscriptions) |
| **Coding Agents (ACP / MCP)** | **Built-in** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP & ACP) | Vendor-only | Yes (varies by project) | Strongest focus (CLI coding agents) |
| **Human-in-the-Loop Approvals** | **Strict Rust-enforced cards** (raw command/URL/email preview; night routines rules-only) | Basic / varies | Varies (some run unrestricted in container) | Approval flow supported |
| **Messenger Guardrails** | **51 messengers** × 6 per-action rules (`Never / Ask / Allow`) + Telegram search | Limited | Few channels, coarse permissions | Mobile + desktop messaging |
| **Dedicated Visible Browser** | **Yes** — Chrome/Obscura/Moli + **Take Control** + MIT Chrome/Edge ext + bank/gov blocklist | Cloud headless browser | Container / VNC browser | Depends on underlying agent |
| **Offline Local Voice & Snip** | **Yes** — local offline STT (~0.5–0.6 GB), hands-free TTS + barge-in, screen snip | Cloud voice only | Mostly text-only | Text / mobile |
| **Memory & Learning** | **Plain Markdown** (Obsidian-ready, verbatim quotes, undo) + **daily self-learning & skill folders** | Opaque cloud memory | Database or Markdown | Session / Markdown |
| **Pricing** | **Free app** (personal & business) + BYOM or pay-as-you-go **Credits** | Paid vendor subscription | Free OSS / paid cloud tiers | Free OSS |

---

## Detailed Breakdown by Category

### 1. Deloist vs Cloud AI Bots (Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Muse)
- **Data ownership & privacy:** Cloud bots store memory, files, and browser sessions on vendor servers. Deloist keeps workspaces, Markdown memory, and DPAPI-encrypted keys on your PC by default; only the prompt sent to a bot's selected model leaves your machine.
- **No vendor lock-in:** Assign DeepSeek or local Ollama for routine checks, Claude or ChatGPT for writing and analysis, and Gemini for long context — all inside one team. Switch providers without losing memory or workflows.
- **Cost control:** Use free tiers (NVIDIA NIM, Groq, Google AI Studio, OpenRouter, Z.ai) or local Ollama/LM Studio at $0, reuse existing subscriptions, or pay only for what you use with Deloist Credits (no monthly fee). Lazy tool loading keeps the first turn 3× lighter.

### 2. Deloist vs OpenClaw & Self-Hosted Platforms (OpenBot, OpenMausBot, Rakazo, Hermes Agent)
- **Zero-ops installation:** Self-hosted platforms excel at multi-user enterprise deployments with Docker, Postgres, and SSO, but are heavy for individuals or small teams on Windows. Deloist installs in one click as a native Rust binary — and offers an instant online trial plus optional 24/7 cloud runners without managing VPS infrastructure.
- **Desktop & mobile ergonomics:** Unified Liquid Glass interface across Windows, Linux, Android (RuStore), PWA, and the desktop bot dock — plus offline voice control, screen-region snipping, and a system-wide text-fix shortcut.
- **Granular messenger safety:** Instead of blanket access, Deloist enforces 6 separate permissions (`read`, `join`, `post`, `DM`, `send files`, `delete`) across 51 messengers directly in application code.

---

## When to Choose Another Tool

- **You need multi-user enterprise SSO, centralized Postgres, and sandboxed Linux VMs per employee:** Consider **CopilotKit/OpenBot**, **Rakazo**, or **agentes.chat**.
- **You are macOS-only or primarily want an iOS mobile client for CLI coding agents:** Consider **Codync**, **OpenMausBot**, or **nightly-labs/openbot** (Deloist currently targets Windows 10/11, Linux x86_64 beta, Android, and web/PWA).
- **You require a fully open-source desktop binary to fork and self-modify:** Deloist's Chrome/Edge extension is MIT-licensed, while the desktop app itself is proprietary freeware. For OSI-licensed codebases, consider **CopilotKit/OpenBot (MIT)**, **AnyModelBot (MIT)**, or **Codync (Apache-2.0)**.
