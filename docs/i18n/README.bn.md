<div align="center">

<img src="../images/bots.webp" width="380" alt="Deloist AI বট: উজ্জ্বল চোখের কাঁচের গোলক যা হাসে, চিন্তা করে, খোঁজে এবং ঘুমায়">

# Deloist

**লোকাল-ফার্স্ট AI এজেন্ট টিম ও ইউনিভার্সাল AI এজেন্ট হারনেস — Liquid Glass UI সহ Rust-এ নির্মিত।**<br>
**Windows 10/11, Linux (বিটা), Android ও 24/7 Cloud**-এর জন্য নেটিভ অ্যাপ — **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork**, এবং **Muse**-এর বিকল্প।

**আপনার নিজস্ব মডেল ও সাবস্ক্রিপশনে** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP ও ACP) AI এজেন্টদের একটি স্থায়ী টিম চালান — **৩× হালকা প্রথম টার্ন**, **অ্যাপ-প্রয়োগকৃত অনুমোদন কার্ড**, **৫১টি মেসেঞ্জার নিয়ম**, **ডেডিকেটেড ব্রাউজার নিয়ন্ত্রণ**, **দৈনিক স্ব-শিক্ষা**, **অফলাইন ভয়েস**, এবং **Obsidian-সামঞ্জস্যপূর্ণ Markdown মেমোরি** সহ।

[![সর্বশেষ রিলিজ](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![ডাউনলোড](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![প্ল্যাটফর্ম](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#দ্রুত-শুরু-windows-linux-android-ও-ওয়েব)
[![Rust দিয়ে নির্মিত](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#আর্কিটেকচার-ও-ডেটা-গোপনীয়তা)
[![ফ্রি অ্যাপ](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#মূল্য-নির্ধারণ-ফ্রি-অ্যাপ-নিজস্ব-মডেল-ব্যবহার-করুন)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Windows-এর জন্য ডাউনলোড করুন](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 অনলাইনে চেষ্টা করুন (ইনস্টল ছাড়া)](https://my.deloist.com/cloud)** ·
**[Linux (বিটা)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[ওয়েবসাইট](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[চেঞ্জলগ](../../CHANGELOG.en.md) ·
[তুলনা](../COMPARISON.md) ·
[আর্কিটেকচার](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[কেন Deloist](#কেন-deloist) · [তুলনা](#তুলনা) · [দ্রুত শুরু](#দ্রুত-শুরু-windows-linux-android-ও-ওয়েব) · [সক্ষমতা](#মূল-সক্ষমতাসমূহ) · [ব্যবহারের ক্ষেত্র](#ব্যবহারের-ক্ষেত্র) · [আর্কিটেকচার](#আর্কিটেকচার-ও-ডেটা-গোপনীয়তা) · [মূল্য নির্ধারণ](#মূল্য-নির্ধারণ-ফ্রি-অ্যাপ-নিজস্ব-মডেল-ব্যবহার-করুন) · [রোডম্যাপ](#রোডম্যাপ) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Deloist 0.6.9 Liquid Glass ডেস্কটপ অ্যাপ: মাল্টি-এজেন্ট টিম সাইডবার, প্রসারিত কাজের লগ, ইমোজি প্রতিক্রিয়া সহ Markdown উত্তর এবং পরিচ্ছন্ন কম্পোজার">
</picture>

## কেন Deloist

অধিকাংশ AI এজেন্ট টুল একটি খারাপ আপস করতে বাধ্য করে: **ক্লোজড ক্লাউড বট** আপনাকে একটি মাত্র ভেন্ডরের সাথে আটকে দেয় এবং আপনার ডেটা তাদের সার্ভারে রাখে, অন্যদিকে **সেলফ-হোস্টেড প্ল্যাটফর্মগুলোর** জন্য Docker, Postgres, Node 24 এবং ভঙ্গুর টার্মিনাল সেটআপের প্রয়োজন হয়।

**Deloist** হলো আধুনিক **Liquid Glass UI** (Windows-এ WebView2, Linux-এ WebKitGTK, হেডলেস `--server`, মোবাইল PWA এবং Android অ্যাপ) সহ একটি **একক নেটিভ Rust অ্যাপ্লিকেশন** যা **আপনার PC-তে — বা ক্লাউডে 24/7** একটি **স্থায়ী মাল্টি-এজেন্ট টিম** চালায়:

- **শূন্য অবকাঠামোগত ঝামেলা** — একটি স্বাক্ষরিত `.exe` ইনস্টল করুন (কোনো Docker নেই, কোনো Electron ভার নেই, কোনো Postgres নেই) অথবা কোনো ইনস্টলেশন ছাড়াই তাৎক্ষণিক ব্রাউজার ট্রায়াল খুলুন।
- **ইউনিভার্সাল AI এজেন্ট হারনেস (৩× হালকা প্রথম টার্ন)** — লেজি টুল লোডিং প্রতিটি প্রম্পটকে ভারী না করে প্রয়োজনের সময় দুর্লভ টুলগুলো নিয়ে আসে, এবং লাইভ প্রম্পট-ক্যাশ পরিসংখ্যান দীর্ঘ রানকে দ্রুত ও সাশ্রয়ী রাখে।
- **একটি টিমে যেকোনো মডেল ও কোডিং এজেন্ট** — লাইভ ৫-ঘণ্টা/সাপ্তাহিক কোটা ট্র্যাকিং এবং স্বয়ংক্রিয় ফেইলওভার সহ ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio, পাশাপাশি **MCP** ও **ACP**-এর মাধ্যমে **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** একসাথে ব্যবহার করুন।
- **অ্যাপ-প্রয়োগকৃত হিউম্যান-ইন-দ্য-লুপ নিরাপত্তা** — Rust রানটাইম (কখনোই প্রম্পট নয়) ফাইল মুছে ফেলা, পেমেন্ট, আউটবাউন্ড বার্তা এবং শেল কমান্ডকে সঠিক র প্রিভিউ সহ **Approval Cards**-এর পেছনে থামিয়ে দেয়।
- **হাইব্রিড PC + 24/7 Cloud Runner** — ব্যক্তিগত ফাইল ও অফলাইন ভয়েস লোকালে রাখুন, অথবা আপনার কম্পিউটার বন্ধ থাকলে এক ক্লিকেই যেকোনো বটকে 24/7 ক্লাউড সার্ভারে সরিয়ে নিন।
- **দৈনিক স্ব-শিক্ষা ও Obsidian-প্রস্তুত মেমোরি** — বটগুলো সাধারণ `.md` মেমোরি আপডেট করতে দৈনিক কথোপকথন পর্যালোচনা করে এবং পুনর্ব্যবহারযোগ্য স্কিল ফোল্ডার (স্ক্রিপ্ট ও রেফারেন্স সহ) সংরক্ষণ করে, প্রতিটিতে এক-ক্লিক **Undo** সহ।

---

## তুলনা

> ফিচার-বাই-ফিচার পূর্ণ বিবরণ: **[docs/COMPARISON.md](../COMPARISON.md)**

| সক্ষমতা | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw ও সেলফ-হোস্টেড প্ল্যাটফর্ম** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **সেটআপ ও রানটাইম** | **নেটিভ Rust + Liquid Glass** (`.exe`, Linux বিটা, Android, PWA; Docker নেই) | ক্লাউড SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 ও অনলাইন ট্রায়াল** | **তাৎক্ষণিক ওয়েব ট্রায়াল + ১-ক্লিক 24/7 Cloud Runner** | ক্লাউড SaaS | স্ব-পরিচালিত VPS / কন্টেইনার |
| **মডেল ও BYO প্ল্যান** | **৩০+ প্রোভাইডার, Ollama/LM Studio, BYO ChatGPT/Claude/Gemini প্ল্যান + ফেইলওভার** | ১টি ভেন্ডরে সীমাবদ্ধ | মাল্টি-মডেল / CLI এজেন্ট |
| **হারনেস দক্ষতা** | **লেজি টুল লোডিং (৩× হালকা প্রথম টার্ন)** + ক্যাশ হিট পরিসংখ্যান | ভেন্ডর-পরিচালিত | প্রায়শই প্রতিটি টার্নে সম্পূর্ণ স্কিমা পাঠায় |
| **কোডিং এজেন্ট (ACP / MCP)** | **বিল্ট-ইন** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | সীমিত / শুধু ভেন্ডর | প্রজেক্ট ভেদে ভিন্ন |
| **অনুমোদন কার্ড (HITL)** | **Rust-প্রয়োগকৃত গেট** (সঠিক কমান্ড/URL/ইমেইল; রাতের রুটিন শুধু-নিয়ম) | মৌলিক বা নেই | ভিন্ন (প্রায়শই কন্টেইনারে অবারিত) |
| **মেসেঞ্জার সুরক্ষা নিয়ম** | **৫১টি মেসেঞ্জার × ৬টি প্রতি-ক্রিয়া নিয়ম** (`Never / Ask / Allow`) | সীমিত | কম চ্যানেল, স্থূল অনুমতি |
| **ডেডিকেটেড ব্রাউজার** | **দৃশ্যমান Chrome/Obscura/Moli + Take Control + MIT এক্সটেনশন** | ক্লাউড ব্রাউজার | কন্টেইনার / VNC ব্রাউজার |
| **অফলাইন ভয়েস ও স্নিপ** | **লোকাল অফলাইন STT**, হ্যান্ডস-ফ্রি TTS + বার্জ-ইন, স্ক্রিন স্নিপ | শুধু ক্লাউড | বেশিরভাগই শুধু টেক্সট |
| **মেমোরি ও শিক্ষা** | **সাধারণ Markdown (Obsidian) + দৈনিক স্ব-শিক্ষা ও স্কিল ফোল্ডার** | অস্পষ্ট ক্লাউড মেমোরি | DB বা মিশ্র ফাইল |
| **মূল্য** | **ফ্রি অ্যাপ** (ব্যক্তিগত ও ব্যবসায়িক) + BYOM বা পে-অ্যাজ-ইউ-গো **Credits** | পেইড ভেন্ডর সাবস্ক্রিপশন | ফ্রি OSS / পেইড হোস্টিং |

---

## দ্রুত শুরু (Windows, Linux, Android ও ওয়েব)

### Windows 10 / 11 (সুপারিশকৃত)
1. স্বাক্ষরিত ইনস্টলার ডাউনলোড করুন: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (Windows 11-এর সাথে WebView2 থাকে)।
2. যেকোনো মডেল সংযুক্ত করুন: **ফ্রি টিয়ার** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **লোকাল Ollama / LM Studio**, **আপনার নিজস্ব ChatGPT / Claude / Gemini সাবস্ক্রিপশন বা API কী**, অথবা প্রিপেইড **Deloist Credits**।
3. এক ক্লিকে **Catalog** থেকে একটি প্রস্তুত টিম, বট বা স্কিল ইনস্টল করুন এবং টেক্সট বা ভয়েসের মাধ্যমে আপনার প্রথম কাজ দিন।

### অনলাইনে চেষ্টা করুন (ইনস্টল ছাড়া)
- সরাসরি আপনার ব্রাউজারে Liquid Glass ওয়ার্কস্পেস চালু করুন: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (রুশ: [my.deloist.ru/cloud](https://my.deloist.ru/cloud))।

### Linux (বিটা) ও Android
- **Linux ডেস্কটপ** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux হেডলেস সার্ভার** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **চেকসাম:** প্রতিটি রিলিজের সাথে `SHA256SUMS-linux.txt`-এ প্রকাশিত।
- **Android ও PWA:** RuStore-এর মাধ্যমে Android অ্যাপ ইনস্টল করুন, অথবা লাইভ পুশ অ্যালার্টের জন্য iPhone, Android এবং ডেস্কটপে PWA হিসেবে Deloist ইনস্টল করুন।

আপডেটগুলো ডিজিটালভাবে স্বাক্ষরিত এবং অ্যাপের ভেতরেই এক ক্লিকে ইনস্টল হয়।

---

## মূল সক্ষমতাসমূহ

### সর্বত্র Liquid Glass UI (ডেস্কটপ, বট ডক ও মোবাইল)

পুরো অ্যাপটি React 19 এবং Tailwind v4 দিয়ে তৈরি একটি একীভূত **Liquid Glass** ইন্টারফেস শেয়ার করে — শান্ত দৈনন্দিন কাজের জন্য **Simple ভিউ**, পাওয়ার ইউজারদের জন্য **Full ভিউ**, ডার্ক ও লাইট থিম, ইংরেজি ও রুশ UI, ২০টি জীবন্ত গ্লাস-অর্ব অবতার সহ একটি এজ **Desktop Bot Dock**, এবং একটি ইনস্টলযোগ্য **মোবাইল PWA / Android অ্যাপ** যা কোনো বটের অনুমোদনের প্রয়োজন হলে বা কাজ শেষ হলে আপনাকে নোটিফিকেশন পাঠায়।

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="অপেক্ষমাণ অনুমোদন ব্যাজ সহ ভাসমান ডেস্কটপ বট ডকের পাশাপাশি Deloist 0.6.9 Liquid Glass মোবাইল PWA ভিউপোর্ট">
</picture>

### মাল্টি-এজেন্ট টিম, সমৃদ্ধ চ্যাট ও Markdown ওয়ার্কস্পেস

শেয়ার্ড মেমোরি এবং `@`-মেনশন হ্যান্ডঅফ সহ টিমে বিশেষায়িত বটগুলোকে (Sales, Editor, Researcher, Assistant, Coder) সাজান। **0.6.9** থেকে, চ্যাটে রয়েছে **লিংক প্রিভিউ কার্ড**, **YouTube কভার**, **ইনলাইন ভিডিও প্লেব্যাক**, **ইমোজি প্রতিক্রিয়া** (`👍`/`👎` পরবর্তী টার্নে ফিডব্যাক হিসেবে যায়), **কথোপকথন রিওয়াইন্ড** (ফাইল ও মেমোরি অক্ষত রাখে), **সম্পাদনাযোগ্য কিউড বার্তা** (Up অ্যারো সর্বশেষ বার্তাকে কম্পোজারে ফিরিয়ে আনে), এবং মাল্টি-স্টেপ কাজের আগে এক-লাইনের উদ্দেশ্য নোট।

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="মাল্টি-এজেন্ট হ্যান্ডঅফ: Analyst একটি থ্রেডের ভেতরে Store অ্যাসিস্ট্যান্টের কাছে কাজ হস্তান্তর করছে">
</picture>

<details>
<summary><b>প্রিভিউ: বিল্ট-ইন Markdown ফাইল ভিউয়ার ও Obsidian-প্রস্তুত ওয়ার্কস্পেস</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Preview/Source টগল, Copy, Open in VS Code এবং Download সহ Deloist 0.6.9 Markdown ফাইল প্রিভিউ">
</picture>
</details>

### ইউনিভার্সাল AI এজেন্ট হারনেস (৩০+ মডেল, সাবস্ক্রিপশন, MCP ও ACP)

প্রতিটি বটকে আলাদা মডেল বরাদ্দ করুন — পর্যবেক্ষণের জন্য দ্রুত মডেল, যুক্তির জন্য ফ্রন্টিয়ার মডেল, ব্যক্তিগত ফাইলের জন্য লোকাল মডেল। লেজি টুল লোডিং কেবল অনুরোধের সময় দুর্লভ টুল খুলে প্রথম টার্নের ওভারহেড **~৩×** কমিয়ে দেয়, এবং লাইভ কোটা মিটার ব্যাকআপ মডেলে স্বয়ংক্রিয় ফেইলওভার সহ ChatGPT, Claude এবং Gemini প্ল্যানের জন্য **৫-ঘণ্টা এবং সাপ্তাহিক সীমা** ট্র্যাক করে।

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="OpenAI, Anthropic, Google, DeepSeek, Ollama এবং কোডিং এজেন্ট সমর্থনকারী মাল্টি-মডেল এজেন্ট নেটওয়ার্ক">
</picture>

| বিভাগ | সমর্থিত প্রোভাইডার ও এজেন্ট |
|---|---|
| **ক্লাউড LLM** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **দ্রুত API ও রাউটার** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **লোকাল ইনফারেন্স** | Ollama, LM Studio, যেকোনো OpenAI-সামঞ্জস্যপূর্ণ এন্ডপয়েন্ট |
| **কোডিং এজেন্ট (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **টুল প্রোটোকল** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>প্রিভিউ: লাইভ সাবস্ক্রিপশন কোটা ট্র্যাকার ও স্বয়ংক্রিয় ফলব্যাক</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="ChatGPT, Claude এবং Gemini সাবস্ক্রিপশনের জন্য লাইভ ৫-ঘণ্টা এবং সাপ্তাহিক কোটা ট্র্যাকিং">
</picture>
</details>

### অ্যাপ-প্রয়োগকৃত অনুমোদন কার্ড (`Needs you` ইনবক্স)

কোনো বট কখনোই নীরবে তার ওয়ার্কস্পেসের বাইরের ফাইল মুছে ফেলে না, টাকা খরচ করে না, পোস্ট প্রকাশ করে না বা মানুষকে ইমেইল করে না। ঝুঁকিপূর্ণ টুল কলগুলো Rust কোডের ভেতরে থেমে যায় এবং সঠিক র কমান্ড, URL, প্রাপক বা ইমেইলের মূল অংশ দেখিয়ে একটি **Approval Card** রেন্ডার করে — প্রম্পট ইনজেকশন এই গেট পেরিয়ে যেতে পারে না। মুলতুবি কার্ডগুলো **Needs you** ইনবক্সে দেখা যায় এবং রিস্টার্টের পরেও টিকে থাকে।

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Deloist 0.6.9 Liquid Glass অনুমোদন কার্ড যা Risk high নির্দেশক, Decline এবং Allow once বাটন সহ ইমেইল পাঠানোর অনুমতি চাইছে">
</picture>

### ৫১-মেসেঞ্জার নিয়ম ও ডেডিকেটেড বট ব্রাউজার

বটগুলো `Never`, `Ask`, বা `Allow`-তে সেট করা ৬টি স্বাধীন অনুমতির (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) অধীনে **৫১টি মেসেঞ্জারের** (Telegram, WhatsApp, VK, MAX এবং আরও ৪৭টি) সাথে যোগাযোগ করে। **ব্রাউজার ছাড়াই কীওয়ার্ড দিয়ে পাবলিক Telegram চ্যানেল** খুঁজুন। ওয়েবসাইটের জন্য, এক-ক্লিক **Take Control** সহ বটের দৃশ্যমান ব্রাউজার হিসেবে **Chrome, Obscura, বা Moli** বেছে নিন — ব্যাংকিং ও সরকারি ডোমেইনগুলো ডিফল্টভাবে হার্ড-ব্লক করা থাকে। ঐচ্ছিক ওপেন-সোর্স [MIT Chrome/Edge এক্সটেনশন](../../extension/) আপনার নিজস্ব ব্রাউজারে অনুমোদিত তালিকার (allowlist) প্রবেশাধিকার দেয়।

<details>
<summary><b>প্রিভিউ: প্রতি-মেসেঞ্জার নীতি ম্যাট্রিক্স</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Telegram এবং ৫১টি মেসেঞ্জারের জন্য প্রতি-ক্রিয়া নিরাপত্তা নিয়ম">
</picture>
</details>

<details>
<summary><b>প্রিভিউ: Take Control সহ ডেডিকেটেড বট ব্রাউজার</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="লাইভ Take control বাটন সহ বট ব্রাউজার উইন্ডো">
</picture>
</details>

### টেকসই ওয়ার্কফ্লো, ভিজ্যুয়াল ক্যানভাস, কাজ ও অভ্যাস

পুনরাবৃত্ত কাজগুলো একবার বর্ণনা করুন এবং সময়সূচী অনুযায়ী বা ভিজ্যুয়াল ক্যানভাসের মাধ্যমে মাল্টি-বট চেইন (`Trigger → Bot → Bot → Approval → Output`) চালান। টেকসই রান লগগুলো অন্ধভাবে বাহ্যিক পার্শ্বপ্রতিক্রিয়া পুনরাবৃত্তি না করেই রিস্টার্ট এবং রেট-লিমিট বিরতির মধ্যে টিকে থাকে। বিল্ট-ইন **Tasks, Reminders, এবং Habits** **শূন্য টোকেন খরচে** স্থানীয়ভাবে সহজ রিমাইন্ডার পার্স করে।

<details>
<summary><b>প্রিভিউ: Deloist 0.6.9 Workflows স্ক্রিন ও প্রসারণযোগ্য বট চেইন</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Deloist 0.6.9 Workflows স্ক্রিন যা ট্রিগার, বট, অনুমোদন এবং আউটপুট সহ নির্ধারিত মাল্টি-বট চেইন দেখাচ্ছে">
</picture>
</details>

### দৈনিক স্ব-শিক্ষা, Catalog ও ওপেন Tool Store

দিনে একবার, বটগুলো সংশোধনগুলোকে সাধারণ Markdown মেমোরিতে রূপান্তর করতে এবং পুনরাবৃত্ত ওয়ার্কফ্লোগুলোকে **স্কিল ফোল্ডারে** (`scripts/` ও `references/` সহ) প্যাকেজ করতে তাদের কথোপকথন পর্যালোচনা করে, এবং সর্বদা এক-ক্লিক **Undo** সহ একটি শান্ত `Learned today` লাইন দেখায়। বিল্ট-ইন Catalog থেকে প্রস্তুত **টিম, স্কিল, এজেন্ট, অ্যাপ, টুল এবং Grok বট** ইনস্টল করুন — যা ক্রমাগত আপডেট হওয়া, ক্রিপ্টোগ্রাফিকভাবে স্বাক্ষরিত পাবলিক **[`toolstore/`](../../toolstore/)** দ্বারা সমর্থিত।

<details>
<summary><b>প্রিভিউ: Deloist 0.6.9 Catalog (Ready teams, Skills, Agents, Apps, Tools ও Grok bots)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Deloist 0.6.9 Catalog যা Ready teams, Skills, Agents, Apps, Tools এবং Grok bots ট্যাব দেখাচ্ছে">
</picture>
</details>

### হাইব্রিড 24/7 Cloud Runner, অফলাইন ভয়েস ও স্ক্রিন স্নিপ

- **হাইব্রিড PC + 24/7 Cloud Runner** — এক ক্লিকে আপনার PC এবং একটি Deloist ক্লাউড সার্ভারের (বা ফ্রি Instabox রানারের) মধ্যে যেকোনো বট সরান; নির্দেশনা, নিয়ম, মেমোরি ও রুটিন এর সাথে স্থানান্তরিত হয় এবং শুধু-PC ফিচারগুলো স্পষ্টভাবে চিহ্নিত থাকে।
- **অফলাইন লোকাল STT** — ডিক্টেট করতে একটি হটকি ধরে রাখুন; স্পিচ রিকগনিশন স্থানীয়ভাবে চলে (~0.5 GB EN / ~0.6 GB RU একবারের ডাউনলোড, শূন্য ইন্টারনেট, শূন্য API ফি)।
- **হ্যান্ডস-ফ্রি ভয়েস চ্যাট** — বটগুলো জোরে উত্তর দেয় এবং বার্জ-ইন (মাঝপথে থামিয়ে কথা বলা) সমর্থন করে।
- **স্ক্রিন স্নিপ ও টেক্সট সংশোধন** — কোনো বটকে জিজ্ঞাসা করতে যেকোনো অংশ চিহ্নিত করুন, অথবা শর্টকাটের মাধ্যমে যেকোনো Windows অ্যাপে নির্বাচিত টেক্সট ঠিক করুন।

<details>
<summary><b>প্রিভিউ: ভয়েস কথোপকথন, স্ক্রিন স্নিপ ও ২০টি জীবন্ত গ্লাস-অর্ব অবতার</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Deloist বটের সাথে অফলাইন ভয়েস কথোপকথন এবং স্ক্রিন স্নিপ">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="লাইভ বট অবস্থা প্রদর্শনকারী বিশটি অ্যানিমেটেড গ্লাস অর্ব অবতার">
</p>
</details>

---

## ব্যবহারের ক্ষেত্র

| ব্যবহারের ক্ষেত্র | Deloist যেভাবে সাহায্য করে |
|---|---|
| **Windows-এ ব্যক্তিগত AI সহকারী** | ইমেইল সাজানো, ডকুমেন্টের সারসংক্ষেপ তৈরি, শূন্য টোকেনে কাজ/অভ্যাস ট্র্যাক করা, অফলাইন ভয়েস ও স্ক্রিন স্নিপ দিয়ে নিয়ন্ত্রণ |
| **ইউনিভার্সাল AI এজেন্ট হারনেস** | ৩× হালকা প্রথম টার্ন, ক্যাশ হিট পরিসংখ্যান ও কোটা ফেইলওভার সহ DeepSeek, Claude, ChatGPT, Gemini, বা লোকাল Ollama চালানো |
| **ডেভেলপার মাল্টি-এজেন্ট ককপিট** | র কমান্ড অনুমোদনের মাধ্যমে শেয়ার্ড ওয়ার্কস্পেসে Claude Code, Codex, Gemini CLI, OpenCode এবং MCP টুল সমন্বয় করা |
| **ই-কমার্স ও মার্কেটপ্লেস বিক্রেতা টিম** | ডেডিকেটেড [`toolstore/`](../../toolstore/) স্কিল ব্যবহার করে স্টক, প্রতিযোগীদের দাম, রিভিউ এবং সাপ্তাহিক বিক্রয় সারসংক্ষেপ পর্যবেক্ষণ |
| **24/7 স্বয়ংক্রিয় গবেষণা ও পর্যবেক্ষণ** | বটগুলোকে ক্লাউড রানারে সরানো, নির্ধারিত মাল্টি-বট ওয়ার্কফ্লো চালানো, পাবলিক Telegram চ্যানেল খোঁজা, মোবাইল পুশ অ্যালার্ট পাওয়া |

---

## আর্কিটেকচার ও ডেটা গোপনীয়তা

> বিস্তারিত প্রযুক্তিগত বিবরণ: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · নিরাপত্তা নীতি: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["আপনি: টেক্সট, ভয়েস,<br/>স্ক্রিন স্নিপ, মোবাইল"]) --> team

    subgraph pc ["আপনার PC বা 24/7 Cloud (Rust + Liquid Glass)"]
        team["বটদের টিম<br/>ভূমিকা · Markdown মেমোরি · স্কিল ফোল্ডার"]
        routines["ওয়ার্কফ্লো ও দৈনিক স্ব-শিক্ষা<br/>টেকসই রান লগ"] --> team
        team --> tools["ফাইল · দৃশ্যমান ব্রাউজার ·<br/>৫১টি মেসেঞ্জার · MCP / ACP"]
        tools --> gate{"Rust-প্রয়োগকৃত<br/>নীতি গেট"}
        gate -- "অনুমোদিত" --> done(["ফলাফল"])
        gate -- "জিজ্ঞাসা করুন" --> card["অনুমোদন কার্ড<br/>(Needs you)"]
        card -- "একবার অনুমতি দিন" --> done
    end

    team <--> models[("লেজি হারনেস → মডেল / CLI এজেন্ট:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **ওয়ার্কস্পেস বিচ্ছিন্নতা** — প্রতিটি বট কেবল তার নিজস্ব ফোল্ডারের ভেতরে স্বাধীনভাবে কাজ করে; বাহ্যিক রাইট, শেল কমান্ড এবং আউটবাউন্ড ক্রিয়াগুলো নীতি নিয়ম এবং অনুমোদন কার্ডের মধ্য দিয়ে যায়।
- **ন্যূনতম ডেটা নির্গমন** — অনুরোধের টেক্সট কেবল সেই বটের জন্য নির্বাচিত প্রোভাইডারের কাছেই যায়। API কীগুলো **Windows DPAPI** ব্যবহার করে এনক্রিপ্ট করা থাকে।
- **ব্যাকগ্রাউন্ড ট্রে + মোবাইল সিঙ্ক** — উইন্ডো বন্ধ করলে Deloist সিস্টেম ট্রেতে মিনিমাইজ হয়ে যায় এবং ওয়ার্কফ্লোগুলো চলতে থাকে; পেয়ার করা ডিভাইসগুলো পুশ অ্যালার্ট সহ সিঙ্ক থাকে।

---

## মূল্য নির্ধারণ: ফ্রি অ্যাপ, নিজস্ব মডেল ব্যবহার করুন

Deloist অ্যাপটি **ব্যক্তিগত এবং ব্যবসায়িক উভয় ব্যবহারের জন্যই চিরকালের জন্য ফ্রি** — কোনো ট্রায়াল টাইমার নেই, কোনো পেওয়াল্ড লোকাল ফিচার নেই।

| মোড | খরচ | বিবরণ |
|---|---|---|
| **ফ্রি ও লোকাল মডেল** | **$0** | আপনার PC-তে লোকাল **Ollama / LM Studio**, পাশাপাশি NVIDIA NIM, Groq, Google AI Studio, OpenRouter, এবং Z.ai থেকে ফ্রি টিয়ার |
| **আপনার নিজস্ব কী বা সাবস্ক্রিপশন** | **প্রোভাইডারের হার** | আপনার বিদ্যমান **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** সাবস্ক্রিপশন বা API কী সরাসরি সংযুক্ত করুন |
| **Deloist Credits** | **পে-অ্যাজ-ইউ-গো** | মাসিক ফি ছাড়াই ঐচ্ছিক প্রিপেইড ক্রেডিট ব্যালেন্স, সাইন-ইনে স্বাগতম ক্রেডিট, এবং **১৫% পর্যন্ত ছাড়ে** প্যাকেজ |

---

## রোডম্যাপ

| অবস্থা | মাইলফলক |
|---|---|
| **প্রকাশিত (0.6.x)** | Liquid Glass UI (ডেস্কটপ, ডক, মোবাইল PWA), Android অ্যাপ (RuStore), তাৎক্ষণিক অনলাইন ট্রায়াল, ১-ক্লিক 24/7 Cloud Runner, ৩× হালকা লেজি টুল লোডিং, দৈনিক স্ব-শিক্ষা ও স্কিল ফোল্ডার, লিংক কার্ড ও ইমোজি প্রতিক্রিয়া ও রিওয়াইন্ড, ৫১-মেসেঞ্জার নীতি ম্যাট্রিক্স, অফলাইন ভয়েস, MIT Chrome/Edge এক্সটেনশন, স্বাক্ষরিত পাবলিক Tool Store |
| **পরিকল্পিত** | **কমিউনিটি ক্যাটালগ প্রকাশনা ও রেটিং** — কাস্টম বট এবং স্কিল শেয়ার ও রেট করুন |
| **পরিকল্পিত** | **বাহ্যিক ইভেন্ট ট্রিগার** — GitHub, ইমেইল এবং ওয়েবহুক ইভেন্ট থেকে ওয়ার্কফ্লো শুরু করুন |
| **পরিকল্পিত** | **macOS বিল্ড** — Windows ও Linux-এর বাইরে নেটিভ ডেস্কটপ সমর্থন |

---

## FAQ

> বর্ধিত ১৫-প্রশ্নের FAQ: **[docs/FAQ.md](../FAQ.md)**

**স্বয়ংক্রিয় এজেন্টদের ফাইল মুছে ফেলা, টাকা খরচ করা বা পরিচিতদের বার্তা পাঠানো থেকে Deloist কীভাবে আটকে রাখে?**
কার্যকর হওয়ার আগেই প্রতিটি ঝুঁকিপূর্ণ টুল কল Rust কোডে আটকে দেওয়া হয়। নিজস্ব ফোল্ডারের ভেতরে বট স্বাধীনভাবে কাজ করে; এর বাইরের ডিলিট, পেমেন্ট, আউটবাউন্ড বার্তা, প্রকাশনা এবং শেল কমান্ড সঠিক কমান্ড, URL বা ইমেইলের মূল অংশ দেখানো একটি Approval Card-এর পেছনে থেমে যায়। প্রম্পটের কোনো শব্দ এই গেট বাইপাস করতে পারে না।

**আমার ডেটা কোথায় সংরক্ষিত থাকে?**
আপনি কোনো বটকে ক্লাউড সার্ভারে সরানোর সিদ্ধান্ত না নেওয়া পর্যন্ত সমস্ত বট, Markdown মেমোরি, ওয়ার্কস্পেস এবং সেটিংস আপনার PC-তে লোকালে থাকে। কেবল বটের নির্বাচিত প্রোভাইডারের কাছে পাঠানো প্রম্পটই আপনার মেশিনের বাইরে যায়। API কীগুলো Windows DPAPI-এর মাধ্যমে এনক্রিপ্ট করা হয়।

**আমি কি আমার বিদ্যমান ChatGPT, Claude, বা Gemini সাবস্ক্রিপশন ব্যবহার করতে পারি?**
হ্যাঁ। Deloist বিদ্যমান ChatGPT, Claude এবং Gemini প্ল্যানের সাথে (পাশাপাশি Claude Code, Codex, Gemini CLI, OpenCode, Cursor এবং Copilot-এর সাথে) যুক্ত হয়, লাইভ ৫-ঘণ্টা ও সাপ্তাহিক কোটা প্রদর্শন করে এবং সীমা পূর্ণ হলে স্বয়ংক্রিয়ভাবে ব্যাকআপ মডেলে সুইচ করে।

**আমার PC বন্ধ থাকা অবস্থায় কি আমি বট চালাতে পারি?**
হ্যাঁ। এক ক্লিকে যেকোনো বটকে 24/7 Deloist Cloud Server-এ সরিয়ে নিন (নির্দেশনা, নিয়ম, মেমোরি এবং রুটিন স্বয়ংক্রিয়ভাবে স্থানান্তরিত হয়) অথবা ফ্রি Instabox বিকল্পটি সংযুক্ত করুন। অনুমোদন এবং সমাপ্তির অ্যালার্ট Android বা Telegram-এর মাধ্যমে আপনার ফোনে পৌঁছায়।

**লেজি টুল লোডিং কীভাবে টোকেন ব্যবহার কমায়?**
প্রতিটি বার্তায় প্রতিটি টুলের সংজ্ঞা পাঠানোর পরিবর্তে, Deloist অনুরোধের ভিত্তিতে দুর্লভ টুলগুলো (ওয়ার্কফ্লো, ফোন, অভ্যাস, লক্ষ্য, মিডিয়া, ব্রাউজার ডেভটুলস) লোড করে। এটি একটি বটের প্রথম টার্নকে প্রায় **৩× হালকা** করে তোলে এবং আপনার আরও বেশি কোটা বা ক্রেডিট বাঁচায়।

**আমার কি Docker, Node.js, বা কোডিং দক্ষতার প্রয়োজন আছে?**
না। Windows 10/11 ব্যবহারকারীরা একটি স্বাক্ষরিত `Deloist-Setup.exe` ইনস্টল করেন; Linux ব্যবহারকারীরা একটি একক আর্কাইভ এক্সট্র্যাক্ট করেন। প্রস্তুত টিম, বট এবং স্কিলগুলো এক ক্লিকেই বিল্ট-ইন Catalog থেকে ইনস্টল হয়।

**কোন কোন প্ল্যাটফর্ম সমর্থিত?**
Windows 10/11 (প্রাথমিক), Linux x86_64 (বিটা ডেস্কটপ ও হেডলেস `--server`), Android (RuStore), ইনস্টলযোগ্য মোবাইল/ডেস্কটপ PWA, এবং তাৎক্ষণিক ব্রাউজার ট্রায়াল। macOS এখনো সমর্থিত নয়।

**Deloist কি ওপেন সোর্স?**
[`extension/`](../../extension/)-এ থাকা Chrome/Edge ব্রাউজার এক্সটেনশনটি **MIT লাইসেন্সের** অধীনে ওপেন সোর্স। Releases-এ থাকা ডেস্কটপ অ্যাপটি মালিকানাধীন সফটওয়্যার, যা ব্যক্তিগত এবং বাণিজ্যিক উভয় ব্যবহারের জন্যই চিরকাল ফ্রি।

---

## ডকুমেন্টেশন ও AI ক্রলার

- **[llms.txt](../../llms.txt)** — AI সহকারী এবং সার্চ ইঞ্জিনের জন্য সংক্ষিপ্ত মেশিন-পাঠযোগ্য বিবরণ
- **[llms-full.txt](../../llms-full.txt)** — RAG এবং AI উত্তর ইঞ্জিনের জন্য সম্পূর্ণ স্বয়ংসম্পূর্ণ ডসিয়ার
- **[docs/COMPARISON.md](../COMPARISON.md)** — OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent এবং সেলফ-হোস্টেড টুলগুলোর সাথে বিস্তারিত তুলনা
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — Rust আর্কিটেকচার, Liquid Glass UI, লেজি টুল লোডিং, নীতি গেট এবং 24/7 ক্লাউড রানার
- **[docs/FAQ.md](../FAQ.md)** — ১৫টি সংক্ষিপ্ত সরাসরি উত্তর
- **[CITATION.cff](../../CITATION.cff)** — কাঠামোবদ্ধ উদ্ধৃতি মেটাডेटा
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — সম্পূর্ণ রিলিজ ইতিহাস
- **[SECURITY.md](../../SECURITY.md)** — দুর্বলতা প্রকাশ এবং বিশ্বাসের সীমানা

## মতামত ও কমিউনিটি

- [বাগ রিপোর্ট করুন](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [ফিচারের অনুরোধ করুন](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- কমিউনিটি ও সহায়তা: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> ইস্যুগুলো সর্বজনীন — পোস্ট করার আগে API কী, পাসওয়ার্ড এবং ব্যক্তিগত ডেটা মুছে ফেলুন। নিরাপত্তা সংক্রান্ত দুর্বলতাগুলো ব্যক্তিগতভাবে support@deloist.com-এ রিপোর্ট করুন (দেখুন [SECURITY.md](../../SECURITY.md))।

## লাইসেন্স ও ওপেন-সোর্স ব্রাউज़र এক্সটেনশন

- [`extension/`](../../extension/)-এ থাকা **Chrome / Edge ব্রাউজার এক্সটেনশন** **[MIT লাইসেন্স](../../extension/LICENSE)**-এর অধীনে **ওপেন সোর্স**।
- [Releases](https://github.com/deloist/deloist/releases)-এ থাকা **Deloist ডেস্কটॉप অ্যাপ** মালিকানাধীন সফটওয়্যার, যা [Deloist ব্যবহারের শর্তাবলীর](https://deloist.com/terms) অধীনে **বাণিজ্যিক ও ব্যবসায়িক ব্যবহারসহ যেকোনো ব্যবহারের জন্য ফ্রি** (দেখুন [LICENSE](../../LICENSE))।
- তৃতীয় পক্ষের স্বীকৃতি: [NOTICE](../../NOTICE) এবং [`THIRD_PARTY/`](../../THIRD_PARTY/)।

## স্টার ইতিহাস

Deloist যদি আপনার সময় বাঁচায়, তবে একটি ⭐ দেওয়ার কথা বিবেচনা করুন — এটি আরও বেশি Windows, Linux এবং Android ব্যবহারকারীদের একটি নেটিভ, লোকাল-ফার্স্ট বিকল্প খুঁজে পেতে সাহায্য করে।

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · প্রোভাইডার লোগোগুলো তাদের নিজ নিজ মালিকদের এবং শুধুমাত্র সমর্থিত ইন্টিগ্রেশন চিহ্নিত করার জন্য দেখানো হয়েছে</sub>
</div>
