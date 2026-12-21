<div align="center" dir="rtl">

<img src="../images/bots.webp" width="380" alt="בוטי הבינה המלאכותית של Deloist: כדורי זכוכית עם עיניים זוהרות שמחייכים, חושבים, מחפשים וישנים">

# Deloist

**צוות סוכני AI מקומי-תחילה (Local-first) ומעטפת סוכני AI אוניברסלית — בנוי ב-Rust עם ממשק Liquid Glass.**<br>
אפליקציות נייטיב עבור **Windows 10/11, Linux (בטא), Android וענן 24/7** — החלופה ל-**OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork** ו-**Muse**.

הפעילו צוות מתמשך של סוכני AI על גבי **המודלים והמנויים שלכם** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP ו-ACP) — עם **סבב ראשון קל פי 3**, **כרטיסי אישור שנאכפים על ידי האפליקציה**, **51 כללי מסנג'ר**, **שליטה ייעודית בדפדפן**, **למידה עצמית יומית**, **קול לא מקוון** ו**זיכרון Markdown תואם Obsidian**.

[![גרסה אחרונה](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![הורדות](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![פלטפורמות](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#התחלה-מהירה-windows-linux-android-ו-web)
[![בנוי ב-Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#ארכיטקטורה-ופרטיות-נתונים)
[![אפליקציה חינמית](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#תמחור-אפליקציה-חינמית-הביאו-מודלים-משלכם)
[![כוכבי GitHub](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ הורדה ל-Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 נסו אונליין (ללא התקנה)](https://my.deloist.com/cloud)** ·
**[Linux (בטא)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[אתר אינטרנט](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[יומן שינויים](../../CHANGELOG.en.md) ·
[השוואה](../COMPARISON.md) ·
[ארכיטקטורה](../ARCHITECTURE.md) ·
[שאלות נפוצות](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[למה Deloist](#למה-deloist) · [השוואה](#השוואה) · [התחלה מהירה](#התחלה-מהירה-windows-linux-android-ו-web) · [יכולות מרכזיות](#יכולות-מרכזיות) · [תרחישי שימוש](#תרחישי-שימוש) · [ארכיטקטורה](#ארכיטקטורה-ופרטיות-נתונים) · [תמחור](#תמחור-אפליקציה-חינמית-הביאו-מודלים-משלכם) · [מפת דרכים](#מפת-דרכים) · [שאלות נפוצות](#שאלות-נפוצות)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="אפליקציית שולחן העבודה Deloist 0.6.9 בעיצוב Liquid Glass: סרגל צד של צוות מרובה סוכנים, יומן עבודה מורחב, תשובת Markdown עם תגובות אימוג'י ושדה כתיבה נקי">
</picture>

<div dir="rtl">

## למה Deloist

רוב כלי סוכני ה-AI כופים פשרה גרועה: **בוטים סגורים בענן** נועלים אתכם לספק אחד ושומרים את הנתונים שלכם על השרתים שלהם, בעוד **פלטפורמות באירוח עצמי** דורשות Docker, Postgres, Node 24 והגדרות טרמינל שבריריות.

**Deloist** היא **אפליקציית Rust נייטיב יחידה** עם ממשק **Liquid Glass** מודרני (WebView2 ב-Windows, WebKitGTK ב-Linux, מצב `--server` ללא ממשק, PWA לנייד ואפליקציית Android) שמריצה **צוות מרובה-סוכנים מתמשך על המחשב שלכם — או 24/7 בענן**:

- **אפס תקורת תשתית** — התקינו קובץ `.exe` חתום אחד (בלי Docker, בלי ניפוח Electron, בלי Postgres) או פתחו את ההתנסות המיידית בדפדפן ללא התקנה כלל.
- **מעטפת סוכני AI אוניברסלית (סבב ראשון קל פי 3)** — טעינת כלים עצלה שולפת כלים נדירים לפי דרישה במקום לנפח כל פרומפט, ונתוני מטמון פרומפט חיים שומרים על ריצות ארוכות מהירות וזולות.
- **כל מודל וסוכן קוד בצוות אחד** — שלבו ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio, בנוסף ל-**Claude Code, Codex, Gemini CLI, Cursor, OpenCode** דרך **MCP** ו-**ACP** עם מעקב חי אחר מכסות 5 שעות ומכסות שבועיות ומעבר אוטומטי לגיבוי.
- **בטיחות Human-in-the-loop שנאכפת על ידי האפליקציה** — סביבת הריצה של Rust (ולעולם לא הפרומפט) משהה מחיקות, תשלומים, הודעות יוצאות ופקודות מעטפת מאחורי **כרטיסי אישור (Approval Cards)** עם תצוגה מקדימה גולמית מדויקת.
- **היברידי: מחשב אישי + ענן 24/7** — שמרו קבצים פרטיים וקול לא מקוון אצלכם מקומית, או העבירו כל בוט לשרת ענן 24/7 בלחיצה אחת כשהמחשב כבוי.
- **למידה עצמית יומית וזיכרון מוכן ל-Obsidian** — בוטים סוקרים שיחות יומיות כדי לעדכן זיכרון `.md` פשוט ולשמור תיקיות מיומנות לשימוש חוזר (עם סקריפטים והפניות), כל אחת עם כפתור **ביטול (Undo)** בלחיצה אחת.

---

## השוואה

> פירוט מלא תכונה אחר תכונה: **[docs/COMPARISON.md](../COMPARISON.md)**

| יכולת | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw ופלטפורמות אירוח עצמי** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **התקנה וסביבת ריצה** | **Rust נייטיב + Liquid Glass** (`.exe`, Linux בטא, Android, PWA; ללא Docker) | ענן SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 והתנסות אונליין** | **התנסות ווב מיידית + מריץ ענן 24/7 בלחיצה אחת** | ענן SaaS | VPS / קונטיינר בניהול עצמי |
| **מודלים ותוכניות אישיות (BYO)** | **מעל 30 ספקים, Ollama/LM Studio, תוכניות ChatGPT/Claude/Gemini אישיות + גיבוי** | נעול לספק אחד | ריבוי מודלים / סוכני CLI |
| **יעילות המעטפת** | **טעינת כלים עצלה (סבב ראשון קל פי 3)** + נתוני פגיעת מטמון | מנוהל על ידי הספק | לרוב שולח סכמות מלאות בכל סבב |
| **סוכני קוד (ACP / MCP)** | **מובנה** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | מוגבל / ספק בלבד | משתנה לפי פרויקט |
| **כרטיסי אישור (HITL)** | **שער שנאכף ב-Rust** (פקודה/כתובת/דוא"ל מדויקים; שגרות לילה לפי כללים בלבד) | בסיסי או לא קיים | משתנה (לרוב ללא הגבלה בקונטיינר) |
| **גדרות בטיחות למסנג'ר** | **51 אפליקציות מסרים × 6 כללים לפעולה** (`Never / Ask / Allow`) | מוגבל | מעט ערוצים, הרשאות גסות |
| **דפדפן ייעודי** | **Chrome/Obscura/Moli גלוי + Take Control + תוסף MIT** | דפדפן ענן | דפדפן קונטיינר / VNC |
| **קול לא מקוון ולכידת מסך** | **זיהוי דיבור מקומי לא מקוון**, TTS ללא ידיים + קטיעה, גזירת מסך | ענן בלבד | בעיקר טקסט בלבד |
| **זיכרון ולמידה** | **Markdown פשוט (Obsidian) + למידה עצמית יומית ותיקיות מיומנות** | זיכרון ענן אטום | מסד נתונים או קבצים מעורבים |
| **מחיר** | **אפליקציה חינמית** (אישי ועסקי) + BYOM או **Credits** לפי שימוש | מנוי ספק בתשלום | קוד פתוח חינמי / אירוח בתשלום |

---

## התחלה מהירה (Windows, Linux, Android ו-Web)

### Windows 10 / 11 (מומלץ)
1. הורידו את תוכנית ההתקנה החתומה: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 מגיע מובנה עם Windows 11).
2. חברו כל מודל: **מסלולים חינמיים** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **Ollama / LM Studio מקומי**, **מנוי או מפתח API משלכם של ChatGPT / Claude / Gemini**, או יתרת **Deloist Credits** בתשלום מראש.
3. התקינו צוות, בוט או מיומנות מוכנים מתוך **הקטלוג (Catalog)** בלחיצה אחת ותנו את המשימה הראשונה בטקסט או בקול.

### נסו אונליין (ללא התקנה)
- הפעילו את סביבת העבודה Liquid Glass ישירות בדפדפן: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (רוסית: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (בטא) ו-Android
- **שולחן עבודה Linux** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **שרת Linux ללא ממשק** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **בדיקות אימות:** מתפרסמות בקובץ `SHA256SUMS-linux.txt` בכל מהדורה.
- **Android ו-PWA:** התקינו את אפליקציית Android דרך RuStore, או התקינו את Deloist כ-PWA ב-iPhone, Android ובמחשב לקבלת התראות דחיפה חיות.

עדכונים חתומים דיגיטלית ומותקנים בלחיצה אחת מתוך האפליקציה.

---

## יכולות מרכזיות

### ממשק Liquid Glass בכל מקום (שולחן עבודה, דוק בוטים ונייד)

האפליקציה כולה חולקת ממשק **Liquid Glass** אחיד הבנוי עם React 19 ו-Tailwind v4 — **תצוגה פשוטה** לעבודה יומיומית רגועה, **תצוגה מלאה** למשתמשים מתקדמים, ערכות נושא כהה ובהירה, ממשק באנגלית וברוסית, **דוק בוטים צדדי לשולחן העבודה** עם 20 אווטארים חיים של כדורי זכוכית, ו**אפליקציית PWA לנייד / Android** הניתנת להתקנה שמתריעה בכל פעם שבוט זקוק לאישור או מסיים משימה.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="תצוגת PWA לנייד של Deloist 0.6.9 Liquid Glass לצד דוק הבוטים הצף לשולחן העבודה עם תג המתנה לאישור">
</picture>

### צוות מרובה סוכנים, צ'אט עשיר וסביבות עבודה ב-Markdown

קבצו בוטים מתמחים (מכירות, עורך, חוקר, עוזר, מתכנת) לצוותים עם זיכרון משותף והעברות משימה באמצעות אזכור `@`. החל מגרסה **0.6.9**, צ'אטים כוללים **כרטיסי תצוגה מקדימה של קישורים**, **תמונות נושא מ-YouTube**, **ניגון וידאו מוטמע**, **תגובות אימוג'י** (`👍`/`👎` מוזנות חזרה לסבב הבא), **הרצת שיחה אחורה** (משאיר קבצים וזיכרון שלמים), **הודעות בתור הניתנות לעריכה** (חץ למעלה מחזיר את האחרונה לשדה הכתיבה), והערת כוונה בת שורה אחת לפני עבודה מרובת שלבים.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="העברת משימה בין סוכנים: האנליסט מעביר משימה לעוזר החנות בתוך שרשור אחד">
</picture>

<details>
<summary><b>תצוגה מקדימה: מציג קובצי Markdown מובנה וסביבת עבודה מוכנה ל-Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="תצוגה מקדימה של קובץ Markdown ב-Deloist 0.6.9 עם מתג Preview/Source, העתקה, פתיחה ב-VS Code והורדה">
</picture>
</details>

### מעטפת סוכני AI אוניברסלית (מעל 30 מודלים, מנויים, MCP ו-ACP)

הקצו מודל שונה לכל בוט — מודלים מהירים לניטור, מודלים מתקדמים להסקה ומודלים מקומיים לקבצים פרטיים. טעינת כלים עצלה מקטינה את תקורת הסבב הראשון בערך **פי 3** באמצעות פתיחת כלים נדירים רק לפי בקשה, ומדי מכסה חיים עוקבים אחר **מגבלות 5 שעות ומגבלות שבועיות** עבור תוכניות ChatGPT, Claude ו-Gemini עם מעבר אוטומטי למודל גיבוי.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="רשת סוכנים מרובת מודלים התומכת ב-OpenAI, Anthropic, Google, DeepSeek, Ollama וסוכני קוד">
</picture>

| קטגוריה | ספקים וסוכנים נתמכים |
|---|---|
| **מודלי LLM בענן** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **ממשקי API מהירים ונתבים** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **הסקה מקומית** | Ollama, LM Studio, כל נקודת קצה תואמת OpenAI |
| **סוכני קוד (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **פרוטוקולי כלים** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>תצוגה מקדימה: מעקב מכסות מנוי חי ומעבר אוטומטי לגיבוי</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="מעקב חי אחר מכסות 5 שעות ושבועיות למנויי ChatGPT, Claude ו-Gemini">
</picture>
</details>

### כרטיסי אישור שנאכפים על ידי האפליקציה (תיבת `Needs you`)

בוט לעולם אינו מוחק בשקט קבצים מחוץ לסביבת העבודה שלו, אינו מוציא כסף, אינו מפרסם פוסטים ואינו שולח דוא"ל לאנשים. קריאות כלים מסוכנות נעצרות בתוך קוד Rust ומציגות **כרטיס אישור (Approval Card)** המציג את הפקודה הגולמית המדויקת, הכתובת, הנמענים או גוף ההודעה — הזרקת פרומפט לא יכולה לעקוף את השער הזה. כרטיסים ממתינים מופיעים בתיבת **Needs you** ושורדים הפעלה מחדש.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="כרטיס אישור Liquid Glass ב-Deloist 0.6.9 המבקש לשלוח דוא&quot;ל עם מחוון סיכון גבוה וכפתורי דחייה ואישור חד-פעמי">
</picture>

### כללים ל-51 אפליקציות מסרים ודפדפן בוט ייעודי

בוטים מתקשרים עם **51 אפליקציות מסרים** (Telegram, WhatsApp, VK, MAX ו-47 נוספות) תחת 6 הרשאות עצמאיות (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) המוגדרות ל-`Never`, `Ask` או `Allow`. חפשו **ערוצי Telegram ציבוריים לפי מילת מפתח ללא דפדפן**. עבור אתרי אינטרנט, בחרו ב-**Chrome, Obscura או Moli** כדפדפן הגלוי של הבוט עם **Take Control** בלחיצה אחת — דומיינים בנקאיים וממשלתיים חסומים בקשיחות כברירת מחדל. [תוסף Chrome/Edge בקוד פתוח ברישיון MIT](../../extension/) אופציונלי מעניק גישה מבוקרת מרשימת היתר לדפדפן שלכם.

<details>
<summary><b>תצוגה מקדימה: מטריצת מדיניות לכל אפליקציית מסרים</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="כללי אבטחה לפי פעולה עבור Telegram ו-51 אפליקציות מסרים">
</picture>
</details>

<details>
<summary><b>תצוגה מקדימה: דפדפן בוט ייעודי עם Take Control</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="חלון דפדפן הבוט עם כפתור Take control חי">
</picture>
</details>

### תהליכי עבודה עמידים, קנבס חזותי, משימות והרגלים

תארו עבודות חוזרות פעם אחת והריצו שרשראות מרובות בוטים (`Trigger → Bot → Bot → Approval → Output`) לפי לוח זמנים או דרך קנבס חזותי. יומני ריצה עמידים שורדים הפעלה מחדש והשהיות של מגבלות קצב מבלי לחזור בעיוורון על תופעות לוואי חיצוניות. **משימות, תזכורות והרגלים** מובנים מנתחים תזכורות פשוטות מקומית ב**עלות של אפס טוקנים**.

<details>
<summary><b>תצוגה מקדימה: מסך תהליכי העבודה של Deloist 0.6.9 ושרשרת בוטים מתרחבת</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="מסך תהליכי העבודה ב-Deloist 0.6.9 המציג שרשרת בוטים מתוזמנת עם טריגר, בוטים, אישור ופלט">
</picture>
</details>

### למידה עצמית יומית, קטלוג וחנות כלים פתוחה

פעם ביום בוטים סוקרים את השיחות שלהם כדי להפוך תיקונים לזיכרון Markdown פשוט ולארוז תהליכי עבודה חוזרים ב**תיקיות מיומנות** (עם `scripts/` ו-`references/`), ותמיד מציגים שורת `Learned today` שקטה עם **ביטול (Undo)** בלחיצה אחת. התקינו **צוותים, מיומנויות, סוכנים, אפליקציות, כלים ובוטי Grok** מוכנים מהקטלוג המובנה — המגובה ב**[`toolstore/`](../../toolstore/)** הציבורי, המתעדכן ברציפות וחתום קריפטוגרפית.

<details>
<summary><b>תצוגה מקדימה: קטלוג Deloist 0.6.9 (צוותים מוכנים, מיומנויות, סוכנים, אפליקציות, כלים ובוטי Grok)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="קטלוג Deloist 0.6.9 המציג לשוניות Ready teams, Skills, Agents, Apps, Tools ו-Grok bots">
</picture>
</details>

### מריץ ענן היברידי 24/7, קול לא מקוון ולכידת מסך

- **היברידי: מחשב אישי + מריץ ענן 24/7** — העבירו כל בוט בין המחשב שלכם לשרת ענן של Deloist (או מריץ Instabox החינמי) בלחיצה אחת; הוראות, כללים, זיכרון ושגרות עוברים יחד איתו, בעוד תכונות למחשב בלבד מסומנות בבירור.
- **STT מקומי לא מקוון** — החזיקו מקש קיצור להכתבה; זיהוי הדיבור פועל מקומית (הורדה חד-פעמית של כ-0.5 GB באנגלית / כ-0.6 GB ברוסית, אפס אינטרנט, אפס עלות API).
- **שיחה קולית ללא ידיים** — בוטים עונים בקול ותומכים בקטיעה באמצע הדיבור (barge-in).
- **לכידת מסך ותיקון טקסט** — סמנו כל אזור במסך כדי לשאול בוט עליו, או תקנו טקסט מסומן בכל אפליקציית Windows באמצעות קיצור דרך.

<details>
<summary><b>תצוגה מקדימה: שיחה קולית, לכידת מסך ו-20 אווטארים חיים של כדורי זכוכית</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="שיחה קולית לא מקוונת ולכידת מסך עם בוט של Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="עשרים אווטארים מונפשים של כדורי זכוכית המציגים מצבי בוט חיים">
</p>
</details>

---

## תרחישי שימוש

| תרחיש שימוש | כיצד Deloist עוזר |
|---|---|
| **עוזר AI אישי ב-Windows** | מיון דוא"ל, סיכום מסמכים, מעקב משימות/הרגלים באפס טוקנים, שליטה באמצעות קול לא מקוון ולכידת מסך |
| **מעטפת סוכני AI אוניברסלית** | הרצת DeepSeek, Claude, ChatGPT, Gemini או Ollama מקומי עם סבב ראשון קל פי 3, נתוני מטמון ומעבר מכסות אוטומטי |
| **קוקפיט מרובה סוכנים למפתחים** | תזמור Claude Code, Codex, Gemini CLI, OpenCode וכלי MCP בסביבות עבודה משותפות עם אישורי פקודות גולמיות |
| **צוות מסחר אלקטרוני ומוכרים בזירות מסחר** | ניטור מלאי, מחירי מתחרים, ביקורות וסיכומי מכירות שבועיים באמצעות מיומנויות [`toolstore/`](../../toolstore/) ייעודיות |
| **מחקר וניטור אוטומטיים 24/7** | העברת בוטים למריץ ענן, הרצת תהליכי עבודה מתוזמנים מרובי בוטים, חיפוש בערוצי Telegram ציבוריים, קבלת התראות דחיפה לנייד |

---

## ארכיטקטורה ופרטיות נתונים

> סקירה טכנית מפורטת: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · מדיניות אבטחה: **[SECURITY.md](../../SECURITY.md)**

</div>

<div dir="ltr">

```mermaid
flowchart LR
    you(["אתם: טקסט, קול,<br/>לכידת מסך, נייד"]) --> team

    subgraph pc ["המחשב שלכם או ענן 24/7 (Rust + Liquid Glass)"]
        team["צוות בוטים<br/>תפקידים · זיכרון Markdown · תיקיות מיומנות"]
        routines["תהליכי עבודה ולמידה עצמית יומית<br/>יומן ריצה עמיד"] --> team
        team --> tools["קבצים · דפדפן גלוי ·<br/>51 מסנג'רים · MCP / ACP"]
        tools --> gate{"שער מדיניות<br/>נאכף ב-Rust"}
        gate -- "מותר" --> done(["תוצאה"])
        gate -- "שאל" --> card["כרטיס אישור<br/>(Needs you)"]
        card -- "אשר פעם אחת" --> done
    end

    team <--> models[("מעטפת עצלה ← מודל / סוכן CLI:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

</div>

<div dir="rtl">

- **בידוד סביבת העבודה** — כל בוט פועל בחופשיות רק בתוך התיקייה שלו; כתיבה חיצונית, פקודות מעטפת ופעולות יוצאות עוברות דרך כללי מדיניות וכרטיסי אישור.
- **יציאת נתונים מינימלית** — טקסט הבקשה נשלח רק לספק שנבחר עבור אותו בוט. מפתחות API מוצפנים במנוחה באמצעות **Windows DPAPI**.
- **מגש רקע + סנכרון נייד** — סגירת החלון ממזערת את Deloist למגש המערכת בזמן שתהליכי העבודה רצים; מכשירים מצומדים נשארים מסונכרנים עם התראות דחיפה.

---

## תמחור: אפליקציה חינמית, הביאו מודלים משלכם

אפליקציית Deloist **חינמית לתמיד לשימוש אישי ועסקי כאחד** — ללא טיימר ניסיון וללא תכונות מקומיות נעולות בתשלום.

| מצב | עלות | פרטים |
|---|---|---|
| **מודלים חינמיים ומקומיים** | **$0** | **Ollama / LM Studio** מקומית על המחשב שלכם, בנוסף למסלולים חינמיים מ-NVIDIA NIM, Groq, Google AI Studio, OpenRouter ו-Z.ai |
| **המפתח או המנוי שלכם** | **תעריף הספק** | חברו ישירות את מנוי **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** הקיים שלכם או מפתח API |
| **Deloist Credits** | **תשלום לפי שימוש** | יתרת קרדיט משולמת מראש אופציונלית ללא דמי מנוי חודשיים, קרדיט קבלת פנים בהתחברות וחבילות בעד **15% הנחה** |

---

## מפת דרכים

| סטטוס | אבן דרך |
|---|---|
| **שוחרר (0.6.x)** | ממשק Liquid Glass (שולחן עבודה, דוק, PWA לנייד), אפליקציית Android (RuStore), התנסות אונליין מיידית, מריץ ענן 24/7 בלחיצה אחת, טעינת כלים עצלה קלה פי 3, למידה עצמית יומית ותיקיות מיומנות, כרטיסי קישורים ותגובות אימוג'י והרצה אחורה, מטריצת מדיניות ל-51 מסנג'רים, קול לא מקוון, תוסף Chrome/Edge ברישיון MIT, Tool Store ציבורי חתום |
| **מתוכנן** | **פרסום ודירוגים בקטלוג הקהילה** — שיתוף ודירוג של בוטים ומיומנויות מותאמים אישית |
| **מתוכנן** | **טריגרים לאירועים חיצוניים** — הפעלת תהליכי עבודה מאירועי GitHub, דוא"ל ו-webhook |
| **מתוכנן** | **גרסת macOS** — תמיכת שולחן עבודה נייטיב מעבר ל-Windows ו-Linux |

---

## שאלות נפוצות

> שאלות נפוצות מורחבות עם 15 שאלות: **[docs/FAQ.md](../FAQ.md)**

**כיצד Deloist מונעת מסוכנים אוטונומיים למחוק קבצים, לבזבז כסף או לשלוח הודעות לאנשי קשר?**
כל קריאת כלי מסוכנת מיורטת בקוד Rust לפני הביצוע. בתוך התיקייה שלו הבוט עובד בחופשיות; מחיקות מחוצה לה, תשלומים, הודעות יוצאות, פרסומים ופקודות מעטפת נעצרות מאחורי כרטיס אישור המציג את הפקודה, הכתובת או גוף הדוא"ל המדויקים. ניסוח הפרומפט אינו יכול לעקוף שער זה.

**היכן הנתונים שלי נשמרים?**
כל הבוטים, זיכרון ה-Markdown, סביבות העבודה וההגדרות נשארים מקומית על המחשב שלכם, אלא אם תבחרו להעביר בוט לשרת ענן. רק הפרומפט שנשלח לספק הנבחר של הבוט עוזב את המכונה שלכם. מפתחות API מוצפנים באמצעות Windows DPAPI.

**האם אוכל להשתמש במנוי ChatGPT, Claude או Gemini הקיים שלי?**
כן. Deloist מתחברת לתוכניות ChatGPT, Claude ו-Gemini קיימות (ובנוסף ל-Claude Code, Codex, Gemini CLI, OpenCode, Cursor ו-Copilot), מציגה מכסות חיות ל-5 שעות ומכסות שבועיות, ועוברת אוטומטית למודל גיבוי כשמגיעים למגבלה.

**האם אוכל להריץ בוטים כשהמחשב שלי כבוי?**
כן. העבירו כל בוט לשרת הענן 24/7 של Deloist בלחיצה אחת (הוראות, כללים, זיכרון ושגרות עוברים אוטומטית) או חברו את אפשרות Instabox החינמית. התראות אישור והשלמה מגיעות לטלפון שלכם דרך Android או Telegram.

**כיצד טעינת כלים עצלה מפחיתה את השימוש בטוקנים?**
במקום לשלוח כל הגדרת כלי בכל הודעה, Deloist טוענת כלים נדירים (תהליכי עבודה, טלפון, הרגלים, יעדים, מדיה, כלי פיתוח לדפדפן) לפי בקשה. הדבר הופך את הסבב הראשון של הבוט לקל בערך **פי 3** ושומר על יותר מהמכסה או הקרדיטים שלכם.

**האם אני צריך Docker, Node.js או כישורי תכנות?**
לא. משתמשי Windows 10/11 מתקינים קובץ `Deloist-Setup.exe` חתום אחד; משתמשי Linux מחלצים ארכיון יחיד. צוותים, בוטים ומיומנויות מוכנים מותקנים מהקטלוג המובנה בלחיצה אחת.

**אילו פלטפורמות נתמכות?**
Windows 10/11 (ראשי), Linux x86_64 (שולחן עבודה בטא ו-`--server` ללא ממשק), Android (RuStore), PWA ניתן להתקנה לנייד/שולחן עבודה והתנסות מיידית בדפדפן. macOS אינו נתמך עדיין.

**האם Deloist היא קוד פתוח?**
תוסף הדפדפן ל-Chrome/Edge ב-[`extension/`](../../extension/) הוא בקוד פתוח תחת **רישיון MIT**. אפליקציית שולחן העבודה ב-Releases היא תוכנה קניינית, חינמית לתמיד לשימוש אישי ומסחרי כאחד.

---

## תיעוד וזוחלי AI

- **[llms.txt](../../llms.txt)** — סקירה תמציתית קריאה למכונה עבור עוזרי AI ומנועי חיפוש
- **[llms-full.txt](../../llms-full.txt)** — תיק מלא ועצמאי עבור RAG ומנועי תשובות AI
- **[docs/COMPARISON.md](../COMPARISON.md)** — השוואה מפורטת מול OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent וכלים באירוח עצמי
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — ארכיטקטורת Rust, ממשק Liquid Glass, טעינת כלים עצלה, שער מדיניות ומריץ ענן 24/7
- **[docs/FAQ.md](../FAQ.md)** — 15 תשובות תמציתיות וישירות
- **[CITATION.cff](../../CITATION.cff)** — מטא-דאטה מובנה לציטוט
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — היסטוריית גרסאות מלאה
- **[SECURITY.md](../../SECURITY.md)** — חשיפת פגיעויות וגבולות אמון

## משוב וקהילה

- [דיווח על באג](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [בקשת תכונה](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [דיוני GitHub](https://github.com/deloist/deloist/discussions)
- קהילה ותמיכה: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> תקלות (Issues) הן ציבוריות — הסירו מפתחות API, סיסמאות ונתונים אישיים לפני הפרסום. דווחו על פגיעויות אבטחה באופן פרטי אל support@deloist.com (ראו [SECURITY.md](../../SECURITY.md)).

## רישיון ותוסף דפדפן בקוד פתוח

- **תוסף הדפדפן ל-Chrome / Edge** ב-[`extension/`](../../extension/) הוא **קוד פתוח תחת [רישיון MIT](../../extension/LICENSE)**.
- **אפליקציית שולחן העבודה Deloist** ב-[Releases](https://github.com/deloist/deloist/releases) היא תוכנה קניינית, **חינמית לכל שימוש כולל שימוש מסחרי ועסקי** תחת [תנאי השימוש של Deloist](https://deloist.com/terms) (ראו [LICENSE](../../LICENSE)).
- ייחוסי צד שלישי: [NOTICE](../../NOTICE) ו-[`THIRD_PARTY/`](../../THIRD_PARTY/).

## היסטוריית כוכבים

אם Deloist חוסכת לכם זמן, שקלו לתת לה ⭐ — זה עוזר ליותר משתמשי Windows, Linux ו-Android לגלות חלופה נייטיב ומקומית-תחילה.

[![גרף היסטוריית כוכבים](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

</div>

<div align="center" dir="rtl">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · סמלי הספקים שייכים לבעליהם החוקיים ומוצגים אך ורק לצורך זיהוי שילובים נתמכים</sub>
</div>
