<div align="center">

<img src="../images/bots.webp" width="380" alt="Bot AI Deloist: sfera kaca dengan mata bercahaya yang tersenyum, berfikir, mencari, dan tidur">

# Deloist

**Pasukan ejen AI utamakan tempatan (local-first) & rangka kerja ejen AI universal — dibina dalam Rust dengan antara muka Liquid Glass.**<br>
Aplikasi natif untuk **Windows 10/11, Linux (beta), Android & Awan 24/7** — alternatif kepada **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork**, dan **Muse**.

Jalankan pasukan ejen AI yang berterusan menggunakan **model dan langganan anda sendiri** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP & ACP) — dengan **pusingan pertama 3× lebih ringan**, **kad kelulusan yang dikuatkuasakan oleh aplikasi**, **51 peraturan messenger**, **kawalan pelayar khusus**, **pembelajaran kendiri harian**, **suara luar talian**, dan **memori Markdown yang serasi dengan Obsidian**.

[![Keluaran terkini](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Muat turun](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![Platform](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#mula-pantas-windows-linux-android--web)
[![Dibina dengan Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#seni-bina--privasi-data)
[![Aplikasi Percuma](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#harga-aplikasi-percuma-bawa-model-anda-sendiri)
[![Bintang GitHub](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Muat turun untuk Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Cuba Dalam Talian (Tanpa Pemasangan)](https://my.deloist.com/cloud)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Laman Web](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[Log Perubahan](../../CHANGELOG.en.md) ·
[Perbandingan](../COMPARISON.md) ·
[Seni Bina](../ARCHITECTURE.md) ·
[Soalan Lazim](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Mengapa Deloist](#mengapa-deloist) · [Perbandingan](#perbandingan) · [Mula Pantas](#mula-pantas-windows-linux-android--web) · [Keupayaan Utama](#keupayaan-utama) · [Kes Penggunaan](#kes-penggunaan) · [Seni Bina](#seni-bina--privasi-data) · [Harga](#harga-aplikasi-percuma-bawa-model-anda-sendiri) · [Peta Hala Tuju](#peta-hala-tuju) · [Soalan Lazim](#soalan-lazim)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Aplikasi desktop Deloist 0.6.9 Liquid Glass: bar sisi pasukan berbilang ejen, log kerja dikembangkan, jawapan Markdown dengan reaksi emoji, dan ruang karang yang kemas">
</picture>

## Mengapa Deloist

Kebanyakan alat ejen AI memaksa kompromi yang merugikan: **bot awan tertutup** mengunci anda kepada satu vendor dan menyimpan data anda pada pelayan mereka, manakala **platform hos kendiri** memerlukan Docker, Postgres, Node 24, dan tetapan terminal yang rapuh.

**Deloist** ialah **satu aplikasi natif Rust** dengan antara muka **Liquid Glass** moden (WebView2 pada Windows, WebKitGTK pada Linux, `--server` tanpa kepala, PWA mudah alih, dan aplikasi Android) yang menjalankan **pasukan berbilang ejen yang berterusan pada PC anda — atau 24/7 di awan**:

- **Sifar beban infrastruktur** — pasang satu fail `.exe` yang ditandatangani (tiada Docker, tiada beban Electron, tiada Postgres) atau buka percubaan pelayar segera tanpa sebarang pemasangan.
- **Rangka kerja ejen AI universal (pusingan pertama 3× lebih ringan)** — pemuatan alat secara malas (lazy tool loading) mengambil alat jarang atas permintaan berbanding memenuhi setiap prompt, dan statistik cache prompt langsung memastikan larian panjang kekal pantas serta menjimatkan.
- **Mana-mana model & ejen pengekodan dalam satu pasukan** — gabungkan ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio, serta **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** melalui **MCP** dan **ACP** dengan penjejakan kuota 5 jam/mingguan secara langsung dan failover automatik.
- **Keselamatan pengawasan manusia yang dikuatkuasakan aplikasi** — masa jalan Rust (bukan sekali-kali prompt) menjeda pemadaman, pembayaran, mesej keluar, dan arahan shell di sebalik **Kad Kelulusan (Approval Cards)** dengan pratonton mentah yang tepat.
- **Hibrid PC + Pelari Awan 24/7** — simpan fail peribadi dan suara luar talian secara tempatan, atau pindahkan mana-mana bot ke pelayan awan 24/7 dalam satu klik apabila komputer anda dimatikan.
- **Pembelajaran kendiri harian & memori sedia Obsidian** — bot menyemak perbualan harian untuk mengemas kini memori `.md` biasa dan menyimpan folder kemahiran boleh guna semula (berserta skrip & rujukan), setiap satunya dengan **Buat Asal (Undo)** satu klik.

---

## Perbandingan

> Pecahan penuh ciri demi ciri: **[docs/COMPARISON.md](../COMPARISON.md)**

| Keupayaan | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw & Platform Hos Kendiri** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Pemasangan & masa jalan** | **Rust Natif + Liquid Glass** (`.exe`, Linux beta, Android, PWA; tiada Docker) | SaaS Awan | Docker + Postgres / Electron + Node 24 |
| **24/7 & percubaan dalam talian** | **Percubaan web segera + Pelari Awan 24/7 1 klik** | SaaS Awan | VPS / kontena urus sendiri |
| **Model & pelan sendiri (BYO)** | **30+ penyedia, Ollama/LM Studio, pelan ChatGPT/Claude/Gemini sendiri + failover** | Terkunci kepada 1 vendor | Berbilang model / ejen CLI |
| **Kecekapan rangka kerja** | **Pemuatan alat malas (pusingan pertama 3× lebih ringan)** + statistik capaian cache | Diuruskan vendor | Selalunya menghantar skema penuh setiap pusingan |
| **Ejen pengekodan (ACP / MCP)** | **Terbina dalam** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Terhad / vendor sahaja | Berbeza mengikut projek |
| **Kad kelulusan (HITL)** | **Pintu kawalan dikuatkuasakan Rust** (arahan/URL/e-mel tepat; rutin malam ikut peraturan sahaja) | Asas atau tiada | Berbeza (selalunya tanpa sekatan dalam kontena) |
| **Kawalan messenger** | **51 messenger × 6 peraturan setiap tindakan** (`Never / Ask / Allow`) | Terhad | Sedikit saluran, kebenaran kasar |
| **Pelayar khusus** | **Chrome/Obscura/Moli kelihatan + Take Control + sambungan MIT** | Pelayar awan | Pelayar kontena / VNC |
| **Suara luar talian & keratan skrin** | **STT luar talian tempatan**, TTS bebas tangan + sampukan, keratan skrin | Awan sahaja | Kebanyakannya teks sahaja |
| **Memori & pembelajaran** | **Markdown biasa (Obsidian) + pembelajaran kendiri harian & folder kemahiran** | Memori awan kabur | Pangkalan data atau fail bercampur |
| **Harga** | **Aplikasi percuma** (peribadi & perniagaan) + BYOM atau **Credits** bayar ikut guna | Langganan vendor berbayar | OSS percuma / pengehosan berbayar |

---

## Mula Pantas (Windows, Linux, Android & Web)

### Windows 10 / 11 (disyorkan)
1. Muat turun pemasang yang ditandatangani: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 disertakan bersama Windows 11).
2. Sambungkan mana-mana model: **peringkat percuma** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **Ollama / LM Studio tempatan**, **langganan atau kunci API ChatGPT / Claude / Gemini anda sendiri**, atau **Deloist Credits** prabayar.
3. Pasang pasukan, bot, atau kemahiran siap pakai daripada **Katalog (Catalog)** dalam satu klik dan berikan tugasan pertama anda melalui teks atau suara.

### Cuba Dalam Talian (Tanpa Pemasangan)
- Lancarkan ruang kerja Liquid Glass terus dalam pelayar anda: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (Bahasa Rusia: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (beta) & Android
- **Desktop Linux** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Pelayan Tanpa Kepala Linux** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Checksum:** diterbitkan dalam `SHA256SUMS-linux.txt` bersama setiap keluaran.
- **Android & PWA:** pasang aplikasi Android melalui RuStore, atau pasang Deloist sebagai PWA pada iPhone, Android, dan desktop untuk makluman tolak masa nyata.

Kemas kini ditandatangani secara digital dan dipasang dalam satu klik di dalam aplikasi.

---

## Keupayaan Utama

### Antara Muka Liquid Glass Di Mana-Mana (Desktop, Dok Bot & Mudah Alih)

Keseluruhan aplikasi berkongsi satu antara muka **Liquid Glass** bersepadu yang dibina dengan React 19 dan Tailwind v4 — **Paparan mudah** untuk kerja harian yang tenang, **Paparan penuh** untuk pengguna mahir, tema Gelap & Cerah, antara muka Bahasa Inggeris & Rusia, **Dok Bot Desktop** di sisi dengan 20 avatar sfera kaca hidup, serta **PWA mudah alih / aplikasi Android** boleh pasang yang memaklumkan anda setiap kali bot memerlukan kelulusan atau menyelesaikan tugasan.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Paparan PWA mudah alih Deloist 0.6.9 Liquid Glass di sebelah dok bot desktop terapung dengan lencana menunggu kelulusan">
</picture>

### Pasukan Berbilang Ejen, Sembang Kaya & Ruang Kerja Markdown

Kumpulkan bot pakar (Jualan, Penyunting, Penyelidik, Pembantu, Pengaturcara) ke dalam pasukan dengan memori kongsi dan serahan tugasan melalui `@`-sebutan. Sejak **0.6.9**, sembang merangkumi **kad pratonton pautan**, **muka depan YouTube**, **main balik video sebaris**, **reaksi emoji** (`👍`/`👎` disalurkan kembali sebagai maklum balas pada pusingan seterusnya), **undur perbualan** (mengekalkan fail dan memori), **mesej beratur boleh edit** (anak panah Atas menarik mesej terkini kembali ke ruang karang), dan nota niat sebaris sebelum kerja berbilang langkah.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Serahan berbilang ejen: Penganalisis menyerahkan tugasan kepada pembantu Kedai dalam satu utas">
</picture>

<details>
<summary><b>Pratonton: pemapar fail Markdown terbina dalam & ruang kerja sedia Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Pratonton fail Markdown Deloist 0.6.9 dengan togol Pratonton/Sumber, Salin, Buka dalam VS Code, dan Muat Turun">
</picture>
</details>

### Rangka Kerja Ejen AI Universal (30+ Model, Langganan, MCP & ACP)

Tetapkan model berbeza untuk setiap bot — model pantas untuk pemantauan, model perintis untuk penaakulan, model tempatan untuk fail peribadi. Pemuatan alat secara malas mengurangkan beban pusingan pertama sekitar **3×** dengan hanya membuka alat jarang apabila diminta, dan meter kuota langsung menjejaki **had 5 jam dan mingguan** bagi pelan ChatGPT, Claude, serta Gemini dengan failover automatik ke model sandaran.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Rangkaian ejen berbilang model yang menyokong OpenAI, Anthropic, Google, DeepSeek, Ollama, dan ejen pengekodan">
</picture>

| Kategori | Penyedia & Ejen Disokong |
|---|---|
| **LLM Awan** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **API Pantas & Penghala** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Inferens Tempatan** | Ollama, LM Studio, mana-mana titik akhir serasi OpenAI |
| **Ejen Pengekodan (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Protokol Alat** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Pratonton: penjejak kuota langganan langsung & sandaran automatik</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Penjejakan kuota 5 jam dan mingguan secara langsung untuk langganan ChatGPT, Claude, dan Gemini">
</picture>
</details>

### Kad Kelulusan Dikuatkuasakan Aplikasi (Peti Masuk `Needs you`)

Bot tidak pernah memadam fail di luar ruang kerjanya secara senyap, membelanjakan wang, menerbitkan hantaran, atau menghantar e-mel kepada orang lain. Panggilan alat berisiko dijeda di dalam kod Rust dan memaparkan **Kad Kelulusan (Approval Card)** yang menunjukkan arahan mentah tepat, URL, penerima, atau isi e-mel — suntikan prompt tidak dapat melepasi sekatan ini. Kad yang menunggu muncul dalam peti masuk **Needs you** dan kekal walaupun selepas dimulakan semula.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Kad kelulusan Liquid Glass Deloist 0.6.9 meminta untuk menghantar e-mel dengan penunjuk Risiko tinggi, butang Tolak, dan Benarkan sekali">
</picture>

### Peraturan 51 Messenger & Pelayar Bot Khusus

Bot berinteraksi dengan **51 messenger** (Telegram, WhatsApp, VK, MAX & 47 lagi) di bawah 6 kebenaran bebas (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) yang ditetapkan kepada `Never`, `Ask`, atau `Allow`. Cari **saluran Telegram awam mengikut kata kunci tanpa pelayar**. Untuk laman web, pilih **Chrome, Obscura, atau Moli** sebagai pelayar kelihatan milik bot dengan **Take Control** satu klik — domain perbankan dan kerajaan disekat keras secara lalai. [Sambungan Chrome/Edge sumber terbuka MIT](../../extension/) pilihan memberi akses tersenarai dibenarkan ke pelayar anda sendiri.

<details>
<summary><b>Pratonton: matriks dasar setiap messenger</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Peraturan keselamatan setiap tindakan untuk Telegram dan 51 messenger">
</picture>
</details>

<details>
<summary><b>Pratonton: pelayar bot khusus dengan Take Control</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Tetingkap pelayar bot dengan butang Take control langsung">
</picture>
</details>

### Aliran Kerja Tahan Lasak, Kanvas Visual, Tugasan & Tabiat

Terangkan tugasan berulang sekali dan jalankan rantaian berbilang bot (`Trigger → Bot → Bot → Approval → Output`) mengikut jadual atau melalui kanvas visual. Log larian tahan lasak kekal merentas permulaan semula dan jeda had kadar tanpa mengulangi kesan sampingan luaran secara membuta tuli. **Tugasan, Peringatan, dan Tabiat** terbina dalam menghurai peringatan ringkas secara tempatan dengan **kos token sifar**.

<details>
<summary><b>Pratonton: skrin Aliran Kerja Deloist 0.6.9 & rantaian bot boleh kembang</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Skrin Aliran Kerja Deloist 0.6.9 menunjukkan rantaian berbilang bot berjadual dengan pencetus, bot, kelulusan, dan output">
</picture>
</details>

### Pembelajaran Kendiri Harian, Katalog & Kedai Alat Terbuka

Sekali sehari, bot menyemak perbualan mereka untuk menukar pembetulan menjadi memori Markdown biasa dan membungkus aliran kerja berulang ke dalam **folder kemahiran** (dengan `scripts/` dan `references/`), sentiasa memaparkan baris `Learned today` yang ringkas dengan **Buat Asal (Undo)** satu klik. Pasang **pasukan, kemahiran, ejen, aplikasi, alat, dan bot Grok** siap pakai daripada Katalog terbina dalam — disokong oleh **[`toolstore/`](../../toolstore/)** awam yang sentiasa dikemas kini dan ditandatangani secara kriptografi.

<details>
<summary><b>Pratonton: Katalog Deloist 0.6.9 (Pasukan sedia ada, Kemahiran, Ejen, Aplikasi, Alat & bot Grok)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Katalog Deloist 0.6.9 menunjukkan tab Ready teams, Skills, Agents, Apps, Tools, dan Grok bots">
</picture>
</details>

### Pelari Awan Hibrid 24/7, Suara Luar Talian & Keratan Skrin

- **Hibrid PC + Pelari Awan 24/7** — pindahkan mana-mana bot antara PC anda dan pelayan awan Deloist (atau pelari Instabox percuma) dalam satu klik; arahan, peraturan, memori, dan rutin dipindahkan bersamanya manakala ciri khusus PC dilabel dengan jelas.
- **STT tempatan luar talian** — tekan dan tahan kekunci pintas untuk merencana; pengecaman pertuturan berjalan secara tempatan (~0.5 GB EN / ~0.6 GB RU muat turun sekali sahaja, tiada internet, tiada yuran API).
- **Sembang suara bebas tangan** — bot membalas dengan kuat dan menyokong sampukan ketika bercakap.
- **Keratan skrin & pembaikan teks** — gariskan mana-mana kawasan untuk bertanya kepada bot mengenainya, atau baiki teks yang dipilih dalam mana-mana aplikasi Windows melalui pintasan.

<details>
<summary><b>Pratonton: perbualan suara, keratan skrin & 20 avatar sfera kaca hidup</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Perbualan suara luar talian dan keratan skrin dengan bot Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Dua puluh avatar sfera kaca beranimasi yang menunjukkan status bot secara langsung">
</p>
</details>

---

## Kes Penggunaan

| Kes Penggunaan | Bagaimana Deloist Membantu |
|---|---|
| **Pembantu AI peribadi di Windows** | Isih e-mel, ringkaskan dokumen, jejak tugasan/tabiat tanpa token, kawal dengan suara luar talian & keratan skrin |
| **Rangka kerja ejen AI universal** | Jalankan DeepSeek, Claude, ChatGPT, Gemini, atau Ollama tempatan dengan pusingan pertama 3× lebih ringan, statistik cache & failover kuota |
| **Kokpit berbilang ejen pembangun** | Atur Claude Code, Codex, Gemini CLI, OpenCode & alat MCP merentas ruang kerja kongsi dengan kelulusan arahan mentah |
| **Pasukan penjual e-dagang & pasaran** | Pantau stok, harga pesaing, ulasan, dan ringkasan jualan mingguan menggunakan kemahiran [`toolstore/`](../../toolstore/) khusus |
| **Penyelidikan & pemantauan automatik 24/7** | Pindahkan bot ke pelari awan, jalankan aliran kerja berbilang bot berjadual, cari saluran Telegram awam, terima makluman tolak mudah alih |

---

## Seni Bina & Privasi Data

> Gambaran keseluruhan teknikal terperinci: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Dasar keselamatan: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Anda: teks, suara,<br/>keratan skrin, mudah alih"]) --> team

    subgraph pc ["PC Anda atau Awan 24/7 (Rust + Liquid Glass)"]
        team["Pasukan bot<br/>peranan · memori Markdown · folder kemahiran"]
        routines["Aliran kerja & pembelajaran kendiri harian<br/>log larian tahan lasak"] --> team
        team --> tools["Fail · pelayar kelihatan ·<br/>51 messenger · MCP / ACP"]
        tools --> gate{"Pintu dasar<br/>dikuatkuasakan Rust"}
        gate -- "dibenarkan" --> done(["Hasil"])
        gate -- "tanya" --> card["Kad kelulusan<br/>(Needs you)"]
        card -- "Benarkan sekali" --> done
    end

    team <--> models[("Rangka kerja malas → Model / ejen CLI:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Pengasingan ruang kerja** — setiap bot beroperasi secara bebas hanya di dalam foldernya sendiri; penulisan luaran, arahan shell, dan tindakan keluar melalui peraturan dasar serta kad kelulusan.
- **Pengeluaran data minimum** — teks permintaan hanya dihantar kepada penyedia yang dipilih untuk bot tersebut. Kunci API disulitkan semasa rehat menggunakan **Windows DPAPI**.
- **Dulang latar belakang + penyegerakan mudah alih** — menutup tetingkap meminimumkan Deloist ke dulang sistem sementara aliran kerja terus berjalan; peranti berpasangan kekal disegerakkan dengan makluman tolak.

---

## Harga: Aplikasi Percuma, Bawa Model Anda Sendiri

Aplikasi Deloist adalah **percuma selamanya untuk kegunaan peribadi dan perniagaan** — tiada pemasa percubaan, tiada ciri tempatan berbayar.

| Mod | Kos | Butiran |
|---|---|---|
| **Model Percuma & Tempatan** | **$0** | **Ollama / LM Studio** tempatan pada PC anda, serta peringkat percuma daripada NVIDIA NIM, Groq, Google AI Studio, OpenRouter, dan Z.ai |
| **Kunci atau Langganan Anda Sendiri** | **Kadar penyedia** | Sambungkan langganan atau kunci API **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** sedia ada anda secara langsung |
| **Deloist Credits** | **Bayar ikut guna** | Baki kredit prabayar pilihan tanpa yuran bulanan, kredit alu-aluan semasa log masuk, dan pakej dengan diskaun sehingga **15%** |

---

## Peta Hala Tuju

| Status | Pencapaian |
|---|---|
| **Dikeluarkan (0.6.x)** | Antara muka Liquid Glass (desktop, dok, PWA mudah alih), aplikasi Android (RuStore), percubaan dalam talian segera, Pelari Awan 24/7 1 klik, pemuatan alat malas 3× lebih ringan, pembelajaran kendiri harian & folder kemahiran, kad pautan & reaksi emoji & undur, matriks dasar 51 messenger, suara luar talian, sambungan Chrome/Edge MIT, Tool Store awam bertandatangan |
| **Dirancang** | **Penerbitan & penilaian katalog komuniti** — kongsi dan nilai bot serta kemahiran tersuai |
| **Dirancang** | **Pencetus acara luaran** — mulakan aliran kerja daripada acara GitHub, e-mel, dan webhook |
| **Dirancang** | **Binaan macOS** — sokongan desktop natif selain Windows & Linux |

---

## Soalan Lazim

> Soalan Lazim lanjutan 15 soalan: **[docs/FAQ.md](../FAQ.md)**

**Bagaimanakah Deloist menghalang ejen autonomi daripada memadam fail, membelanjakan wang, atau menghantar mesej kepada kenalan?**
Setiap panggilan alat berisiko dipintas dalam kod Rust sebelum dilaksanakan. Di dalam foldernya sendiri bot bekerja dengan bebas; pemadaman di luarnya, pembayaran, mesej keluar, penerbitan, dan arahan shell dijeda di sebalik Kad Kelulusan yang menunjukkan arahan, URL, atau isi e-mel yang tepat. Susunan ayat prompt tidak dapat memintas sekatan ini.

**Di manakah data saya disimpan?**
Semua bot, memori Markdown, ruang kerja, dan tetapan kekal secara tempatan pada PC anda melainkan anda memilih untuk memindahkan bot ke pelayan awan. Hanya prompt yang dihantar kepada penyedia pilihan bot yang meninggalkan mesin anda. Kunci API disulitkan melalui Windows DPAPI.

**Bolehkah saya menggunakan langganan ChatGPT, Claude, atau Gemini saya yang sedia ada?**
Ya. Deloist bersambung ke pelan ChatGPT, Claude, dan Gemini sedia ada (serta Claude Code, Codex, Gemini CLI, OpenCode, Cursor, dan Copilot), memaparkan kuota 5 jam dan mingguan secara langsung, dan bertukar secara automatik ke model sandaran apabila had dicapai.

**Bolehkah saya menjalankan bot semasa PC saya dimatikan?**
Ya. Pindahkan mana-mana bot ke Pelayan Awan Deloist 24/7 dalam satu klik (arahan, peraturan, memori, dan rutin dipindahkan secara automatik) atau sambungkan pilihan Instabox percuma. Makluman kelulusan dan penyiapan sampai ke telefon anda melalui Android atau Telegram.

**Bagaimanakah pemuatan alat secara malas mengurangkan penggunaan token?**
Daripada menghantar setiap definisi alat pada setiap mesej, Deloist memuatkan alat jarang (aliran kerja, telefon, tabiat, matlamat, media, alat pembangun pelayar) atas permintaan. Itu menjadikan pusingan pertama bot kira-kira **3× lebih ringan** dan menjimatkan lebih banyak kuota atau kredit anda.

**Adakah saya memerlukan Docker, Node.js, atau kemahiran pengekodan?**
Tidak. Pengguna Windows 10/11 memasang satu `Deloist-Setup.exe` yang ditandatangani; pengguna Linux mengekstrak satu arkib. Pasukan, bot, dan kemahiran siap pakai dipasang daripada Katalog terbina dalam dengan satu klik.

**Apakah platform yang disokong?**
Windows 10/11 (utama), Linux x86_64 (desktop beta & `--server` tanpa kepala), Android (RuStore), PWA mudah alih/desktop boleh pasang, dan percubaan pelayar segera. macOS belum disokong lagi.

**Adakah Deloist sumber terbuka?**
Sambungan pelayar Chrome/Edge dalam [`extension/`](../../extension/) ialah sumber terbuka di bawah **MIT License**. Aplikasi desktop dalam Releases ialah perisian proprietari, percuma selamanya untuk kegunaan peribadi dan komersial.

---

## Dokumentasi & Perangkak AI

- **[llms.txt](../../llms.txt)** — gambaran ringkas boleh dibaca mesin untuk pembantu AI dan enjin carian
- **[llms-full.txt](../../llms-full.txt)** — dosier kendiri lengkap untuk RAG dan enjin jawapan AI
- **[docs/COMPARISON.md](../COMPARISON.md)** — perbandingan terperinci berbanding OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent & alat hos kendiri
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — seni bina Rust, antara muka Liquid Glass, pemuatan alat malas, pintu dasar & pelari awan 24/7
- **[docs/FAQ.md](../FAQ.md)** — 15 jawapan ringkas dan terus
- **[CITATION.cff](../../CITATION.cff)** — metadata petikan berstruktur
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — sejarah keluaran penuh
- **[SECURITY.md](../../SECURITY.md)** — pendedahan kelemahan dan sempadan kepercayaan

## Maklum Balas & Komuniti

- [Laporkan pepijat](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Minta ciri](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [Perbincangan GitHub](https://github.com/deloist/deloist/discussions)
- Komuniti & sokongan: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Isu adalah terbuka kepada umum — buang kunci API, kata laluan, dan data peribadi sebelum menghantar. Laporkan kelemahan keselamatan secara peribadi ke support@deloist.com (lihat [SECURITY.md](../../SECURITY.md)).

## Lesen & Sambungan Pelayar Sumber Terbuka

- **Sambungan pelayar Chrome / Edge** dalam [`extension/`](../../extension/) ialah **sumber terbuka di bawah [MIT License](../../extension/LICENSE)**.
- **Aplikasi desktop Deloist** dalam [Releases](https://github.com/deloist/deloist/releases) ialah perisian proprietari, **percuma untuk sebarang kegunaan termasuk kegunaan komersial dan perniagaan** di bawah [terma penggunaan Deloist](https://deloist.com/terms) (lihat [LICENSE](../../LICENSE)).
- Atribusi pihak ketiga: [NOTICE](../../NOTICE) dan [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Sejarah Bintang

Jika Deloist menjimatkan masa anda, pertimbangkan untuk memberikannya ⭐ — ia membantu lebih ramai pengguna Windows, Linux & Android menemui alternatif natif yang mengutamakan tempatan.

[![Carta Sejarah Bintang](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Logo penyedia adalah hak milik pemilik masing-masing dan dipaparkan semata-mata untuk mengenal pasti integrasi yang disokong</sub>
</div>
