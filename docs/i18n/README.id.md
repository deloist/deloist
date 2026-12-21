<div align="center">

<img src="../images/bots.webp" width="380" alt="Bot AI Deloist: bola kaca dengan mata bercahaya yang tersenyum, berpikir, mencari, dan tidur">

# Deloist

**Tim agen AI lokal-utama (local-first) & harness agen AI universal — dibangun dengan Rust dan antarmuka Liquid Glass UI.**<br>
Aplikasi natif untuk **Windows 10/11, Linux (beta), Android & Cloud 24/7** — alternatif bagi **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork**, dan **Muse**.

Jalankan tim agen AI yang persisten menggunakan **model dan langganan Anda sendiri** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP & ACP) — dengan **giliran pertama 3× lebih ringan**, **kartu persetujuan yang ditegakkan aplikasi**, **51 aturan messenger**, **kontrol peramban khusus**, **pembelajaran mandiri harian**, **suara luring (offline)**, dan **memori Markdown yang kompatibel dengan Obsidian**.

[![Rilis terbaru](https://img.shields.io/github/v/release/deloist/deloist?label=rilis&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Unduhan](https://img.shields.io/github/downloads/deloist/deloist/total?label=unduhan&color=f97316)](https://github.com/deloist/deloist/releases)
[![Platform](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#mulai-cepat-windows-linux-android--web)
[![Dibangun dengan Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#arsitektur--privasi-data)
[![Aplikasi Gratis](https://img.shields.io/badge/app-gratis%20(pribadi%20%26%20bisnis)-22c55e)](#harga-aplikasi-gratis-bawa-model-anda-sendiri)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Unduh untuk Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Coba Online (Tanpa Instalasi)](https://my.deloist.com/cloud)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Situs Web](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[Catatan Rilis](../../CHANGELOG.en.md) ·
[Perbandingan](../COMPARISON.md) ·
[Arsitektur](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Mengapa Deloist](#mengapa-deloist) · [Perbandingan](#perbandingan) · [Mulai Cepat](#mulai-cepat-windows-linux-android--web) · [Kemampuan](#kemampuan-utama) · [Kasus Penggunaan](#kasus-penggunaan) · [Arsitektur](#arsitektur--privasi-data) · [Harga](#harga-aplikasi-gratis-bawa-model-anda-sendiri) · [Peta Jalan](#peta-jalan) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Aplikasi desktop Deloist 0.6.9 Liquid Glass: bilah sisi tim multi-agen, log kerja yang diperluas, jawaban Markdown dengan reaksi emoji, dan kotak pesan yang bersih">
</picture>

## Mengapa Deloist

Sebagian besar alat agen AI memaksa kompromi yang buruk: **bot cloud tertutup** mengunci Anda ke satu vendor dan menyimpan data Anda di server mereka, sementara **platform self-hosted** menuntut Docker, Postgres, Node 24, dan pengaturan terminal yang rapuh.

**Deloist** adalah **satu aplikasi Rust natif** dengan antarmuka modern **Liquid Glass UI** (WebView2 di Windows, WebKitGTK di Linux, `--server` tanpa antarmuka, PWA seluler, dan aplikasi Android) yang menjalankan **tim multi-agen persisten di PC Anda — atau 24/7 di cloud**:

- **Tanpa beban infrastruktur** — pasang satu berkas `.exe` bertanda tangan digital (tanpa Docker, tanpa beban Electron, tanpa Postgres) atau langsung buka uji coba peramban tanpa instalasi sama sekali.
- **Harness agen AI universal (giliran pertama 3× lebih ringan)** — pemuatan alat secara malas (lazy tool loading) hanya mengambil alat yang jarang dipakai saat diminta alih-alih membebani setiap prompt, dan statistik prompt-cache langsung menjaga eksekusi panjang tetap cepat dan hemat.
- **Model & agen pemrograman apa pun dalam satu tim** — padukan ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio, ditambah **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** melalui **MCP** dan **ACP** dengan pelacakan kuota 5 jam/mingguan secara langsung serta failover otomatis.
- **Keamanan human-in-the-loop yang ditegakkan aplikasi** — runtime Rust (bukan prompt) menjeda penghapusan berkas, pembayaran, pesan keluar, dan perintah shell di balik **Kartu Persetujuan (Approval Cards)** dengan pratinjau mentah yang persis.
- **Hibrida PC + Cloud Runner 24/7** — simpan berkas pribadi dan suara luring secara lokal, atau pindahkan bot mana pun ke server cloud 24/7 dalam satu klik saat komputer Anda dimatikan.
- **Pembelajaran mandiri harian & memori siap Obsidian** — bot meninjau percakapan harian untuk memperbarui memori `.md` biasa dan menyimpan folder keterampilan yang dapat dipakai ulang (lengkap dengan skrip & referensi), masing-masing disertai **Undo** satu klik.

---

## Perbandingan

> Rincian lengkap fitur demi fitur: **[docs/COMPARISON.md](../COMPARISON.md)**

| Kemampuan | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw & Platform Self-Hosted** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Instalasi & runtime** | **Rust Natif + Liquid Glass** (`.exe`, Linux beta, Android, PWA; tanpa Docker) | Cloud SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 & uji coba online** | **Uji coba web instan + Cloud Runner 24/7 satu klik** | Cloud SaaS | VPS / kontainer kelola sendiri |
| **Model & paket BYO** | **30+ penyedia, Ollama/LM Studio, paket BYO ChatGPT/Claude/Gemini + failover** | Terkunci pada 1 vendor | Multi-model / agen CLI |
| **Efisiensi harness** | **Lazy tool loading (giliran pertama 3× lebih ringan)** + statistik cache hit | Dikelola vendor | Sering mengirim seluruh skema di tiap giliran |
| **Agen pemrograman (ACP / MCP)** | **Bawaan** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Terbatas / khusus vendor | Bervariasi tiap proyek |
| **Kartu persetujuan (HITL)** | **Gerbang ditegakkan Rust** (perintah/URL/email persis; rutinitas malam khusus aturan) | Dasar atau tidak ada | Bervariasi (sering bebas di dalam kontainer) |
| **Pengaman messenger** | **51 messenger × 6 aturan per tindakan** (`Never / Ask / Allow`) | Terbatas | Saluran sedikit, izin kasar |
| **Peramban khusus** | **Chrome/Obscura/Moli terlihat + Take Control + ekstensi MIT** | Peramban cloud | Peramban kontainer / VNC |
| **Suara luring & snip layar** | **STT luring lokal**, TTS bebas genggam + menyela (barge-in), snip layar | Hanya cloud | Sebagian besar hanya teks |
| **Memori & pembelajaran** | **Markdown biasa (Obsidian) + pembelajaran mandiri harian & folder keterampilan** | Memori cloud buram | Basis data atau berkas campuran |
| **Harga** | **Aplikasi gratis** (pribadi & bisnis) + BYOM atau **Credits** bayar sesuai pakai | Langganan vendor berbayar | OSS gratis / hosting berbayar |

---

## Mulai Cepat (Windows, Linux, Android & Web)

### Windows 10 / 11 (disarankan)
1. Unduh pemasang bertanda tangan digital: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 sudah tersedia di Windows 11).
2. Hubungkan model apa saja: **paket gratis** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **Ollama / LM Studio lokal**, **langganan atau kunci API ChatGPT / Claude / Gemini Anda sendiri**, atau **Deloist Credits** prabayar.
3. Pasang tim, bot, atau keterampilan siap pakai dari **Catalog** dalam satu klik dan berikan tugas pertama Anda lewat teks atau suara.

### Coba Online (Tanpa Instalasi)
- Luncurkan ruang kerja Liquid Glass langsung di peramban Anda: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (Bahasa Rusia: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (beta) & Android
- **Linux Desktop** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux Headless Server** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Checksum:** diterbitkan dalam `SHA256SUMS-linux.txt` di setiap rilis.
- **Android & PWA:** pasang aplikasi Android melalui RuStore, atau pasang Deloist sebagai PWA di iPhone, Android, dan desktop untuk notifikasi push langsung.

Pembaruan ditandatangani secara digital dan dipasang dalam satu klik dari dalam aplikasi.

---

## Kemampuan Utama

### Liquid Glass UI di Mana Saja (Desktop, Bot Dock & Seluler)

Seluruh aplikasi berbagi satu antarmuka **Liquid Glass** terpadu yang dibangun dengan React 19 dan Tailwind v4 — **Tampilan Simple** untuk kerja harian yang tenang, **Tampilan Full** untuk pengguna mahir, tema Gelap & Terang, UI Bahasa Inggris & Rusia, **Desktop Bot Dock** di tepi layar dengan 20 avatar bola kaca hidup, serta **aplikasi seluler PWA / Android** yang dapat dipasang untuk memberi tahu Anda kapan pun bot memerlukan persetujuan atau menyelesaikan tugas.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Tampilan PWA seluler Liquid Glass Deloist 0.6.9 bersama dock bot desktop mengambang dengan lencana menunggu persetujuan">
</picture>

### Tim Multi-Agen, Obrolan Kaya Fitur & Ruang Kerja Markdown

Kelompokkan bot spesialis (Sales, Editor, Researcher, Assistant, Coder) ke dalam tim dengan memori bersama dan serah terima `@`-mention. Sejak **0.6.9**, obrolan menyertakan **kartu pratinjau tautan**, **sampul YouTube**, **pemutaran video langsung**, **reaksi emoji** (`👍`/`👎` memberi umpan balik ke giliran berikutnya), **putar ulang percakapan** (menjaga berkas dan memori tetap utuh), **pesan antrean yang dapat diedit** (panah Atas menarik kembali pesan terbaru ke kotak ketik), serta catatan niat satu baris sebelum pekerjaan multi-langkah.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Serah terima multi-agen: Analyst meneruskan tugas ke asisten Store di dalam satu utas">
</picture>

<details>
<summary><b>Pratinjau: penampil berkas Markdown bawaan & ruang kerja siap Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Pratinjau berkas Markdown Deloist 0.6.9 dengan tombol alih Preview/Source, Copy, Open in VS Code, dan Download">
</picture>
</details>

### Harness Agen AI Universal (30+ Model, Langganan, MCP & ACP)

Tetapkan model berbeda untuk setiap bot — model cepat untuk pemantauan, model terdepan untuk penalaran, model lokal untuk berkas pribadi. Lazy tool loading memangkas beban giliran pertama sekitar **~3×** dengan hanya membuka alat yang jarang dipakai saat diminta, dan pengukur kuota langsung melacak **batas 5 jam dan mingguan** untuk paket ChatGPT, Claude, serta Gemini dengan failover otomatis ke model cadangan.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Jaringan agen multi-model yang mendukung OpenAI, Anthropic, Google, DeepSeek, Ollama, dan agen pemrograman">
</picture>

| Kategori | Penyedia & Agen yang Didukung |
|---|---|
| **LLM Cloud** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **API Cepat & Router** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Inferensi Lokal** | Ollama, LM Studio, titik akhir apa pun yang kompatibel dengan OpenAI |
| **Agen Pemrograman (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Protokol Alat** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Pratinjau: pelacak kuota langganan langsung & cadangan otomatis</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Pelacakan kuota 5 jam dan mingguan secara langsung untuk langganan ChatGPT, Claude, dan Gemini">
</picture>
</details>

### Kartu Persetujuan yang Ditegakkan Aplikasi (Kotak Masuk `Needs you`)

Bot tidak pernah diam-diam menghapus berkas di luar ruang kerjanya, membelanjakan uang, menerbitkan postingan, atau mengirim email ke orang lain. Pemanggilan alat yang berisiko dijeda di dalam kode Rust dan menampilkan **Kartu Persetujuan (Approval Card)** yang memperlihatkan perintah mentah, URL, penerima, atau isi email secara persis — prompt injection tidak dapat menembus gerbang ini. Kartu yang tertunda muncul di kotak masuk **Needs you** dan tetap bertahan meski aplikasi dimulai ulang.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Kartu persetujuan Liquid Glass Deloist 0.6.9 yang meminta izin mengirim email dengan indikator Risk high, tombol Decline, dan Allow once">
</picture>

### Aturan 51 Messenger & Peramban Bot Khusus

Bot berinteraksi dengan **51 messenger** (Telegram, WhatsApp, VK, MAX & 47 lainnya) di bawah 6 izin independen (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) yang diatur ke `Never`, `Ask`, atau `Allow`. Cari **saluran Telegram publik berdasarkan kata kunci tanpa peramban**. Untuk situs web, pilih **Chrome, Obscura, atau Moli** sebagai peramban terlihat milik bot dengan **Take Control** satu klik — domain perbankan dan pemerintah diblokir keras secara bawaan. [Ekstensi Chrome/Edge sumber terbuka MIT](../../extension/) opsional memberikan akses berbasis daftar izin ke peramban Anda sendiri.

<details>
<summary><b>Pratinjau: matriks kebijakan per messenger</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Aturan keamanan per tindakan untuk Telegram dan 51 messenger">
</picture>
</details>

<details>
<summary><b>Pratinjau: peramban bot khusus dengan Take Control</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Jendela peramban bot dengan tombol Take control langsung">
</picture>
</details>

### Alur Kerja Tahan Lama, Kanvas Visual, Tugas & Kebiasaan

Jelaskan pekerjaan berulang satu kali dan jalankan rantai multi-bot (`Trigger → Bot → Bot → Approval → Output`) sesuai jadwal atau melalui kanvas visual. Log eksekusi yang tahan lama tetap bertahan melewati restart dan jeda batas laju tanpa mengulang efek samping eksternal secara membabi buta. **Tasks, Reminders, dan Habits** bawaan mengurai pengingat sederhana secara lokal dengan **biaya nol token**.

<details>
<summary><b>Pratinjau: layar Workflows Deloist 0.6.9 & rantai bot yang dapat diperluas</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Layar Workflows Deloist 0.6.9 yang menampilkan rantai multi-bot terjadwal dengan pemicu, bot, persetujuan, dan keluaran">
</picture>
</details>

### Pembelajaran Mandiri Harian, Catalog & Tool Store Terbuka

Sekali sehari, bot meninjau percakapan mereka untuk mengubah koreksi menjadi memori Markdown biasa dan mengemas alur kerja berulang menjadi **folder keterampilan** (dengan `scripts/` dan `references/`), selalu menampilkan baris `Learned today` yang tenang dengan **Undo** satu klik. Pasang **tim, keterampilan, agen, aplikasi, alat, dan bot Grok** siap pakai dari Catalog bawaan — didukung oleh **[`toolstore/`](../../toolstore/)** publik yang terus diperbarui dan ditandatangani secara kriptografis.

<details>
<summary><b>Pratinjau: Catalog Deloist 0.6.9 (Ready teams, Skills, Agents, Apps, Tools & Grok bots)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Catalog Deloist 0.6.9 yang menampilkan tab Ready teams, Skills, Agents, Apps, Tools, dan Grok bots">
</picture>
</details>

### Cloud Runner 24/7 Hibrida, Suara Luring & Snip Layar

- **Hibrida PC + Cloud Runner 24/7** — pindahkan bot mana saja antara PC Anda dan server cloud Deloist (atau runner Instabox gratis) dalam satu klik; instruksi, aturan, memori, dan rutinitas ikut berpindah sementara fitur khusus PC ditandai dengan jelas.
- **STT lokal luring** — tahan pintasan keyboard untuk mendikte; pengenalan suara berjalan secara lokal (unduhan satu kali ~0.5 GB EN / ~0.6 GB RU, tanpa internet, tanpa biaya API).
- **Obrolan suara bebas genggam** — bot membalas dengan suara keras dan mendukung penyelaan (barge-in).
- **Snip layar & perbaikan teks** — lingkari area mana saja untuk bertanya kepada bot tentangnya, atau perbaiki teks terpilih di aplikasi Windows mana pun melalui pintasan.

<details>
<summary><b>Pratinjau: percakapan suara, snip layar & 20 avatar bola kaca hidup</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Percakapan suara luring dan snip layar dengan bot Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Dua puluh avatar bola kaca animasi yang menampilkan status bot secara langsung">
</p>
</details>

---

## Kasus Penggunaan

| Kasus Penggunaan | Bagaimana Deloist Membantu |
|---|---|
| **Asisten AI pribadi di Windows** | Pilah email, ringkas dokumen, lacak tugas/kebiasaan dengan nol token, kendalikan dengan suara luring & snip layar |
| **Harness agen AI universal** | Jalankan DeepSeek, Claude, ChatGPT, Gemini, atau Ollama lokal dengan giliran pertama 3× lebih ringan, statistik cache hit & failover kuota |
| **Kokpit multi-agen pengembang** | Orkestrasi Claude Code, Codex, Gemini CLI, OpenCode & alat MCP di seluruh ruang kerja bersama dengan persetujuan perintah mentah |
| **Tim penjual e-commerce & marketplace** | Pantau stok, harga pesaing, ulasan, dan ringkasan penjualan mingguan menggunakan keterampilan khusus [`toolstore/`](../../toolstore/) |
| **Riset & pemantauan otomatis 24/7** | Pindahkan bot ke cloud runner, jalankan alur kerja multi-bot terjadwal, cari saluran Telegram publik, terima notifikasi push seluler |

---

## Arsitektur & Privasi Data

> Ringkasan teknis terperinci: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Kebijakan keamanan: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Anda: teks, suara,<br/>snip layar, seluler"]) --> team

    subgraph pc ["PC Anda atau Cloud 24/7 (Rust + Liquid Glass)"]
        team["Tim bot<br/>peran · memori Markdown · folder keterampilan"]
        routines["Alur kerja & pembelajaran mandiri harian<br/>log eksekusi tahan lama"] --> team
        team --> tools["Berkas · peramban terlihat ·<br/>51 messenger · MCP / ACP"]
        tools --> gate{"Gerbang kebijakan<br/>ditegakkan Rust"}
        gate -- "diizinkan" --> done(["Hasil"])
        gate -- "tanya" --> card["Kartu persetujuan<br/>(Needs you)"]
        card -- "Izinkan sekali" --> done
    end

    team <--> models[("Lazy harness → Model / agen CLI:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Isolasi ruang kerja** — setiap bot hanya beroperasi bebas di dalam foldernya sendiri; penulisan eksternal, perintah shell, dan tindakan keluar melewati aturan kebijakan dan kartu persetujuan.
- **Pengeluaran data minimal** — teks permintaan hanya dikirim ke penyedia yang dipilih untuk bot tersebut. Kunci API dienkripsi saat disimpan menggunakan **Windows DPAPI**.
- **Baki sistem latar belakang + sinkronisasi seluler** — menutup jendela akan meminimalkan Deloist ke baki sistem sementara alur kerja tetap berjalan; perangkat yang dipasangkan tetap tersinkronisasi dengan notifikasi push.

---

## Harga: Aplikasi Gratis, Bawa Model Anda Sendiri

Aplikasi Deloist **gratis selamanya baik untuk penggunaan pribadi maupun bisnis** — tanpa batas waktu uji coba, tanpa fitur lokal di balik paywall.

| Mode | Biaya | Rincian |
|---|---|---|
| **Model Gratis & Lokal** | **$0** | **Ollama / LM Studio** lokal di PC Anda, ditambah paket gratis dari NVIDIA NIM, Groq, Google AI Studio, OpenRouter, dan Z.ai |
| **Kunci atau Langganan Anda Sendiri** | **Tarif penyedia** | Hubungkan langsung langganan atau kunci API **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** Anda yang sudah ada |
| **Deloist Credits** | **Bayar sesuai pakai** | Saldo kredit prabayar opsional tanpa biaya bulanan, kredit selamat datang saat masuk, dan paket hemat hingga **15%** |

---

## Peta Jalan

| Status | Tonggak Pencapaian |
|---|---|
| **Dirilis (0.6.x)** | Liquid Glass UI (desktop, dock, PWA seluler), aplikasi Android (RuStore), uji coba online instan, Cloud Runner 24/7 satu klik, lazy tool loading 3× lebih ringan, pembelajaran mandiri harian & folder keterampilan, kartu tautan & reaksi emoji & putar ulang, matriks kebijakan 51 messenger, suara luring, ekstensi Chrome/Edge MIT, Tool Store publik bertanda tangan digital |
| **Direncanakan** | **Penerbitan & penilaian katalog komunitas** — bagikan dan beri peringkat bot serta keterampilan kustom |
| **Direncanakan** | **Pemicu peristiwa eksternal** — mulai alur kerja dari peristiwa GitHub, email, dan webhook |
| **Direncanakan** | **Build macOS** — dukungan desktop natif selain Windows & Linux |

---

## FAQ

> FAQ lengkap 15 pertanyaan: **[docs/FAQ.md](../FAQ.md)**

**Bagaimana Deloist mencegah agen otonom menghapus berkas, membelanjakan uang, atau mengirim pesan ke kontak?**
Setiap pemanggilan alat yang berisiko dicegat dalam kode Rust sebelum dijalankan. Di dalam foldernya sendiri, bot bekerja dengan bebas; penghapusan di luar folder tersebut, pembayaran, pesan keluar, penerbitan, dan perintah shell dijeda di balik Kartu Persetujuan yang menampilkan perintah, URL, atau isi email persis. Kalimat pada prompt tidak dapat melewati gerbang ini.

**Di mana data saya disimpan?**
Semua bot, memori Markdown, ruang kerja, dan pengaturan tetap berada secara lokal di PC Anda kecuali Anda memilih untuk memindahkan bot ke server cloud. Hanya prompt yang dikirim ke penyedia pilihan bot yang keluar dari mesin Anda. Kunci API dienkripsi melalui Windows DPAPI.

**Dapatkah saya menggunakan langganan ChatGPT, Claude, atau Gemini saya yang sudah ada?**
Ya. Deloist terhubung ke paket ChatGPT, Claude, dan Gemini yang sudah ada (serta Claude Code, Codex, Gemini CLI, OpenCode, Cursor, dan Copilot), menampilkan kuota 5 jam dan mingguan secara langsung, serta otomatis beralih ke model cadangan saat batas tercapai.

**Dapatkah saya menjalankan bot saat PC saya dimatikan?**
Ya. Pindahkan bot mana pun ke Deloist Cloud Server 24/7 dalam satu klik (instruksi, aturan, memori, dan rutinitas berpindah otomatis) atau hubungkan opsi Instabox gratis. Pemberitahuan persetujuan dan penyelesaian masuk ke ponsel Anda melalui Android atau Telegram.

**Bagaimana lazy tool loading mengurangi penggunaan token?**
Alih-alih mengirim semua definisi alat pada setiap pesan, Deloist memuat alat yang jarang dipakai (alur kerja, telepon, kebiasaan, sasaran, media, devtools peramban) saat diminta. Hal itu membuat giliran pertama bot kira-kira **3× lebih ringan** dan menghemat lebih banyak kuota atau kredit Anda.

**Apakah saya memerlukan Docker, Node.js, atau keahlian pemrograman?**
Tidak. Pengguna Windows 10/11 cukup memasang satu `Deloist-Setup.exe` bertanda tangan digital; pengguna Linux mengekstrak satu arsip. Tim, bot, dan keterampilan siap pakai dipasang dari Catalog bawaan dalam satu klik.

**Platform apa saja yang didukung?**
Windows 10/11 (utama), Linux x86_64 (desktop beta & `--server` tanpa antarmuka), Android (RuStore), PWA seluler/desktop yang dapat dipasang, dan uji coba peramban instan. macOS belum didukung.

**Apakah Deloist bersumber terbuka (open source)?**
Ekstensi peramban Chrome/Edge di [`extension/`](../../extension/) bersumber terbuka di bawah **Lisensi MIT**. Aplikasi desktop di Releases adalah perangkat lunak berpemilik, gratis selamanya untuk penggunaan pribadi maupun komersial.

---

## Dokumentasi & Perayap AI

- **[llms.txt](../../llms.txt)** — ringkasan ringkas yang dapat dibaca mesin untuk asisten AI dan mesin pencari
- **[llms-full.txt](../../llms-full.txt)** — berkas lengkap mandiri untuk RAG dan mesin penjawab AI
- **[docs/COMPARISON.md](../COMPARISON.md)** — perbandingan terperinci vs OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent & alat self-hosted
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — arsitektur Rust, Liquid Glass UI, lazy tool loading, gerbang kebijakan & cloud runner 24/7
- **[docs/FAQ.md](../FAQ.md)** — 15 jawaban langsung yang ringkas
- **[CITATION.cff](../../CITATION.cff)** — metadata sitasi terstruktur
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — riwayat rilis lengkap
- **[SECURITY.md](../../SECURITY.md)** — pengungkapan kerentanan dan batas kepercayaan

## Masukan & Komunitas

- [Laporkan bug](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Minta fitur](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- Komunitas & dukungan: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Issue bersifat publik — hapus kunci API, kata sandi, dan data pribadi sebelum mengirim. Laporkan kerentanan keamanan secara pribadi ke support@deloist.com (lihat [SECURITY.md](../../SECURITY.md)).

## Lisensi & Ekstensi Peramban Sumber Terbuka

- **Ekstensi peramban Chrome / Edge** di [`extension/`](../../extension/) bersifat **sumber terbuka di bawah [Lisensi MIT](../../extension/LICENSE)**.
- **Aplikasi desktop Deloist** di [Releases](https://github.com/deloist/deloist/releases) adalah perangkat lunak berpemilik, **gratis untuk segala penggunaan termasuk penggunaan komersial dan bisnis** berdasarkan [ketentuan penggunaan Deloist](https://deloist.com/terms) (lihat [LICENSE](../../LICENSE)).
- Atribusi pihak ketiga: [NOTICE](../../NOTICE) dan [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Riwayat Bintang

Jika Deloist menghemat waktu Anda, pertimbangkan untuk memberikan ⭐ — ini membantu lebih banyak pengguna Windows, Linux & Android menemukan alternatif natif yang mengutamakan lokal.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Logo penyedia adalah milik masing-masing pemiliknya dan ditampilkan semata-mata untuk mengidentifikasi integrasi yang didukung</sub>
</div>
