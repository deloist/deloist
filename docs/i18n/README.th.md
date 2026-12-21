<div align="center">

<img src="../images/bots.webp" width="380" alt="บอท AI ของ Deloist: ลูกแก้วเรืองแสงที่มีดวงตาส่องสว่างซึ่งยิ้ม คิด ค้นหา และหลับ">

# Deloist

**ทีมเอเจนต์ AI แบบ Local-first และ AI Agent Harness อเนกประสงค์ — สร้างด้วย Rust พร้อม Liquid Glass UI**<br>
แอปเนทีฟสำหรับ **Windows 10/11, Linux (เบต้า), Android และคลาวด์ 24/7** — ทางเลือกแทน **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork**, และ **Muse**

รันทีมเอเจนต์ AI ที่ทำงานต่อเนื่องบน**โมเดลและการสมัครสมาชิกของคุณเอง** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP และ ACP) — ด้วย**เทิร์นแรกที่เบาลง 3×**, **การ์ดอนุมัติที่บังคับใช้โดยแอป**, **กฎเมสเซนเจอร์ 51 แอป**, **การควบคุมเบราว์เซอร์เฉพาะทาง**, **การเรียนรู้ด้วยตนเองรายวัน**, **เสียงแบบออฟไลน์**, และ **หน่วยความจำ Markdown ที่เข้ากันได้กับ Obsidian**

[![รุ่นล่าสุด](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![ยอดดาวน์โหลด](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![แพลตฟอร์ม](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#เริ่มต้นใช้งานอย่างรวดเร็ว-windows-linux-android-และเว็บ)
[![สร้างด้วย Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#สถาปัตยกรรมและความเป็นส่วนตัวของข้อมูล)
[![แอปฟรี](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#ราคา-แอปฟรี-นำโมเดลของคุณมาเอง)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ ดาวน์โหลดสำหรับ Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 ทดลองใช้ออนไลน์ (ไม่ต้องติดตั้ง)](https://my.deloist.com/cloud)** ·
**[Linux (เบต้า)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[เว็บไซต์](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[บันทึกการเปลี่ยนแปลง](../../CHANGELOG.en.md) ·
[การเปรียบเทียบ](../COMPARISON.md) ·
[สถาปัตยกรรม](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[ทำไมต้อง Deloist](#ทำไมต้อง-deloist) · [การเปรียบเทียบ](#การเปรียบเทียบ) · [เริ่มต้นใช้งาน](#เริ่มต้นใช้งานอย่างรวดเร็ว-windows-linux-android-และเว็บ) · [ความสามารถ](#ความสามารถหลัก) · [กรณีการใช้งาน](#กรณีการใช้งาน) · [สถาปัตยกรรม](#สถาปัตยกรรมและความเป็นส่วนตัวของข้อมูล) · [ราคา](#ราคา-แอปฟรี-นำโมเดลของคุณมาเอง) · [แผนงาน](#แผนงาน) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="แอปเดสก์ท็อป Deloist 0.6.9 Liquid Glass: แถบด้านข้างทีมหลายเอเจนต์ บันทึกการทำงานแบบขยาย คำตอบ Markdown พร้อมอิโมจิรีแอ็กชัน และช่องพิมพ์ข้อความที่สะอาดตา">
</picture>

## ทำไมต้อง Deloist

เครื่องมือเอเจนต์ AI ส่วนใหญ่บังคับให้คุณต้องยอมแลกอย่างน่าเสียดาย: **บอทคลาวด์แบบปิด** ผูกมัดคุณไว้กับผู้ให้บริการรายเดียวและเก็บข้อมูลของคุณไว้บนเซิร์ฟเวอร์ของพวกเขา ในขณะที่ **แพลตฟอร์มแบบ Self-hosted** ต้องการ Docker, Postgres, Node 24 และการตั้งค่าเทอร์มินัลที่เปราะบาง

**Deloist** คือ**แอปพลิเคชัน Rust เนทีฟตัวเดียว**พร้อม **Liquid Glass UI** ที่ทันสมัย (WebView2 บน Windows, WebKitGTK บน Linux, `--server` แบบไร้หน้าจอ, PWA บนมือถือ และแอป Android) ที่รัน**ทีมหลายเอเจนต์แบบต่อเนื่องบน PC ของคุณ — หรือ 24/7 บนคลาวด์**:

- **ไม่มีภาระด้านโครงสร้างพื้นฐาน** — ติดตั้งไฟล์ `.exe` ที่ลงนามแล้วเพียงไฟล์เดียว (ไม่มี Docker, ไม่มีภาระ Electron, ไม่มี Postgres) หรือเปิดทดลองใช้บนเบราว์เซอร์ทันทีโดยไม่ต้องติดตั้งเลย
- **AI Agent Harness อเนกประสงค์ (เทิร์นแรกเบาลง 3×)** — การโหลดเครื่องมือแบบ Lazy จะดึงเครื่องมือที่ใช้ไม่บ่อยมาเฉพาะเมื่อจำเป็นแทนที่จะทำให้ทุกพรอมต์บวม และสถิติ prompt-cache แบบเรียลไทม์ช่วยให้การรันระยะยาวรวดเร็วและประหยัด
- **โมเดลและเอเจนต์เขียนโค้ดใดก็ได้ในทีมเดียว** — ผสมผสาน ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio รวมถึง **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** ผ่าน **MCP** และ **ACP** พร้อมการติดตามโควตา 5 ชั่วโมง/รายสัปดาห์แบบสดและการสลับสำรองอัตโนมัติ
- **ความปลอดภัยแบบมีมนุษย์ร่วมตัดสินใจที่บังคับใช้โดยแอป** — รันไทม์ Rust (ไม่ใช่พรอมต์) จะหยุดการลบไฟล์ การชำระเงิน ข้อความขาออก และคำสั่งเชลล์ไว้เบื้องหลัง **Approval Cards** พร้อมตัวอย่างข้อมูลดิบที่แม่นยำ
- **ไฮบริด PC + 24/7 Cloud Runner** — เก็บไฟล์ส่วนตัวและเสียงออฟไลน์ไว้ในเครื่อง หรือย้ายบอทใดก็ได้ไปยังเซิร์ฟเวอร์คลาวด์ 24/7 ได้ในคลิกเดียวเมื่อคุณปิดคอมพิวเตอร์
- **การเรียนรู้ด้วยตนเองรายวันและหน่วยความจำพร้อมใช้กับ Obsidian** — บอทจะทบทวนบทสนทนาประจำวันเพื่ออัปเดตหน่วยความจำ `.md` ธรรมดา และบันทึกโฟลเดอร์ทักษะที่ใช้ซ้ำได้ (พร้อมสคริปต์และเอกสารอ้างอิง) โดยทุกอย่างมีปุ่ม **Undo** ในคลิกเดียว

---

## การเปรียบเทียบ

> รายละเอียดเปรียบเทียบทีละฟีเจอร์: **[docs/COMPARISON.md](../COMPARISON.md)**

| ความสามารถ | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw และแพลตฟอร์ม Self-Hosted** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **การติดตั้งและรันไทม์** | **เนทีฟ Rust + Liquid Glass** (`.exe`, Linux เบต้า, Android, PWA; ไม่มี Docker) | Cloud SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 และทดลองใช้ออนไลน์** | **ทดลองใช้บนเว็บทันที + 24/7 Cloud Runner ใน 1 คลิก** | Cloud SaaS | จัดการ VPS / คอนเทนเนอร์เอง |
| **โมเดลและแผน BYO** | **ผู้ให้บริการ 30+ ราย, Ollama/LM Studio, แผน BYO ChatGPT/Claude/Gemini + สลับสำรอง** | ล็อกกับผู้ให้บริการ 1 ราย | หลายโมเดล / เอเจนต์ CLI |
| **ประสิทธิภาพ Harness** | **โหลดเครื่องมือแบบ Lazy (เทิร์นแรกเบาลง 3×)** + สถิติ Cache Hit | จัดการโดยผู้ให้บริการ | มักส่งสคีมาทั้งหมดในทุกเทิร์น |
| **เอเจนต์เขียนโค้ด (ACP / MCP)** | **มีในตัว** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | จำกัด / เฉพาะของผู้ให้บริการ | แตกต่างกันตามโปรเจกต์ |
| **การ์ดอนุมัติ (HITL)** | **เกตที่บังคับใช้โดย Rust** (คำสั่ง/URL/อีเมลที่แม่นยำ; รูทีนกลางคืนตามกฎเท่านั้น) | พื้นฐานหรือไม่มี | แตกต่างกัน (มักไม่จำกัดในคอนเทนเนอร์) |
| **กฎควบคุมเมสเซนเจอร์** | **51 เมสเซนเจอร์ × 6 กฎต่อการกระทำ** (`Never / Ask / Allow`) | จำกัด | ช่องทางน้อย สิทธิ์แบบหยาบ |
| **เบราว์เซอร์เฉพาะทาง** | **Chrome/Obscura/Moli ที่มองเห็นได้ + Take Control + ส่วนขยาย MIT** | เบราว์เซอร์คลาวด์ | เบราว์เซอร์คอนเทนเนอร์ / VNC |
| **เสียงออฟไลน์และ Snip หน้าจอ** | **STT ออฟไลน์ในเครื่อง**, TTS แฮนด์ฟรี + พูดแทรกได้, Snip หน้าจอ | คลาวด์เท่านั้น | ส่วนใหญ่เป็นข้อความเท่านั้น |
| **หน่วยความจำและการเรียนรู้** | **Markdown ธรรมดา (Obsidian) + การเรียนรู้รายวันและโฟลเดอร์ทักษะ** | หน่วยความจำคลาวด์แบบปิด | ฐานข้อมูลหรือไฟล์ผสม |
| **ราคา** | **แอปฟรี** (ส่วนตัวและธุรกิจ) + BYOM หรือ **Credits** แบบจ่ายตามจริง | สมัครสมาชิกแบบเสียเงิน | OSS ฟรี / โฮสติ้งแบบเสียเงิน |

---

## เริ่มต้นใช้งานอย่างรวดเร็ว (Windows, Linux, Android และเว็บ)

### Windows 10 / 11 (แนะนำ)
1. ดาวน์โหลดตัวติดตั้งที่ลงนามแล้ว: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (Windows 11 มาพร้อม WebView2 ในตัว)
2. เชื่อมต่อโมเดลใดก็ได้: **แพ็กเกจฟรี** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **Ollama / LM Studio ในเครื่อง**, **การสมัครสมาชิกหรือ API key ของ ChatGPT / Claude / Gemini ของคุณเอง**, หรือ **Deloist Credits** แบบเติมเงิน
3. ติดตั้งทีม บอท หรือทักษะสำเร็จรูปจาก **Catalog** ในคลิกเดียว แล้วมอบหมายงานแรกของคุณด้วยข้อความหรือเสียง

### ทดลองใช้ออนไลน์ (ไม่ต้องติดตั้ง)
- เปิดพื้นที่ทำงาน Liquid Glass ได้โดยตรงในเบราว์เซอร์ของคุณ: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (ภาษารัสเซีย: [my.deloist.ru/cloud](https://my.deloist.ru/cloud))

### Linux (เบต้า) และ Android
- **Linux เดสก์ท็อป** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux Headless Server** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Checksums:** เผยแพร่ใน `SHA256SUMS-linux.txt` พร้อมทุกรุ่นที่ปล่อยออกมา
- **Android และ PWA:** ติดตั้งแอป Android ผ่าน RuStore หรือติดตั้ง Deloist เป็น PWA บน iPhone, Android และเดสก์ท็อปเพื่อรับการแจ้งเตือนแบบพุชทันที

การอัปเดตทั้งหมดมีการลงนามดิจิทัลและติดตั้งได้ในคลิกเดียวภายในแอป

---

## ความสามารถหลัก

### Liquid Glass UI ทุกที่ (เดสก์ท็อป, Bot Dock และมือถือ)

ทั้งแอปใช้อินเทอร์เฟซ **Liquid Glass** ที่เป็นหนึ่งเดียวกันซึ่งสร้างด้วย React 19 และ Tailwind v4 — **มุมมอง Simple** สำหรับงานประจำวันที่เรียบง่าย, **มุมมอง Full** สำหรับผู้ใช้ขั้นสูง, ธีมมืดและสว่าง, UI ภาษาอังกฤษและรัสเซีย, **Desktop Bot Dock** ที่ขอบจอพร้อมอวาตาร์ลูกแก้วมีชีวิต 20 แบบ, และ **แอปมือถือ PWA / Android** ที่ติดตั้งได้ซึ่งจะแจ้งเตือนคุณเมื่อใดก็ตามที่บอทต้องการการอนุมัติหรือทำงานเสร็จ

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="มุมมอง PWA มือถือของ Deloist 0.6.9 Liquid Glass คู่กับ Bot Dock แบบลอยบนเดสก์ท็อปที่มีป้ายรออนุมัติ">
</picture>

### ทีมหลายเอเจนต์ แชทที่ครบเครื่อง และพื้นที่ทำงาน Markdown

จัดกลุ่มบอทเฉพาะทาง (Sales, Editor, Researcher, Assistant, Coder) เป็นทีมที่มีหน่วยความจำร่วมกันและการส่งต่อด้วย `@`-mention ตั้งแต่เวอร์ชัน **0.6.9** แชทมาพร้อม**การ์ดตัวอย่างลิงก์**, **ภาพปก YouTube**, **การเล่นวิดีโอในแชท**, **อิโมจิรีแอ็กชัน** (`👍`/`👎` ส่งผลย้อนกลับไปยังเทิร์นถัดไป), **การย้อนกลับบทสนทนา** (คงไฟล์และหน่วยความจำไว้ครบถ้วน), **ข้อความในคิวที่แก้ไขได้** (ลูกศรขึ้นจะดึงข้อความล่าสุดกลับมาในช่องพิมพ์), และบันทึกเจตนาหนึ่งบรรทัดก่อนเริ่มงานหลายขั้นตอน

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="การส่งต่อหลายเอเจนต์: Analyst ส่งต่องานให้ผู้ช่วย Store ภายในเธรดเดียวกัน">
</picture>

<details>
<summary><b>ตัวอย่าง: ตัวดูไฟล์ Markdown ในตัวและพื้นที่ทำงานที่พร้อมสำหรับ Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="ตัวอย่างไฟล์ Markdown ของ Deloist 0.6.9 พร้อมปุ่มสลับ Preview/Source, Copy, Open in VS Code และ Download">
</picture>
</details>

### AI Agent Harness อเนกประสงค์ (30+ โมเดล, การสมัครสมาชิก, MCP และ ACP)

กำหนดโมเดลที่แตกต่างกันให้บอทแต่ละตัว — โมเดลที่รวดเร็วสำหรับการเฝ้าติดตาม, โมเดลชั้นนำสำหรับการให้เหตุผล, โมเดลในเครื่องสำหรับไฟล์ส่วนตัว การโหลดเครื่องมือแบบ Lazy ช่วยลดภาระของเทิร์นแรกได้ **~3×** โดยเปิดใช้เครื่องมือที่ไม่ค่อยได้ใช้เมื่อมีการร้องขอเท่านั้น และมาตรวัดโควตาแบบสดจะติดตาม**ขีดจำกัด 5 ชั่วโมงและรายสัปดาห์**สำหรับแผน ChatGPT, Claude และ Gemini พร้อมสลับไปยังโมเดลสำรองโดยอัตโนมัติ

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="เครือข่ายเอเจนต์หลายโมเดลที่รองรับ OpenAI, Anthropic, Google, DeepSeek, Ollama และเอเจนต์เขียนโค้ด">
</picture>

| หมวดหมู่ | ผู้ให้บริการและเอเจนต์ที่รองรับ |
|---|---|
| **LLM บนคลาวด์** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **API ความเร็วสูงและเราเตอร์** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **การประมวลผลในเครื่อง** | Ollama, LM Studio, เอนด์พอยต์ใดก็ได้ที่เข้ากันได้กับ OpenAI |
| **เอเจนต์เขียนโค้ด (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **โปรโตคอลเครื่องมือ** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>ตัวอย่าง: ตัวติดตามโควตาการสมัครสมาชิกแบบสดและการสลับสำรองอัตโนมัติ</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="การติดตามโควตา 5 ชั่วโมงและรายสัปดาห์แบบสดสำหรับการสมัครสมาชิก ChatGPT, Claude และ Gemini">
</picture>
</details>

### การ์ดอนุมัติที่บังคับใช้โดยแอป (กล่องขาเข้า `Needs you`)

บอทจะไม่ลบไฟล์นอกพื้นที่ทำงานของตนเอง ใช้จ่ายเงิน โพสต์สาธารณะ หรือส่งอีเมลหาผู้อื่นโดยเงียบๆ เด็ดขาด การเรียกใช้เครื่องมือที่มีความเสี่ยงจะหยุดชั่วคราวภายในโค้ด Rust และแสดง **Approval Card** ที่เผยให้เห็นคำสั่งดิบ URL ผู้รับ หรือเนื้อหาอีเมลอย่างแม่นยำ — การแทรกคำสั่ง (prompt injection) ไม่สามารถทะลุเกตนี้ได้ การ์ดที่รอดำเนินการจะปรากฏในกล่องขาเข้า **Needs you** และยังคงอยู่แม้รีสตาร์ทแอป

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="การ์ดอนุมัติ Deloist 0.6.9 Liquid Glass ที่ขออนุญาตส่งอีเมลพร้อมตัวบ่งชี้ Risk high ปุ่ม Decline และ Allow once">
</picture>

### กฎ 51 เมสเซนเจอร์และเบราว์เซอร์เฉพาะสำหรับบอท

บอทโต้ตอบกับ **51 เมสเซนเจอร์** (Telegram, WhatsApp, VK, MAX และอีก 47 แอป) ภายใต้สิทธิ์อิสระ 6 ข้อ (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) ที่ตั้งค่าเป็น `Never`, `Ask`, หรือ `Allow` ค้นหา**ช่อง Telegram สาธารณะด้วยคีย์เวิร์ดโดยไม่ต้องใช้เบราว์เซอร์** สำหรับเว็บไซต์ เลือก **Chrome, Obscura หรือ Moli** เป็นเบราว์เซอร์ที่มองเห็นได้ของบอทพร้อมปุ่ม **Take Control** ในคลิกเดียว — โดเมนธนาคารและหน่วยงานรัฐจะถูกบล็อกอย่างเข้มงวดเป็นค่าเริ่มต้น และมี [ส่วนขยาย Chrome/Edge โอเพนซอร์ส MIT](../../extension/) ให้เลือกใช้เพื่ออนุญาตการเข้าถึงเฉพาะรายการที่กำหนดในเบราว์เซอร์ของคุณเอง

<details>
<summary><b>ตัวอย่าง: เมทริกซ์นโยบายรายเมสเซนเจอร์</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="กฎความปลอดภัยต่อการกระทำสำหรับ Telegram และ 51 เมสเซนเจอร์">
</picture>
</details>

<details>
<summary><b>ตัวอย่าง: เบราว์เซอร์เฉพาะสำหรับบอทพร้อม Take Control</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="หน้าต่างเบราว์เซอร์ของบอทพร้อมปุ่ม Take control แบบสด">
</picture>
</details>

### เวิร์กโฟลว์ที่ทนทาน แคนวาสแบบภาพ งาน และนิสัย

อธิบายงานที่ทำซ้ำเพียงครั้งเดียว แล้วรันห่วงโซ่หลายบอท (`Trigger → Bot → Bot → Approval → Output`) ตามกำหนดเวลาหรือผ่านแคนวาสแบบภาพ บันทึกการรันที่ทนทานจะคงอยู่ข้ามการรีสตาร์ทและการหยุดชั่วคราวจาก Rate-limit โดยไม่ทำซ้ำผลกระทบภายนอกแบบสุ่มสี่สุ่มห้า **Tasks, Reminders, และ Habits** ในตัวจะแยกวิเคราะห์การเตือนความจำง่ายๆ ในเครื่องโดยมี**ค่าใช้จ่าย 0 โทเคน**

<details>
<summary><b>ตัวอย่าง: หน้าจอ Workflows ของ Deloist 0.6.9 และห่วงโซ่บอทที่ขยายได้</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="หน้าจอ Workflows ของ Deloist 0.6.9 แสดงห่วงโซ่หลายบอทตามกำหนดเวลาที่มีทริกเกอร์ บอท การอนุมัติ และเอาต์พุต">
</picture>
</details>

### การเรียนรู้ด้วยตนเองรายวัน, Catalog และ Tool Store แบบเปิด

วันละครั้ง บอทจะทบทวนบทสนทนาของตนเพื่อเปลี่ยนการแก้ไขให้เป็นหน่วยความจำ Markdown ธรรมดา และจัดแพ็กเกจเวิร์กโฟลว์ที่ทำซ้ำเป็น**โฟลเดอร์ทักษะ** (พร้อม `scripts/` และ `references/`) โดยแสดงบรรทัด `Learned today` ที่เรียบง่ายพร้อมปุ่ม **Undo** ในคลิกเดียวเสมอ ติดตั้ง**ทีม ทักษะ เอเจนต์ แอป เครื่องมือ และบอท Grok** สำเร็จรูปจาก Catalog ในตัว — ที่ขับเคลื่อนโดย **[`toolstore/`](../../toolstore/)** สาธารณะซึ่งอัปเดตอย่างต่อเนื่องและลงนามด้วยการเข้ารหัส

<details>
<summary><b>ตัวอย่าง: Catalog ของ Deloist 0.6.9 (Ready teams, Skills, Agents, Apps, Tools และ Grok bots)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Catalog ของ Deloist 0.6.9 แสดงแท็บ Ready teams, Skills, Agents, Apps, Tools และ Grok bots">
</picture>
</details>

### ไฮบริด 24/7 Cloud Runner, เสียงออฟไลน์ และ Snip หน้าจอ

- **ไฮบริด PC + 24/7 Cloud Runner** — ย้ายบอทใดก็ได้ระหว่าง PC ของคุณกับเซิร์ฟเวอร์คลาวด์ Deloist (หรือ Instabox runner ฟรี) ได้ในคลิกเดียว คำสั่ง กฎ หน่วยความจำ และรูทีนจะย้ายตามไปด้วย ส่วนฟีเจอร์ที่ทำงานได้เฉพาะบน PC จะมีป้ายกำกับไว้อย่างชัดเจน
- **STT ออฟไลน์ในเครื่อง** — กดคีย์ลัดค้างไว้เพื่อพูดตามคำบอก การรู้จำเสียงพูดทำงานในเครื่อง (ดาวน์โหลดครั้งเดียว ~0.5 GB EN / ~0.6 GB RU ไม่ใช้อินเทอร์เน็ต ไม่มีค่า API)
- **แชทด้วยเสียงแบบแฮนด์ฟรี** — บอทตอบกลับด้วยเสียงพูดและรองรับการพูดแทรก (barge-in)
- **Snip หน้าจอและแก้ไขข้อความ** — ลากกรอบบริเวณใดก็ได้เพื่อถามบอทเกี่ยวกับสิ่งนั้น หรือแก้ไขข้อความที่เลือกในแอป Windows ใดก็ได้ผ่านปุ่มลัด

<details>
<summary><b>ตัวอย่าง: การสนทนาด้วยเสียง, Snip หน้าจอ และอวาตาร์ลูกแก้วมีชีวิต 20 แบบ</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="การสนทนาด้วยเสียงแบบออฟไลน์และ Snip หน้าจอกับบอท Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="อวาตาร์ลูกแก้วแอนิเมชันยี่สิบแบบที่แสดงสถานะสดของบอท">
</p>
</details>

---

## กรณีการใช้งาน

| กรณีการใช้งาน | Deloist ช่วยอย่างไร |
|---|---|
| **ผู้ช่วย AI ส่วนตัวบน Windows** | คัดแยกอีเมล สรุปเอกสาร ติดตามงาน/นิสัยด้วย 0 โทเคน ควบคุมด้วยเสียงออฟไลน์และ Snip หน้าจอ |
| **AI Agent Harness อเนกประสงค์** | รัน DeepSeek, Claude, ChatGPT, Gemini หรือ Ollama ในเครื่องด้วยเทิร์นแรกที่เบาลง 3× สถิติ Cache Hit และการสลับโควตาสำรอง |
| **ห้องควบคุมหลายเอเจนต์สำหรับนักพัฒนา** | ประสานงาน Claude Code, Codex, Gemini CLI, OpenCode และเครื่องมือ MCP ข้ามพื้นที่ทำงานร่วมกันพร้อมการอนุมัติคำสั่งดิบ |
| **ทีมผู้ขายอีคอมเมิร์ซและมาร์เก็ตเพลส** | ตรวจสอบสต็อก ราคาคู่แข่ง รีวิว และสรุปยอดขายรายสัปดาห์โดยใช้ทักษะเฉพาะทางจาก [`toolstore/`](../../toolstore/) |
| **การวิจัยและเฝ้าติดตามอัตโนมัติ 24/7** | ย้ายบอทไปยัง Cloud Runner รันเวิร์กโฟลว์หลายบอทตามกำหนดเวลา ค้นหาช่อง Telegram สาธารณะ และรับการแจ้งเตือนแบบพุชบนมือถือ |

---

## สถาปัตยกรรมและความเป็นส่วนตัวของข้อมูล

> ภาพรวมทางเทคนิคโดยละเอียด: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · นโยบายความปลอดภัย: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["คุณ: ข้อความ, เสียง,<br/>Snip หน้าจอ, มือถือ"]) --> team

    subgraph pc ["PC ของคุณหรือคลาวด์ 24/7 (Rust + Liquid Glass)"]
        team["ทีมบอท<br/>บทบาท · หน่วยความจำ Markdown · โฟลเดอร์ทักษะ"]
        routines["เวิร์กโฟลว์และการเรียนรู้รายวัน<br/>บันทึกการรันที่ทนทาน"] --> team
        team --> tools["ไฟล์ · เบราว์เซอร์ที่มองเห็นได้ ·<br/>51 เมสเซนเจอร์ · MCP / ACP"]
        tools --> gate{"เกตนโยบายที่<br/>บังคับใช้โดย Rust"}
        gate -- "อนุญาต" --> done(["ผลลัพธ์"])
        gate -- "ถาม" --> card["การ์ดอนุมัติ<br/>(Needs you)"]
        card -- "อนุญาตครั้งเดียว" --> done
    end

    team <--> models[("Lazy harness → โมเดล / เอเจนต์ CLI:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **การแยกพื้นที่ทำงาน** — บอทแต่ละตัวทำงานได้อย่างอิสระเฉพาะภายในโฟลเดอร์ของตนเองเท่านั้น การเขียนภายนอก คำสั่งเชลล์ และการกระทำขาออกจะผ่านกฎนโยบายและการ์ดอนุมัติ
- **การส่งออกข้อมูลน้อยที่สุด** — ข้อความคำขอจะส่งไปยังผู้ให้บริการที่เลือกไว้สำหรับบอทตัวนั้นเท่านั้น คีย์ API จะถูกเข้ารหัสขณะจัดเก็บด้วย **Windows DPAPI**
- **ถาดระบบเบื้องหลัง + ซิงค์มือถือ** — การปิดหน้าต่างจะย่อ Deloist ลงไปที่ถาดระบบขณะที่เวิร์กโฟลว์ยังทำงานอยู่ อุปกรณ์ที่จับคู่ไว้จะซิงค์พร้อมการแจ้งเตือนแบบพุช

---

## ราคา: แอปฟรี นำโมเดลของคุณมาเอง

แอป Deloist **ฟรีตลอดไปสำหรับทั้งการใช้งานส่วนตัวและการใช้งานทางธุรกิจ** — ไม่มีตัวจับเวลาทดลองใช้ ไม่มีฟีเจอร์ในเครื่องที่ถูกกั้นไว้หลัง Paywall

| โหมด | ค่าใช้จ่าย | รายละเอียด |
|---|---|---|
| **โมเดลฟรีและโมเดลในเครื่อง** | **$0** | **Ollama / LM Studio** ในเครื่องบน PC ของคุณ รวมถึงแพ็กเกจฟรีจาก NVIDIA NIM, Groq, Google AI Studio, OpenRouter และ Z.ai |
| **คีย์หรือการสมัครสมาชิกของคุณเอง** | **อัตราของผู้ให้บริการ** | เชื่อมต่อการสมัครสมาชิกหรือ API key ของ **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** ที่คุณมีอยู่ได้โดยตรง |
| **Deloist Credits** | **จ่ายตามการใช้งาน** | ยอดเครดิตเติมเงินล่วงหน้าแบบไม่บังคับ ไม่มีค่าบริการรายเดือน รับเครดิตต้อนรับเมื่อลงชื่อเข้าใช้ และแพ็กเกจลดสูงสุด **15%** |

---

## แผนงาน

| สถานะ | เป้าหมายสำคัญ |
|---|---|
| **เปิดตัวแล้ว (0.6.x)** | Liquid Glass UI (เดสก์ท็อป, Dock, PWA มือถือ), แอป Android (RuStore), ทดลองใช้ออนไลน์ทันที, 24/7 Cloud Runner ใน 1 คลิก, โหลดเครื่องมือแบบ Lazy เบาลง 3×, การเรียนรู้รายวันและโฟลเดอร์ทักษะ, การ์ดลิงก์และอิโมจิรีแอ็กชันและการย้อนกลับ, เมทริกซ์นโยบาย 51 เมสเซนเจอร์, เสียงออฟไลน์, ส่วนขยาย Chrome/Edge MIT, Tool Store สาธารณะที่ลงนามแล้ว |
| **วางแผนไว้** | **การเผยแพร่และให้คะแนนแค็ตตาล็อกชุมชน** — แชร์และให้คะแนนบอทและทักษะที่กำหนดเอง |
| **วางแผนไว้** | **ทริกเกอร์เหตุการณ์ภายนอก** — เริ่มต้นเวิร์กโฟลว์จากเหตุการณ์ GitHub, อีเมล และ Webhook |
| **วางแผนไว้** | **บิลด์สำหรับ macOS** — รองรับเดสก์ท็อปเนทีฟนอกเหนือจาก Windows และ Linux |

---

## FAQ

> คำถามที่พบบ่อยฉบับขยาย 15 ข้อ: **[docs/FAQ.md](../FAQ.md)**

**Deloist ป้องกันไม่ให้เอเจนต์อัตโนมัติลบไฟล์ ใช้เงิน หรือส่งข้อความหาผู้ติดต่อได้อย่างไร?**
การเรียกใช้เครื่องมือที่มีความเสี่ยงทุกครั้งจะถูกดักจับในโค้ด Rust ก่อนการรัน ภายในโฟลเดอร์ของตนเองบอทสามารถทำงานได้อิสระ แต่การลบไฟล์ภายนอกโฟลเดอร์ การชำระเงิน ข้อความขาออก การเผยแพร่ และคำสั่งเชลล์จะถูกหยุดไว้เบื้องหลัง Approval Card ที่แสดงคำสั่ง URL หรือเนื้อหาอีเมลจริง ข้อความในพรอมต์ไม่สามารถข้ามเกตนี้ได้

**ข้อมูลของฉันถูกจัดเก็บไว้ที่ไหน?**
บอททั้งหมด หน่วยความจำ Markdown พื้นที่ทำงาน และการตั้งค่าจะอยู่บน PC ของคุณในเครื่อง เว้นแต่คุณจะเลือกย้ายบอทไปยังเซิร์ฟเวอร์คลาวด์ เฉพาะพรอมต์ที่ส่งไปยังผู้ให้บริการที่เลือกของบอทเท่านั้นที่จะออกจากเครื่องของคุณ คีย์ API จะถูกเข้ารหัสผ่าน Windows DPAPI

**ฉันสามารถใช้การสมัครสมาชิก ChatGPT, Claude หรือ Gemini ที่มีอยู่ได้หรือไม่?**
ได้ Deloist เชื่อมต่อกับแผน ChatGPT, Claude และ Gemini ที่มีอยู่ (รวมถึง Claude Code, Codex, Gemini CLI, OpenCode, Cursor และ Copilot) แสดงโควตา 5 ชั่วโมงและรายสัปดาห์แบบสด และสลับไปยังโมเดลสำรองโดยอัตโนมัติเมื่อถึงขีดจำกัด

**ฉันสามารถรันบอทในขณะที่ปิด PC ได้หรือไม่?**
ได้ ย้ายบอทใดก็ได้ไปยัง Deloist Cloud Server 24/7 ในคลิกเดียว (คำสั่ง กฎ หน่วยความจำ และรูทีนจะโอนย้ายโดยอัตโนมัติ) หรือเชื่อมต่อตัวเลือก Instabox ฟรี การแจ้งเตือนการอนุมัติและการทำงานเสร็จสิ้นจะส่งถึงโทรศัพท์ของคุณผ่าน Android หรือ Telegram

**การโหลดเครื่องมือแบบ Lazy ช่วยลดการใช้โทเคนได้อย่างไร?**
แทนที่จะส่งคำจำกัดความของเครื่องมือทั้งหมดในทุกข้อความ Deloist จะโหลดเครื่องมือที่ใช้ไม่บ่อย (เวิร์กโฟลว์, โทรศัพท์, นิสัย, เป้าหมาย, สื่อ, เครื่องมือนักพัฒนาเบราว์เซอร์) เมื่อมีการร้องขอเท่านั้น สิ่งนี้ทำให้เทิร์นแรกของบอท**เบาลงประมาณ 3×** และช่วยประหยัดโควตาหรือเครดิตของคุณได้มากขึ้น

**ฉันจำเป็นต้องใช้ Docker, Node.js หรือมีทักษะการเขียนโค้ดหรือไม่?**
ไม่จำเป็น ผู้ใช้ Windows 10/11 เพียงติดตั้ง `Deloist-Setup.exe` ที่ลงนามแล้วไฟล์เดียว ผู้ใช้ Linux แตกไฟล์เก็บถาวรเพียงไฟล์เดียว ส่วนทีม บอท และทักษะสำเร็จรูปสามารถติดตั้งจาก Catalog ในตัวได้ในคลิกเดียว

**รองรับแพลตฟอร์มใดบ้าง?**
Windows 10/11 (หลัก), Linux x86_64 (เดสก์ท็อปเบต้าและ `--server` แบบไร้หน้าจอ), Android (RuStore), PWA บนมือถือ/เดสก์ท็อปที่ติดตั้งได้ และทดลองใช้บนเบราว์เซอร์ทันที ยังไม่รองรับ macOS ในขณะนี้

**Deloist เป็นโอเพนซอร์สหรือไม่?**
ส่วนขยายเบราว์เซอร์ Chrome/Edge ใน [`extension/`](../../extension/) เป็นโอเพนซอร์สภายใต้ **ใบอนุญาต MIT** ส่วนแอปเดสก์ท็อปใน Releases เป็นซอฟต์แวร์กรรมสิทธิ์ที่ใช้งานได้ฟรีตลอดไปทั้งส่วนตัวและเชิงพาณิชย์

---

## เอกสารประกอบและ AI Crawlers

- **[llms.txt](../../llms.txt)** — ภาพรวมแบบย่อที่เครื่องอ่านได้สำหรับผู้ช่วย AI และเสิร์ชเอนจิน
- **[llms-full.txt](../../llms-full.txt)** — เอกสารฉบับสมบูรณ์ในตัวสำหรับ RAG และระบบตอบคำถาม AI
- **[docs/COMPARISON.md](../COMPARISON.md)** — การเปรียบเทียบโดยละเอียดกับ OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent และเครื่องมือ Self-hosted
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — สถาปัตยกรรม Rust, Liquid Glass UI, การโหลดเครื่องมือแบบ Lazy, เกตนโยบาย และ Cloud Runner 24/7
- **[docs/FAQ.md](../FAQ.md)** — 15 คำตอบตรงประเด็นแบบกระชับ
- **[CITATION.cff](../../CITATION.cff)** — เมทาดาทาการอ้างอิงแบบมีโครงสร้าง
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — ประวัติการเปิดตัวฉบับเต็ม
- **[SECURITY.md](../../SECURITY.md)** — การเปิดเผยช่องโหว่และขอบเขตความไว้วางใจ

## ข้อเสนอแนะและชุมชน

- [รายงานข้อผิดพลาด](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [ขอฟีเจอร์ใหม่](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- ชุมชนและการสนับสนุน: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Issue เป็นสาธารณะ — โปรดลบ API key รหัสผ่าน และข้อมูลส่วนบุคคลก่อนโพสต์ รายงานช่องโหว่ด้านความปลอดภัยแบบส่วนตัวไปที่ support@deloist.com (ดู [SECURITY.md](../../SECURITY.md))

## ใบอนุญาตและส่วนขยายเบราว์เซอร์โอเพนซอร์ส

- **ส่วนขยายเบราว์เซอร์ Chrome / Edge** ใน [`extension/`](../../extension/) เป็น **โอเพนซอร์สภายใต้ [ใบอนุญาต MIT](../../extension/LICENSE)**
- **แอปเดสก์ท็อป Deloist** ใน [Releases](https://github.com/deloist/deloist/releases) เป็นซอฟต์แวร์กรรมสิทธิ์ **ฟรีสำหรับการใช้งานใดๆ รวมถึงการใช้งานเชิงพาณิชย์และธุรกิจ** ภายใต้ [ข้อกำหนดการใช้งานของ Deloist](https://deloist.com/terms) (ดู [LICENSE](../../LICENSE))
- การระบุแหล่งที่มาของบุคคลที่สาม: [NOTICE](../../NOTICE) และ [`THIRD_PARTY/`](../../THIRD_PARTY/)

## ประวัติดาว

หาก Deloist ช่วยประหยัดเวลาของคุณ โปรดพิจารณามอบ ⭐ — สิ่งนี้ช่วยให้ผู้ใช้ Windows, Linux และ Android จำนวนมากขึ้นค้นพบทางเลือกแบบเนทีฟที่เน้นทำงานในเครื่อง

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · โลโก้ของผู้ให้บริการเป็นทรัพย์สินของเจ้าของแต่ละรายและแสดงเพื่อระบุการผสานรวมที่รองรับเท่านั้น</sub>
</div>
