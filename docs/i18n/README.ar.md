<div align="center" dir="rtl">

<img src="../images/bots.webp" width="380" alt="روبوتات Deloist بالذكاء الاصطناعي: كرات زجاجية بعيون متوهجة تبتسم وتفكر وتبحث وتنام">

# Deloist

**فريق وكلاء ذكاء اصطناعي محلي أولاً (Local-first) وإطار عمل شامل لوكلاء الذكاء الاصطناعي — مبني بلغة Rust مع واجهة Liquid Glass.**<br>
تطبيقات أصلية لأنظمة **Windows 10/11 وLinux (تجريبي) وAndroid وسحابة 24/7** — البديل لـ **OpenClaw** و**Grok Bot** و**Claude Duet** و**OpenAI dots** و**Claude Cowork** و**Muse**.

شغّل فريقاً مستمراً من وكلاء الذكاء الاصطناعي باستخدام **نماذجك واشتراكاتك الخاصة** (ChatGPT وClaude وGemini وDeepSeek وOllama وClaude Code وCodex وMCP وACP) — مع **أدوار أولى أخف بـ 3 مرات**، و**بطاقات موافقة يفرضها التطبيق**، و**51 قاعدة للمراسلة**، و**تحكم مخصص بالمتصفح**، و**تعلّم ذاتي يومي**، و**صوت دون اتصال**، و**ذاكرة Markdown متوافقة مع Obsidian**.

[![أحدث إصدار](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![التنزيلات](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![المنصات](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#البدء-السريع-windows-وlinux-وandroid-والويب)
[![مبني بلغة Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#البنية-المعمارية-وخصوصية-البيانات)
[![تطبيق مجاني](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#الأسعار-تطبيق-مجاني-وأحضر-نماذجك-الخاصة)
[![نجوم GitHub](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ تنزيل لنظام Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 جرّب عبر الإنترنت (دون تثبيت)](https://my.deloist.com/cloud)** ·
**[Linux (تجريبي)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[الموقع الإلكتروني](https://deloist.com) ·
[متجر الأدوات (Tool Store)](../../toolstore/) ·
[سجل التغييرات](../../CHANGELOG.en.md) ·
[المقارنة](../COMPARISON.md) ·
[البنية المعمارية](../ARCHITECTURE.md) ·
[الأسئلة الشائعة](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[لماذا Deloist](#لماذا-deloist) · [المقارنة](#المقارنة) · [البدء السريع](#البدء-السريع-windows-وlinux-وandroid-والويب) · [القدرات الرئيسية](#القدرات-الرئيسية) · [حالات الاستخدام](#حالات-الاستخدام) · [البنية المعمارية](#البنية-المعمارية-وخصوصية-البيانات) · [الأسعار](#الأسعار-تطبيق-مجاني-وأحضر-نماذجك-الخاصة) · [خارطة الطريق](#خارطة-الطريق) · [الأسئلة الشائعة](#الأسئلة-الشائعة)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="تطبيق سطح المكتب Deloist 0.6.9 بواجهة Liquid Glass: الشريط الجانبي لفريق الوكلاء، وسجل العمل الموسّع، وإجابة Markdown مع تفاعلات الرموز التعبيرية، ومربع كتابة نظيف">
</picture>

<div dir="rtl">

## لماذا Deloist

تفرض معظم أدوات وكلاء الذكاء الاصطناعي مقايضة سيئة: **الروبوتات السحابية المغلقة** تقيدك بمزود واحد وتحتفظ ببياناتك على خوادمه، بينما تتطلب **المنصات المستضافة ذاتياً** Docker وPostgres وNode 24 وإعدادات طرفية هشة.

**Deloist** هو **تطبيق Rust أصلي واحد** بواجهة **Liquid Glass** حديثة (WebView2 على Windows، وWebKitGTK على Linux، وخادم بدون واجهة `--server`، وتطبيق ويب تقدمي PWA للهاتف، وتطبيق Android) يشغّل **فريقاً مستمراً متعدد الوكلاء على حاسوبك — أو على مدار الساعة 24/7 في السحابة**:

- **دون أي عبء بنية تحتية** — ثبّت ملف `.exe` موقّعاً واحداً (بلا Docker، وبلا تضخم Electron، وبلا Postgres) أو افتح التجربة الفورية عبر المتصفح دون أي تثبيت على الإطلاق.
- **إطار عمل شامل لوكلاء الذكاء الاصطناعي (دور أول أخف بـ 3 مرات)** — التحميل الكسول للأدوات يجلب الأدوات النادرة عند الطلب بدلاً من تضخيم كل موجه، وتحافظ إحصاءات ذاكرة التخزين المؤقت الفورية على سرعة التشغيل الطويل وتكلفته المنخفضة.
- **أي نموذج ووكيل برمجة في فريق واحد** — امزج بين ChatGPT وClaude وGemini وDeepSeek وGrok وOllama وLM Studio، بالإضافة إلى **Claude Code وCodex وGemini CLI وCursor وOpenCode** عبر **MCP** و**ACP** مع تتبع حي لحصص الـ 5 ساعات والحصص الأسبوعية وتبديل تلقائي عند التعطل.
- **أمان بمشاركة بشرية يفرضه التطبيق** — بيئة تشغيل Rust (وليس الموجه النصي أبداً) توقف عمليات الحذف والمدفوعات والرسائل الصادرة وأوامر الطرفية خلف **بطاقات موافقة (Approval Cards)** تعرض المعاينة الأولية الدقيقة.
- **تشغيل هجين على الحاسوب + سحابة 24/7** — احتفظ بالملفات الخاصة والصوت دون اتصال محلياً، أو انقل أي روبوت إلى خادم سحابي يعمل 24/7 بنقرة واحدة عندما يكون حاسوبك مطفأً.
- **تعلّم ذاتي يومي وذاكرة جاهزة لـ Obsidian** — تراجع الروبوتات محادثاتها اليومية لتحديث ذاكرة `.md` نصية بسيطة وحفظ مجلدات مهارات قابلة لإعادة الاستخدام (مع السكربتات والمراجع)، ولكل منها زر **تراجع (Undo)** بنقرة واحدة.

---

## المقارنة

> تفصيل كامل ميزة بميزة: **[docs/COMPARISON.md](../COMPARISON.md)**

| القدرة | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw والمنصات المستضافة ذاتياً** *(OpenBot، OpenMausBot، Rakazo، Hermes)* |
|---|---|---|---|
| **الإعداد وبيئة التشغيل** | **Rust أصلي + Liquid Glass** (`.exe`، Linux تجريبي، Android، PWA؛ بدون Docker) | خدمة سحابية SaaS | Docker + Postgres / Electron + Node 24 |
| **التشغيل 24/7 والتجربة عبر الإنترنت** | **تجربة ويب فورية + مشغّل سحابي 24/7 بنقرة واحدة** | خدمة سحابية SaaS | خادم VPS أو حاوية بإدارة ذاتية |
| **النماذج والخطط الخاصة (BYO)** | **أكثر من 30 مزوداً، Ollama/LM Studio، خطط ChatGPT/Claude/Gemini الخاصة + تبديل احتياطي** | مقيد بمزود واحد | متعدد النماذج / وكلاء CLI |
| **كفاءة إطار العمل** | **تحميل كسول للأدوات (دور أول أخف بـ 3 مرات)** + إحصاءات إصابة ذاكرة التخزين المؤقت | بإدارة المزود | غالباً يرسل المخططات الكاملة في كل دور |
| **وكلاء البرمجة (ACP / MCP)** | **مدمج** (Claude Code، Codex، Gemini CLI، OpenCode، Cursor، Copilot، MCP) | محدود / للمزود فقط | يختلف حسب المشروع |
| **بطاقات الموافقة (HITL)** | **بوابة يفرضها Rust** (الأمر/الرابط/البريد الدقيق؛ الروتين الليلي بالقواعد فقط) | أساسي أو غير موجود | يختلف (غالباً غير مقيد داخل الحاوية) |
| **ضوابط تطبيقات المراسلة** | **51 تطبيق مراسلة × 6 قواعد لكل إجراء** (`Never / Ask / Allow`) | محدود | قنوات قليلة، أذونات خشنة |
| **متصفح مخصص** | **Chrome/Obscura/Moli مرئي + تولّي التحكم + إضافة MIT** | متصفح سحابي | متصفح حاوية / VNC |
| **الصوت دون اتصال والتقاط الشاشة** | **تحويل كلام لنص محلي دون اتصال**، نطق صوتي حر + مقاطعة، قص الشاشة | سحابي فقط | نصي فقط في الغالب |
| **الذاكرة والتعلّم** | **Markdown بسيط (Obsidian) + تعلّم ذاتي يومي ومجلدات مهارات** | ذاكرة سحابية مبهمة | قاعدة بيانات أو ملفات مختلطة |
| **السعر** | **تطبيق مجاني** (للأفراد والشركات) + أحضر نموذجك أو رصيد **Credits** بالدفع حسب الاستخدام | اشتراك مدفوع للمزود | برمجيات مفتوحة مجانية / استضافة مدفوعة |

---

## البدء السريع (Windows وLinux وAndroid والويب)

### Windows 10 / 11 (موصى به)
1. نزّل المثبّت الموقّع: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (يتوفر WebView2 مسبقاً مع Windows 11).
2. اربط أي نموذج: **الفئات المجانية** (NVIDIA، Groq، Google AI Studio، OpenRouter، Z.ai)، أو **Ollama / LM Studio المحلي**، أو **اشتراكك أو مفتاح API الخاص لـ ChatGPT / Claude / Gemini**، أو رصيد **Deloist Credits** المدفوع مسبقاً.
3. ثبّت فريقاً أو روبوتاً أو مهارة جاهزة من **الكتالوج (Catalog)** بنقرة واحدة وأعطِ مهمتك الأولى نصياً أو صوتياً.

### جرّب عبر الإنترنت (دون تثبيت)
- أطلق مساحة عمل Liquid Glass مباشرة في متصفحك: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (بالروسية: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (تجريبي) وAndroid
- **سطح مكتب Linux** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **خادم Linux بدون واجهة** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **بصمات التحقق:** منشورة في `SHA256SUMS-linux.txt` مع كل إصدار.
- **Android وPWA:** ثبّت تطبيق Android عبر RuStore، أو ثبّت Deloist كتطبيق ويب PWA على iPhone وAndroid وسطح المكتب لتلقي تنبيهات فورية.

التحديثات موقّعة رقمياً وتُثبّت بنقرة واحدة داخل التطبيق.

---

## القدرات الرئيسية

### واجهة Liquid Glass في كل مكان (سطح المكتب، شريط الروبوتات، والهاتف)

يتشارك التطبيق بأكمله واجهة **Liquid Glass** موحدة مبنية بـ React 19 وTailwind v4 — **العرض البسيط** للعمل اليومي الهادئ، و**العرض الكامل** للمستخدمين المتقدمين، وسمتان داكنة وفاتحة، وواجهة بالإنجليزية والروسية، و**شريط روبوتات جانبي لسطح المكتب** يضم 20 صورة رمزية حية من الكرات الزجاجية، و**تطبيق PWA للهاتف / Android** قابل للتثبيت ينبّهك كلما احتاج روبوت إلى موافقة أو أنهى مهمة.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="شاشة تطبيق الويب للهاتف Deloist 0.6.9 بواجهة Liquid Glass بجانب شريط الروبوتات العائم لسطح المكتب مع شارة انتظار الموافقة">
</picture>

### فريق متعدد الوكلاء، دردشة غنية ومساحات عمل Markdown

جمّع روبوتات متخصصة (مبيعات، محرر، باحث، مساعد، مبرمج) في فرق بذاكرة مشتركة وتمرير مهام عبر الإشارة `@`. منذ الإصدار **0.6.9**، تتضمن الدردشات **بطاقات معاينة الروابط**، و**أغلفة YouTube**، و**تشغيل الفيديو المضمّن**، و**تفاعلات الرموز التعبيرية** (تعود `👍`/`👎` كتغذية راجعة في الدور التالي)، و**إرجاع المحادثة** (مع إبقاء الملفات والذاكرة سليمة)، و**الرسائل المنتظرة القابلة للتعديل** (سهم للأعلى يعيد آخر رسالة إلى مربع الكتابة)، وملاحظة نية من سطر واحد قبل العمل متعدد الخطوات.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="تمرير المهام بين الوكلاء: المحلل يمرر مهمة إلى مساعد المتجر داخل سلسلة محادثة واحدة">
</picture>

<details>
<summary><b>معاينة: عارض ملفات Markdown المدمج ومساحة عمل جاهزة لـ Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="معاينة ملف Markdown في Deloist 0.6.9 مع تبديل المعاينة/المصدر، النسخ، الفتح في VS Code، والتنزيل">
</picture>
</details>

### إطار عمل شامل لوكلاء الذكاء الاصطناعي (أكثر من 30 نموذجاً، اشتراكات، MCP وACP)

عيّن نموذجاً مختلفاً لكل روبوت — نماذج سريعة للمراقبة، ونماذج رائدة للاستدلال، ونماذج محلية للملفات الخاصة. يقلل التحميل الكسول للأدوات عبء الدور الأول بنحو **3 مرات** عبر فتح الأدوات النادرة عند الطلب فقط، وتراقب عدادات الحصص الحية **حدود الـ 5 ساعات والحدود الأسبوعية** لخطط ChatGPT وClaude وGemini مع تبديل تلقائي إلى نموذج احتياطي.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="شبكة وكلاء متعددة النماذج تدعم OpenAI وAnthropic وGoogle وDeepSeek وOllama ووكلاء البرمجة">
</picture>

| الفئة | المزودون والوكلاء المدعومون |
|---|---|
| **النماذج السحابية (LLMs)** | ChatGPT (OpenAI)، Claude (Anthropic)، Gemini (Google)، Grok (xAI)، DeepSeek، Mistral، Qwen، Kimi، YandexGPT، GigaChat، Z.ai، Perplexity، Cohere |
| **الواجهات السريعة والموجّهات** | OpenRouter، Groq، Cerebras، NVIDIA NIM، Together، Fireworks، Hugging Face |
| **الاستدلال المحلي** | Ollama، LM Studio، أي نقطة نهاية متوافقة مع OpenAI |
| **وكلاء البرمجة (ACP / CLI)** | Claude Code، Codex، Gemini CLI، OpenCode، Cursor، GitHub Copilot، Cline، Kilo Code، Goose، Amp، Qoder |
| **بروتوكولات الأدوات** | MCP (Model Context Protocol)، ACP (Agent Client Protocol) |

<details>
<summary><b>معاينة: متتبع حصص الاشتراكات الحي والتبديل الاحتياطي التلقائي</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="تتبع حي لحصص الـ 5 ساعات والحصص الأسبوعية لاشتراكات ChatGPT وClaude وGemini">
</picture>
</details>

### بطاقات الموافقة التي يفرضها التطبيق (صندوق `Needs you`)

لا يحذف الروبوت أبداً ملفات خارج مساحة عمله بصمت، ولا ينفق أموالاً، ولا ينشر منشورات، ولا يراسل أشخاصاً عبر البريد. تتوقف استدعاءات الأدوات الخطرة داخل كود Rust وتعرض **بطاقة موافقة (Approval Card)** تُظهر الأمر الخام الدقيق أو الرابط أو المستلمين أو نص البريد — ولا يمكن لحقن الموجهات (prompt injection) تجاوز هذه البوابة. تظهر البطاقات المعلقة في صندوق **Needs you** وتصمد أمام إعادة التشغيل.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="بطاقة موافقة Liquid Glass في Deloist 0.6.9 تطلب الإذن لإرسال بريد إلكتروني مع مؤشر خطورة عالٍ وزرَي رفض وسماح لمرة واحدة">
</picture>

### قواعد 51 تطبيق مراسلة ومتصفح مخصص للروبوت

تتفاعل الروبوتات مع **51 تطبيق مراسلة** (Telegram وWhatsApp وVK وMAX و47 غيرها) تحت 6 أذونات مستقلة (`read`، `join groups`، `post in groups`، `DM people`، `send files`، `delete messages`) مضبوطة على `Never` أو `Ask` أو `Allow`. ابحث في **قنوات Telegram العامة بالكلمات المفتاحية دون متصفح**. وبالنسبة للمواقع، اختر **Chrome أو Obscura أو Moli** كمتصفح مرئي للروبوت مع زر **تولّي التحكم (Take Control)** بنقرة واحدة — مع حظر صارم افتراضياً للنطاقات المصرفية والحكومية. وتمنح [إضافة Chrome/Edge مفتوحة المصدر برخصة MIT](../../extension/) وصولاً محدداً بقائمة سماح إلى متصفحك الخاص.

<details>
<summary><b>معاينة: مصفوفة السياسات لكل تطبيق مراسلة</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="قواعد أمان لكل إجراء لتطبيق Telegram و51 تطبيق مراسلة">
</picture>
</details>

<details>
<summary><b>معاينة: متصفح الروبوت المخصص مع ميزة تولّي التحكم</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="نافذة متصفح الروبوت مع زر تولّي التحكم المباشر">
</picture>
</details>

### سير العمل الدائم، اللوحة المرئية، المهام والعادات

صف المهام المتكررة مرة واحدة وشغّل سلاسل متعددة الروبوتات (`Trigger → Bot → Bot → Approval → Output`) وفق جدول زمني أو عبر لوحة مرئية. تصمد سجلات التشغيل الدائمة أمام إعادة التشغيل وتوقفات حدود المعدل دون تكرار الآثار الجانبية الخارجية بشكل أعمى. وتحلل أدوات **المهام والتذكيرات والعادات** المدمجة التذكيرات البسيطة محلياً **بتكلفة صفر من الرموز (Tokens)**.

<details>
<summary><b>معاينة: شاشة سير العمل في Deloist 0.6.9 وسلسلة الروبوتات القابلة للتوسيع</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="شاشة سير العمل في Deloist 0.6.9 تعرض سلسلة روبوتات مجدولة مع المشغّل والروبوتات والموافقة والمخرجات">
</picture>
</details>

### التعلّم الذاتي اليومي، الكتالوج ومتجر الأدوات المفتوح

مرة واحدة يومياً، تراجع الروبوتات محادثاتها لتحويل التصحيحات إلى ذاكرة Markdown نصية وتجميع المسارات المتكررة في **مجلدات مهارات** (مع `scripts/` و`references/`)، وتعرض دائماً سطراً هادئاً `Learned today` مع زر **تراجع (Undo)** بنقرة واحدة. ثبّت **فرقاً ومهارات ووكلاء وتطبيقات وأدوات وروبوتات Grok** جاهزة من الكتالوج المدمج — والمدعوم بالمتجر العام الموقّع تشفيرياً والمحدّث باستمرار **[`toolstore/`](../../toolstore/)**.

<details>
<summary><b>معاينة: كتالوج Deloist 0.6.9 (فرق جاهزة، مهارات، وكلاء، تطبيقات، أدوات وروبوتات Grok)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="كتالوج Deloist 0.6.9 يعرض تبويبات الفرق الجاهزة والمهارات والوكلاء والتطبيقات والأدوات وروبوتات Grok">
</picture>
</details>

### المشغّل السحابي الهجين 24/7، الصوت دون اتصال وقص الشاشة

- **تشغيل هجين على الحاسوب + سحابة 24/7** — انقل أي روبوت بين حاسوبك وخادم Deloist السحابي (أو مشغّل Instabox المجاني) بنقرة واحدة؛ تنتقل التعليمات والقواعد والذاكرة والروتين معه بينما تُعلّم ميزات الحاسوب فقط بوضوح.
- **تحويل الكلام إلى نص محلياً دون اتصال** — اضغط مطولاً على اختصار لوحة المفاتيح للإملاء؛ يعمل التعرف على الكلام محلياً (تنزيل لمرة واحدة ~0.5 جيجابايت للإنجليزية / ~0.6 جيجابايت للروسية، دون إنترنت ودون رسوم API).
- **محادثة صوتية دون استخدام اليدين** — ترد الروبوتات بصوت مسموع وتدعم المقاطعة الفورية أثناء الحديث.
- **قص الشاشة وإصلاح النص** — حدّد أي منطقة على الشاشة لسؤال روبوت عنها، أو أصلح النص المحدد في أي تطبيق Windows عبر اختصار.

<details>
<summary><b>معاينة: محادثة صوتية، قص الشاشة و20 صورة رمزية حية من الكرات الزجاجية</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="محادثة صوتية دون اتصال وقص شاشة مع روبوت Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="عشرون صورة رمزية متحركة من الكرات الزجاجية تُظهر حالات الروبوت الحية">
</p>
</details>

---

## حالات الاستخدام

| حالة الاستخدام | كيف يساعدك Deloist |
|---|---|
| **مساعد ذكاء اصطناعي شخصي على Windows** | فرز البريد، تلخيص المستندات، تتبع المهام والعادات دون استهلاك رموز، والتحكم عبر الصوت دون اتصال وقص الشاشة |
| **إطار عمل شامل لوكلاء الذكاء الاصطناعي** | تشغيل DeepSeek أو Claude أو ChatGPT أو Gemini أو Ollama المحلي بأدوار أولى أخف بـ 3 مرات وإحصاءات الذاكرة المؤقتة وتبديل الحصص التلقائي |
| **مقصورة قيادة متعددة الوكلاء للمطورين** | تنسيق Claude Code وCodex وGemini CLI وOpenCode وأدوات MCP عبر مساحات عمل مشتركة مع موافقات على الأوامر الخام |
| **فريق للتجارة الإلكترونية وبائعي المتاجر** | مراقبة المخزون وأسعار المنافسين والمراجعات وملخصات المبيعات الأسبوعية باستخدام مهارات [`toolstore/`](../../toolstore/) المخصصة |
| **بحث ومراقبة مؤتمتة على مدار 24/7** | نقل الروبوتات إلى مشغّل سحابي، وتشغيل سلاسل عمل مجدولة متعددة الروبوتات، والبحث في قنوات Telegram العامة، وتلقي تنبيهات الهاتف |

---

## البنية المعمارية وخصوصية البيانات

> نظرة تقنية مفصّلة: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · سياسة الأمان: **[SECURITY.md](../../SECURITY.md)**

</div>

<div dir="ltr">

```mermaid
flowchart LR
    you(["أنت: نص، صوت،<br/>قص شاشة، هاتف"]) --> team

    subgraph pc ["حاسوبك أو سحابة 24/7 (Rust + Liquid Glass)"]
        team["فريق الروبوتات<br/>أدوار · ذاكرة Markdown · مجلدات مهارات"]
        routines["سير العمل والتعلّم الذاتي اليومي<br/>سجل تشغيل دائم"] --> team
        team --> tools["ملفات · متصفح مرئي ·<br/>51 مراسلاً · MCP / ACP"]
        tools --> gate{"بوابة سياسات<br/>يفرضها Rust"}
        gate -- "مسموح" --> done(["النتيجة"])
        gate -- "اسأل" --> card["بطاقة موافقة<br/>(Needs you)"]
        card -- "سماح لمرة واحدة" --> done
    end

    team <--> models[("إطار كسول ← نموذج / وكيل CLI:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

</div>

<div dir="rtl">

- **عزل مساحة العمل** — يعمل كل روبوت بحرية داخل مجلده الخاص فقط؛ أما الكتابة الخارجية وأوامر الطرفية والإجراءات الصادرة فتمر عبر قواعد السياسات وبطاقات الموافقة.
- **أدنى خروج للبيانات** — يذهب نص الطلب فقط إلى المزود المختار لذلك الروبوت. وتُشفَّر مفاتيح API أثناء التخزين باستخدام **Windows DPAPI**.
- **شريط النظام في الخلفية + مزامنة الهاتف** — يؤدي إغلاق النافذة إلى تصغير Deloist إلى شريط النظام بينما تستمر مسارات العمل في التشغيل؛ وتبقى الأجهزة المقترنة متزامنة مع تنبيهات فورية.

---

## الأسعار: تطبيق مجاني، وأحضر نماذجك الخاصة

تطبيق Deloist **مجاني للأبد للاستخدام الشخصي والتجاري** — بلا مؤقت تجريبي، وبلا ميزات محلية مقفلة خلف الدفع.

| الوضع | التكلفة | التفاصيل |
|---|---|---|
| **نماذج مجانية ومحلية** | **$0** | **Ollama / LM Studio** محلياً على حاسوبك، بالإضافة إلى الفئات المجانية من NVIDIA NIM وGroq وGoogle AI Studio وOpenRouter وZ.ai |
| **مفتاحك أو اشتراكك الخاص** | **تسعيرة المزود** | اربط اشتراكك الحالي في **ChatGPT أو Claude أو Gemini أو DeepSeek أو Grok أو GigaChat** أو مفتاح API مباشرة |
| **Deloist Credits** | **الدفع حسب الاستخدام** | رصيد اختياري مسبق الدفع دون رسوم شهرية، مع رصيد ترحيبي عند تسجيل الدخول وباقات بخصم يصل إلى **15%** |

---

## خارطة الطريق

| الحالة | المحطة |
|---|---|
| **تم الإطلاق (0.6.x)** | واجهة Liquid Glass (سطح المكتب، الشريط الجانبي، تطبيق PWA للهاتف)، تطبيق Android (RuStore)، تجربة فورية عبر الإنترنت، مشغّل سحابي 24/7 بنقرة واحدة، تحميل كسول للأدوات أخف بـ 3 مرات، تعلّم ذاتي يومي ومجلدات مهارات، بطاقات الروابط وتفاعلات الرموز وإرجاع المحادثة، مصفوفة سياسات 51 مراسلاً، صوت دون اتصال، إضافة Chrome/Edge برخصة MIT، متجر Tool Store عام موقّع |
| **مخطط له** | **نشر وتقييمات الكتالوج المجتمعي** — مشاركة وتقييم الروبوتات والمهارات المخصصة |
| **مخطط له** | **مشغّلات الأحداث الخارجية** — بدء مسارات العمل من أحداث GitHub والبريد الإلكتروني والويب هوك |
| **مخطط له** | **نسخة macOS** — دعم أصلي لسطح المكتب إلى جانب Windows وLinux |

---

## الأسئلة الشائعة

> قائمة موسعة من 15 سؤالاً شائعاً: **[docs/FAQ.md](../FAQ.md)**

**كيف يمنع Deloist الوكلاء المستقلين من حذف الملفات أو إنفاق المال أو مراسلة جهات الاتصال؟**
يُعترض كل استدعاء أداة خطير داخل كود Rust قبل التنفيذ. داخل مجلده الخاص يعمل الروبوت بحرية؛ أما عمليات الحذف خارجه والمدفوعات والرسائل الصادرة والنشر وأوامر الطرفية فتتوقف خلف بطاقة موافقة تعرض الأمر أو الرابط أو نص البريد الدقيق. ولا يمكن لصياغة الموجه النصي تجاوز هذه البوابة.

**أين تُخزَّن بياناتي؟**
تبقى جميع الروبوتات وذاكرة Markdown ومساحات العمل والإعدادات محلياً على حاسوبك ما لم تختر نقل روبوت إلى خادم سحابي. يغادر جهازك فقط الموجه المرسل إلى المزود المحدد للروبوت. وتُشفَّر مفاتيح API عبر Windows DPAPI.

**هل يمكنني استخدام اشتراكي الحالي في ChatGPT أو Claude أو Gemini؟**
نعم. يتصل Deloist بخطط ChatGPT وClaude وGemini الحالية (بالإضافة إلى Claude Code وCodex وGemini CLI وOpenCode وCursor وCopilot)، ويعرض حصص الـ 5 ساعات والحصص الأسبوعية الحية، وينتقل تلقائياً إلى نموذج احتياطي عند بلوغ الحد.

**هل يمكنني تشغيل الروبوتات بينما حاسوبي مطفأ؟**
نعم. انقل أي روبوت إلى خادم Deloist السحابي 24/7 بنقرة واحدة (تنتقل التعليمات والقواعد والذاكرة والروتين تلقائياً) أو اربط خيار Instabox المجاني. وتصل تنبيهات الموافقة والإنجاز إلى هاتفك عبر Android أو Telegram.

**كيف يقلل التحميل الكسول للأدوات من استهلاك الرموز (Tokens)؟**
بدلاً من إرسال تعريف كل أداة مع كل رسالة، يحمّل Deloist الأدوات النادرة (سير العمل، الهاتف، العادات، الأهداف، الوسائط، أدوات مطوري المتصفح) عند الطلب فقط. هذا يجعل الدور الأول للروبوت أخف بنحو **3 مرات** ويحافظ على قدر أكبر من حصتك أو رصيدك.

**هل أحتاج إلى Docker أو Node.js أو مهارات برمجية؟**
لا. مستخدمو Windows 10/11 يثبّتون ملف `Deloist-Setup.exe` موقّعاً واحداً؛ ومستخدمو Linux يفكون ضغط أرشيف واحد. وتُثبّت الفرق والروبوتات والمهارات الجاهزة من الكتالوج المدمج بنقرة واحدة.

**ما المنصات المدعومة؟**
Windows 10/11 (الأساسي)، وLinux x86_64 (سطح مكتب تجريبي وخادم بدون واجهة `--server`)، وAndroid (RuStore)، وتطبيق PWA قابل للتثبيت للهاتف وسطح المكتب، وتجربة فورية عبر المتصفح. نظام macOS غير مدعوم بعد.

**هل Deloist مفتوح المصدر؟**
إضافة متصفح Chrome/Edge في [`extension/`](../../extension/) مفتوحة المصدر بموجب **رخصة MIT**. أما تطبيق سطح المكتب في الإصدارات (Releases) فهو برمجية مملوكة، ومجانية للأبد للاستخدام الشخصي والتجاري.

---

## التوثيق وزواحف الذكاء الاصطناعي

- **[llms.txt](../../llms.txt)** — نظرة عامة موجزة قابلة للقراءة آلياً لمساعدي الذكاء الاصطناعي ومحركات البحث
- **[llms-full.txt](../../llms-full.txt)** — ملف تعريفي متكامل ومستقل لأنظمة RAG ومحركات الإجابة بالذكاء الاصطناعي
- **[docs/COMPARISON.md](../COMPARISON.md)** — مقارنة مفصّلة مقابل OpenClaw وGrok Bot وClaude Duet وOpenAI dots وClaude Cowork وHermes Agent والأدوات المستضافة ذاتياً
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — بنية Rust، واجهة Liquid Glass، التحميل الكسول للأدوات، بوابة السياسات ومشغّل السحابة 24/7
- **[docs/FAQ.md](../FAQ.md)** — 15 إجابة مباشرة وموجزة
- **[CITATION.cff](../../CITATION.cff)** — بيانات استشهاد مهيكلة
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — سجل الإصدارات الكامل
- **[SECURITY.md](../../SECURITY.md)** — الإفصاح عن الثغرات الأمنية وحدود الثقة

## الملاحظات والمجتمع

- [الإبلاغ عن خطأ](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [طلب ميزة](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [نقاشات GitHub](https://github.com/deloist/deloist/discussions)
- المجتمع والدعم: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> البلاغات عامة — أزل مفاتيح API وكلمات المرور والبيانات الشخصية قبل النشر. أبلغ عن الثغرات الأمنية بشكل خاص إلى support@deloist.com (انظر [SECURITY.md](../../SECURITY.md)).

## الترخيص وإضافة المتصفح مفتوحة المصدر

- **إضافة متصفح Chrome / Edge** في [`extension/`](../../extension/) **مفتوحة المصدر بموجب [رخصة MIT](../../extension/LICENSE)**.
- **تطبيق سطح المكتب Deloist** في [الإصدارات (Releases)](https://github.com/deloist/deloist/releases) هو برمجية مملوكة، **مجانية لأي استخدام بما في ذلك الاستخدام التجاري وللأعمال** بموجب [شروط استخدام Deloist](https://deloist.com/terms) (انظر [LICENSE](../../LICENSE)).
- إسنادات الطرف الثالث: [NOTICE](../../NOTICE) و[`THIRD_PARTY/`](../../THIRD_PARTY/).

## سجل النجوم

إذا وفّر لك Deloist الوقت، فكّر في منحه ⭐ — فهذا يساعد المزيد من مستخدمي Windows وLinux وAndroid على اكتشاف بديل أصلي يعمل محلياً أولاً.

[![مخطط سجل النجوم](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

</div>

<div align="center" dir="rtl">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · شعارات المزودين مملوكة لأصحابها وتُعرض فقط لتحديد التكاملات المدعومة</sub>
</div>
