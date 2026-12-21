<div align="center">

<img src="../images/bots.webp" width="380" alt="Deloist AI बॉट: चमकती आँखों वाले कांच के गोले जो मुस्कुराते, सोचते, खोजते और सोते हैं">

# Deloist

**लोकल-फर्स्ट AI एजेंट टीम और यूनिवर्सल AI एजेंट हार्नेस — Liquid Glass UI के साथ Rust में निर्मित।**<br>
**Windows 10/11, Linux (बीटा), Android और 24/7 Cloud** के लिए नेटिव ऐप — **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork**, और **Muse** का विकल्प।

**अपने खुद के मॉडल और सब्सक्रिप्शन** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP और ACP) पर AI एजेंट्स की एक स्थायी टीम चलाएँ — **3× हल्के पहले टर्न**, **ऐप-द्वारा लागू स्वीकृति कार्ड (Approval Cards)**, **51 मैसेंजर नियम**, **समर्पित ब्राउज़र नियंत्रण**, **दैनिक स्व-शिक्षण**, **ऑफलाइन वॉइस**, और **Obsidian-संगत Markdown मेमोरी** के साथ।

[![नवीनतम रिलीज़](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![डाउनलोड](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![प्लेटफ़ॉर्म](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#क्विक-स्टार्ट-windows-linux-android-और-वेब)
[![Rust में निर्मित](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#आर्किटेक्चर-और-डेटा-गोपनीयता)
[![मुफ़्त ऐप](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#मूल्य-निर्धारण-मुफ़्त-ऐप-अपने-मॉडल-लाएँ)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Windows के लिए डाउनलोड करें](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 ऑनलाइन आज़माएँ (बिना इंस्टॉल)](https://my.deloist.com/cloud)** ·
**[Linux (बीटा)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[वेबसाइट](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[चेंजलॉग](../../CHANGELOG.en.md) ·
[तुलना](../COMPARISON.md) ·
[आर्किटेक्चर](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Deloist क्यों](#deloist-क्यों) · [तुलना](#तुलना) · [क्विक स्टार्ट](#क्विक-स्टार्ट-windows-linux-android-और-वेब) · [क्षमताएँ](#प्रमुख-क्षमताएँ) · [उपयोग के मामले](#उपयोग-के-मामले) · [आर्किटेक्चर](#आर्किटेक्चर-और-डेटा-गोपनीयता) · [मूल्य निर्धारण](#मूल्य-निर्धारण-मुफ़्त-ऐप-अपने-मॉडल-लाएँ) · [रोडमैप](#रोडमैप) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Deloist 0.6.9 Liquid Glass डेस्कटॉप ऐप: मल्टी-एजेंट टीम साइडबार, विस्तृत कार्य लॉग, इमोजी प्रतिक्रियाओं के साथ Markdown उत्तर, और साफ़ कंपोज़र">
</picture>

## Deloist क्यों

अधिकांश AI एजेंट टूल एक खराब समझौता करने पर मजबूर करते हैं: **बंद क्लाउड बॉट** आपको एक ही विक्रेता से बाँध देते हैं और आपका डेटा अपने सर्वर पर रखते हैं, जबकि **सेल्फ-होस्टेड प्लेटफ़ॉर्म** Docker, Postgres, Node 24 और नाज़ुक टर्मिनल सेटअप की माँग करते हैं।

**Deloist** आधुनिक **Liquid Glass UI** (Windows पर WebView2, Linux पर WebKitGTK, हेडलेस `--server`, मोबाइल PWA, और Android ऐप) के साथ एक **एकल नेटिव Rust एप्लिकेशन** है जो **आपके PC पर — या क्लाउड में 24/7** एक **स्थायी मल्टी-एजेंट टीम** चलाता है:

- **शून्य इन्फ्रास्ट्रक्चर झंझट** — एक हस्ताक्षरित `.exe` इंस्टॉल करें (कोई Docker नहीं, कोई Electron बोझ नहीं, कोई Postgres नहीं) या बिना किसी इंस्टॉलेशन के तुरंत ब्राउज़र ट्रायल खोलें।
- **यूनिवर्सल AI एजेंट हार्नेस (3× हल्का पहला टर्न)** — लेज़ी टूल लोडिंग हर प्रॉम्प्ट को भारी बनाने के बजाय दुर्लभ टूल्स को ज़रूरत पड़ने पर ही लाती है, और लाइव प्रॉम्प्ट-कैश आँकड़े लंबे रन को तेज़ और किफ़ायती बनाए रखते हैं।
- **एक टीम में कोई भी मॉडल और कोडिंग एजेंट** — लाइव 5-घंटे/साप्ताहिक कोटा ट्रैकिंग और स्वचालित फेलओवर के साथ ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio, तथा **MCP** और **ACP** के ज़रिए **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** को मिलाएँ।
- **ऐप-द्वारा लागू ह्यूमन-इन-द-लूप सुरक्षा** — Rust रनटाइम (कभी प्रॉम्प्ट नहीं) फ़ाइल हटाने, भुगतान, आउटबाउंड संदेशों और शेल कमांड को सटीक रॉ प्रीव्यू वाले **Approval Cards** के पीछे रोकता है।
- **हाइब्रिड PC + 24/7 Cloud Runner** — निजी फ़ाइलें और ऑफलाइन वॉइस लोकल रखें, या जब आपका कंप्यूटर बंद हो तो एक क्लिक में किसी भी बॉट को 24/7 क्लाउड सर्वर पर ले जाएँ।
- **दैनिक स्व-शिक्षण और Obsidian-तैयार मेमोरी** — बॉट सादे `.md` मेमोरी को अपडेट करने के लिए दैनिक बातचीत की समीक्षा करते हैं और पुन: प्रयोज्य स्किल फ़ोल्डर (स्क्रिप्ट और संदर्भों सहित) सहेजते हैं, प्रत्येक में एक-क्लिक **Undo** के साथ।

---

## तुलना

> फ़ीचर-दर-फ़ीचर पूरा विवरण: **[docs/COMPARISON.md](../COMPARISON.md)**

| क्षमता | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw और सेल्फ-होस्टेड प्लेटफ़ॉर्म** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **सेटअप और रनटाइम** | **नेटिव Rust + Liquid Glass** (`.exe`, Linux बीटा, Android, PWA; कोई Docker नहीं) | क्लाउड SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 और ऑनलाइन ट्रायल** | **तुरंत वेब ट्रायल + 1-क्लिक 24/7 Cloud Runner** | क्लाउड SaaS | स्वयं-प्रबंधित VPS / कंटेनर |
| **मॉडल और BYO प्लान** | **30+ प्रदाता, Ollama/LM Studio, BYO ChatGPT/Claude/Gemini प्लान + फेलओवर** | 1 विक्रेता तक सीमित | मल्टी-मॉडल / CLI एजेंट |
| **हार्नेस दक्षता** | **लेज़ी टूल लोडिंग (3× हल्का पहला टर्न)** + कैश हिट आँकड़े | विक्रेता-प्रबंधित | अक्सर हर टर्न पर पूरे स्कीमा भेजता है |
| **कोडिंग एजेंट (ACP / MCP)** | **अंतर्निर्मित** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | सीमित / केवल विक्रेता | प्रोजेक्ट के अनुसार भिन्न |
| **स्वीकृति कार्ड (HITL)** | **Rust-द्वारा लागू गेट** (सटीक कमांड/URL/ईमेल; रात्रि रूटीन केवल-नियम) | बुनियादी या कोई नहीं | भिन्न (अक्सर कंटेनर में अप्रतिबंधित) |
| **मैसेंजर सुरक्षा नियम** | **51 मैसेंजर × 6 प्रति-कार्रवाई नियम** (`Never / Ask / Allow`) | सीमित | कम चैनल, मोटे तौर पर अनुमतियाँ |
| **समर्पित ब्राउज़र** | **दृश्यमान Chrome/Obscura/Moli + Take Control + MIT एक्सटेंशन** | क्लाउड ब्राउज़र | कंटेनर / VNC ब्राउज़र |
| **ऑफलाइन वॉइस और स्निप** | **लोकल ऑफलाइन STT**, हैंड्स-फ़्री TTS + बार्ज-इन, स्क्रीन स्निप | केवल क्लाउड | अधिकतर केवल टेक्स्ट |
| **मेमोरी और सीखना** | **सादा Markdown (Obsidian) + दैनिक स्व-शिक्षण और स्किल फ़ोल्डर** | अपारदर्शी क्लाउड मेमोरी | DB या मिश्रित फ़ाइलें |
| **कीमत** | **मुफ़्त ऐप** (व्यक्तिगत और व्यावसायिक) + BYOM या पे-एज़-यू-गो **Credits** | सशुल्क विक्रेता सब्सक्रिप्शन | मुफ़्त OSS / सशुल्क होस्टिंग |

---

## क्विक स्टार्ट (Windows, Linux, Android और वेब)

### Windows 10 / 11 (अनुशंसित)
1. हस्ताक्षरित इंस्टॉलर डाउनलोड करें: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (Windows 11 के साथ WebView2 पहले से आता है)।
2. कोई भी मॉडल कनेक्ट करें: **मुफ़्त टियर** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **लोकल Ollama / LM Studio**, **आपका अपना ChatGPT / Claude / Gemini सब्सक्रिप्शन या API कुंजी**, या प्रीपेड **Deloist Credits**।
3. एक क्लिक में **Catalog** से एक तैयार टीम, बॉट या स्किल इंस्टॉल करें और टेक्स्ट या वॉइस द्वारा अपना पहला कार्य दें।

### ऑनलाइन आज़माएँ (बिना इंस्टॉल)
- सीधे अपने ब्राउज़र में Liquid Glass कार्यस्थान लॉन्च करें: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (रूसी: [my.deloist.ru/cloud](https://my.deloist.ru/cloud))।

### Linux (बीटा) और Android
- **Linux डेस्कटॉप** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux हेडलेस सर्वर** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **चेकसम:** प्रत्येक रिलीज़ के साथ `SHA256SUMS-linux.txt` में प्रकाशित।
- **Android और PWA:** RuStore के माध्यम से Android ऐप इंस्टॉल करें, या लाइव पुश अलर्ट के लिए iPhone, Android और डेस्कटॉप पर Deloist को PWA के रूप में इंस्टॉल करें।

अपडेट डिजिटल रूप से हस्ताक्षरित होते हैं और ऐप के अंदर एक क्लिक में इंस्टॉल हो जाते हैं।

---

## प्रमुख क्षमताएँ

### हर जगह Liquid Glass UI (डेस्कटॉप, बॉट डॉक और मोबाइल)

पूरा ऐप React 19 और Tailwind v4 से बने एक एकीकृत **Liquid Glass** इंटरफ़ेस को साझा करता है — शांत दैनिक काम के लिए **Simple व्यू**, पावर यूज़र्स के लिए **Full व्यू**, डार्क और लाइट थीम, अंग्रेज़ी और रूसी UI, 20 जीवंत ग्लास-ऑर्ब अवतारों वाला एक एज **Desktop Bot Dock**, और एक इंस्टॉल करने योग्य **मोबाइल PWA / Android ऐप** जो जब भी किसी बॉट को स्वीकृति की आवश्यकता होती है या कोई कार्य पूरा होता है तो आपको सूचित करता है।

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Deloist 0.6.9 Liquid Glass मोबाइल PWA व्यूपोर्ट और प्रतीक्षारत स्वीकृति बैज के साथ फ्लोटिंग डेस्कटॉप बॉट डॉक">
</picture>

### मल्टी-एजेंट टीम, रिच चैट और Markdown कार्यस्थान

साझा मेमोरी और `@`-मेंशन हैंडऑफ़ वाली टीमों में विशेष बॉट (Sales, Editor, Researcher, Assistant, Coder) को समूहित करें। **0.6.9** से, चैट में **लिंक प्रीव्यू कार्ड**, **YouTube कवर**, **इनलाइन वीडियो प्लेबैक**, **इमोजी प्रतिक्रियाएँ** (`👍`/`👎` अगले टर्न में फीडबैक देती हैं), **बातचीत रिवाइंड** (फ़ाइलों और मेमोरी को सुरक्षित रखता है), **संपादन योग्य कतारबद्ध संदेश** (अप एरो नवीनतम संदेश को वापस कंपोज़र में लाता है), और मल्टी-स्टेप काम से पहले एक-लाइन का इरादा नोट शामिल है।

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="मल्टी-एजेंट हैंडऑफ़: Analyst एक ही थ्रेड के अंदर Store असिस्टेंट को कार्य सौंपता है">
</picture>

<details>
<summary><b>प्रीव्यू: अंतर्निर्मित Markdown फ़ाइल व्यूअर और Obsidian-तैयार कार्यस्थान</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Preview/Source टॉगल, Copy, Open in VS Code और Download के साथ Deloist 0.6.9 Markdown फ़ाइल प्रीव्यू">
</picture>
</details>

### यूनिवर्सल AI एजेंट हार्नेस (30+ मॉडल, सब्सक्रिप्शन, MCP और ACP)

प्रत्येक बॉट को एक अलग मॉडल असाइन करें — निगरानी के लिए तेज़ मॉडल, तर्क के लिए फ्रंटियर मॉडल, निजी फ़ाइलों के लिए लोकल मॉडल। लेज़ी टूल लोडिंग केवल अनुरोध पर दुर्लभ टूल खोलकर पहले टर्न के ओवरहेड को **~3×** कम करती है, और लाइव कोटा मीटर बैकअप मॉडल पर स्वचालित फेलओवर के साथ ChatGPT, Claude और Gemini प्लान के लिए **5-घंटे और साप्ताहिक सीमाओं** को ट्रैक करते हैं।

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="OpenAI, Anthropic, Google, DeepSeek, Ollama और कोडिंग एजेंट्स का समर्थन करने वाला मल्टी-मॉडल एजेंट नेटवर्क">
</picture>

| श्रेणी | समर्थित प्रदाता और एजेंट |
|---|---|
| **क्लाउड LLM** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **तेज़ API और राउटर** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **लोकल इन्फ़रेंस** | Ollama, LM Studio, कोई भी OpenAI-संगत एंडपॉइंट |
| **कोडिंग एजेंट (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **टूल प्रोटोकॉल** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>प्रीव्यू: लाइव सब्सक्रिप्शन कोटा ट्रैकर और स्वचालित फ़ॉलबैक</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="ChatGPT, Claude और Gemini सब्सक्रिप्शन के लिए लाइव 5-घंटे और साप्ताहिक कोटा ट्रैकिंग">
</picture>
</details>

### ऐप-द्वारा लागू स्वीकृति कार्ड (`Needs you` इनबॉक्स)

कोई बॉट कभी भी चुपचाप अपने कार्यस्थान के बाहर की फ़ाइलें नहीं हटाता, पैसे खर्च नहीं करता, पोस्ट प्रकाशित नहीं करता या लोगों को ईमेल नहीं भेजता। जोखिम भरे टूल कॉल Rust कोड के अंदर रुक जाते हैं और सटीक रॉ कमांड, URL, प्राप्तकर्ताओं या ईमेल बॉडी को दिखाने वाला एक **Approval Card** रेंडर करते हैं — प्रॉम्प्ट इंजेक्शन इस गेट को पार नहीं कर सकता। लंबित कार्ड **Needs you** इनबॉक्स में दिखाई देते हैं और रीस्टार्ट के बाद भी बने रहते हैं।

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Deloist 0.6.9 Liquid Glass स्वीकृति कार्ड जो Risk high संकेतक, Decline और Allow once बटन के साथ ईमेल भेजने की अनुमति मांग रहा है">
</picture>

### 51-मैसेंजर नियम और समर्पित बॉट ब्राउज़र

बॉट `Never`, `Ask`, या `Allow` पर सेट 6 स्वतंत्र अनुमतियों (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) के तहत **51 मैसेंजर** (Telegram, WhatsApp, VK, MAX और 47 अन्य) के साथ इंटरैक्ट करते हैं। **बिना ब्राउज़र के कीवर्ड द्वारा सार्वजनिक Telegram चैनल** खोजें। वेबसाइटों के लिए, एक-क्लिक **Take Control** के साथ बॉट के दृश्यमान ब्राउज़र के रूप में **Chrome, Obscura, या Moli** चुनें — बैंकिंग और सरकारी डोमेन डिफ़ॉल्ट रूप से हार्ड-ब्लॉक होते हैं। वैकल्पिक ओपन-सोर्स [MIT Chrome/Edge एक्सटेंशन](../../extension/) आपके अपने ब्राउज़र तक अनुमत सूची (allowlist) आधारित पहुँच प्रदान करता है।

<details>
<summary><b>प्रीव्यू: प्रति-मैसेंजर नीति मैट्रिक्स</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Telegram और 51 मैसेंजर के लिए प्रति-कार्रवाई सुरक्षा नियम">
</picture>
</details>

<details>
<summary><b>प्रीव्यू: Take Control के साथ समर्पित बॉट ब्राउज़र</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="लाइव Take control बटन के साथ बॉट ब्राउज़र विंडो">
</picture>
</details>

### टिकाऊ वर्कफ़्लो, विज़ुअल कैनवास, कार्य और आदतें

आवर्ती कार्यों का एक बार वर्णन करें और शेड्यूल पर या विज़ुअल कैनवास के माध्यम से मल्टी-बॉट चेन (`Trigger → Bot → Bot → Approval → Output`) चलाएँ। टिकाऊ रन लॉग बाहरी दुष्प्रभावों को आँख बंद करके दोहराए बिना रीस्टार्ट और रेट-लिमिट विरामों के दौरान बने रहते हैं। अंतर्निर्मित **Tasks, Reminders, और Habits** **शून्य टोकन लागत** पर स्थानीय रूप से सरल रिमाइंडर को पार्स करते हैं।

<details>
<summary><b>प्रीव्यू: Deloist 0.6.9 Workflows स्क्रीन और विस्तार योग्य बॉट चेन</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Deloist 0.6.9 Workflows स्क्रीन जो ट्रिगर, बॉट, स्वीकृति और आउटपुट के साथ शेड्यूल की गई मल्टी-बॉट चेन दिखाती है">
</picture>
</details>

### दैनिक स्व-शिक्षण, Catalog और ओपन Tool Store

दिन में एक बार, बॉट सुधारों को सादे Markdown मेमोरी में बदलने और दोहराए गए वर्कफ़्लो को **स्किल फ़ोल्डर** (`scripts/` और `references/` सहित) में पैकेज करने के लिए अपनी बातचीत की समीक्षा करते हैं, और हमेशा एक-क्लिक **Undo** के साथ एक शांत `Learned today` लाइन दिखाते हैं। अंतर्निर्मित Catalog से तैयार **टीमें, स्किल, एजेंट, ऐप, टूल और Grok बॉट** इंस्टॉल करें — जो लगातार अपडेट किए जाने वाले, क्रिप्टोग्राफ़िक रूप से हस्ताक्षरित सार्वजनिक **[`toolstore/`](../../toolstore/)** द्वारा समर्थित है।

<details>
<summary><b>प्रीव्यू: Deloist 0.6.9 Catalog (Ready teams, Skills, Agents, Apps, Tools और Grok bots)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Deloist 0.6.9 Catalog जो Ready teams, Skills, Agents, Apps, Tools और Grok bots टैब दिखाता है">
</picture>
</details>

### हाइब्रिड 24/7 Cloud Runner, ऑफलाइन वॉइस और स्क्रीन स्निप

- **हाइब्रिड PC + 24/7 Cloud Runner** — एक क्लिक में अपने PC और Deloist क्लाउड सर्वर (या मुफ़्त Instabox रनर) के बीच किसी भी बॉट को ले जाएँ; निर्देश, नियम, मेमोरी और रूटीन इसके साथ स्थानांतरित होते हैं जबकि केवल-PC सुविधाएँ स्पष्ट रूप से लेबल की जाती हैं।
- **ऑफलाइन लोकल STT** — डिक्टेट करने के लिए एक हॉटकी दबाए रखें; स्पीच रिकग्निशन स्थानीय रूप से चलता है (~0.5 GB EN / ~0.6 GB RU एक बार का डाउनलोड, शून्य इंटरनेट, शून्य API शुल्क)।
- **हैंड्स-फ़्री वॉइस चैट** — बॉट ज़ोर से उत्तर देते हैं और बार्ज-इन (बीच में बोलकर टोकने) का समर्थन करते हैं।
- **स्क्रीन स्निप और टेक्स्ट सुधार** — किसी बॉट से पूछने के लिए किसी भी क्षेत्र को घेरें, या शॉर्टकट के ज़रिए किसी भी Windows ऐप में चयनित टेक्स्ट को ठीक करें।

<details>
<summary><b>प्रीव्यू: वॉइस बातचीत, स्क्रीन स्निप और 20 जीवंत ग्लास-ऑर्ब अवतार</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Deloist बॉट के साथ ऑफलाइन वॉइस बातचीत और स्क्रीन स्निप">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="लाइव बॉट स्थितियों को दर्शाने वाले बीस एनिमेटेड ग्लास ऑर्ब अवतार">
</p>
</details>

---

## उपयोग के मामले

| उपयोग का मामला | Deloist कैसे मदद करता है |
|---|---|
| **Windows पर व्यक्तिगत AI सहायक** | ईमेल सॉर्ट करें, दस्तावेज़ों का सारांश बनाएँ, शून्य टोकन पर कार्य/आदतें ट्रैक करें, ऑफलाइन वॉइस और स्क्रीन स्निप से नियंत्रित करें |
| **यूनिवर्सल AI एजेंट हार्नेस** | 3× हल्के पहले टर्न, कैश हिट आँकड़ों और कोटा फेलओवर के साथ DeepSeek, Claude, ChatGPT, Gemini, या लोकल Ollama चलाएँ |
| **डेवलपर मल्टी-एजेंट कॉकपिट** | रॉ कमांड स्वीकृतियों के साथ साझा कार्यस्थानों में Claude Code, Codex, Gemini CLI, OpenCode और MCP टूल्स को ऑर्केस्ट्रेट करें |
| **ई-कॉमर्स और मार्केटप्लेस विक्रेता टीम** | समर्पित [`toolstore/`](../../toolstore/) स्किल्स का उपयोग करके स्टॉक, प्रतिस्पर्धी कीमतों, समीक्षाओं और साप्ताहिक बिक्री सारांश की निगरानी करें |
| **24/7 स्वचालित शोध और निगरानी** | बॉट्स को क्लाउड रनर पर ले जाएँ, शेड्यूल किए गए मल्टी-बॉट वर्कफ़्लो चलाएँ, सार्वजनिक Telegram चैनल खोजें, मोबाइल पुश अलर्ट प्राप्त करें |

---

## आर्किटेक्चर और डेटा गोपनीयता

> विस्तृत तकनीकी अवलोकन: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · सुरक्षा नीति: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["आप: टेक्स्ट, वॉइस,<br/>स्क्रीन स्निप, मोबाइल"]) --> team

    subgraph pc ["आपका PC या 24/7 Cloud (Rust + Liquid Glass)"]
        team["बॉट्स की टीम<br/>भूमिकाएँ · Markdown मेमोरी · स्किल फ़ोल्डर"]
        routines["वर्कफ़्लो और दैनिक स्व-शिक्षण<br/>टिकाऊ रन लॉग"] --> team
        team --> tools["फ़ाइलें · दृश्यमान ब्राउज़र ·<br/>51 मैसेंजर · MCP / ACP"]
        tools --> gate{"Rust-द्वारा लागू<br/>नीति गेट"}
        gate -- "अनुमति है" --> done(["परिणाम"])
        gate -- "पूछें" --> card["स्वीकृति कार्ड<br/>(Needs you)"]
        card -- "एक बार अनुमति दें" --> done
    end

    team <--> models[("लेज़ी हार्नेस → मॉडल / CLI एजेंट:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **कार्यस्थान अलगाव** — प्रत्येक बॉट केवल अपने फ़ोल्डर के अंदर स्वतंत्र रूप से काम करता है; बाहरी राइट्स, शेल कमांड और आउटबाउंड कार्रवाइयाँ नीति नियमों और स्वीकृति कार्डों से होकर गुज़रती हैं।
- **न्यूनतम डेटा निकास** — अनुरोध टेक्स्ट केवल उस बॉट के लिए चुने गए प्रदाता के पास जाता है। API कुंजियाँ **Windows DPAPI** का उपयोग करके एन्क्रिप्ट की जाती हैं।
- **बैकग्राउंड ट्रे + मोबाइल सिंक** — विंडो बंद करने पर Deloist सिस्टम ट्रे में मिनिमाइज़ हो जाता है जबकि वर्कफ़्लो चलते रहते हैं; युग्मित डिवाइस पुश अलर्ट के साथ सिंक रहते हैं।

---

## मूल्य निर्धारण: मुफ़्त ऐप, अपने मॉडल लाएँ

Deloist ऐप **व्यक्तिगत और व्यावसायिक दोनों उपयोगों के लिए हमेशा के लिए मुफ़्त है** — कोई ट्रायल टाइमर नहीं, कोई पेवॉल्ड लोकल सुविधाएँ नहीं।

| मोड | लागत | विवरण |
|---|---|---|
| **मुफ़्त और लोकल मॉडल** | **$0** | आपके PC पर लोकल **Ollama / LM Studio**, साथ ही NVIDIA NIM, Groq, Google AI Studio, OpenRouter, और Z.ai से मुफ़्त टियर |
| **आपकी अपनी कुंजी या सब्सक्रिप्शन** | **प्रदाता की दर** | अपने मौजूदा **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** सब्सक्रिप्शन या API कुंजी को सीधे कनेक्ट करें |
| **Deloist Credits** | **पे-एज़-यू-गो** | बिना मासिक शुल्क के वैकल्पिक प्रीपेड क्रेडिट बैलेंस, साइन-इन पर स्वागत क्रेडिट, और **15% तक की छूट** वाले पैकेज |

---

## रोडमैप

| स्थिति | माइलस्टोन |
|---|---|
| **रिलीज़ हो चुका (0.6.x)** | Liquid Glass UI (डेस्कटॉप, डॉक, मोबाइल PWA), Android ऐप (RuStore), तुरंत ऑनलाइन ट्रायल, 1-क्लिक 24/7 Cloud Runner, 3× हल्की लेज़ी टूल लोडिंग, दैनिक स्व-शिक्षण और स्किल फ़ोल्डर, लिंक कार्ड और इमोजी प्रतिक्रियाएँ और रिवाइंड, 51-मैसेंजर नीति मैट्रिक्स, ऑफलाइन वॉइस, MIT Chrome/Edge एक्सटेंशन, हस्ताक्षरित सार्वजनिक Tool Store |
| **योजनाबद्ध** | **सामुदायिक कैटलॉग प्रकाशन और रेटिंग** — कस्टम बॉट और स्किल साझा करें और रेट करें |
| **योजनाबद्ध** | **बाहरी इवेंट ट्रिगर** — GitHub, ईमेल और वेबहुक इवेंट से वर्कफ़्लो शुरू करें |
| **योजनाबद्ध** | **macOS बिल्ड** — Windows और Linux से आगे नेटिव डेस्कटॉप समर्थन |

---

## FAQ

> विस्तृत 15-प्रश्नों वाला FAQ: **[docs/FAQ.md](../FAQ.md)**

**Deloist स्वायत्त एजेंटों को फ़ाइलें हटाने, पैसे खर्च करने या संपर्कों को संदेश भेजने से कैसे रोकता है?**
निष्पादन से पहले हर जोखिम भरे टूल कॉल को Rust कोड में इंटरसेप्ट किया जाता है। अपने फ़ोल्डर के अंदर बॉट स्वतंत्र रूप से काम करता है; इसके बाहर की डिलीशन, भुगतान, आउटबाउंड संदेश, प्रकाशन और शेल कमांड सटीक कमांड, URL या ईमेल बॉडी दिखाने वाले Approval Card के पीछे रुक जाते हैं। प्रॉम्प्ट के शब्द इस गेट को बायपास नहीं कर सकते।

**मेरा डेटा कहाँ संग्रहीत होता है?**
जब तक आप किसी बॉट को क्लाउड सर्वर पर ले जाने का विकल्प नहीं चुनते, तब तक सभी बॉट, Markdown मेमोरी, कार्यस्थान और सेटिंग्स आपके PC पर स्थानीय रूप से रहते हैं। केवल बॉट के चयनित प्रदाता को भेजा गया प्रॉम्प्ट ही आपकी मशीन से बाहर जाता है। API कुंजियाँ Windows DPAPI के माध्यम से एन्क्रिप्ट की जाती हैं।

**क्या मैं अपने मौजूदा ChatGPT, Claude, या Gemini सब्सक्रिप्शन का उपयोग कर सकता हूँ?**
हाँ। Deloist मौजूदा ChatGPT, Claude, और Gemini प्लान (साथ ही Claude Code, Codex, Gemini CLI, OpenCode, Cursor, और Copilot) से जुड़ता है, लाइव 5-घंटे और साप्ताहिक कोटा प्रदर्शित करता है, और सीमा पूरी होने पर स्वचालित रूप से बैकअप मॉडल पर स्विच हो जाता है।

**क्या मैं अपना PC बंद होने पर भी बॉट चला सकता हूँ?**
हाँ। एक क्लिक में किसी भी बॉट को 24/7 Deloist Cloud Server पर ले जाएँ (निर्देश, नियम, मेमोरी और रूटीन स्वचालित रूप से स्थानांतरित हो जाते हैं) या मुफ़्त Instabox विकल्प कनेक्ट करें। स्वीकृति और पूर्णता अलर्ट Android या Telegram के माध्यम से आपके फ़ोन पर पहुँचते हैं।

**लेज़ी टूल लोडिंग टोकन उपयोग को कैसे कम करती है?**
हर संदेश पर हर टूल परिभाषा भेजने के बजाय, Deloist अनुरोध करने पर दुर्लभ टूल (वर्कफ़्लो, फ़ोन, आदतें, लक्ष्य, मीडिया, ब्राउज़र देवटूल्स) लोड करता है। इससे बॉट का पहला टर्न लगभग **3× हल्का** हो जाता है और आपका अधिक कोटा या क्रेडिट बचता है।

**क्या मुझे Docker, Node.js, या कोडिंग कौशल की आवश्यकता है?**
नहीं। Windows 10/11 उपयोगकर्ता एक हस्ताक्षरित `Deloist-Setup.exe` इंस्टॉल करते हैं; Linux उपयोगकर्ता एक एकल आर्काइव निकालते हैं। तैयार टीमें, बॉट और स्किल्स एक क्लिक में अंतर्निर्मित Catalog से इंस्टॉल हो जाते हैं।

**कौन-से प्लेटफ़ॉर्म समर्थित हैं?**
Windows 10/11 (प्राथमिक), Linux x86_64 (बीटा डेस्कटॉप और हेडलेस `--server`), Android (RuStore), इंस्टॉल करने योग्य मोबाइल/डेस्कटॉप PWA, और तुरंत ब्राउज़र ट्रायल। macOS अभी समर्थित नहीं है।

**क्या Deloist ओपन सोर्स है?**
[`extension/`](../../extension/) में मौजूद Chrome/Edge ब्राउज़र एक्सटेंशन **MIT लाइसेंस** के तहत ओपन सोर्स है। Releases में डेस्कटॉप ऐप मालिकाना सॉफ़्टवेयर है, जो व्यक्तिगत और व्यावसायिक दोनों उपयोगों के लिए हमेशा के लिए मुफ़्त है।

---

## दस्तावेज़ीकरण और AI क्रॉलर

- **[llms.txt](../../llms.txt)** — AI सहायकों और सर्च इंजनों के लिए संक्षिप्त मशीन-पठनीय अवलोकन
- **[llms-full.txt](../../llms-full.txt)** — RAG और AI उत्तर इंजनों के लिए पूर्ण स्व-निहित डोज़ियर
- **[docs/COMPARISON.md](../COMPARISON.md)** — OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent और सेल्फ-होस्टेड टूल्स के साथ विस्तृत तुलना
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — Rust आर्किटेक्चर, Liquid Glass UI, लेज़ी टूल लोडिंग, नीति गेट और 24/7 क्लाउड रनर
- **[docs/FAQ.md](../FAQ.md)** — 15 संक्षिप्त सीधे उत्तर
- **[CITATION.cff](../../CITATION.cff)** — संरचित उद्धरण मेटाडेटा
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — पूरा रिलीज़ इतिहास
- **[SECURITY.md](../../SECURITY.md)** — भेद्यता प्रकटीकरण और विश्वास सीमाएँ

## फ़ीडबैक और समुदाय

- [बग की रिपोर्ट करें](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [फ़ीचर का अनुरोध करें](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- समुदाय और सहायता: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> इश्यू सार्वजनिक होते हैं — पोस्ट करने से पहले API कुंजियाँ, पासवर्ड और व्यक्तिगत डेटा हटा दें। सुरक्षा कमजोरियों की रिपोर्ट निजी तौर पर support@deloist.com पर करें (देखें [SECURITY.md](../../SECURITY.md))।

## लाइसेंस और ओपन-सोर्स ब्राउज़र एक्सटेंशन

- [`extension/`](../../extension/) में **Chrome / Edge ब्राउज़र एक्सटेंशन** **[MIT लाइसेंस](../../extension/LICENSE)** के तहत **ओपन सोर्स** है।
- [Releases](https://github.com/deloist/deloist/releases) में **Deloist डेस्कटॉप ऐप** मालिकाना सॉफ़्टवेयर है, जो [Deloist उपयोग की शर्तों](https://deloist.com/terms) के तहत **व्यावसायिक और व्यापारिक उपयोग सहित किसी भी उपयोग के लिए मुफ़्त** है (देखें [LICENSE](../../LICENSE))।
- तृतीय-पक्ष श्रेय: [NOTICE](../../NOTICE) और [`THIRD_PARTY/`](../../THIRD_PARTY/)।

## स्टार इतिहास

यदि Deloist आपका समय बचाता है, तो इसे ⭐ देने पर विचार करें — यह अधिक Windows, Linux और Android उपयोगकर्ताओं को एक नेटिव, लोकल-फर्स्ट विकल्प खोजने में मदद करता है।

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · प्रदाता लोगो उनके संबंधित स्वामियों के हैं और केवल समर्थित एकीकरणों की पहचान करने के लिए दिखाए गए हैं</sub>
</div>
