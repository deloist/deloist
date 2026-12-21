<div align="center">

<img src="../images/bots.webp" width="380" alt="Deloist AI botları: gülümseyen, düşünen, arayan ve uyuyan parlayan gözlü cam küreler">

# Deloist

**Yerel öncelikli AI ajan ekibi ve evrensel AI ajan harness'ı — Liquid Glass UI ile Rust'ta geliştirildi.**<br>
**Windows 10/11, Linux (beta), Android ve 7/24 Bulut** için yerel uygulamalar — **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork** ve **Muse** alternatifi.

**Kendi modelleriniz ve abonelikleriniz** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP ve ACP) üzerinde kalıcı bir AI ajan ekibi çalıştırın — **3× daha hafif ilk turlar**, **uygulama tarafından zorlanan onay kartları**, **51 mesajlaşma uygulaması kuralı**, **özel tarayıcı kontrolü**, **günlük kendi kendine öğrenme**, **çevrimdışı ses** ve **Obsidian uyumlu Markdown bellek** ile.

[![Son sürüm](https://img.shields.io/github/v/release/deloist/deloist?label=s%C3%BCr%C3%BCm&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![İndirmeler](https://img.shields.io/github/downloads/deloist/deloist/total?label=indirme&color=f97316)](https://github.com/deloist/deloist/releases)
[![Platformlar](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#hızlı-başlangıç-windows-linux-android-ve-web)
[![Rust ile geliştirildi](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#mimari-ve-veri-gizliliği)
[![Ücretsiz Uygulama](https://img.shields.io/badge/uygulama-%C3%BCcretsiz%20(ki%C5%9Fisel%20%26%20kurumsal)-22c55e)](#fiyatlandırma-ücretsiz-uygulama-kendi-modellerinizi-getirin)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Windows için İndir](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Çevrimiçi Dene (Kurulumsuz)](https://my.deloist.com/cloud)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Web Sitesi](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[Değişiklik Günlüğü](../../CHANGELOG.en.md) ·
[Karşılaştırma](../COMPARISON.md) ·
[Mimari](../ARCHITECTURE.md) ·
[SSS](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Neden Deloist](#neden-deloist) · [Karşılaştırma](#karşılaştırma) · [Hızlı Başlangıç](#hızlı-başlangıç-windows-linux-android-ve-web) · [Yetenekler](#temel-yetenekler) · [Kullanım Senaryoları](#kullanım-senaryoları) · [Mimari](#mimari-ve-veri-gizliliği) · [Fiyatlandırma](#fiyatlandırma-ücretsiz-uygulama-kendi-modellerinizi-getirin) · [Yol Haritası](#yol-haritası) · [SSS](#sss)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Deloist 0.6.9 Liquid Glass masaüstü uygulaması: çoklu ajan ekip kenar çubuğu, genişletilmiş çalışma günlüğü, emoji tepkili Markdown yanıtı ve sade ileti yazma alanı">
</picture>

## Neden Deloist

Çoğu AI ajan aracı kötü bir ödün vermeye zorlar: **kapalı bulut botları** sizi tek bir sağlayıcıya kilitler ve verilerinizi kendi sunucularında tutar; **kendi barındırılan (self-hosted) platformlar** ise Docker, Postgres, Node 24 ve kırılgan terminal kurulumları gerektirir.

**Deloist**, modern **Liquid Glass UI** (Windows'ta WebView2, Linux'ta WebKitGTK, başsız `--server`, mobil PWA ve Android uygulaması) ile **PC'nizde — veya bulutta 7/24** **kalıcı bir çoklu ajan ekibi** çalıştıran **tek bir yerel Rust uygulamasıdır**:

- **Sıfır altyapı yükü** — imzalı tek bir `.exe` kurun (Docker yok, Electron şişkinliği yok, Postgres yok) ya da hiç kurulum yapmadan anında tarayıcı denemesini açın.
- **Evrensel AI ajan harness'ı (3× daha hafif ilk tur)** — tembel (lazy) araç yükleme, her istemi şişirmek yerine nadir araçları yalnızca ihtiyaç duyulduğunda getirir; canlı istem önbellek istatistikleri uzun çalıştırmaları hızlı ve ekonomik tutar.
- **Tek ekipte her model ve kodlama ajanı** — canlı 5 saatlik/haftalık kota takibi ve otomatik yedek geçişiyle ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio ile birlikte **MCP** ve **ACP** üzerinden **Claude Code, Codex, Gemini CLI, Cursor, OpenCode**'u bir arada kullanın.
- **Uygulama tarafından zorlanan insan onaylı güvenlik** — Rust çalışma zamanı (asla istem değil), silme işlemlerini, ödemeleri, giden mesajları ve kabuk komutlarını birebir ham önizlemeli **Onay Kartları** arkasında durdurur.
- **Hibrit PC + 7/24 Cloud Runner** — özel dosyaları ve çevrimdışı sesi yerelde tutun veya bilgisayarınız kapalıyken tek tıkla herhangi bir botu 7/24 çalışan bulut sunucusuna taşıyın.
- **Günlük kendi kendine öğrenme ve Obsidian uyumlu bellek** — botlar düz `.md` belleğini güncellemek için günlük konuşmaları gözden geçirir ve her birinde tek tıkla **Geri Al** seçeneği bulunan yeniden kullanılabilir yetenek klasörlerini (betikler ve referanslarla) kaydeder.

---

## Karşılaştırma

> Özellik bazında tam karşılaştırma: **[docs/COMPARISON.md](../COMPARISON.md)**

| Yetenek | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw & Kendi Barındırılan Platformlar** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Kurulum ve çalışma zamanı** | **Yerel Rust + Liquid Glass** (`.exe`, Linux beta, Android, PWA; Docker yok) | Bulut SaaS | Docker + Postgres / Electron + Node 24 |
| **7/24 ve çevrimiçi deneme** | **Anında web denemesi + tek tıkla 7/24 Cloud Runner** | Bulut SaaS | Kendi yönetilen VPS / konteyner |
| **Modeller ve BYO planlar** | **30+ sağlayıcı, Ollama/LM Studio, BYO ChatGPT/Claude/Gemini planları + yedekleme** | 1 sağlayıcıya kilitli | Çoklu model / CLI ajanları |
| **Harness verimliliği** | **Tembel araç yükleme (3× daha hafif ilk tur)** + önbellek isabet istatistikleri | Sağlayıcı yönetimli | Genellikle her turda tüm şemaları gönderir |
| **Kodlama ajanları (ACP / MCP)** | **Yerleşik** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Sınırlı / yalnızca sağlayıcı | Projeye göre değişir |
| **Onay kartları (HITL)** | **Rust tarafından zorlanan kapı** (kesin komut/URL/e-posta; gece rutinleri yalnızca kural) | Temel veya yok | Değişken (genellikle konteyner içinde kısıtlamasız) |
| **Mesajlaşma koruma kuralları** | **51 mesajlaşma uygulaması × 6 eylem bazlı kural** (`Never / Ask / Allow`) | Sınırlı | Az kanal, kaba izinler |
| **Özel tarayıcı** | **Görünür Chrome/Obscura/Moli + Take Control + MIT uzantısı** | Bulut tarayıcı | Konteyner / VNC tarayıcı |
| **Çevrimdışı ses ve ekran kırpma** | **Yerel çevrimdışı STT**, eller serbest TTS + söz kesme (barge-in), ekran kırpma | Yalnızca bulut | Çoğunlukla yalnızca metin |
| **Bellek ve öğrenme** | **Düz Markdown (Obsidian) + günlük kendi kendine öğrenme ve yetenek klasörleri** | Opak bulut belleği | Veritabanı veya karma dosyalar |
| **Fiyat** | **Ücretsiz uygulama** (kişisel ve ticari) + BYOM veya kullandıkça öde **Credits** | Ücretli sağlayıcı aboneliği | Ücretsiz OSS / ücretli barındırma |

---

## Hızlı Başlangıç (Windows, Linux, Android ve Web)

### Windows 10 / 11 (önerilen)
1. İmzalı yükleyiciyi indirin: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2, Windows 11 ile birlikte gelir).
2. Herhangi bir modeli bağlayın: **ücretsiz katmanlar** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **yerel Ollama / LM Studio**, **kendi ChatGPT / Claude / Gemini aboneliğiniz veya API anahtarınız**, ya da ön ödemeli **Deloist Credits**.
3. Tek tıkla **Catalog** üzerinden hazır bir ekip, bot veya yetenek yükleyin ve ilk görevinizi metin ya da sesle verin.

### Çevrimiçi Dene (Kurulumsuz)
- Liquid Glass çalışma alanını doğrudan tarayıcınızda başlatın: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (Rusça: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (beta) ve Android
- **Linux Masaüstü** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux Başsız Sunucu** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Sağlama toplamları:** her sürümle birlikte `SHA256SUMS-linux.txt` dosyasında yayımlanır.
- **Android ve PWA:** Android uygulamasını RuStore üzerinden yükleyin veya canlı anlık bildirimler için Deloist'i iPhone, Android ve masaüstünde PWA olarak kurun.

Güncellemeler dijital olarak imzalanır ve uygulama içinde tek tıkla kurulur.

---

## Temel Yetenekler

### Her Yerde Liquid Glass UI (Masaüstü, Bot Dock ve Mobil)

Tüm uygulama, React 19 ve Tailwind v4 ile oluşturulmuş tek bir birleşik **Liquid Glass** arayüzünü paylaşır — sakin günlük işler için **Simple görünüm**, ileri düzey kullanıcılar için **Full görünüm**, Koyu ve Açık temalar, İngilizce ve Rusça arayüz, 20 canlı cam küre avatarına sahip kenar **Desktop Bot Dock** ve bir botun onaya ihtiyacı olduğunda veya bir görevi bitirdiğinde sizi uyaran kurulabilir bir **mobil PWA / Android uygulaması**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Bekleyen onay rozetine sahip kayan masaüstü bot dock'u ile birlikte Deloist 0.6.9 Liquid Glass mobil PWA görünümü">
</picture>

### Çoklu Ajan Ekibi, Zengin Sohbet ve Markdown Çalışma Alanları

Uzmanlaşmış botları (Sales, Editor, Researcher, Assistant, Coder) paylaşılan belleğe ve `@`-bahsetme devirlerine sahip ekiplerde gruplayın. **0.6.9** sürümünden itibaren sohbetler **bağlantı önizleme kartları**, **YouTube kapakları**, **satır içi video oynatma**, **emoji tepkileri** (`👍`/`👎` bir sonraki tura geri bildirim gönderir), **konuşmayı geri sarma** (dosyaları ve belleği korur), **düzenlenebilir kuyruk mesajları** (Yukarı ok tuşu son mesajı ileti alanına geri çeker) ve çok adımlı çalışmadan önce tek satırlık bir niyet notu içerir.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Çoklu ajan devri: Analyst tek bir sohbet dizisi içinde Store asistanına bir görev devrediyor">
</picture>

<details>
<summary><b>Önizleme: yerleşik Markdown dosya görüntüleyici ve Obsidian uyumlu çalışma alanı</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Preview/Source geçişi, Copy, Open in VS Code ve Download seçenekleriyle Deloist 0.6.9 Markdown dosya önizlemesi">
</picture>
</details>

### Evrensel AI Ajan Harness'ı (30+ Model, Abonelikler, MCP ve ACP)

Her bota farklı bir model atayın — izleme için hızlı modeller, akıl yürütme için öncü modeller, özel dosyalar için yerel modeller. Tembel araç yükleme, nadir araçları yalnızca istek üzerine açarak ilk tur yükünü **~3×** azaltır ve canlı kota sayaçları, yedek modele otomatik geçişle ChatGPT, Claude ve Gemini planları için **5 saatlik ve haftalık limitleri** takip eder.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="OpenAI, Anthropic, Google, DeepSeek, Ollama ve kodlama ajanlarını destekleyen çok modelli ajan ağı">
</picture>

| Kategori | Desteklenen Sağlayıcılar ve Ajanlar |
|---|---|
| **Bulut LLM'ler** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **Hızlı API'ler ve Yönlendiriciler** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Yerel Çıkarım** | Ollama, LM Studio, herhangi bir OpenAI uyumlu uç nokta |
| **Kodlama Ajanları (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Araç Protokolleri** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Önizleme: canlı abonelik kota takipçisi ve otomatik yedek geçiş</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="ChatGPT, Claude ve Gemini abonelikleri için canlı 5 saatlik ve haftalık kota takibi">
</picture>
</details>

### Uygulama Tarafından Zorlanan Onay Kartları (`Needs you` Gelen Kutusu)

Bir bot asla kendi çalışma alanı dışındaki dosyaları sessizce silmez, para harcamaz, gönderi yayımlamaz veya insanlara e-posta göndermez. Riskli araç çağrıları Rust kodu içinde duraklatılır ve kesin ham komutu, URL'yi, alıcıları veya e-posta gövdesini gösteren bir **Onay Kartı** oluşturur — istem enjeksiyonu (prompt injection) bu kapıyı aşamaz. Bekleyen kartlar **Needs you** gelen kutusunda görünür ve yeniden başlatmalardan sonra da korunur.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Risk high göstergesi, Decline ve Allow once düğmeleriyle e-posta gönderme izni isteyen Deloist 0.6.9 Liquid Glass onay kartı">
</picture>

### 51 Mesajlaşma Uygulaması Kuralı ve Özel Bot Tarayıcısı

Botlar, `Never`, `Ask` veya `Allow` olarak ayarlanmış 6 bağımsız izin (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) altında **51 mesajlaşma uygulamasıyla** (Telegram, WhatsApp, VK, MAX ve 47 tane daha) etkileşime girer. **Tarayıcı olmadan anahtar kelimeyle herkese açık Telegram kanallarında arama yapın**. Web siteleri için tek tıkla **Take Control** özelliğine sahip botun görünür tarayıcısı olarak **Chrome, Obscura veya Moli**'yi seçin — bankacılık ve devlet alan adları varsayılan olarak kesin şekilde engellenir. İsteğe bağlı açık kaynaklı [MIT Chrome/Edge uzantısı](../../extension/), kendi tarayıcınıza izin listesi tabanlı erişim sağlar.

<details>
<summary><b>Önizleme: mesajlaşma uygulaması bazında politika matrisi</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Telegram ve 51 mesajlaşma uygulaması için eylem bazında güvenlik kuralları">
</picture>
</details>

<details>
<summary><b>Önizleme: Take Control özellikli özel bot tarayıcısı</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Canlı Take control düğmeli bot tarayıcı penceresi">
</picture>
</details>

### Dayanıklı İş Akışları, Görsel Tuval, Görevler ve Alışkanlıklar

Yinelenen işleri bir kez tanımlayın ve zamanlamaya göre veya görsel bir tuval üzerinden çoklu bot zincirlerini (`Trigger → Bot → Bot → Approval → Output`) çalıştırın. Dayanıklı çalışma günlükleri, dış yan etkileri körü körüne tekrarlamadan yeniden başlatmalar ve hız sınırı duraklamaları boyunca korunur. Yerleşik **Tasks, Reminders ve Habits**, basit hatırlatıcıları **sıfır token maliyetiyle** yerel olarak ayrıştırır.

<details>
<summary><b>Önizleme: Deloist 0.6.9 Workflows ekranı ve genişletilebilir bot zinciri</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Tetikleyici, botlar, onay ve çıktı içeren zamanlanmış çoklu bot zincirini gösteren Deloist 0.6.9 Workflows ekranı">
</picture>
</details>

### Günlük Kendi Kendine Öğrenme, Catalog ve Açık Tool Store

Botlar günde bir kez düzeltmeleri düz Markdown belleğine dönüştürmek ve tekrarlanan iş akışlarını **yetenek klasörlerine** (`scripts/` ve `references/` ile) paketlemek için konuşmalarını inceler; her zaman tek tıkla **Undo** içeren sade bir `Learned today` satırı gösterir. Yerleşik Catalog'dan hazır **ekipler, yetenekler, ajanlar, uygulamalar, araçlar ve Grok botları** kurun — sürekli güncellenen, kriptografik olarak imzalanmış herkese açık **[`toolstore/`](../../toolstore/)** tarafından desteklenir.

<details>
<summary><b>Önizleme: Deloist 0.6.9 Catalog (Ready teams, Skills, Agents, Apps, Tools ve Grok bots)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Ready teams, Skills, Agents, Apps, Tools ve Grok bots sekmelerini gösteren Deloist 0.6.9 Catalog">
</picture>
</details>

### Hibrit 7/24 Cloud Runner, Çevrimdışı Ses ve Ekran Kırpma

- **Hibrit PC + 7/24 Cloud Runner** — tek tıkla herhangi bir botu PC'niz ile Deloist bulut sunucusu (veya ücretsiz Instabox runner) arasında taşıyın; yönergeler, kurallar, bellek ve rutinler onunla birlikte aktarılırken yalnızca PC özellikleri açıkça etiketlenir.
- **Çevrimdışı yerel STT** — dikte etmek için bir kısayol tuşunu basılı tutun; konuşma tanıma yerel olarak çalışır (~0.5 GB EN / ~0.6 GB RU tek seferlik indirme, sıfır internet, sıfır API ücreti).
- **Eller serbest sesli sohbet** — botlar sesli yanıt verir ve söz kesmeyi (barge-in) destekler.
- **Ekran kırpma ve metin düzeltme** — bir bota sormak için herhangi bir bölgeyi çevreleyin veya kısayol aracılığıyla herhangi bir Windows uygulamasında seçili metni düzeltin.

<details>
<summary><b>Önizleme: sesli konuşma, ekran kırpma ve 20 canlı cam küre avatarı</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Deloist botuyla çevrimdışı sesli konuşma ve ekran kırpma">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Canlı bot durumlarını gösteren yirmi animasyonlu cam küre avatarı">
</p>
</details>

---

## Kullanım Senaryoları

| Kullanım Senaryosu | Deloist Nasıl Yardımcı Olur |
|---|---|
| **Windows'ta kişisel AI asistanı** | E-postaları sıralayın, belgeleri özetleyin, sıfır token ile görevleri/alışkanlıkları takip edin, çevrimdışı ses ve ekran kırpma ile kontrol edin |
| **Evrensel AI ajan harness'ı** | 3× daha hafif ilk turlar, önbellek isabet istatistikleri ve kota yedeklemesi ile DeepSeek, Claude, ChatGPT, Gemini veya yerel Ollama çalıştırın |
| **Geliştirici çoklu ajan kokpiti** | Ham komut onaylarıyla paylaşılan çalışma alanlarında Claude Code, Codex, Gemini CLI, OpenCode ve MCP araçlarını orkestre edin |
| **E-ticaret ve pazaryeri satıcı ekibi** | Özel [`toolstore/`](../../toolstore/) yeteneklerini kullanarak stokları, rakip fiyatlarını, yorumları ve haftalık satış özetlerini izleyin |
| **7/24 otomatik araştırma ve izleme** | Botları bulut runner'a taşıyın, zamanlanmış çoklu bot iş akışları çalıştırın, herkese açık Telegram kanallarını arayın, mobil anlık bildirimler alın |

---

## Mimari ve Veri Gizliliği

> Ayrıntılı teknik genel bakış: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Güvenlik politikası: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Siz: metin, ses,<br/>ekran kırpma, mobil"]) --> team

    subgraph pc ["PC'niz veya 7/24 Bulut (Rust + Liquid Glass)"]
        team["Bot ekibi<br/>roller · Markdown bellek · yetenek klasörleri"]
        routines["İş akışları ve günlük kendi kendine öğrenme<br/>dayanıklı çalışma günlüğü"] --> team
        team --> tools["Dosyalar · görünür tarayıcı ·<br/>51 mesajlaşma uygulaması · MCP / ACP"]
        tools --> gate{"Rust tarafından zorlanan<br/>politika kapısı"}
        gate -- "izinli" --> done(["Sonuç"])
        gate -- "sor" --> card["Onay kartı<br/>(Needs you)"]
        card -- "Bir kez izin ver" --> done
    end

    team <--> models[("Tembel harness → Model / CLI ajanı:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Çalışma alanı izolasyonu** — her bot yalnızca kendi klasörü içinde serbestçe çalışır; dış yazma işlemleri, kabuk komutları ve giden eylemler politika kurallarından ve onay kartlarından geçer.
- **Minimum veri çıkışı** — istek metni yalnızca o bot için seçilen sağlayıcıya gider. API anahtarları **Windows DPAPI** kullanılarak durağan halde şifrelenir.
- **Arka plan tepsisi + mobil senkronizasyon** — pencereyi kapatmak, iş akışları çalışırken Deloist'i sistem tepsisine küçültür; eşleştirilmiş cihazlar anlık bildirimlerle senkronize kalır.

---

## Fiyatlandırma: Ücretsiz Uygulama, Kendi Modellerinizi Getirin

Deloist uygulaması **hem kişisel hem de ticari kullanım için sonsuza kadar ücretsizdir** — deneme süresi yok, ödeme duvarı arkasında yerel özellik yok.

| Mod | Maliyet | Ayrıntılar |
|---|---|---|
| **Ücretsiz ve Yerel Modeller** | **$0** | PC'nizde yerel **Ollama / LM Studio**, ayrıca NVIDIA NIM, Groq, Google AI Studio, OpenRouter ve Z.ai'den ücretsiz katmanlar |
| **Kendi Anahtarınız veya Aboneliğiniz** | **Sağlayıcı tarifesi** | Mevcut **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** aboneliğinizi veya API anahtarınızı doğrudan bağlayın |
| **Deloist Credits** | **Kullandıkça öde** | Aylık ücret olmadan isteğe bağlı ön ödemeli kredi bakiyesi, oturum açmada hoş geldin kredileri ve **%15'e varan indirimli** paketler |

---

## Yol Haritası

| Durum | Kilometre Taşı |
|---|---|
| **Yayımlandı (0.6.x)** | Liquid Glass UI (masaüstü, dock, mobil PWA), Android uygulaması (RuStore), anında çevrimiçi deneme, tek tıkla 7/24 Cloud Runner, 3× daha hafif tembel araç yükleme, günlük kendi kendine öğrenme ve yetenek klasörleri, bağlantı kartları ve emoji tepkileri ve geri sarma, 51 mesajlaşma uygulaması politika matrisi, çevrimdışı ses, MIT Chrome/Edge uzantısı, imzalı herkese açık Tool Store |
| **Planlanan** | **Topluluk kataloğu yayımlama ve derecelendirme** — özel botları ve yetenekleri paylaşın ve oylayın |
| **Planlanan** | **Harici olay tetikleyicileri** — GitHub, e-posta ve webhook olaylarından iş akışları başlatın |
| **Planlanan** | **macOS derlemesi** — Windows ve Linux ötesinde yerel masaüstü desteği |

---

## SSS

> Genişletilmiş 15 soruluk SSS: **[docs/FAQ.md](../FAQ.md)**

**Deloist, otonom ajanların dosyaları silmesini, para harcamasını veya kişilere mesaj göndermesini nasıl önler?**
Her riskli araç çağrısı yürütülmeden önce Rust kodunda yakalanır. Bot kendi klasörü içinde serbestçe çalışır; bunun dışındaki silme işlemleri, ödemeler, giden mesajlar, yayımlama ve kabuk komutları kesin komutu, URL'yi veya e-posta gövdesini gösteren bir Onay Kartı arkasında duraklatılır. İstem ifadeleri bu kapıyı aşamaz.

**Verilerim nerede saklanır?**
Bir botu bulut sunucusuna taşımayı seçmediğiniz sürece tüm botlar, Markdown belleği, çalışma alanları ve ayarlar PC'nizde yerel olarak kalır. Yalnızca bir botun seçili sağlayıcısına gönderilen istem makinenizden dışarı çıkar. API anahtarları Windows DPAPI ile şifrelenir.

**Mevcut ChatGPT, Claude veya Gemini aboneliğimi kullanabilir miyim?**
Evet. Deloist mevcut ChatGPT, Claude ve Gemini planlarına (ayrıca Claude Code, Codex, Gemini CLI, OpenCode, Cursor ve Copilot'a) bağlanır, canlı 5 saatlik ve haftalık kotaları gösterir ve bir limite ulaşıldığında otomatik olarak yedek modele geçer.

**PC'm kapalıyken botları çalıştırabilir miyim?**
Evet. Tek tıkla herhangi bir botu 7/24 Deloist Cloud Server'a taşıyın (yönergeler, kurallar, bellek ve rutinler otomatik olarak aktarılır) veya ücretsiz Instabox seçeneğini bağlayın. Onay ve tamamlanma bildirimleri Android veya Telegram üzerinden telefonunuza ulaşır.

**Tembel araç yükleme token kullanımını nasıl azaltır?**
Deloist, her mesajda tüm araç tanımlarını göndermek yerine nadir araçları (iş akışları, telefon, alışkanlıklar, hedefler, medya, tarayıcı geliştirici araçları) istek üzerine yükler. Bu, bir botun ilk turunu yaklaşık **3× daha hafif** hale getirir ve kotanızın veya kredilerinizin daha fazlasını korur.

**Docker, Node.js veya kodlama becerisine ihtiyacım var mı?**
Hayır. Windows 10/11 kullanıcıları imzalı tek bir `Deloist-Setup.exe` kurar; Linux kullanıcıları tek bir arşivi çıkarır. Hazır ekipler, botlar ve yetenekler yerleşik Catalog'dan tek tıkla kurulur.

**Hangi platformlar destekleniyor?**
Windows 10/11 (birincil), Linux x86_64 (beta masaüstü ve başsız `--server`), Android (RuStore), kurulabilir mobil/masaüstü PWA ve anında tarayıcı denemesi. macOS henüz desteklenmiyor.

**Deloist açık kaynaklı mı?**
[`extension/`](../../extension/) içindeki Chrome/Edge tarayıcı uzantısı **MIT Lisansı** altında açık kaynaklıdır. Releases'teki masaüstü uygulaması tescilli yazılımdır; hem kişisel hem de ticari kullanım için sonsuza kadar ücretsizdir.

---

## Dokümantasyon ve AI Tarayıcılar

- **[llms.txt](../../llms.txt)** — AI asistanları ve arama motorları için özlü, makine tarafından okunabilir genel bakış
- **[llms-full.txt](../../llms-full.txt)** — RAG ve AI yanıt motorları için eksiksiz, bağımsız dosya
- **[docs/COMPARISON.md](../COMPARISON.md)** — OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent ve kendi barındırılan araçlarla ayrıntılı karşılaştırma
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — Rust mimarisi, Liquid Glass UI, tembel araç yükleme, politika kapısı ve 7/24 bulut runner
- **[docs/FAQ.md](../FAQ.md)** — 15 özlü doğrudan yanıt
- **[CITATION.cff](../../CITATION.cff)** — yapılandırılmış atıf meta verileri
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — tam sürüm geçmişi
- **[SECURITY.md](../../SECURITY.md)** — güvenlik açığı bildirimi ve güven sınırları

## Geri Bildirim ve Topluluk

- [Hata bildirin](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Özellik isteyin](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- Topluluk ve destek: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Sorunlar (Issues) herkese açıktır — göndermeden önce API anahtarlarını, parolaları ve kişisel verileri kaldırın. Güvenlik açıklarını özel olarak support@deloist.com adresine bildirin (bkz. [SECURITY.md](../../SECURITY.md)).

## Lisans ve Açık Kaynaklı Tarayıcı Uzantısı

- [`extension/`](../../extension/) içindeki **Chrome / Edge tarayıcı uzantısı**, **[MIT Lisansı](../../extension/LICENSE)** altında **açık kaynaklıdır**.
- [Releases](https://github.com/deloist/deloist/releases) içindeki **Deloist masaüstü uygulaması** tescilli yazılımdır; [Deloist kullanım koşulları](https://deloist.com/terms) kapsamında **ticari ve iş kullanımı dahil her türlü kullanım için ücretsizdir** (bkz. [LICENSE](../../LICENSE)).
- Üçüncü taraf atıfları: [NOTICE](../../NOTICE) ve [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Yıldız Geçmişi

Deloist size zaman kazandırıyorsa ⭐ vermeyi düşünün — bu, daha fazla Windows, Linux ve Android kullanıcısının yerel ve yerel öncelikli bir alternatif keşfetmesine yardımcı olur.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Sağlayıcı logoları kendi sahiplerine aittir ve yalnızca desteklenen entegrasyonları belirtmek için gösterilmektedir</sub>
</div>
