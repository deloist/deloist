<div align="center" dir="rtl">

<img src="../images/bots.webp" width="380" alt="ربات‌های هوش مصنوعی Deloist: گوی‌های شیشه‌ای با چشم‌های درخشان که لبخند می‌زنند، فکر می‌کنند، جستجو می‌کنند و می‌خوابند">

# Deloist

**تیم عامل‌های هوش مصنوعی محلی‌محور (Local-first) و چارچوب جامع عامل‌های هوش مصنوعی — ساخته‌شده با Rust و رابط کاربری Liquid Glass.**<br>
اپلیکیشن‌های بومی برای **Windows 10/11، Linux (بتا)، Android و ابر ۲۴/۷** — جایگزینی برای **OpenClaw**، **Grok Bot**، **Claude Duet**، **OpenAI dots**، **Claude Cowork** و **Muse**.

تیمی پایدار از عامل‌های هوش مصنوعی را با **مدل‌ها و اشتراک‌های خودتان** (ChatGPT، Claude، Gemini، DeepSeek، Ollama، Claude Code، Codex، MCP و ACP) اجرا کنید — با **نوبت اول ۳ برابر سبک‌تر**، **کارت‌های تایید اعمال‌شده توسط اپلیکیشن**، **۵۱ قانون پیام‌رسان**، **کنترل اختصاصی مرورگر**، **خودآموزی روزانه**، **صدای آفلاین** و **حافظه Markdown سازگار با Obsidian**.

[![آخرین انتشار](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![دانلودها](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![پلتفرم‌ها](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#شروع-سریع-windows-linux-android-و-وب)
[![ساخته‌شده با Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#معماری-و-حریم-خصوصی-داده‌ها)
[![اپلیکیشن رایگان](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#قیمت‌گذاری-اپلیکیشن-رایگان-مدل‌های-خودتان-را-بیاورید)
[![ستاره‌های GitHub](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ دانلود برای Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 امتحان آنلاین (بدون نصب)](https://my.deloist.com/cloud)** ·
**[Linux (بتا)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[وب‌سایت](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[تاریخچه تغییرات](../../CHANGELOG.en.md) ·
[مقایسه](../COMPARISON.md) ·
[معماری](../ARCHITECTURE.md) ·
[سوالات متداول](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[چرا Deloist](#چرا-deloist) · [مقایسه](#مقایسه) · [شروع سریع](#شروع-سریع-windows-linux-android-و-وب) · [قابلیت‌های کلیدی](#قابلیت‌های-کلیدی) · [موارد استفاده](#موارد-استفاده) · [معماری](#معماری-و-حریم-خصوصی-داده‌ها) · [قیمت‌گذاری](#قیمت‌گذاری-اپلیکیشن-رایگان-مدل‌های-خودتان-را-بیاورید) · [نقشه راه](#نقشه-راه) · [سوالات متداول](#سوالات-متداول)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="اپلیکیشن دسکتاپ Deloist 0.6.9 با رابط Liquid Glass: نوار کناری تیم چندعاملی، گزارش کار بازشده، پاسخ Markdown همراه با واکنش‌های ایموجی و کادر نوشتن تمیز">
</picture>

<div dir="rtl">

## چرا Deloist

بیشتر ابزارهای عامل هوش مصنوعی یک معامله بد را تحمیل می‌کنند: **ربات‌های ابری بسته** شما را به یک ارائه‌دهنده قفل می‌کنند و داده‌هایتان را روی سرورهای خودشان نگه می‌دارند، در حالی که **پلتفرم‌های خودمیزبان (self-hosted)** به Docker، Postgres، Node 24 و تنظیمات شکننده ترمینال نیاز دارند.

**Deloist** یک **اپلیکیشن بومی Rust یکپارچه** با رابط کاربری مدرن **Liquid Glass** است (WebView2 در Windows، WebKitGTK در Linux، حالت بدون رابط `--server`، PWA موبایل و اپلیکیشن Android) که یک **تیم پایدار چندعاملی را روی رایانه شخصی شما — یا به‌صورت ۲۴/۷ در ابر — اجرا می‌کند**:

- **بدون سربار زیرساخت** — یک فایل `.exe` امضاشده را نصب کنید (بدون Docker، بدون حجم اضافی Electron، بدون Postgres) یا نسخه آزمایشی فوری مرورگر را بدون هیچ نصبی باز کنید.
- **چارچوب جامع عامل هوش مصنوعی (نوبت اول ۳ برابر سبک‌تر)** — بارگذاری تنبل ابزارها (lazy tool loading) به‌جای حجیم کردن هر پرامپت، ابزارهای کم‌کاربرد را هنگام نیاز فراخوانی می‌کند و آمار زنده کش پرامپت، اجراهای طولانی را سریع و مقرون‌به‌صرفه نگه می‌دارد.
- **هر مدل و عامل برنامه‌نویسی در یک تیم** — ترکیب ChatGPT، Claude، Gemini، DeepSeek، Grok، Ollama، LM Studio به‌علاوه **Claude Code، Codex، Gemini CLI، Cursor، OpenCode** از طریق **MCP** و **ACP** با پایش زنده سهمیه ۵ ساعته/هفتگی و جایگزینی خودکار هنگام خطا.
- **ایمنی با نظارت انسانیِ اعمال‌شده توسط اپلیکیشن** — زمان اجرای Rust (و هرگز خود پرامپت نه) عملیات حذف، پرداخت‌ها، پیام‌های خروجی و دستورات پوسته (shell) را پشت **کارت‌های تایید (Approval Cards)** با پیش‌نمایش دقیق خام متوقف می‌کند.
- **ترکیب رایانه شخصی + اجراگر ابری ۲۴/۷** — فایل‌های خصوصی و صدای آفلاین را محلی نگه دارید، یا وقتی رایانه‌تان خاموش است، هر رباتی را با یک کلیک به سرور ابری ۲۴/۷ منتقل کنید.
- **خودآموزی روزانه و حافظه آماده Obsidian** — ربات‌ها مکالمات روزانه را مرور می‌کنند تا حافظه ساده `.md` را به‌روزرسانی کرده و پوشه‌های مهارت قابل استفاده مجدد (همراه با اسکریپت‌ها و مراجع) را ذخیره کنند که هر کدام دکمه **واگرد (Undo)** یک‌کلیکی دارند.

---

## مقایسه

> بررسی کامل ویژگی به ویژگی: **[docs/COMPARISON.md](../COMPARISON.md)**

| قابلیت | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw و پلتفرم‌های خودمیزبان** *(OpenBot، OpenMausBot، Rakazo، Hermes)* |
|---|---|---|---|
| **نصب و زمان اجرا** | **Rust بومی + Liquid Glass** (`.exe`، Linux بتا، Android، PWA؛ بدون Docker) | سرویس ابری SaaS | Docker + Postgres / Electron + Node 24 |
| **۲۴/۷ و آزمایش آنلاین** | **آزمایش فوری وب + اجراگر ابری ۲۴/۷ با یک کلیک** | سرویس ابری SaaS | سرور VPS یا کانتینر با مدیریت شخصی |
| **مدل‌ها و اشتراک‌های شخصی (BYO)** | **بیش از ۳۰ ارائه‌دهنده، Ollama/LM Studio، اشتراک‌های شخصی ChatGPT/Claude/Gemini + جایگزینی خودکار** | قفل‌شده به ۱ ارائه‌دهنده | چندمدلی / عامل‌های CLI |
| **کارایی چارچوب (Harness)** | **بارگذاری تنبل ابزارها (نوبت اول ۳ برابر سبک‌تر)** + آمار کش | تحت مدیریت ارائه‌دهنده | اغلب تمام اسکیماها را در هر نوبت ارسال می‌کند |
| **عامل‌های برنامه‌نویسی (ACP / MCP)** | **داخلی (Built-in)** (Claude Code، Codex، Gemini CLI، OpenCode، Cursor، Copilot، MCP) | محدود / فقط مختص ارائه‌دهنده | بسته به پروژه متغیر است |
| **کارت‌های تایید (HITL)** | **دروازه اعمال‌شده توسط Rust** (دستور/نشانی/ایمیل دقیق؛ روتین‌های شبانه فقط بر پایه قوانین) | پایه یا بدون آن | متغیر (اغلب بدون محدودیت در کانتینر) |
| **محدودیت‌های پیام‌رسان** | **۵۱ پیام‌رسان × ۶ قانون برای هر اقدام** (`Never / Ask / Allow`) | محدود | کانال‌های کم، مجوزهای کلی |
| **مرورگر اختصاصی** | **Chrome/Obscura/Moli قابل مشاهده + Take Control + افزونه MIT** | مرورگر ابری | مرورگر کانتینر / VNC |
| **صدای آفلاین و برش صفحه** | **تبدیل گفتار به متن محلی آفلاین**، TTS هندزفری + قطع کردن، برش صفحه | فقط ابری | عمدتاً فقط متنی |
| **حافظه و یادگیری** | **Markdown ساده (Obsidian) + خودآموزی روزانه و پوشه‌های مهارت** | حافظه ابری مبهم | پایگاه‌داده یا فایل‌های ترکیبی |
| **قیمت** | **اپلیکیشن رایگان** (شخصی و تجاری) + BYOM یا اعتبار **Credits** پرداخت به‌ازای مصرف | اشتراک پولی ارائه‌دهنده | متن‌باز رایگان / میزبانی پولی |

---

## شروع سریع (Windows، Linux، Android و وب)

### Windows 10 / 11 (پیشنهادی)
1. نصب‌کننده امضاشده را دانلود کنید: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 به‌صورت پیش‌فرض در Windows 11 وجود دارد).
2. هر مدلی را متصل کنید: **طرح‌های رایگان** (NVIDIA، Groq، Google AI Studio، OpenRouter، Z.ai)، **Ollama / LM Studio محلی**، **اشتراک یا کلید API خودتان برای ChatGPT / Claude / Gemini**، یا اعتبار پیش‌پرداخت **Deloist Credits**.
3. یک تیم، ربات یا مهارت آماده را با یک کلیک از **کاتالوگ (Catalog)** نصب کنید و اولین وظیفه خود را به‌صورت متنی یا صوتی بدهید.

### امتحان آنلاین (بدون نصب)
- فضای کاری Liquid Glass را مستقیماً در مرورگر خود اجرا کنید: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (روسی: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (بتا) و Android
- **دسکتاپ Linux** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **سرور بدون رابط Linux** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **چک‌سام‌ها:** همراه با هر انتشار در `SHA256SUMS-linux.txt` منتشر می‌شوند.
- **Android و PWA:** اپلیکیشن Android را از طریق RuStore نصب کنید، یا Deloist را به‌عنوان PWA روی iPhone، Android و دسکتاپ برای دریافت اعلان‌های لحظه‌ای نصب کنید.

به‌روزرسانی‌ها امضای دیجیتال دارند و با یک کلیک درون اپلیکیشن نصب می‌شوند.

---

## قابلیت‌های کلیدی

### رابط کاربری Liquid Glass همه‌جا (دسکتاپ، داک ربات‌ها و موبایل)

کل اپلیکیشن از یک رابط یکپارچه **Liquid Glass** ساخته‌شده با React 19 و Tailwind v4 بهره می‌برد — **نمای ساده** برای کار روزمره آرام، **نمای کامل** برای کاربران حرفه‌ای، تم‌های تیره و روشن، رابط انگلیسی و روسی، یک **داک ربات‌های دسکتاپ** در لبه صفحه با ۲۰ آواتار زنده گوی شیشه‌ای، و یک **PWA موبایل / اپلیکیشن Android** قابل نصب که هر زمان رباتی نیاز به تایید داشته باشد یا کاری را تمام کند به شما اطلاع می‌دهد.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="نمای PWA موبایل Deloist 0.6.9 Liquid Glass در کنار داک شناور ربات‌های دسکتاپ با نشانگر انتظار تایید">
</picture>

### تیم چندعاملی، گفتگوی غنی و فضاهای کاری Markdown

ربات‌های تخصصی (فروش، ویراستار، پژوهشگر، دستیار، برنامه‌نویس) را با حافظه مشترک و واگذاری وظایف با `@`-منشن در تیم‌ها گروه‌بندی کنید. از نسخه **0.6.9**، گفتگوها شامل **کارت‌های پیش‌نمایش لینک**، **کاورهای YouTube**، **پخش ویدیوی درون‌خطی**، **واکنش‌های ایموجی** (`👍`/`👎` به‌عنوان بازخورد به نوبت بعدی برمی‌گردند)، **بازگردانی گفتگو** (فایل‌ها و حافظه دست‌نخورده می‌مانند)، **پیام‌های در صف قابل ویرایش** (فلش بالا آخرین پیام را به کادر نوشتن برمی‌گرداند) و یک یادداشت قصد یک‌خطی پیش از کارهای چندمرحله‌ای هستند.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="واگذاری چندعاملی: تحلیلگر وظیفه‌ای را در یک رشته گفتگو به دستیار فروشگاه می‌سپارد">
</picture>

<details>
<summary><b>پیش‌نمایش: نمایشگر داخلی فایل Markdown و فضای کاری آماده Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="پیش‌نمایش فایل Markdown در Deloist 0.6.9 با کلید تغییر Preview/Source، کپی، باز کردن در VS Code و دانلود">
</picture>
</details>

### چارچوب جامع عامل هوش مصنوعی (بیش از ۳۰ مدل، اشتراک‌ها، MCP و ACP)

به هر ربات مدل متفاوتی اختصاص دهید — مدل‌های سریع برای پایش، مدل‌های پیشرفته برای استدلال و مدل‌های محلی برای فایل‌های خصوصی. بارگذاری تنبل ابزارها با باز کردن ابزارهای کم‌کاربرد تنها در زمان درخواست، سربار نوبت اول را حدود **۳ برابر** کاهش می‌دهد و سهمیه‌سنج‌های زنده **محدودیت‌های ۵ ساعته و هفتگی** اشتراک‌های ChatGPT، Claude و Gemini را با جایگزینی خودکار با مدل پشتیبان ردیابی می‌کنند.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="شبکه عامل‌های چندمدلی با پشتیبانی از OpenAI، Anthropic، Google، DeepSeek، Ollama و عامل‌های برنامه‌نویسی">
</picture>

| دسته | ارائه‌دهندگان و عامل‌های پشتیبانی‌شده |
|---|---|
| **مدل‌های زبانی ابری (LLMs)** | ChatGPT (OpenAI)، Claude (Anthropic)، Gemini (Google)، Grok (xAI)، DeepSeek، Mistral، Qwen، Kimi، YandexGPT، GigaChat، Z.ai، Perplexity، Cohere |
| **APIهای سریع و مسیریاب‌ها** | OpenRouter، Groq، Cerebras، NVIDIA NIM، Together، Fireworks، Hugging Face |
| **استنتاج محلی** | Ollama، LM Studio، هر نقطه پایانی سازگار با OpenAI |
| **عامل‌های برنامه‌نویسی (ACP / CLI)** | Claude Code، Codex، Gemini CLI، OpenCode، Cursor، GitHub Copilot، Cline، Kilo Code، Goose، Amp، Qoder |
| **پروتکل‌های ابزار** | MCP (Model Context Protocol)، ACP (Agent Client Protocol) |

<details>
<summary><b>پیش‌نمایش: ردیاب زنده سهمیه اشتراک و جایگزینی خودکار</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="ردیابی زنده سهمیه ۵ ساعته و هفتگی برای اشتراک‌های ChatGPT، Claude و Gemini">
</picture>
</details>

### کارت‌های تایید اعمال‌شده توسط اپلیکیشن (صندوق `Needs you`)

هیچ رباتی هرگز فایل‌های بیرون از فضای کاری خود را بی‌صدا حذف نمی‌کند، پول خرج نمی‌کند، پست منتشر نمی‌کند یا به کسی ایمیل نمی‌فرستد. فراخوانی ابزارهای پرخطر درون کد Rust متوقف می‌شوند و یک **کارت تایید (Approval Card)** شامل دستور خام دقیق، نشانی اینترنتی، گیرندگان یا متن ایمیل نمایش می‌دهند — تزریق پرامپت نمی‌تواند از این دروازه عبور کند. کارت‌های در انتظار در صندوق **Needs you** ظاهر می‌شوند و پس از راه‌اندازی مجدد نیز باقی می‌مانند.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="کارت تایید Liquid Glass در Deloist 0.6.9 که درخواست ارسال ایمیل با نشانگر ریسک بالا و دکمه‌های رد و اجازه یک‌باره دارد">
</picture>

### قوانین ۵۱ پیام‌رسان و مرورگر اختصاصی ربات

ربات‌ها با **۵۱ پیام‌رسان** (Telegram، WhatsApp، VK، MAX و ۴۷ مورد دیگر) تحت ۶ مجوز مستقل (`read`، `join groups`، `post in groups`، `DM people`، `send files`، `delete messages`) که روی `Never`، `Ask` یا `Allow` تنظیم می‌شوند تعامل دارند. **کانال‌های عمومی Telegram را بر اساس کلیدواژه بدون مرورگر جستجو کنید**. برای وب‌سایت‌ها، **Chrome، Obscura یا Moli** را به‌عنوان مرورگر قابل مشاهده ربات با قابلیت یک‌کلیکی **Take Control** انتخاب کنید — دامنه‌های بانکی و دولتی به‌صورت پیش‌فرض کاملاً مسدود هستند. [افزونه متن‌باز MIT برای Chrome/Edge](../../extension/) دسترسی محدود به فهرست مجاز را به مرورگر خودتان می‌دهد.

<details>
<summary><b>پیش‌نمایش: ماتریس سیاست برای هر پیام‌رسان</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="قوانین امنیتی به تفکیک اقدام برای Telegram و ۵۱ پیام‌رسان">
</picture>
</details>

<details>
<summary><b>پیش‌نمایش: مرورگر اختصاصی ربات با Take Control</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="پنجره مرورگر ربات همراه با دکمه زنده Take control">
</picture>
</details>

### گردش کار پایدار، بوم بصری، وظایف و عادت‌ها

کارهای تکراری را یک بار شرح دهید و زنجیره‌های چندرباتی (`Trigger → Bot → Bot → Approval → Output`) را طبق زمان‌بندی یا از طریق بوم بصری اجرا کنید. گزارش‌های اجرای پایدار پس از راه‌اندازی مجدد و توقف‌های محدودیت نرخ بدون تکرار کورکورانه اثرات جانبی بیرونی باقی می‌مانند. ابزارهای داخلی **وظایف، یادآورها و عادت‌ها** یادآوری‌های ساده را به‌صورت محلی و با **هزینه توکن صفر** پردازش می‌کنند.

<details>
<summary><b>پیش‌نمایش: صفحه گردش کار Deloist 0.6.9 و زنجیره ربات قابل گسترش</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="صفحه گردش کار Deloist 0.6.9 که زنجیره چندرباتی زمان‌بندی‌شده را با محرک، ربات‌ها، تایید و خروجی نشان می‌دهد">
</picture>
</details>

### خودآموزی روزانه، کاتالوگ و فروشگاه باز ابزارها

روزی یک بار، ربات‌ها مکالمات خود را مرور می‌کنند تا اصلاحات را به حافظه ساده Markdown تبدیل کرده و گردش‌کارهای تکراری را در **پوشه‌های مهارت** (دارای `scripts/` و `references/`) بسته‌بندی کنند و همیشه یک خط آرام `Learned today` با دکمه **واگرد (Undo)** یک‌کلیکی نمایش می‌دهند. **تیم‌ها، مهارت‌ها، عامل‌ها، اپ‌ها، ابزارها و ربات‌های Grok** آماده را از کاتالوگ داخلی نصب کنید — با پشتیبانی فروشگاه عمومی به‌روزرسانی‌شونده و امضاشده رمزنگاری‌شده **[`toolstore/`](../../toolstore/)**.

<details>
<summary><b>پیش‌نمایش: کاتالوگ Deloist 0.6.9 (تیم‌های آماده، مهارت‌ها، عامل‌ها، اپ‌ها، ابزارها و ربات‌های Grok)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="کاتالوگ Deloist 0.6.9 با سربرگ‌های تیم‌های آماده، مهارت‌ها، عامل‌ها، اپ‌ها، ابزارها و ربات‌های Grok">
</picture>
</details>

### اجراگر ابری ترکیبی ۲۴/۷، صدای آفلاین و برش صفحه

- **ترکیب رایانه شخصی + اجراگر ابری ۲۴/۷** — هر رباتی را با یک کلیک بین رایانه شخصی و سرور ابری Deloist (یا اجراگر رایگان Instabox) جابه‌جا کنید؛ دستورات، قوانین، حافظه و روتین‌ها با آن منتقل می‌شوند و قابلیت‌های مختص رایانه به‌وضوح برچسب‌گذاری شده‌اند.
- **تبدیل گفتار به متن محلی آفلاین** — کلید میانبر را برای دیکته نگه دارید؛ تشخیص گفتار به‌صورت محلی اجرا می‌شود (~0.5 GB انگلیسی / ~0.6 GB روسی دانلود یک‌باره، بدون اینترنت و بدون هزینه API).
- **گفتگوی صوتی هندزفری** — ربات‌ها با صدای بلند پاسخ می‌دهند و از قطع کردن صحبت میان جمله پشتیبانی می‌کنند.
- **برش صفحه و اصلاح متن** — هر ناحیه‌ای از صفحه را مشخص کنید تا از یک ربات درباره آن بپرسید، یا متن انتخاب‌شده در هر اپلیکیشن Windows را با کلید میانبر اصلاح کنید.

<details>
<summary><b>پیش‌نمایش: گفتگوی صوتی، برش صفحه و ۲۰ آواتار زنده گوی شیشه‌ای</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="گفتگوی صوتی آفلاین و برش صفحه با یک ربات Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="بیست آواتار متحرک گوی شیشه‌ای که وضعیت زنده ربات‌ها را نشان می‌دهند">
</p>
</details>

---

## موارد استفاده

| مورد استفاده | چگونه Deloist کمک می‌کند |
|---|---|
| **دستیار هوش مصنوعی شخصی در Windows** | مرتب‌سازی ایمیل، خلاصه‌سازی اسناد، پیگیری وظایف/عادت‌ها با مصرف صفر توکن، کنترل با صدای آفلاین و برش صفحه |
| **چارچوب جامع عامل هوش مصنوعی** | اجرای DeepSeek، Claude، ChatGPT، Gemini یا Ollama محلی با نوبت اول ۳ برابر سبک‌تر، آمار کش و جایگزینی خودکار سهمیه |
| **کاکپیت چندعاملی توسعه‌دهندگان** | هماهنگ‌سازی Claude Code، Codex، Gemini CLI، OpenCode و ابزارهای MCP در فضاهای کاری مشترک با تایید دستورات خام |
| **تیم فروشندگان تجارت الکترونیک و مارکت‌پلیس** | پایش موجودی، قیمت رقبا، نظرات و خلاصه‌های فروش هفتگی با استفاده از مهارت‌های اختصاصی [`toolstore/`](../../toolstore/) |
| **پژوهش و پایش خودکار ۲۴/۷** | انتقال ربات‌ها به اجراگر ابری، اجرای گردش‌کارهای زمان‌بندی‌شده چندرباتی، جستجوی کانال‌های عمومی Telegram، دریافت اعلان‌های موبایل |

---

## معماری و حریم خصوصی داده‌ها

> مرور فنی جامع: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · سیاست امنیتی: **[SECURITY.md](../../SECURITY.md)**

</div>

<div dir="ltr">

```mermaid
flowchart LR
    you(["شما: متن، صدا،<br/>برش صفحه، موبایل"]) --> team

    subgraph pc ["رایانه شما یا ابر ۲۴/۷ (Rust + Liquid Glass)"]
        team["تیم ربات‌ها<br/>نقش‌ها · حافظه Markdown · پوشه‌های مهارت"]
        routines["گردش کار و خودآموزی روزانه<br/>گزارش اجرای پایدار"] --> team
        team --> tools["فایل‌ها · مرورگر قابل مشاهده ·<br/>۵۱ پیام‌رسان · MCP / ACP"]
        tools --> gate{"دروازه سیاست<br/>اعمال‌شده با Rust"}
        gate -- "مجاز" --> done(["نتیجه"])
        gate -- "بپرس" --> card["کارت تایید<br/>(Needs you)"]
        card -- "اجازه یک‌باره" --> done
    end

    team <--> models[("چارچوب تنبل ← مدل / عامل CLI:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

</div>

<div dir="rtl">

- **جداسازی فضای کاری** — هر ربات فقط درون پوشه خودش آزادانه عمل می‌کند؛ نوشتن در بیرون، دستورات پوسته و اقدامات خروجی از قوانین سیاست و کارت‌های تایید عبور می‌کنند.
- **حداقل خروج داده** — متن درخواست فقط به ارائه‌دهنده انتخاب‌شده برای آن ربات ارسال می‌شود. کلیدهای API در حالت استراحت با **Windows DPAPI** رمزگذاری می‌شوند.
- **سینی پس‌زمینه + همگام‌سازی موبایل** — بستن پنجره، Deloist را در سینی سیستم کوچک می‌کند در حالی که گردش‌های کار ادامه دارند؛ دستگاه‌های جفت‌شده با اعلان‌های فوری همگام می‌مانند.

---

## قیمت‌گذاری: اپلیکیشن رایگان، مدل‌های خودتان را بیاورید

اپلیکیشن Deloist **برای استفاده شخصی و تجاری برای همیشه رایگان است** — بدون تایمر آزمایشی و بدون ویژگی‌های محلی پولی.

| حالت | هزینه | جزئیات |
|---|---|---|
| **مدل‌های رایگان و محلی** | **$0** | **Ollama / LM Studio** محلی روی رایانه شما، به‌علاوه طرح‌های رایگان NVIDIA NIM، Groq، Google AI Studio، OpenRouter و Z.ai |
| **کلید یا اشتراک خودتان** | **نرخ ارائه‌دهنده** | اشتراک فعلی **ChatGPT، Claude، Gemini، DeepSeek، Grok، GigaChat** یا کلید API خودتان را مستقیماً متصل کنید |
| **Deloist Credits** | **پرداخت به‌ازای مصرف** | موجودی اعتباری پیش‌پرداخت اختیاری بدون هزینه ماهانه، اعتبار خوش‌آمدگویی هنگام ورود و بسته‌هایی با حداکثر **۱۵٪ تخفیف** |

---

## نقشه راه

| وضعیت | دستاورد |
|---|---|
| **منتشرشده (0.6.x)** | رابط Liquid Glass (دسکتاپ، داک، PWA موبایل)، اپ Android (RuStore)، آزمایش آنلاین فوری، اجراگر ابری ۲۴/۷ با ۱ کلیک، بارگذاری تنبل ابزارها ۳ برابر سبک‌تر، خودآموزی روزانه و پوشه‌های مهارت، کارت‌های لینک و واکنش‌های ایموجی و بازگردانی گفتگو، ماتریس سیاست ۵۱ پیام‌رسان، صدای آفلاین، افزونه MIT برای Chrome/Edge، فروشگاه عمومی امضاشده Tool Store |
| **برنامه‌ریزی‌شده** | **انتشار و امتیازدهی کاتالوگ جامعه** — اشتراک‌گذاری و امتیازدهی به ربات‌ها و مهارت‌های سفارشی |
| **برنامه‌ریزی‌شده** | **محرک‌های رویداد خارجی** — آغاز گردش کار از رویدادهای GitHub، ایمیل و وب‌هوک |
| **برنامه‌ریزی‌شده** | **نسخه macOS** — پشتیبانی بومی دسکتاپ فراتر از Windows و Linux |

---

## سوالات متداول

> پرسش‌های متداول تکمیلی (۱۵ سوال): **[docs/FAQ.md](../FAQ.md)**

**Deloist چگونه جلوی حذف فایل‌ها، خرج کردن پول یا پیام دادن عامل‌های خودکار به مخاطبان را می‌گیرد؟**
هر فراخوانی ابزار پرخطر پیش از اجرا در کد Rust رهگیری می‌شود. درون پوشه خودش ربات آزادانه کار می‌کند؛ حذف‌های بیرون از آن، پرداخت‌ها، پیام‌های خروجی، انتشار و دستورات پوسته پشت کارت تاییدی متوقف می‌شوند که دستور، نشانی یا متن دقیق ایمیل را نشان می‌دهد. جمله‌بندی پرامپت نمی‌تواند این دروازه را دور بزند.

**داده‌های من کجا ذخیره می‌شوند؟**
تمام ربات‌ها، حافظه Markdown، فضاهای کاری و تنظیمات به‌صورت محلی روی رایانه شما باقی می‌مانند، مگر اینکه خودتان رباتی را به سرور ابری منتقل کنید. فقط پرامپت ارسالی به ارائه‌دهنده انتخاب‌شده برای ربات از دستگاه شما خارج می‌شود. کلیدهای API از طریق Windows DPAPI رمزگذاری می‌شوند.

**آیا می‌توانم از اشتراک فعلی ChatGPT، Claude یا Gemini خودم استفاده کنم؟**
بله. Deloist به طرح‌های فعلی ChatGPT، Claude و Gemini (به‌علاوه Claude Code، Codex، Gemini CLI، OpenCode، Cursor و Copilot) متصل می‌شود، سهمیه‌های زنده ۵ ساعته و هفتگی را نمایش می‌دهد و هنگام رسیدن به محدودیت به‌صورت خودکار به مدل پشتیبان سوئیچ می‌کند.

**آیا وقتی رایانه‌ام خاموش است می‌توانم ربات‌ها را اجرا کنم؟**
بله. هر رباتی را با یک کلیک به سرور ابری ۲۴/۷ Deloist منتقل کنید (دستورات، قوانین، حافظه و روتین‌ها به‌طور خودکار منتقل می‌شوند) یا گزینه رایگان Instabox را متصل کنید. اعلان‌های تایید و تکمیل از طریق Android یا Telegram به گوشی شما می‌رسد.

**بارگذاری تنبل ابزارها چگونه مصرف توکن را کاهش می‌دهد؟**
به‌جای ارسال تعریف تمام ابزارها در هر پیام، Deloist ابزارهای کم‌کاربرد (گردش کار، تلفن، عادت‌ها، اهداف، رسانه، ابزارهای توسعه‌دهنده مرورگر) را فقط هنگام درخواست بارگذاری می‌کند. این کار نوبت اول ربات را حدود **۳ برابر سبک‌تر** کرده و سهمیه یا اعتبار بیشتری برایتان حفظ می‌کند.

**آیا به Docker، Node.js یا مهارت برنامه‌نویسی نیاز دارم؟**
خیر. کاربران Windows 10/11 یک فایل امضاشده `Deloist-Setup.exe` را نصب می‌کنند؛ کاربران Linux یک آرشیو را استخراج می‌کنند. تیم‌ها، ربات‌ها و مهارت‌های آماده با یک کلیک از کاتالوگ داخلی نصب می‌شوند.

**چه پلتفرم‌هایی پشتیبانی می‌شوند؟**
Windows 10/11 (اصلی)، Linux x86_64 (دسکتاپ بتا و سرور بدون رابط `--server`)، Android (RuStore)، PWA قابل نصب موبایل/دسکتاپ و آزمایش فوری مرورگر. macOS هنوز پشتیبانی نمی‌شود.

**آیا Deloist متن‌باز است؟**
افزونه مرورگر Chrome/Edge در [`extension/`](../../extension/) تحت **مجوز MIT** متن‌باز است. اپلیکیشن دسکتاپ در بخش Releases نرم‌افزار اختصاصی است که برای استفاده شخصی و تجاری برای همیشه رایگان است.

---

## مستندات و خزنده‌های هوش مصنوعی

- **[llms.txt](../../llms.txt)** — مرور مختصر قابل‌خواندن برای ماشین ویژه دستیارهای هوش مصنوعی و موتورهای جستجو
- **[llms-full.txt](../../llms-full.txt)** — پرونده کامل و مستقل برای RAG و موتورهای پاسخ‌گویی هوش مصنوعی
- **[docs/COMPARISON.md](../COMPARISON.md)** — مقایسه دقیق در برابر OpenClaw، Grok Bot، Claude Duet، OpenAI dots، Claude Cowork، Hermes Agent و ابزارهای خودمیزبان
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — معماری Rust، رابط Liquid Glass، بارگذاری تنبل ابزارها، دروازه سیاست و اجراگر ابری ۲۴/۷
- **[docs/FAQ.md](../FAQ.md)** — ۱۵ پاسخ کوتاه و مستقیم
- **[CITATION.cff](../../CITATION.cff)** — ابرداده استناد ساختاریافته
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — تاریخچه کامل انتشارها
- **[SECURITY.md](../../SECURITY.md)** — افشای آسیب‌پذیری‌ها و مرزهای اعتماد

## بازخورد و جامعه

- [گزارش اشکال](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [درخواست قابلیت](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [گفتگوهای GitHub](https://github.com/deloist/deloist/discussions)
- جامعه و پشتیبانی: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> گزارش‌ها عمومی هستند — پیش از ارسال، کلیدهای API، رمزهای عبور و داده‌های شخصی را حذف کنید. آسیب‌پذیری‌های امنیتی را به‌صورت خصوصی به support@deloist.com گزارش دهید (ببینید [SECURITY.md](../../SECURITY.md)).

## مجوز و افزونه متن‌باز مرورگر

- **افزونه مرورگر Chrome / Edge** در [`extension/`](../../extension/) تحت **[مجوز MIT](../../extension/LICENSE) متن‌باز است**.
- **اپلیکیشن دسکتاپ Deloist** در [Releases](https://github.com/deloist/deloist/releases) نرم‌افزار اختصاصی است که تحت [شرایط استفاده Deloist](https://deloist.com/terms) **برای هر نوع استفاده‌ای از جمله استفاده تجاری و کسب‌وکار رایگان است** (ببینید [LICENSE](../../LICENSE)).
- انتسابات شخص ثالث: [NOTICE](../../NOTICE) و [`THIRD_PARTY/`](../../THIRD_PARTY/).

## تاریخچه ستاره‌ها

اگر Deloist در وقت شما صرفه‌جویی می‌کند، دادن یک ⭐ را در نظر بگیرید — این کار به کاربران بیشتری در Windows، Linux و Android کمک می‌کند یک جایگزین بومی و محلی‌محور را پیدا کنند.

[![نمودار تاریخچه ستاره‌ها](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

</div>

<div align="center" dir="rtl">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · لوگوهای ارائه‌دهندگان متعلق به صاحبانشان است و صرفاً برای شناسایی یکپارچه‌سازی‌های پشتیبانی‌شده نمایش داده می‌شوند</sub>
</div>
