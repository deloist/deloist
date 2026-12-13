# Deloist Architecture & Security Model

This document describes how **Deloist** runs a local-first multi-agent team on Windows and Linux without Docker, Postgres, or Electron.

---

## 1. Native Desktop Runtime

- **Core engine:** Written in **Rust** as a single native executable (`deloist.exe` on Windows, `deloist` / `deloist --server` on Linux x86_64).
- **UI layer:** Native **WebView2** on Windows (ships with Windows 11) and **WebKitGTK 4.1** on Linux, rendering a lightweight React interface (the bot dock and the desktop pet use Svelte 5) with minimal RAM overhead compared to Electron.
- **Background execution:** Closing the window minimizes Deloist to the system tray so scheduled routines, workflows, and background turns continue running.

---

## 2. Workspace Isolation & Policy Gate (Human-in-the-Loop)

Every bot is assigned an isolated workspace directory, its own role prompt, model configuration, memory, and permission policy.

1. **Workspace boundary:** Inside its own workspace folder, a bot can read and write files freely.
2. **Application-enforced policy gate:** Any action outside the workspace — external file modification, deletion, shell execution, outbound messaging, payment, or publishing — is intercepted by the Rust runtime before execution. Prompt injection cannot override this gate because enforcement happens in application code, not in the model prompt.
3. **Approval cards:** Risky actions pause execution and present an **Approval Card** displaying the exact raw command, target URL, recipients, or file path.
4. **Scoped approval memory:** Routine "always allow" grants for safe read operations never unlock destructive or outbound actions (payments, deletes, messaging contacts, publishing).
5. **Strict unattended mode:** Scheduled routines and overnight workflows run strictly on pre-configured rules; interactive chat permissions do not leak into unattended runs.
6. **Hard-blocked sensitive domains:** Banking and government service domains are blocked from bot browser automation by default.

---

## 3. Durable Multi-Step Execution

Long-running workflows and scheduled routines are designed to complete reliably even across restarts and provider rate limits:

- **Persistent run log:** Runs are recorded before execution begins so interrupted sessions can resume cleanly.
- **Safe retry classification:** Interrupted steps are separated into read-only, local, and external side-effect steps — external side effects (such as sending messages) are never blindly re-executed.
- **Rate-limit awareness & quota failover:** Live 5-hour and weekly quota tracking for ChatGPT, Claude, and Gemini plans allows bots to either pause until reset (surviving restarts) or automatically fail over to a configured backup model.
- **Persistent approval cards:** Pending approval cards survive application restarts so unattended workflows wait cleanly until the user reviews them.
- **Stuck-turn guards & wake handling:** Prevents silent stalls during long tasks and keeps the PC awake for scheduled runs.

---

## 4. Multi-Model, MCP & ACP Integration

- **Per-bot model routing:** Each bot in a team can run on a different provider — cloud APIs (OpenAI, Anthropic, Google, xAI, DeepSeek, Mistral, Qwen, Kimi, GigaChat, YandexGPT), fast routers (OpenRouter, Groq, NVIDIA NIM, Cerebras), local runtimes (Ollama, LM Studio), or any OpenAI-compatible endpoint.
- **BYO Subscriptions & CLI Coding Agents:** Connects to existing ChatGPT, Claude, and Gemini plans and integrates external coding agents (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose) via **ACP (Agent Client Protocol)** and **MCP (Model Context Protocol)**.
- **Minimal data egress:** Only the prompt for a specific bot is sent to that bot's chosen provider. Provider API keys are stored encrypted at rest using **Windows DPAPI** and are never sent to third-party endpoints.

---

## 5. Browser Automation & MIT Extension

- **Dedicated bot browser:** Bots browse websites and 51 messengers in a visible window where the user can click **Take Control** at any moment (e.g., for login, 2FA, or captcha).
- **Per-messenger policy matrix:** Six independent actions (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) configurable as `Never`, `Ask`, or `Allow` per messenger.
- **Open-source Chrome / Edge extension:** For users who want a bot to work inside their own browser on allowlisted sites, the extension source code is published under the [MIT License](../extension/LICENSE) in [`extension/`](../extension/).

---

## 6. Plain Markdown Memory & Offline Voice

- **Obsidian-compatible memory:** Bot memory, team context, and personal facts are stored as plain `.md` files on disk with verbatim quotes, separate team vs personal scopes, and an undo log.
- **Offline speech-to-text:** Voice input runs locally on the user's PC (one-time ~0.6 GB model download) with zero internet dependency and zero per-minute API fees.

---

For vulnerability reporting and trust boundaries, see [SECURITY.md](../SECURITY.md).
