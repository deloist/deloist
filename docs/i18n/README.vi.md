<div align="center">

<img src="../images/bots.webp" width="380" alt="Bot AI Deloist: những quả cầu thủy tinh với đôi mắt phát sáng biết mỉm cười, suy nghĩ, tìm kiếm và ngủ">

# Deloist

**Đội ngũ tác tử AI chạy cục bộ (local-first) & harness tác tử AI đa năng — xây dựng bằng Rust với giao diện Liquid Glass UI.**<br>
Ứng dụng gốc cho **Windows 10/11, Linux (beta), Android & Đám mây 24/7** — giải pháp thay thế cho **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork**, và **Muse**.

Vận hành một đội ngũ tác tử AI bền bỉ trên **chính các mô hình và gói đăng ký của bạn** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP & ACP) — với **lượt đầu nhẹ hơn 3×**, **thẻ phê duyệt do ứng dụng cưỡng chế**, **51 quy tắc nhắn tin**, **điều khiển trình duyệt chuyên dụng**, **tự học hàng ngày**, **giọng nói ngoại tuyến**, và **bộ nhớ Markdown tương thích Obsidian**.

[![Bản phát hành mới nhất](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Lượt tải](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![Nền tảng](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#bắt-đầu-nhanh-windows-linux-android--web)
[![Xây dựng bằng Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#kiến-trúc--quyền-riêng-tư-dữ-liệu)
[![Ứng dụng miễn phí](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#bảng-giá-ứng-dụng-miễn-phí-tự-mang-mô-hình-của-bạn)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Tải xuống cho Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Dùng thử trực tuyến (Không cần cài đặt)](https://my.deloist.com/cloud)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Trang web](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[Nhật ký thay đổi](../../CHANGELOG.en.md) ·
[So sánh](../COMPARISON.md) ·
[Kiến trúc](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Tại sao chọn Deloist](#tại-sao-chọn-deloist) · [So sánh](#so-sánh) · [Bắt đầu nhanh](#bắt-đầu-nhanh-windows-linux-android--web) · [Tính năng](#tính-năng-chính) · [Trường hợp sử dụng](#trường-hợp-sử-dụng) · [Kiến trúc](#kiến-trúc--quyền-riêng-tư-dữ-liệu) · [Bảng giá](#bảng-giá-ứng-dụng-miễn-phí-tự-mang-mô-hình-của-bạn) · [Lộ trình](#lộ-trình) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Ứng dụng máy tính Liquid Glass của Deloist 0.6.9: thanh bên đội ngũ đa tác tử, nhật ký công việc mở rộng, câu trả lời Markdown kèm biểu tượng cảm xúc và khung soạn thảo gọn gàng">
</picture>

## Tại sao chọn Deloist

Hầu hết các công cụ tác tử AI buộc bạn phải đánh đổi khó chịu: **các bot đám mây đóng** trói buộc bạn vào một nhà cung cấp duy nhất và giữ dữ liệu của bạn trên máy chủ của họ, trong khi **các nền tảng tự lưu trữ (self-hosted)** lại đòi hỏi Docker, Postgres, Node 24 và cấu hình dòng lệnh mong manh.

**Deloist** là một **ứng dụng Rust gốc duy nhất** với giao diện **Liquid Glass UI** hiện đại (WebView2 trên Windows, WebKitGTK trên Linux, `--server` không giao diện, PWA di động và ứng dụng Android) vận hành một **đội ngũ đa tác tử bền bỉ ngay trên PC của bạn — hoặc 24/7 trên đám mây**:

- **Không tốn công hạ tầng** — cài đặt một tệp `.exe` đã ký số (không Docker, không cồng kềnh Electron, không Postgres) hoặc mở ngay bản dùng thử trên trình duyệt mà không cần cài đặt.
- **Harness tác tử AI đa năng (lượt đầu nhẹ hơn 3×)** — cơ chế tải công cụ lười (lazy tool loading) chỉ nạp các công cụ hiếm khi có yêu cầu thay vì làm phình mọi câu lệnh, cùng thống kê bộ nhớ đệm (prompt-cache) trực tiếp giúp các tác vụ dài luôn nhanh và tiết kiệm.
- **Mọi mô hình & tác tử lập trình trong một đội** — kết hợp ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio, cùng **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** qua **MCP** và **ACP** với theo dõi hạn mức 5 giờ/hàng tuần trực tiếp và tự động chuyển dự phòng.
- **An toàn có sự giám sát của con người do ứng dụng cưỡng chế** — runtime Rust (không bao giờ dựa vào prompt) sẽ tạm dừng các thao tác xóa tệp, thanh toán, tin nhắn gửi ra ngoài và lệnh shell đằng sau **Thẻ phê duyệt (Approval Cards)** kèm bản xem trước thô chính xác.
- **Kết hợp PC + Cloud Runner 24/7** — giữ tệp riêng tư và giọng nói ngoại tuyến tại máy cục bộ, hoặc chuyển bất kỳ bot nào lên máy chủ đám mây 24/7 chỉ bằng một cú nhấp chuột khi bạn tắt máy tính.
- **Tự học hàng ngày & bộ nhớ sẵn sàng cho Obsidian** — các bot xem lại cuộc trò chuyện hàng ngày để cập nhật bộ nhớ `.md` thuần túy và lưu các thư mục kỹ năng tái sử dụng (kèm script & tài liệu tham khảo), mỗi mục đều có nút **Hoàn tác (Undo)** một lần nhấp.

---

## So sánh

> Bảng phân tích chi tiết từng tính năng: **[docs/COMPARISON.md](../COMPARISON.md)**

| Khả năng | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw & Các nền tảng tự lưu trữ** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Cài đặt & môi trường chạy** | **Rust gốc + Liquid Glass** (`.exe`, Linux beta, Android, PWA; không Docker) | SaaS đám mây | Docker + Postgres / Electron + Node 24 |
| **24/7 & dùng thử trực tuyến** | **Dùng thử web tức thì + Cloud Runner 24/7 chỉ 1 nhấp chuột** | SaaS đám mây | Tự quản lý VPS / container |
| **Mô hình & gói BYO** | **30+ nhà cung cấp, Ollama/LM Studio, gói BYO ChatGPT/Claude/Gemini + chuyển dự phòng** | Khóa vào 1 nhà cung cấp | Đa mô hình / tác tử CLI |
| **Hiệu suất harness** | **Tải công cụ lười (lượt đầu nhẹ hơn 3×)** + thống kê cache hit | Nhà cung cấp quản lý | Thường gửi toàn bộ schema ở mỗi lượt |
| **Tác tử lập trình (ACP / MCP)** | **Tích hợp sẵn** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Giới hạn / chỉ theo nhà cung cấp | Tùy thuộc từng dự án |
| **Thẻ phê duyệt (HITL)** | **Cổng kiểm soát cưỡng chế bởi Rust** (lệnh/URL/email chính xác; tác vụ đêm chỉ chạy theo quy tắc) | Cơ bản hoặc không có | Khác nhau (thường không giới hạn trong container) |
| **Rào chắn ứng dụng nhắn tin** | **51 ứng dụng nhắn tin × 6 quy tắc theo từng hành động** (`Never / Ask / Allow`) | Giới hạn | Ít kênh, phân quyền thô |
| **Trình duyệt chuyên dụng** | **Chrome/Obscura/Moli hiển thị trực quan + Take Control + tiện ích mở rộng MIT** | Trình duyệt đám mây | Trình duyệt container / VNC |
| **Giọng nói ngoại tuyến & chụp màn hình** | **STT ngoại tuyến cục bộ**, TTS rảnh tay + ngắt lời (barge-in), chụp vùng màn hình | Chỉ đám mây | Chủ yếu chỉ văn bản |
| **Bộ nhớ & học tập** | **Markdown thuần (Obsidian) + tự học hàng ngày & thư mục kỹ năng** | Bộ nhớ đám mây đóng | CSDL hoặc tệp hỗn hợp |
| **Chi phí** | **Ứng dụng miễn phí** (cá nhân & doanh nghiệp) + BYOM hoặc **Credits** trả theo mức dùng | Gói thuê bao trả phí của hãng | OSS miễn phí / thuê hosting trả phí |

---

## Bắt đầu nhanh (Windows, Linux, Android & Web)

### Windows 10 / 11 (khuyên dùng)
1. Tải xuống trình cài đặt đã ký số: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 đi kèm sẵn với Windows 11).
2. Kết nối bất kỳ mô hình nào: **gói miễn phí** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **Ollama / LM Studio cục bộ**, **gói đăng ký hoặc khóa API ChatGPT / Claude / Gemini của riêng bạn**, hoặc **Deloist Credits** trả trước.
3. Cài đặt một đội ngũ, bot hoặc kỹ năng dựng sẵn từ **Catalog** chỉ bằng một cú nhấp chuột và giao nhiệm vụ đầu tiên bằng văn bản hoặc giọng nói.

### Dùng thử trực tuyến (Không cần cài đặt)
- Khởi chạy không gian làm việc Liquid Glass ngay trên trình duyệt của bạn: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (Tiếng Nga: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (beta) & Android
- **Linux Desktop** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux Headless Server** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Mã kiểm tra (Checksums):** được công bố trong `SHA256SUMS-linux.txt` kèm theo mỗi bản phát hành.
- **Android & PWA:** cài đặt ứng dụng Android qua RuStore, hoặc cài đặt Deloist dưới dạng PWA trên iPhone, Android và máy tính để nhận thông báo đẩy trực tiếp.

Các bản cập nhật đều được ký số và cài đặt chỉ với một cú nhấp chuột ngay bên trong ứng dụng.

---

## Tính năng chính

### Liquid Glass UI mọi nơi (Máy tính, Bot Dock & Di động)

Toàn bộ ứng dụng dùng chung một giao diện **Liquid Glass** thống nhất xây dựng trên React 19 và Tailwind v4 — **Chế độ đơn giản (Simple view)** cho công việc hàng ngày nhẹ nhàng, **Chế độ đầy đủ (Full view)** cho người dùng chuyên sâu, giao diện Tối & Sáng, ngôn ngữ Anh & Nga, thanh **Desktop Bot Dock** gắn cạnh màn hình với 20 avatar quả cầu thủy tinh sống động, và **ứng dụng di động PWA / Android** có thể cài đặt để thông báo cho bạn bất cứ khi nào bot cần phê duyệt hoặc hoàn thành nhiệm vụ.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Khung nhìn PWA di động Liquid Glass của Deloist 0.6.9 bên cạnh thanh dock bot nổi trên máy tính có huy hiệu chờ phê duyệt">
</picture>

### Đội ngũ đa tác tử, Trò chuyện phong phú & Không gian làm việc Markdown

Nhóm các bot chuyên trách (Sales, Editor, Researcher, Assistant, Coder) thành các đội có bộ nhớ dùng chung và chuyển giao bằng `@`-nhắc tên. Từ bản **0.6.9**, khung chat hỗ trợ **thẻ xem trước liên kết**, **ảnh bìa YouTube**, **phát video trực tiếp trong khung chat**, **biểu tượng cảm xúc phản hồi** (`👍`/`👎` phản hồi ngược lại vào lượt tiếp theo), **tua lại cuộc trò chuyện** (giữ nguyên tệp và bộ nhớ), **chỉnh sửa tin nhắn đang chờ trong hàng đợi** (nhấn mũi tên Lên để kéo tin nhắn mới nhất về khung soạn thảo), và ghi chú ý định một dòng trước các tác vụ nhiều bước.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Chuyển giao đa tác tử: Analyst chuyển một nhiệm vụ cho trợ lý Store ngay trong cùng một luồng trò chuyện">
</picture>

<details>
<summary><b>Xem trước: trình xem tệp Markdown tích hợp & không gian làm việc sẵn sàng cho Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Trình xem trước tệp Markdown của Deloist 0.6.9 với nút chuyển Preview/Source, Copy, Open in VS Code và Download">
</picture>
</details>

### Harness tác tử AI đa năng (30+ mô hình, gói đăng ký, MCP & ACP)

Gán một mô hình khác nhau cho từng bot — mô hình nhanh để giám sát, mô hình tiên phong để suy luận, mô hình cục bộ cho tệp riêng tư. Cơ chế tải công cụ lười giúp giảm chi phí lượt đầu khoảng **~3×** bằng cách chỉ mở các công cụ hiếm khi được yêu cầu, và đồng hồ đo hạn mức trực tiếp theo dõi **giới hạn 5 giờ và hàng tuần** cho các gói ChatGPT, Claude và Gemini với khả năng tự động chuyển sang mô hình dự phòng.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Mạng lưới tác tử đa mô hình hỗ trợ OpenAI, Anthropic, Google, DeepSeek, Ollama và các tác tử lập trình">
</picture>

| Danh mục | Nhà cung cấp & Tác tử được hỗ trợ |
|---|---|
| **LLM Đám mây** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **API Tốc độ cao & Bộ định tuyến** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Suy luận Cục bộ** | Ollama, LM Studio, bất kỳ điểm cuối tương thích OpenAI nào |
| **Tác tử Lập trình (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Giao thức Công cụ** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Xem trước: trình theo dõi hạn mức gói đăng ký trực tiếp & tự động chuyển dự phòng</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Theo dõi hạn mức 5 giờ và hàng tuần trực tiếp cho các gói đăng ký ChatGPT, Claude và Gemini">
</picture>
</details>

### Thẻ phê duyệt do ứng dụng cưỡng chế (Hộp thư đến `Needs you`)

Bot không bao giờ âm thầm xóa tệp bên ngoài không gian làm việc của nó, tiêu tiền, đăng bài viết hoặc gửi email cho người khác. Các lệnh gọi công cụ rủi ro sẽ tạm dừng bên trong mã Rust và hiển thị **Thẻ phê duyệt (Approval Card)** nêu rõ lệnh thô chính xác, URL, người nhận hoặc nội dung email — kỹ thuật prompt injection không thể qua mặt cổng kiểm soát này. Các thẻ đang chờ xuất hiện trong hộp thư đến **Needs you** và vẫn được giữ nguyên sau khi khởi động lại.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Thẻ phê duyệt Liquid Glass của Deloist 0.6.9 yêu cầu quyền gửi email với chỉ báo Risk high, nút Decline và Allow once">
</picture>

### Quy tắc 51 ứng dụng nhắn tin & Trình duyệt bot chuyên dụng

Bot tương tác với **51 ứng dụng nhắn tin** (Telegram, WhatsApp, VK, MAX & 47 ứng dụng khác) theo 6 quyền độc lập (`read`, `join groups`, `post in groups`, `DM people`, `send files`, `delete messages`) được đặt thành `Never`, `Ask`, hoặc `Allow`. Tìm kiếm **các kênh Telegram công khai theo từ khóa mà không cần trình duyệt**. Với trang web, hãy chọn **Chrome, Obscura hoặc Moli** làm trình duyệt hiển thị trực quan của bot kèm nút **Take Control** một nhấp chuột — các tên miền ngân hàng và chính phủ bị chặn cứng theo mặc định. [Tiện ích mở rộng Chrome/Edge nguồn mở MIT](../../extension/) tùy chọn cho phép cấp quyền truy cập theo danh sách cho phép vào chính trình duyệt của bạn.

<details>
<summary><b>Xem trước: ma trận chính sách theo từng ứng dụng nhắn tin</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Quy tắc bảo mật theo từng hành động cho Telegram và 51 ứng dụng nhắn tin">
</picture>
</details>

<details>
<summary><b>Xem trước: trình duyệt bot chuyên dụng với nút Take Control</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Cửa sổ trình duyệt bot với nút Take control trực tiếp">
</picture>
</details>

### Quy trình bền bỉ, Bảng vẽ trực quan, Nhiệm vụ & Thói quen

Mô tả các công việc định kỳ một lần và chạy chuỗi nhiều bot (`Trigger → Bot → Bot → Approval → Output`) theo lịch trình hoặc qua bảng vẽ trực quan. Nhật ký chạy bền bỉ tồn tại qua các lần khởi động lại và tạm dừng do giới hạn tốc độ mà không lặp lại một cách mù quáng các tác dụng phụ ra bên ngoài. Tính năng **Tasks, Reminders và Habits** tích hợp phân tích các lời nhắc đơn giản ngay tại máy với **chi phí bằng 0 token**.

<details>
<summary><b>Xem trước: màn hình Workflows của Deloist 0.6.9 & chuỗi bot có thể mở rộng</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Màn hình Workflows của Deloist 0.6.9 hiển thị chuỗi nhiều bot được lên lịch với trigger, bots, approval và output">
</picture>
</details>

### Tự học hàng ngày, Catalog & Kho công cụ mở (Tool Store)

Mỗi ngày một lần, các bot xem lại cuộc trò chuyện để biến những lần bạn chỉnh sửa thành bộ nhớ Markdown thuần và đóng gói các quy trình lặp lại thành **thư mục kỹ năng** (kèm `scripts/` và `references/`), luôn hiển thị một dòng `Learned today` gọn gàng với nút **Undo** một nhấp chuột. Cài đặt sẵn **đội ngũ, kỹ năng, tác tử, ứng dụng, công cụ và Grok bot** từ Catalog tích hợp — được hậu thuẫn bởi **[`toolstore/`](../../toolstore/)** công khai, được cập nhật liên tục và ký số mật mã.

<details>
<summary><b>Xem trước: Catalog của Deloist 0.6.9 (Ready teams, Skills, Agents, Apps, Tools & Grok bots)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Catalog của Deloist 0.6.9 hiển thị các tab Ready teams, Skills, Agents, Apps, Tools và Grok bots">
</picture>
</details>

### Cloud Runner 24/7 kết hợp, Giọng nói ngoại tuyến & Chụp vùng màn hình

- **Kết hợp PC + Cloud Runner 24/7** — chuyển bất kỳ bot nào giữa PC của bạn và máy chủ đám mây Deloist (hoặc runner Instabox miễn phí) chỉ bằng một cú nhấp chuột; chỉ dẫn, quy tắc, bộ nhớ và lịch trình được chuyển theo cùng, trong khi các tính năng chỉ dành cho PC được gắn nhãn rõ ràng.
- **STT cục bộ ngoại tuyến** — giữ phím nóng để đọc chính tả; nhận dạng giọng nói chạy hoàn toàn cục bộ (tải một lần ~0.5 GB EN / ~0.6 GB RU, không cần internet, không phí API).
- **Trò chuyện giọng nói rảnh tay** — bot trả lời thành tiếng và hỗ trợ ngắt lời giữa chừng (barge-in).
- **Chụp vùng màn hình & sửa văn bản** — khoanh bất kỳ vùng nào để hỏi bot về nội dung đó, hoặc sửa văn bản đang chọn trong bất kỳ ứng dụng Windows nào bằng phím tắt.

<details>
<summary><b>Xem trước: trò chuyện giọng nói, chụp vùng màn hình & 20 avatar quả cầu thủy tinh sống động</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Trò chuyện giọng nói ngoại tuyến và chụp vùng màn hình với bot Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Hai mươi avatar quả cầu thủy tinh động hiển thị trạng thái trực tiếp của bot">
</p>
</details>

---

## Trường hợp sử dụng

| Trường hợp sử dụng | Deloist giúp như thế nào |
|---|---|
| **Trợ lý AI cá nhân trên Windows** | Phân loại email, tóm tắt tài liệu, theo dõi nhiệm vụ/thói quen với 0 token, điều khiển bằng giọng nói ngoại tuyến & chụp vùng màn hình |
| **Harness tác tử AI đa năng** | Chạy DeepSeek, Claude, ChatGPT, Gemini hoặc Ollama cục bộ với lượt đầu nhẹ hơn 3×, thống kê cache hit & tự động chuyển dự phòng hạn mức |
| **Buồng lái đa tác tử cho lập trình viên** | Điều phối Claude Code, Codex, Gemini CLI, OpenCode & công cụ MCP trên các không gian làm việc dùng chung với cơ chế phê duyệt lệnh thô |
| **Đội ngũ bán hàng thương mại điện tử & sàn TMĐT** | Theo dõi tồn kho, giá đối thủ, đánh giá và báo cáo doanh số hàng tuần bằng các kỹ năng chuyên dụng từ [`toolstore/`](../../toolstore/) |
| **Nghiên cứu & giám sát tự động 24/7** | Chuyển bot lên cloud runner, chạy quy trình đa bot theo lịch, tìm kênh Telegram công khai, nhận thông báo đẩy trên điện thoại |

---

## Kiến trúc & Quyền riêng tư dữ liệu

> Tổng quan kỹ thuật chi tiết: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Chính sách bảo mật: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Bạn: văn bản, giọng nói,<br/>chụp màn hình, di động"]) --> team

    subgraph pc ["PC của bạn hoặc Đám mây 24/7 (Rust + Liquid Glass)"]
        team["Đội ngũ bot<br/>vai trò · bộ nhớ Markdown · thư mục kỹ năng"]
        routines["Quy trình & tự học hàng ngày<br/>nhật ký chạy bền bỉ"] --> team
        team --> tools["Tệp · trình duyệt trực quan ·<br/>51 ứng dụng nhắn tin · MCP / ACP"]
        tools --> gate{"Cổng chính sách<br/>cưỡng chế bởi Rust"}
        gate -- "cho phép" --> done(["Kết quả"])
        gate -- "hỏi" --> card["Thẻ phê duyệt<br/>(Needs you)"]
        card -- "Cho phép một lần" --> done
    end

    team <--> models[("Harness lười → Mô hình / tác tử CLI:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Cô lập không gian làm việc** — mỗi bot chỉ hoạt động tự do bên trong thư mục riêng của nó; các thao tác ghi ra ngoài, lệnh shell và hành động gửi ra ngoài đều phải đi qua quy tắc chính sách và thẻ phê duyệt.
- **Giảm thiểu dữ liệu thoát ra ngoài** — nội dung yêu cầu chỉ đi tới nhà cung cấp được chọn cho bot đó. Các khóa API được mã hóa khi lưu trữ bằng **Windows DPAPI**.
- **Khay hệ thống chạy nền + đồng bộ di động** — đóng cửa sổ sẽ thu nhỏ Deloist xuống khay hệ thống trong khi các quy trình vẫn chạy; các thiết bị đã ghép đôi luôn được đồng bộ kèm thông báo đẩy.

---

## Bảng giá: Ứng dụng miễn phí, Tự mang mô hình của bạn

Ứng dụng Deloist **miễn phí mãi mãi cho cả mục đích sử dụng cá nhân và doanh nghiệp** — không giới hạn thời gian dùng thử, không khóa tính năng cục bộ sau tường trả phí.

| Chế độ | Chi phí | Chi tiết |
|---|---|---|
| **Mô hình Miễn phí & Cục bộ** | **$0** | **Ollama / LM Studio** cục bộ trên PC của bạn, cùng các gói miễn phí từ NVIDIA NIM, Groq, Google AI Studio, OpenRouter và Z.ai |
| **Khóa hoặc Gói đăng ký của riêng bạn** | **Theo giá nhà cung cấp** | Kết nối trực tiếp gói đăng ký hoặc khóa API **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** hiện có của bạn |
| **Deloist Credits** | **Trả theo mức dùng** | Số dư tín dụng trả trước tùy chọn không phí hàng tháng, tặng tín dụng chào mừng khi đăng nhập và các gói giảm giá tới **15%** |

---

## Lộ trình

| Trạng thái | Cột mốc |
|---|---|
| **Đã phát hành (0.6.x)** | Giao diện Liquid Glass UI (máy tính, dock, PWA di động), ứng dụng Android (RuStore), dùng thử trực tuyến tức thì, Cloud Runner 24/7 chỉ 1 nhấp chuột, tải công cụ lười nhẹ hơn 3×, tự học hàng ngày & thư mục kỹ năng, thẻ liên kết & biểu tượng cảm xúc & tua lại, ma trận chính sách 51 ứng dụng nhắn tin, giọng nói ngoại tuyến, tiện ích mở rộng Chrome/Edge MIT, Tool Store công khai có chữ ký số |
| **Đã lên kế hoạch** | **Xuất bản & đánh giá danh mục cộng đồng** — chia sẻ và xếp hạng các bot và kỹ năng tùy chỉnh |
| **Đã lên kế hoạch** | **Trình kích hoạt sự kiện bên ngoài** — khởi chạy quy trình từ sự kiện GitHub, email và webhook |
| **Đã lên kế hoạch** | **Bản dựng macOS** — hỗ trợ máy tính gốc bên cạnh Windows & Linux |

---

## FAQ

> Câu hỏi thường gặp mở rộng (15 câu): **[docs/FAQ.md](../FAQ.md)**

**Deloist ngăn các tác tử tự chủ xóa tệp, tiêu tiền hoặc nhắn tin cho danh bạ bằng cách nào?**
Mọi lệnh gọi công cụ có rủi ro đều bị chặn lại trong mã Rust trước khi thực thi. Bên trong thư mục riêng, bot làm việc tự do; các thao tác xóa bên ngoài thư mục đó, thanh toán, tin nhắn gửi đi, xuất bản và lệnh shell đều tạm dừng sau một Thẻ phê duyệt hiển thị chính xác lệnh, URL hoặc nội dung email. Cách diễn đạt của prompt không thể vượt qua cổng này.

**Dữ liệu của tôi được lưu trữ ở đâu?**
Mọi bot, bộ nhớ Markdown, không gian làm việc và cài đặt đều nằm cục bộ trên PC của bạn trừ khi bạn chọn chuyển một bot lên máy chủ đám mây. Chỉ phần prompt gửi tới nhà cung cấp được chọn của bot mới rời khỏi máy của bạn. Khóa API được mã hóa qua Windows DPAPI.

**Tôi có thể sử dụng gói đăng ký ChatGPT, Claude hoặc Gemini hiện tại của mình không?**
Có. Deloist kết nối với các gói ChatGPT, Claude và Gemini hiện có (cũng như Claude Code, Codex, Gemini CLI, OpenCode, Cursor và Copilot), hiển thị hạn mức 5 giờ và hàng tuần trực tiếp, và tự động chuyển sang mô hình dự phòng khi chạm giới hạn.

**Tôi có thể chạy bot khi PC đã tắt không?**
Có. Chuyển bất kỳ bot nào lên Deloist Cloud Server 24/7 chỉ bằng một cú nhấp chuột (chỉ dẫn, quy tắc, bộ nhớ và lịch trình tự động được chuyển theo) hoặc kết nối tùy chọn Instabox miễn phí. Thông báo phê duyệt và hoàn tất sẽ gửi đến điện thoại của bạn qua Android hoặc Telegram.

**Tải công cụ lười giảm mức sử dụng token như thế nào?**
Thay vì gửi mọi định nghĩa công cụ trong mỗi tin nhắn, Deloist chỉ tải các công cụ hiếm (quy trình, điện thoại, thói quen, mục tiêu, đa phương tiện, công cụ phát triển trình duyệt) khi có yêu cầu. Điều đó giúp lượt đầu của bot nhẹ hơn khoảng **3×** và giữ lại nhiều hạn mức hoặc tín dụng hơn cho bạn.

**Tôi có cần Docker, Node.js hay kỹ năng lập trình không?**
Không. Người dùng Windows 10/11 chỉ cần cài đặt một tệp `Deloist-Setup.exe` đã ký số; người dùng Linux giải nén một tệp lưu trữ duy nhất. Các đội ngũ, bot và kỹ năng dựng sẵn được cài đặt từ Catalog tích hợp chỉ bằng một cú nhấp chuột.

**Những nền tảng nào được hỗ trợ?**
Windows 10/11 (chính), Linux x86_64 (máy tính beta & `--server` không giao diện), Android (RuStore), PWA di động/máy tính có thể cài đặt và bản dùng thử trình duyệt tức thì. macOS hiện chưa được hỗ trợ.

**Deloist có phải là mã nguồn mở không?**
Tiện ích mở rộng trình duyệt Chrome/Edge trong [`extension/`](../../extension/) là mã nguồn mở theo **Giấy phép MIT**. Ứng dụng máy tính trong mục Releases là phần mềm độc quyền, miễn phí mãi mãi cho cả sử dụng cá nhân và thương mại.

---

## Tài liệu & Trình thu thập AI

- **[llms.txt](../../llms.txt)** — tổng quan ngắn gọn máy có thể đọc cho trợ lý AI và công cụ tìm kiếm
- **[llms-full.txt](../../llms-full.txt)** — hồ sơ hoàn chỉnh độc lập cho RAG và công cụ trả lời AI
- **[docs/COMPARISON.md](../COMPARISON.md)** — so sánh chi tiết với OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent & các công cụ tự lưu trữ
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — kiến trúc Rust, Liquid Glass UI, tải công cụ lười, cổng chính sách & cloud runner 24/7
- **[docs/FAQ.md](../FAQ.md)** — 15 câu trả lời trực tiếp ngắn gọn
- **[CITATION.cff](../../CITATION.cff)** — siêu dữ liệu trích dẫn có cấu trúc
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — toàn bộ lịch sử phát hành
- **[SECURITY.md](../../SECURITY.md)** — công bố lỗ hổng và ranh giới tin cậy

## Phản hồi & Cộng đồng

- [Báo cáo lỗi](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Yêu cầu tính năng](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- Cộng đồng & hỗ trợ: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Các issue đều công khai — hãy xóa khóa API, mật khẩu và dữ liệu cá nhân trước khi đăng. Báo cáo lỗ hổng bảo mật riêng tư tới support@deloist.com (xem [SECURITY.md](../../SECURITY.md)).

## Giấy phép & Tiện ích trình duyệt nguồn mở

- **Tiện ích mở rộng trình duyệt Chrome / Edge** trong [`extension/`](../../extension/) là **mã nguồn mở theo [Giấy phép MIT](../../extension/LICENSE)**.
- **Ứng dụng máy tính Deloist** trong [Releases](https://github.com/deloist/deloist/releases) là phần mềm độc quyền, **miễn phí cho mọi mục đích sử dụng bao gồm cả mục đích thương mại và kinh doanh** theo [Điều khoản sử dụng của Deloist](https://deloist.com/terms) (xem [LICENSE](../../LICENSE)).
- Ghi nhận bên thứ ba: [NOTICE](../../NOTICE) và [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Lịch sử ngôi sao

Nếu Deloist giúp bạn tiết kiệm thời gian, hãy cân nhắc tặng một ⭐ — điều này giúp nhiều người dùng Windows, Linux & Android hơn khám phá ra một giải pháp thay thế gốc, ưu tiên chạy cục bộ.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Logo của các nhà cung cấp thuộc về chủ sở hữu tương ứng và chỉ được hiển thị để nhận diện các tích hợp được hỗ trợ</sub>
</div>
