# Deloist Architecture & Security Model

This document describes how **Deloist 0.6.9** runs a local-first multi-agent team and universal AI agent harness across Windows, Linux, Android, and optional 24/7 cloud execution — without Docker, Postgres, or Electron.

---

## 1. Native Desktop, Mobile & Dock Runtime

- **Core engine:** Written in **Rust** as a single native executable (`deloist.exe` on Windows, `deloist` / `deloist --server` on Linux x86_64).
- **Unified Liquid Glass UI:** Built in **React 19 + Tailwind v4** with the Liquid Glass design system across all surfaces:
  - Main desktop app (WebView2 on Windows 10/11, WebKitGTK 4.1 on Linux)
  - Floating **Desktop Bot Dock** with 20 live glass-orb avatars
  - Installable **Mobile / Desktop PWA** and **Android app (RuStore)**
  - **Simple & Full views** share one codebase and differ only in sidebar tool density
- **Background execution:** Closing the window minimizes Deloist to the system tray so scheduled routines, workflows, watchers, and background turns keep running.

---

## 2. Universal AI Agent Harness & Lazy Tool Loading

Deloist acts as a lightweight, model-agnostic harness around any LLM or CLI coding agent:

- **Lazy tool loading (3× lighter first turn):** Rare tool families (workflows, phone, habits/todos, goals, broker orders, media, bot/routine setup, browser devtools) are loaded on request instead of bloating every initial prompt.
- **Context caching visibility:** Each turn surfaces the exact fraction of input tokens served from the provider's prompt cache so long sessions stay fast and inexpensive.
- **Per-bot model routing:** Each bot can run on its own provider — 30+ cloud APIs (OpenAI, Anthropic, Google, xAI, DeepSeek, Mistral, Qwen, Kimi, GigaChat, YandexGPT), fast routers (OpenRouter, Groq, Cerebras, NVIDIA NIM), local runtimes (Ollama, LM Studio), or any OpenAI-compatible URL.
- **BYO Subscriptions, MCP & ACP:** Connects existing ChatGPT, Claude, and Gemini plans and integrates coding agents (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder) via **ACP (Agent Client Protocol)** and **MCP (Model Context Protocol)**.
- **Minimal data egress:** Only the prompt for a specific bot leaves your PC to that bot's chosen provider. API keys are encrypted at rest via **Windows DPAPI**.

---

## 3. Workspace Isolation & Policy Gate (Human-in-the-Loop)

Every bot has an isolated workspace directory, role prompt, model configuration, memory, and permission policy.

1. **Workspace boundary:** Inside its own workspace folder, a bot reads and writes files freely.
2. **Application-enforced policy gate:** External file writes, deletions, shell commands, outbound messages, payments, and publishing are intercepted by the **Rust runtime** before execution. Prompt injection cannot override code-level checks.
3. **Approval cards & `Needs you` inbox:** Risky actions pause execution and present an **Approval Card** displaying the exact raw command, target URL, email body, recipients, or file path. Pending cards survive restarts.
4. **Scoped approval memory:** "Always allow" grants for safe reads never unlock destructive or outbound actions.
5. **Strict unattended mode:** Scheduled night routines obey explicit pre-configured rules only; interactive chat grants do not carry over.
6. **Hard-blocked domains:** Banking and government service domains are blocked from bot browser automation by default.

---

## 4. Durable Multi-Step Execution

- **Persistent run log:** Runs are logged before execution so interrupted sessions resume cleanly across restarts.
- **Safe retry classification:** Interrupted steps are separated into read-only, local, and external side-effect steps — external side effects (sending messages, publishing) are never blindly re-executed.
- **Quota awareness & failover:** Live 5-hour and weekly quota tracking for ChatGPT, Claude, and Gemini plans (plus Antigravity reset parsing) allows bots to pause until reset or automatically switch to a configured backup model.
- **Stuck-turn guards & wake handling:** Prevents silent stalls during long tasks and keeps the PC awake for scheduled runs.
- **Thread hygiene:** Supports conversation rewind (removes messages from context without deleting workspace files or memory), editable queued messages, and emoji feedback reactions (`👍`/`👎` fed back on the next turn).

---

## 5. Hybrid Local PC + 24/7 Cloud Runner

- **Local PC execution (default):** Files, browser automation, offline voice, and encrypted secrets remain on your machine.
- **One-click 24/7 Cloud Server:** Any bot can move between your PC and a Deloist cloud server (or free Instabox runner) while carrying its instructions, rules, memory, and routines. Routines and site watchers wake the server automatically; PC-only capabilities (like local desktop browser control) are clearly indicated before moving.
- **Instant Online Trial:** Browser visitors can launch a Liquid Glass workspace immediately without local installation (`my.deloist.com/cloud` / `my.deloist.ru/cloud`).
- **Paired mobile notifications:** The Android app and Telegram notify you about pending approval cards, questions, finished work, or failures while you're away from your desk.

---

## 6. Daily Self-Learning, Skill Folders & Open Tool Store

- **Daily review:** Once per day, bots review recent conversations (for both API models and ACP subscription agents). Corrections and preferences update Markdown memory; repeated procedures become reusable skills. Every change appears in chat as a quiet `Learned today` line with one-click **Undo** or **Delete**.
- **Folder-based skills:** Skills can bundle `references/` and `scripts/` alongside their instructions. Scripts are only generated automatically for bots granted full autonomy; imported skills from Claude Code or Codex retain their folder layout.
- **Catalog & signed Tool Store (`toolstore/`):** The built-in Catalog installs `Ready teams`, `Skills`, `Agents`, `Apps`, `Tools`, and `Grok bots`. The public [`toolstore/`](../toolstore/) mirror ships cryptographically signed updates (`index.json.sig`) independently of desktop releases.

---

## 7. Browser Automation & MIT Extension

- **Dedicated visible browser:** Choose between **Chrome**, **Obscura**, or **Moli** browser engines in Settings. Bots browse websites and 51 messengers in a live window where you can click **Take Control** at any moment for logins, 2FA, or captchas.
- **Per-messenger policy matrix:** Six independent actions (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) configured as `Never`, `Ask`, or `Allow` per messenger.
- **Browserless Telegram search:** Keyword search across public Telegram channels returns dated posts and links without spawning a browser.
- **Open-source Chrome / Edge extension:** Full source code is published under the [MIT License](../extension/LICENSE) in [`extension/`](../extension/) for allowlisted access to your own browser.

---

## 8. Plain Markdown Memory & Offline Voice

- **Obsidian-compatible memory:** Bot memory, team context, and personal facts live in plain `.md` files with verbatim fact quotes, undo history, a built-in Preview/Source viewer, and one-click `Open in VS Code`.
- **Offline speech-to-text:** Voice input runs locally (~0.5 GB EN / ~0.6 GB RU one-time download) with zero internet dependency and zero per-minute API fees.

---

For vulnerability reporting and trust boundaries, see [SECURITY.md](../SECURITY.md).
