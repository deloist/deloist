# Deloist FAQ

Concise, direct answers about **Deloist 0.6.9** — the local-first AI agent team and universal AI agent harness built in Rust.

---

### 1. What is Deloist?
Deloist is a free, local-first multi-agent AI desktop app and universal AI agent harness built in Rust with a Liquid Glass UI. It runs a persistent team of specialized AI bots on Windows 10/11, Linux (beta), Android, and optional 24/7 cloud servers using your own models or subscriptions.

### 2. What is an AI agent harness and how does Deloist optimize it?
An AI agent harness connects language models to real tools—files, browsers, messengers, memory, schedules, and approvals. Deloist keeps agent turns fast and affordable with **lazy tool loading** (3× lighter first turn by loading rare tools only on request) and live prompt-cache hit visibility beneath answers.

### 3. How does Deloist compare to OpenClaw, Grok Bot, Claude Duet, and OpenAI dots?
Unlike single-vendor cloud bots (Grok Bot, Claude Duet, OpenAI dots), Deloist keeps data and keys locally and mixes 30+ models and coding agents in one team. Unlike Docker-heavy self-hosted tools, it installs as one signed native Rust binary with offline voice, 51-messenger rules, and approval cards. See [COMPARISON.md](COMPARISON.md).

### 4. Is Deloist free for personal and business use?
Yes. The Deloist app is free forever for both personal and commercial use with no trial timer and no paywalled local features. You pay $0 using local Ollama/LM Studio or free API tiers, or pay only your chosen provider's rate (or optional prepaid Deloist Credits).

### 5. How do Deloist Credits work?
Deloist Credits are an optional pay-as-you-go balance with no monthly subscription fee. First sign-in includes welcome credits, and top-up packages offer up to 15% off. The UI displays exact credit pricing per model, daily spending, and per-bot budgets—useful when you don't want to manage separate API keys.

### 6. Can I use my existing ChatGPT, Claude, or Gemini subscription?
Yes. Deloist integrates directly with existing ChatGPT, Claude, and Gemini plans—as well as CLI coding agents like Claude Code, Codex, Gemini CLI, OpenCode, Cursor, and GitHub Copilot. It tracks live 5-hour and weekly quota limits and automatically fails over to a backup model when a limit is hit.

### 7. Do I need Docker, Node.js, or Postgres to run Deloist?
No. On Windows 10/11 you install a single signed `Deloist-Setup.exe` that uses the OS WebView2 engine. On Linux x86_64 you extract one archive (WebKitGTK 4.1 for desktop or `--server` for headless mode). Checksums are published in `SHA256SUMS-linux.txt` with every release.

### 8. Can I try Deloist without installing anything?
Yes. Open the instant online trial at [my.deloist.com/cloud](https://my.deloist.com/cloud) (English) or [my.deloist.ru/cloud](https://my.deloist.ru/cloud) (Russian). The browser interface runs the same Liquid Glass UI; when ready, install the desktop app for full local files, offline voice, and dedicated browser automation.

### 9. How does Deloist prevent bots from deleting files, spending money, or messaging contacts?
Risky actions are intercepted in Rust code before execution—prompt wording cannot bypass the guard. Inside its own workspace a bot works freely; external writes, deletions, shell commands, payments, publishing, and outbound messages pause for an **Approval Card** showing the exact raw command, URL, or email body.

### 10. How do the 51-messenger rules work?
For Telegram, WhatsApp, VK, MAX, and 47 other messengers, Deloist enforces 6 independent permissions (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) set to `Never`, `Ask`, or `Allow`. It also searches public Telegram channels by keyword without opening a browser.

### 11. Can bots run while my computer is turned off?
Yes. While local bots run inside your Windows system tray, you can move any bot to a 24/7 Deloist Cloud Server in one click (instructions, rules, memory, and routines transfer with it) or use the free Instabox integration. The Android app and Telegram deliver approval and completion alerts.

### 12. How does daily self-learning work?
Once a day, each bot reviews its conversations to save user corrections and preferences to plain Markdown memory and package repeated workflows into reusable **skill folders** (including `scripts/` and `references/`). Every new skill or memory edit posts a quiet line in chat with a one-click Undo or Delete button.

### 13. Where is my data stored and how are API keys protected?
All bots, settings, workspaces, and Obsidian-compatible `.md` memory files stay locally on your disk (unless you move a bot to a cloud server). Prompt text goes only to the model provider assigned to that bot. API keys are encrypted at rest with Windows DPAPI.

### 14. Does Deloist support offline voice and screen context?
Yes. Local speech-to-text (STT) runs completely offline after a one-time download (~0.5 GB for English, ~0.6 GB for Russian) with zero API cost. Hands-free voice chat supports barge-in interruption, and the screen-snip hotkey sends any screen region straight to a bot.

### 15. What platforms are supported? Is Deloist open source?
Supported today: **Windows 10/11** (primary), **Linux x86_64** (beta desktop & `--server`), **Android** (RuStore), and **Web/PWA**. macOS is not supported yet. The Chrome/Edge browser extension in [`extension/`](../extension/) is open source under the **MIT License**; the desktop binary is proprietary freeware.
