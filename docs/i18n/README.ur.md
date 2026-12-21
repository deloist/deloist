<div align="center" dir="rtl">

<img src="../images/bots.webp" width="380" alt="Deloist AI بوٹس: چمکتی آنکھوں والے شیشے کے گولے جو مسکراتے، سوچتے، تلاش کرتے اور سوتے ہیں">

# Deloist

**لوکل فرسٹ AI ایجنٹ ٹیم اور یونیورسل AI ایجنٹ ہارنس — Liquid Glass UI کے ساتھ Rust میں تیار کردہ۔**<br>
**Windows 10/11، Linux (بیٹا)، Android اور 24/7 کلاؤڈ** کے لیے مقامی ایپس — **OpenClaw**، **Grok Bot**، **Claude Duet**، **OpenAI dots**، **Claude Cowork** اور **Muse** کا متبادل۔

**اپنے ماڈلز اور سبسکرپشنز** (ChatGPT، Claude، Gemini، DeepSeek، Ollama، Claude Code، Codex، MCP اور ACP) پر AI ایجنٹس کی ایک مستقل ٹیم چلائیں — **3 گنا ہلکی پہلی باری (first turns)**، **ایپ کے نافذ کردہ منظوری کارڈز**، **51 میسنجر قواعد**، **مخصوص براؤزر کنٹرول**، **روزانہ خودکار سیکھنے**، **آف لائن آواز**، اور **Obsidian سے مطابقت رکھنے والی Markdown میموری** کے ساتھ۔

[![تازہ ترین ریلیز](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![ڈاؤن لوڈز](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![پلیٹ فارمز](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#فوری-آغاز-windows-linux-android-اور-ویب)
[![Rust میں تیار کردہ](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#آرکیٹیکچر-اور-ڈیٹا-پرائیویسی)
[![مفت ایپ](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#قیمتیں-مفت-ایپ-اپنے-ماڈلز-خود-لائیں)
[![GitHub ستارے](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Windows کے لیے ڈاؤن لوڈ کریں](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 آن لائن آزمائیں (بغیر انسٹال)](https://my.deloist.com/cloud)** ·
**[Linux (بیٹا)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[ویب سائٹ](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[تبدیلیوں کا ریکارڈ](../../CHANGELOG.en.md) ·
[موازنہ](../COMPARISON.md) ·
[آرکیٹیکچر](../ARCHITECTURE.md) ·
[عمومی سوالات](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Deloist کیوں](#deloist-کیوں) · [موازنہ](#موازنہ) · [فوری آغاز](#فوری-آغاز-windows-linux-android-اور-ویب) · [اہم صلاحیتیں](#اہم-صلاحیتیں) · [استعمال کی مثالیں](#استعمال-کی-مثالیں) · [آرکیٹیکچر](#آرکیٹیکچر-اور-ڈیٹا-پرائیویسی) · [قیمتیں](#قیمتیں-مفت-ایپ-اپنے-ماڈلز-خود-لائیں) · [روڈ میپ](#روڈ-میپ) · [عمومی سوالات](#عمومی-سوالات)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Deloist 0.6.9 Liquid Glass ڈیسک ٹاپ ایپ: ملٹی ایجنٹ ٹیم سائیڈ بار، پھیلا ہوا ورک لاگ، ایموجی ری ایکشنز کے ساتھ Markdown جواب، اور صاف کمپوزر">
</picture>

<div dir="rtl">

## Deloist کیوں

زیادہ تر AI ایجنٹ ٹولز ایک برا سمجھوتہ مسلط کرتے ہیں: **بند کلاؤڈ بوٹس** آپ کو ایک وینڈر تک محدود کر دیتے ہیں اور آپ کا ڈیٹا اپنے سرورز پر رکھتے ہیں، جبکہ **سیلف ہوسٹڈ پلیٹ فارمز** Docker، Postgres، Node 24 اور نازک ٹرمینل سیٹ اپ کا مطالبہ کرتے ہیں۔

**Deloist** جدید **Liquid Glass UI** کے ساتھ ایک **واحد مقامی Rust ایپلیکیشن** ہے (Windows پر WebView2، Linux پر WebKitGTK، ہیڈلیس `--server`، موبائل PWA، اور Android ایپ) جو **آپ کے PC پر — یا کلاؤڈ میں 24/7 — ایک مستقل ملٹی ایجنٹ ٹیم** چلاتی ہے:

- **بنیادی ڈھانچے کا صفر بوجھ** — ایک دستخط شدہ `.exe` انسٹال کریں (کوئی Docker نہیں، کوئی Electron بوجھ نہیں، کوئی Postgres نہیں) یا بغیر کسی انسٹالیشن کے فوری براؤزر ٹرائل کھولیں۔
- **یونیورسل AI ایجنٹ ہارنس (3 گنا ہلکی پہلی باری)** — لیزی ٹول لوڈنگ ہر پرامپٹ کو بھاری کرنے کے بجائے نایاب ٹولز کو ضرورت پر لاتی ہے، اور لائیو پرامپٹ کیش اعدادوشمار طویل عمل کو تیز اور سستا رکھتے ہیں۔
- **ایک ٹیم میں کوئی بھی ماڈل اور کوڈنگ ایجنٹ** — ChatGPT، Claude، Gemini، DeepSeek، Grok، Ollama، LM Studio کے ساتھ **Claude Code، Codex، Gemini CLI، Cursor، OpenCode** کو **MCP** اور **ACP** کے ذریعے ملائیں، 5 گھنٹے اور ہفتہ وار کوٹے کی لائیو نگرانی اور خودکار فیل اوور کے ساتھ۔
- **ایپ کا نافذ کردہ ہیومن اِن دی لوپ تحفظ** — Rust رن ٹائم (نہ کہ پرامپٹ) حذف کرنے، ادائیگیوں، بیرونی پیغامات اور شیل کمانڈز کو عین اصل پیش نظارے کے ساتھ **منظوری کارڈز (Approval Cards)** کے پیچھے روکتا ہے۔
- **ہائبرڈ PC + 24/7 کلاؤڈ رنر** — نجی فائلیں اور آف لائن آواز مقامی رکھیں، یا کمپیوٹر بند ہونے پر کسی بھی بوٹ کو ایک کلک میں 24/7 کلاؤڈ سرور پر منتقل کریں۔
- **روزانہ خودکار سیکھنا اور Obsidian کے لیے تیار میموری** — بوٹس روزانہ کی گفتگو کا جائزہ لے کر سادہ `.md` میموری اپ ڈیٹ کرتے ہیں اور دوبارہ قابلِ استعمال اسکل فولڈرز (اسکرپٹس اور حوالہ جات سمیت) محفوظ کرتے ہیں، جن میں سے ہر ایک کے لیے ایک کلک **Undo** موجود ہے۔

---

## موازنہ

> فیچر بہ فیچر مکمل تفصیل: **[docs/COMPARISON.md](../COMPARISON.md)**

| صلاحیت | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw اور سیلف ہوسٹڈ پلیٹ فارمز** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **سیٹ اپ اور رن ٹائم** | **مقامی Rust + Liquid Glass** (`.exe`، Linux بیٹا، Android، PWA؛ Docker کے بغیر) | کلاؤڈ SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 اور آن لائن ٹرائل** | **فوری ویب ٹرائل + 1-کلک 24/7 کلاؤڈ رنر** | کلاؤڈ SaaS | خود منظم VPS / کنٹینر |
| **ماڈلز اور ذاتی منصوبے (BYO)** | **30+ فراہم کنندگان، Ollama/LM Studio، ذاتی ChatGPT/Claude/Gemini پلانز + فیل اوور** | 1 وینڈر تک محدود | ملٹی ماڈل / CLI ایجنٹس |
| **ہارنس کی کارکردگی** | **لیزی ٹول لوڈنگ (3 گنا ہلکی پہلی باری)** + کیش ہٹ اعدادوشمار | وینڈر کے زیرِ انتظام | اکثر ہر باری میں مکمل اسکیمے بھیجتا ہے |
| **کوڈنگ ایجنٹس (ACP / MCP)** | **بلٹ ان** (Claude Code، Codex، Gemini CLI، OpenCode، Cursor، Copilot، MCP) | محدود / صرف وینڈر | پروجیکٹ کے مطابق مختلف |
| **منظوری کارڈز (HITL)** | **Rust کا نافذ کردہ گیٹ** (عین کمانڈ/URL/ای میل؛ نائٹ روٹینز صرف قواعد کے تحت) | بنیادی یا غیر موجود | مختلف (اکثر کنٹینر میں غیر محدود) |
| **میسنجر حفاظتی حدود** | **51 میسنجرز × فی عمل 6 قواعد** (`Never / Ask / Allow`) | محدود | چند چینلز، موٹی اجازتیں |
| **مخصوص براؤزر** | **مرئی Chrome/Obscura/Moli + Take Control + MIT ایکسٹینشن** | کلاؤڈ براؤزر | کنٹینر / VNC براؤزر |
| **آف لائن آواز اور اسکرین سنپ** | **مقامی آف لائن STT**، ہینڈز فری TTS + مداخلت، اسکرین سنپ | صرف کلاؤڈ | زیادہ تر صرف متن |
| **میموری اور سیکھنا** | **سادہ Markdown (Obsidian) + روزانہ خودکار سیکھنا اور اسکل فولڈرز** | مبہم کلاؤڈ میموری | DB یا ملی جلی فائلیں |
| **قیمت** | **مفت ایپ** (ذاتی و کاروباری) + BYOM یا استعمال کے مطابق ادائیگی **Credits** | ادا شدہ وینڈر سبسکرپشن | مفت OSS / ادا شدہ ہوسٹنگ |

---

## فوری آغاز (Windows، Linux، Android اور ویب)

### Windows 10 / 11 (تجویز کردہ)
1. دستخط شدہ انسٹالر ڈاؤن لوڈ کریں: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 Windows 11 کے ساتھ پہلے سے آتا ہے)۔
2. کوئی بھی ماڈل جوڑیں: **مفت درجے** (NVIDIA، Groq، Google AI Studio، OpenRouter، Z.ai)، **مقامی Ollama / LM Studio**، **آپ کی اپنی ChatGPT / Claude / Gemini سبسکرپشن یا API کلید**، یا پری پیڈ **Deloist Credits**۔
3. **کیٹلاگ (Catalog)** سے ایک کلک میں تیار شدہ ٹیم، بوٹ یا اسکل انسٹال کریں اور متن یا آواز کے ذریعے اپنا پہلا کام دیں۔

### آن لائن آزمائیں (بغیر انسٹال)
- براہِ راست اپنے براؤزر میں Liquid Glass ورک اسپیس شروع کریں: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (روسی: [my.deloist.ru/cloud](https://my.deloist.ru/cloud))۔

### Linux (بیٹا) اور Android
- **Linux ڈیسک ٹاپ** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux ہیڈلیس سرور** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **چیک سمز:** ہر ریلیز کے ساتھ `SHA256SUMS-linux.txt` میں شائع کیے جاتے ہیں۔
- **Android اور PWA:** RuStore کے ذریعے Android ایپ انسٹال کریں، یا لائیو پش الرٹس کے لیے iPhone، Android اور ڈیسک ٹاپ پر Deloist کو PWA کے طور پر انسٹال کریں۔

اپ ڈیٹس ڈیجیٹل طور پر دستخط شدہ ہوتی ہیں اور ایپ کے اندر ایک کلک میں انسٹال ہو جاتی ہیں۔

---

## اہم صلاحیتیں

### ہر جگہ Liquid Glass UI (ڈیسک ٹاپ، بوٹ ڈاک اور موبائل)

پوری ایپ React 19 اور Tailwind v4 سے بنایا گیا ایک متحد **Liquid Glass** انٹرفیس استعمال کرتی ہے — پُرسکون روزمرہ کام کے لیے **سادہ منظر (Simple view)**، ماہر صارفین کے لیے **مکمل منظر (Full view)**، ڈارک اور لائٹ تھیمز، انگریزی اور روسی UI، 20 زندہ شیشے کے گولوں والے اوتارز پر مشتمل کنارے کا **ڈیسک ٹاپ بوٹ ڈاک**، اور قابلِ تنصیب **موبائل PWA / Android ایپ** جو کسی بوٹ کو منظوری درکار ہونے یا کام مکمل ہونے پر آپ کو مطلع کرتی ہے۔

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Deloist 0.6.9 Liquid Glass موبائل PWA ویو پورٹ اور اس کے ساتھ منظوری کے انتظار کے بیج والا فلوٹنگ ڈیسک ٹاپ بوٹ ڈاک">
</picture>

### ملٹی ایجنٹ ٹیم، بھرپور چیٹ اور Markdown ورک اسپیسز

مشترکہ میموری اور `@`-مینشن ہینڈ آف کے ساتھ ماہر بوٹس (سیلز، ایڈیٹر، ریسرچر، اسسٹنٹ، کوڈر) کو ٹیموں میں منظم کریں۔ **0.6.9** سے چیٹس میں **لنک پری ویو کارڈز**، **YouTube کورز**، **ان لائن ویڈیو پلے بیک**، **ایموجی ری ایکشنز** (`👍`/`👎` اگلی باری میں فیڈ بیک کے طور پر شامل ہوتے ہیں)، **گفتگو ریوائنڈ** (فائلیں اور میموری محفوظ رہتی ہیں)، **قابلِ ترمیم قطار بند پیغامات** (اوپر والا تیر تازہ ترین پیغام کو کمپوزر میں واپس لاتا ہے)، اور کثیر مرحلہ کام سے پہلے ایک سطری نیت کا نوٹ شامل ہے۔

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="ملٹی ایجنٹ ہینڈ آف: اینالسٹ ایک ہی تھریڈ کے اندر اسٹور اسسٹنٹ کو کام منتقل کرتا ہے">
</picture>

<details>
<summary><b>پیش نظارہ: بلٹ ان Markdown فائل ویوئر اور Obsidian کے لیے تیار ورک اسپیس</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Deloist 0.6.9 Markdown فائل پیش نظارہ Preview/Source ٹوگل، کاپی، VS Code میں کھولیں اور ڈاؤن لوڈ کے ساتھ">
</picture>
</details>

### یونیورسل AI ایجنٹ ہارنس (30+ ماڈلز، سبسکرپشنز، MCP اور ACP)

ہر بوٹ کو مختلف ماڈل تفویض کریں — نگرانی کے لیے تیز ماڈلز، استدلال کے لیے فرنٹیئر ماڈلز، اور نجی فائلوں کے لیے مقامی ماڈلز۔ لیزی ٹول لوڈنگ صرف درخواست پر نایاب ٹولز کھول کر پہلی باری کا بوجھ تقریباً **3 گنا** کم کرتی ہے، اور لائیو کوٹہ میٹرز ChatGPT، Claude اور Gemini پلانز کی **5 گھنٹے اور ہفتہ وار حدود** کی نگرانی کرتے ہوئے بیک اپ ماڈل پر خودکار فیل اوور فراہم کرتے ہیں۔

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="ملٹی ماڈل ایجنٹ نیٹ ورک جو OpenAI، Anthropic، Google، DeepSeek، Ollama اور کوڈنگ ایجنٹس کو سپورٹ کرتا ہے">
</picture>

| زمرہ | معاونت یافتہ فراہم کنندگان اور ایجنٹس |
|---|---|
| **کلاؤڈ LLMs** | ChatGPT (OpenAI)، Claude (Anthropic)، Gemini (Google)، Grok (xAI)، DeepSeek، Mistral، Qwen، Kimi، YandexGPT، GigaChat، Z.ai، Perplexity، Cohere |
| **تیز APIs اور راؤٹرز** | OpenRouter، Groq، Cerebras، NVIDIA NIM، Together، Fireworks، Hugging Face |
| **مقامی انفرنس** | Ollama، LM Studio، کوئی بھی OpenAI سے مطابقت رکھنے والا اینڈ پوائنٹ |
| **کوڈنگ ایجنٹس (ACP / CLI)** | Claude Code، Codex، Gemini CLI، OpenCode، Cursor، GitHub Copilot، Cline، Kilo Code، Goose، Amp، Qoder |
| **ٹول پروٹوکولز** | MCP (Model Context Protocol)، ACP (Agent Client Protocol) |

<details>
<summary><b>پیش نظارہ: لائیو سبسکرپشن کوٹہ ٹریکر اور خودکار فال بیک</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="ChatGPT، Claude اور Gemini سبسکرپشنز کے لیے لائیو 5 گھنٹے اور ہفتہ وار کوٹہ ٹریکنگ">
</picture>
</details>

### ایپ کے نافذ کردہ منظوری کارڈز (`Needs you` ان باکس)

کوئی بوٹ کبھی بھی اپنے ورک اسپیس سے باہر کی فائلیں خاموشی سے حذف نہیں کرتا، پیسے خرچ نہیں کرتا، پوسٹس شائع نہیں کرتا یا لوگوں کو ای میل نہیں بھیجتا۔ خطرناک ٹول کالز Rust کوڈ کے اندر رکتی ہیں اور عین خام کمانڈ، URL، وصول کنندگان یا ای میل کا متن دکھاتے ہوئے ایک **منظوری کارڈ (Approval Card)** پیش کرتی ہیں — پرامپٹ انجیکشن اس گیٹ کو پار نہیں کر سکتا۔ زیرِ التواء کارڈز **Needs you** ان باکس میں ظاہر ہوتے ہیں اور ری اسٹارٹ کے بعد بھی برقرار رہتے ہیں۔

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Deloist 0.6.9 Liquid Glass منظوری کارڈ جو ہائی رسک اشارے، Decline اور Allow once بٹنوں کے ساتھ ای میل بھیجنے کی اجازت مانگ رہا ہے">
</picture>

### 51 میسنجرز کے قواعد اور مخصوص بوٹ براؤزر

بوٹس **51 میسنجرز** (Telegram، WhatsApp، VK، MAX اور مزید 47) کے ساتھ 6 آزاد اجازتوں (`read`، `join groups`، `post in groups`، `DM people`، `send files`، `delete messages`) کے تحت تعامل کرتے ہیں جنہیں `Never`، `Ask` یا `Allow` پر سیٹ کیا جا سکتا ہے۔ **بغیر براؤزر کے کلیدی الفاظ سے عوامی Telegram چینلز تلاش کریں**۔ ویب سائٹس کے لیے بوٹ کے مرئی براؤزر کے طور پر **Chrome، Obscura یا Moli** منتخب کریں جس میں ایک کلک **Take Control** شامل ہے — بینکنگ اور سرکاری ڈومینز بطورِ طے شدہ سختی سے بلاک رہتے ہیں۔ اختیاری اوپن سورس [MIT Chrome/Edge ایکسٹینشن](../../extension/) آپ کے اپنے براؤزر تک الاؤ لسٹ کے مطابق رسائی دیتی ہے۔

<details>
<summary><b>پیش نظارہ: فی میسنجر پالیسی میٹرکس</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Telegram اور 51 میسنجرز کے لیے فی عمل سیکیورٹی قواعد">
</picture>
</details>

<details>
<summary><b>پیش نظارہ: Take Control کے ساتھ مخصوص بوٹ براؤزر</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="لائیو Take control بٹن کے ساتھ بوٹ براؤزر ونڈو">
</picture>
</details>

### پائیدار ورک فلو، بصری کینوس، کام اور عادات

بار بار ہونے والے کام ایک بار بیان کریں اور شیڈول کے مطابق یا بصری کینوس کے ذریعے ملٹی بوٹ زنجیریں (`Trigger → Bot → Bot → Approval → Output`) چلائیں۔ پائیدار رن لاگز ری اسٹارٹ اور ریٹ لیمٹ کے وقفوں کے بعد بھی بیرونی ضمنی اثرات کو اندھا دھند دہرائے بغیر محفوظ رہتے ہیں۔ بلٹ ان **کام، یاددہانیاں اور عادات** سادہ یاددہانیوں کو مقامی طور پر **صفر ٹوکن لاگت** پر پارس کرتے ہیں۔

<details>
<summary><b>پیش نظارہ: Deloist 0.6.9 ورک فلو اسکرین اور پھیلنے والی بوٹ چین</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Deloist 0.6.9 ورک فلو اسکرین جو ٹریگر، بوٹس، منظوری اور آؤٹ پٹ کے ساتھ شیڈول شدہ ملٹی بوٹ چین دکھا رہی ہے">
</picture>
</details>

### روزانہ خودکار سیکھنا، کیٹلاگ اور اوپن ٹول اسٹور

دن میں ایک بار بوٹس اپنی گفتگو کا جائزہ لے کر اصلاحات کو سادہ Markdown میموری میں بدلتے ہیں اور دہرائے جانے والے ورک فلو کو **اسکل فولڈرز** (بشمول `scripts/` اور `references/`) میں محفوظ کرتے ہیں، اور ہمیشہ ایک کلک **Undo** کے ساتھ ایک پرسکون `Learned today` سطر دکھاتے ہیں۔ بلٹ ان کیٹلاگ سے تیار شدہ **ٹیمیں، اسکلز، ایجنٹس، ایپس، ٹولز اور Grok بوٹس** انسٹال کریں — جو مسلسل اپ ڈیٹ ہونے والے اور کرپٹوگرافک طور پر دستخط شدہ عوامی **[`toolstore/`](../../toolstore/)** سے چلتا ہے۔

<details>
<summary><b>پیش نظارہ: Deloist 0.6.9 کیٹلاگ (تیار ٹیمیں، اسکلز، ایجنٹس، ایپس، ٹولز اور Grok بوٹس)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Deloist 0.6.9 کیٹلاگ جو Ready teams، Skills، Agents، Apps، Tools اور Grok bots ٹیبز دکھا رہا ہے">
</picture>
</details>

### ہائبرڈ 24/7 کلاؤڈ رنر، آف لائن آواز اور اسکرین سنپ

- **ہائبرڈ PC + 24/7 کلاؤڈ رنر** — کسی بھی بوٹ کو ایک کلک میں اپنے PC اور Deloist کلاؤڈ سرور (یا مفت Instabox رنر) کے درمیان منتقل کریں؛ ہدایات، قواعد، میموری اور روٹینز اس کے ساتھ منتقل ہو جاتی ہیں جبکہ صرف PC کے لیے مخصوص فیچرز واضح طور پر لیبل کیے جاتے ہیں۔
- **آف لائن مقامی STT** — املا کے لیے ہاٹ کی دبائے رکھیں؛ اسپیچ ریکگنیشن مقامی طور پر چلتی ہے (~0.5 GB EN / ~0.6 GB RU یکبارگی ڈاؤن لوڈ، صفر انٹرنیٹ، صفر API فیس)۔
- **ہینڈز فری وائس چیٹ** — بوٹس بلند آواز میں جواب دیتے ہیں اور درمیان میں بات کاٹنے (barge-in) کی سہولت دیتے ہیں۔
- **اسکرین سنپ اور ٹیکسٹ فکس** — کسی بوٹ سے پوچھنے کے لیے اسکرین کا کوئی بھی حصہ گھیر کر نشان زد کریں، یا شارٹ کٹ کے ذریعے کسی بھی Windows ایپ میں منتخب متن درست کریں۔

<details>
<summary><b>پیش نظارہ: وائس گفتگو، اسکرین سنپ اور 20 زندہ شیشے کے گولوں والے اوتارز</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Deloist بوٹ کے ساتھ آف لائن وائس گفتگو اور اسکرین سنپ">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="لائیو بوٹ اسٹیٹس دکھانے والے بیس اینیمیٹڈ شیشے کے گولے والے اوتارز">
</p>
</details>

---

## استعمال کی مثالیں

| استعمال کی صورت | Deloist کس طرح مدد کرتا ہے |
|---|---|
| **Windows پر ذاتی AI اسسٹنٹ** | ای میل چھانٹنا، دستاویزات کا خلاصہ، صفر ٹوکنز پر کام/عادات ٹریک کرنا، آف لائن آواز اور اسکرین سنپ سے کنٹرول |
| **یونیورسل AI ایجنٹ ہارنس** | DeepSeek، Claude، ChatGPT، Gemini یا مقامی Ollama کو 3 گنا ہلکی پہلی باری، کیش ہٹ اعدادوشمار اور کوٹہ فیل اوور کے ساتھ چلانا |
| **ڈویلپر ملٹی ایجنٹ کاک پٹ** | خام کمانڈ کی منظوریوں کے ساتھ مشترکہ ورک اسپیسز میں Claude Code، Codex، Gemini CLI، OpenCode اور MCP ٹولز کو مربوط کرنا |
| **ای کامرس اور مارکیٹ پلیس سیلر ٹیم** | مخصوص [`toolstore/`](../../toolstore/) اسکلز کے ذریعے اسٹاک، حریف کی قیمتوں، ریویوز اور ہفتہ وار فروخت کے خلاصوں کی نگرانی |
| **24/7 خودکار تحقیق اور نگرانی** | بوٹس کو کلاؤڈ رنر پر منتقل کرنا، شیڈول شدہ ملٹی بوٹ ورک فلو چلانا، عوامی Telegram چینلز تلاش کرنا، موبائل پش الرٹس حاصل کرنا |

---

## آرکیٹیکچر اور ڈیٹا پرائیویسی

> تفصیلی تکنیکی جائزہ: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · سیکیورٹی پالیسی: **[SECURITY.md](../../SECURITY.md)**

</div>

<div dir="ltr">

```mermaid
flowchart LR
    you(["آپ: متن، آواز،<br/>اسکرین سنپ، موبائل"]) --> team

    subgraph pc ["آپ کا PC یا 24/7 کلاؤڈ (Rust + Liquid Glass)"]
        team["بوٹس کی ٹیم<br/>کردار · Markdown میموری · اسکل فولڈرز"]
        routines["ورک فلو اور روزانہ خودکار سیکھنا<br/>پائیدار رن لاگ"] --> team
        team --> tools["فائلیں · مرئی براؤزر ·<br/>51 میسنجرز · MCP / ACP"]
        tools --> gate{"Rust کا نافذ کردہ<br/>پالیسی گیٹ"}
        gate -- "اجازت ہے" --> done(["نتیجہ"])
        gate -- "پوچھیں" --> card["منظوری کارڈ<br/>(Needs you)"]
        card -- "ایک بار اجازت دیں" --> done
    end

    team <--> models[("لیزی ہارنس ← ماڈل / CLI ایجنٹ:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

</div>

<div dir="rtl">

- **ورک اسپیس تنہائی (Isolation)** — ہر بوٹ صرف اپنے فولڈر کے اندر آزادانہ کام کرتا ہے؛ بیرونی تحریر، شیل کمانڈز اور آؤٹ باؤنڈ کارروائیاں پالیسی قواعد اور منظوری کارڈز سے گزرتی ہیں۔
- **کم سے کم ڈیٹا کا اخراج** — درخواست کا متن صرف اس بوٹ کے لیے منتخب کردہ فراہم کنندہ کے پاس جاتا ہے۔ API کلیدیں **Windows DPAPI** کا استعمال کرتے ہوئے محفوظ حالت میں انکرپٹ کی جاتی ہیں۔
- **بیک گراؤنڈ ٹرے + موبائل سنک** — ونڈو بند کرنے پر Deloist سسٹم ٹرے میں سمٹ جاتا ہے جبکہ ورک فلو چلتے رہتے ہیں؛ جوڑے گئے آلات پش الرٹس کے ساتھ ہم آہنگ رہتے ہیں۔

---

## قیمتیں: مفت ایپ، اپنے ماڈلز خود لائیں

Deloist ایپ **ذاتی اور کاروباری دونوں استعمال کے لیے ہمیشہ مفت ہے** — کوئی ٹرائل ٹائمر نہیں، کوئی مقفل مقامی فیچر نہیں۔

| موڈ | لاگت | تفصیلات |
|---|---|---|
| **مفت اور مقامی ماڈلز** | **$0** | آپ کے PC پر مقامی **Ollama / LM Studio**، نیز NVIDIA NIM، Groq، Google AI Studio، OpenRouter اور Z.ai کے مفت درجے |
| **آپ کی اپنی کلید یا سبسکرپشن** | **فراہم کنندہ کے نرخ** | اپنی موجودہ **ChatGPT، Claude، Gemini، DeepSeek، Grok، GigaChat** سبسکرپشن یا API کلید براہِ راست جوڑیں |
| **Deloist Credits** | **استعمال کے مطابق ادائیگی** | ماہانہ فیس کے بغیر اختیاری پری پیڈ کریڈٹ بیلنس، سائن ان پر خوش آمدید کریڈٹس، اور **15%** تک رعایت والے پیکجز |

---

## روڈ میپ

| حیثیت | سنگِ میل |
|---|---|
| **جاری کردہ (0.6.x)** | Liquid Glass UI (ڈیسک ٹاپ، ڈاک، موبائل PWA)، Android ایپ (RuStore)، فوری آن لائن ٹرائل، 1-کلک 24/7 کلاؤڈ رنر، 3 گنا ہلکی لیزی ٹول لوڈنگ، روزانہ خودکار سیکھنا اور اسکل فولڈرز، لنک کارڈز اور ایموجی ری ایکشنز اور ریوائنڈ، 51-میسنجر پالیسی میٹرکس، آف لائن آواز، MIT Chrome/Edge ایکسٹینشن، دستخط شدہ عوامی Tool Store |
| **منصوبہ بند** | **کمیونٹی کیٹلاگ پبلشنگ اور ریٹنگز** — حسبِ ضرورت بوٹس اور اسکلز شیئر اور ریٹ کریں |
| **منصوبہ بند** | **بیرونی ایونٹ ٹریگرز** — GitHub، ای میل اور ویب ہک ایونٹس سے ورک فلو شروع کریں |
| **منصوبہ بند** | **macOS بلڈ** — Windows اور Linux کے علاوہ مقامی ڈیسک ٹاپ سپورٹ |

---

## عمومی سوالات

> 15 سوالات پر مشتمل تفصیلی FAQ: **[docs/FAQ.md](../FAQ.md)**

**Deloist خود مختار ایجنٹس کو فائلیں حذف کرنے، پیسے خرچ کرنے یا رابطوں کو پیغام بھیجنے سے کیسے روکتا ہے؟**
ہر خطرناک ٹول کال کو عمل درآمد سے پہلے Rust کوڈ میں روک لیا جاتا ہے۔ اپنے فولڈر کے اندر بوٹ آزادانہ کام کرتا ہے؛ اس سے باہر حذف کرنے، ادائیگیوں، بیرونی پیغامات، اشاعت اور شیل کمانڈز منظوری کارڈ کے پیچھے رک جاتی ہیں جو عین کمانڈ، URL یا ای میل کا متن دکھاتا ہے۔ پرامپٹ کے الفاظ اس گیٹ کو بائی پاس نہیں کر سکتے۔

**میرا ڈیٹا کہاں محفوظ ہوتا ہے؟**
تمام بوٹس، Markdown میموری، ورک اسپیسز اور ترتیبات مقامی طور پر آپ کے PC پر رہتی ہیں جب تک کہ آپ کسی بوٹ کو کلاؤڈ سرور پر منتقل کرنے کا انتخاب نہ کریں۔ صرف بوٹ کے منتخب کردہ فراہم کنندہ کو بھیجا جانے والا پرامپٹ آپ کی مشین سے باہر جاتا ہے۔ API کلیدیں Windows DPAPI کے ذریعے انکرپٹ ہوتی ہیں۔

**کیا میں اپنی موجودہ ChatGPT، Claude یا Gemini سبسکرپشن استعمال کر سکتا ہوں؟**
جی ہاں۔ Deloist موجودہ ChatGPT، Claude اور Gemini پلانز (نیز Claude Code، Codex، Gemini CLI، OpenCode، Cursor اور Copilot) سے جڑتا ہے، لائیو 5 گھنٹے اور ہفتہ وار کوٹہ دکھاتا ہے، اور حد پوری ہونے پر خودکار طور پر بیک اپ ماڈل پر منتقل ہو جاتا ہے۔

**کیا میں اپنا PC بند ہونے پر بھی بوٹس چلا سکتا ہوں؟**
جی ہاں۔ کسی بھی بوٹ کو ایک کلک میں 24/7 Deloist کلاؤڈ سرور پر منتقل کریں (ہدایات، قواعد، میموری اور روٹینز خودکار طور پر منتقل ہو جاتی ہیں) یا مفت Instabox آپشن جوڑیں۔ منظوری اور تکمیل کے الرٹس Android یا Telegram کے ذریعے آپ کے فون پر پہنچتے ہیں۔

**لیزی ٹول لوڈنگ ٹوکن کا استعمال کیسے کم کرتی ہے؟**
ہر پیغام کے ساتھ ہر ٹول کی تعریف بھیجنے کے بجائے، Deloist نایاب ٹولز (ورک فلو، فون، عادات، اہداف، میڈیا، براؤزر ڈیو ٹولز) صرف درخواست پر لوڈ کرتا ہے۔ اس سے بوٹ کی پہلی باری تقریباً **3 گنا ہلکی** ہو جاتی ہے اور آپ کے کوٹے یا کریڈٹس کی زیادہ بچت ہوتی ہے۔

**کیا مجھے Docker، Node.js یا کوڈنگ کی مہارت درکار ہے؟**
نہیں۔ Windows 10/11 صارفین ایک دستخط شدہ `Deloist-Setup.exe` انسٹال کرتے ہیں؛ Linux صارفین ایک آرکائیو نکالتے ہیں۔ تیار ٹیمیں، بوٹس اور اسکلز بلٹ ان کیٹلاگ سے ایک کلک میں انسٹال ہو جاتے ہیں۔

**کون سے پلیٹ فارمز سپورٹ کیے جاتے ہیں؟**
Windows 10/11 (بنیادی)، Linux x86_64 (بیٹا ڈیسک ٹاپ اور ہیڈلیس `--server`)، Android (RuStore)، قابلِ تنصیب موبائل/ڈیسک ٹاپ PWA، اور فوری براؤزر ٹرائل۔ macOS ابھی سپورٹڈ نہیں ہے۔

**کیا Deloist اوپن سورس ہے؟**
[`extension/`](../../extension/) میں موجود Chrome/Edge براؤزر ایکسٹینشن **MIT License** کے تحت اوپن سورس ہے۔ Releases میں موجود ڈیسک ٹاپ ایپ ملکیتی سافٹ ویئر ہے، جو ذاتی اور تجارتی دونوں استعمال کے لیے ہمیشہ مفت ہے۔

---

## دستاویزات اور AI کرالرز

- **[llms.txt](../../llms.txt)** — AI اسسٹنٹس اور سرچ انجنز کے لیے مختصر مشین ریڈایبل جائزہ
- **[llms-full.txt](../../llms-full.txt)** — RAG اور AI آنسر انجنز کے لیے مکمل خود مختار ڈوزیئر
- **[docs/COMPARISON.md](../COMPARISON.md)** — OpenClaw، Grok Bot، Claude Duet، OpenAI dots، Claude Cowork، Hermes Agent اور سیلف ہوسٹڈ ٹولز کے ساتھ تفصیلی موازنہ
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — Rust آرکیٹیکچر، Liquid Glass UI، لیزی ٹول لوڈنگ، پالیسی گیٹ اور 24/7 کلاؤڈ رنر
- **[docs/FAQ.md](../FAQ.md)** — 15 مختصر اور براہِ راست جوابات
- **[CITATION.cff](../../CITATION.cff)** — منظم حوالہ جاتی میٹا ڈیٹا
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — ریلیزز کی مکمل تاریخ
- **[SECURITY.md](../../SECURITY.md)** — کمزوریوں کا افشا اور اعتماد کی حدود

## رائے اور کمیونٹی

- [بگ کی اطلاع دیں](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [فیچر کی درخواست کریں](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub مباحث](https://github.com/deloist/deloist/discussions)
- کمیونٹی اور سپورٹ: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> ایشوز عوامی ہوتے ہیں — پوسٹ کرنے سے پہلے API کلیدیں، پاس ورڈز اور ذاتی ڈیٹا ہٹا دیں۔ سیکیورٹی کمزوریوں کی اطلاع نجی طور پر support@deloist.com پر دیں (دیکھیں [SECURITY.md](../../SECURITY.md))۔

## لائسنس اور اوپن سورس براؤزر ایکسٹینشن

- [`extension/`](../../extension/) میں موجود **Chrome / Edge براؤزر ایکسٹینشن** **[MIT License](../../extension/LICENSE) کے تحت اوپن سورس ہے**۔
- [Releases](https://github.com/deloist/deloist/releases) میں موجود **Deloist ڈیسک ٹاپ ایپ** ملکیتی سافٹ ویئر ہے، جو [Deloist کی شرائطِ استعمال](https://deloist.com/terms) کے تحت **تجارتی اور کاروباری استعمال سمیت ہر قسم کے استعمال کے لیے مفت ہے** (دیکھیں [LICENSE](../../LICENSE))۔
- تیسرے فریق کے انتسابات: [NOTICE](../../NOTICE) اور [`THIRD_PARTY/`](../../THIRD_PARTY/)۔

## ستاروں کی تاریخ

اگر Deloist آپ کا وقت بچاتا ہے تو اسے ⭐ دینے پر غور کریں — اس سے Windows، Linux اور Android کے مزید صارفین کو ایک مقامی، لوکل فرسٹ متبادل دریافت کرنے میں مدد ملتی ہے۔

[![اسٹار ہسٹری چارٹ](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

</div>

<div align="center" dir="rtl">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · فراہم کنندگان کے لوگو ان کے متعلقہ مالکان کی ملکیت ہیں اور صرف معاونت یافتہ انضمامات کی شناخت کے لیے دکھائے گئے ہیں</sub>
</div>
