<div align="center">

<img src="../images/bots.webp" width="380" alt="Deloist AI 봇: 미소 짓고, 생각하고, 검색하고, 잠자는 빛나는 눈을 가진 유리 오브">

# Deloist

**Rust와 Liquid Glass UI로 구축된 로컬 우선 AI 에이전트 팀 & 범용 AI 에이전트 하네스.**<br>
**Windows 10/11, Linux(베타), Android 및 24/7 클라우드**용 네이티브 앱 — **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork**, **Muse**의 대안입니다.

**자신의 모델과 구독**(ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP & ACP)으로 상시 작동하는 AI 에이전트 팀을 실행하세요 — **첫 턴 부하 3배 경량화**, **앱 수준 강제 승인 카드**, **51개 메신저 규칙**, **전용 브라우저 제어**, **매일 자기 학습**, **오프라인 음성**, **Obsidian 호환 Markdown 메모리**를 제공합니다.

[![최신 릴리스](https://img.shields.io/github/v/release/deloist/deloist?label=%EC%B5%9C%EC%8B%A0%20%EB%B2%84%EC%A0%84&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![다운로드 수](https://img.shields.io/github/downloads/deloist/deloist/total?label=%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C&color=f97316)](https://github.com/deloist/deloist/releases)
[![지원 플랫폼](https://img.shields.io/badge/%ED%94%8C%EB%9E%AB%ED%8F%BC-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#빠른-시작-windows-linux-android-및-웹)
[![Rust 기반](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#아키텍처-및-데이터-개인정보-보호)
[![무료 앱](https://img.shields.io/badge/%EC%95%B1-%EA%B0%9C%EC%9D%B8%20%EB%B0%8F%20%EA%B8%B0%EC%97%85%20%EB%AC%B4%EB%A3%8C-22c55e)](#요금제-무료-앱-보유-모델-사용)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Windows용 다운로드](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 온라인 체험 (설치 불필요)](https://my.deloist.com/cloud)** ·
**[Linux(베타)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[공식 웹사이트](https://deloist.com) ·
[툴 스토어](../../toolstore/) ·
[변경 이력](../../CHANGELOG.en.md) ·
[비교표](../COMPARISON.md) ·
[아키텍처](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Deloist를 선택하는 이유](#deloist를-선택하는-이유) · [기능 비교](#기능-비교) · [빠른 시작](#빠른-시작-windows-linux-android-및-웹) · [핵심 기능](#핵심-기능) · [활용 사례](#활용-사례) · [아키텍처 및 보안](#아키텍처-및-데이터-개인정보-보호) · [요금제](#요금제-무료-앱-보유-모델-사용) · [로드맵](#로드맵) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Deloist 0.6.9 Liquid Glass 데스크톱 앱: 멀티 에이전트 팀 사이드바, 펼쳐진 작업 로그, 이모지 반응이 포함된 Markdown 응답 및 깔끔한 입력창">
</picture>

## Deloist를 선택하는 이유

대부분의 AI 에이전트 도구는 달갑지 않은 선택을 강요합니다. **폐쇄형 클라우드 봇**은 특정 벤더에 종속시키고 데이터를 서버에 보관하는 반면, **셀프 호스팅 플랫폼**은 Docker, Postgres, Node 24와 까다로운 터미널 설정을 요구합니다.

**Deloist**는 현대적인 **Liquid Glass UI**(Windows의 WebView2, Linux의 WebKitGTK, 헤드리스 `--server`, 모바일 PWA 및 Android 앱 지원)를 갖춘 **단일 네이티브 Rust 애플리케이션**으로, **내 PC 또는 24/7 클라우드에서 지속적인 멀티 에이전트 팀**을 실행할 수 있습니다:

- **인프라 부담 제로** — 서명된 `.exe` 하나만 설치하면 됩니다(Docker 없음, 무거운 Electron 없음, Postgres 없음). 설치 없이 즉시 브라우저에서 체험할 수도 있습니다.
- **범용 AI 에이전트 하네스(첫 턴 3배 경량화)** — 지연 도구 로딩(Lazy Tool Loading)이 드물게 쓰는 도구를 필요할 때만 불러와 매 프롬프트가 비대해지는 것을 막고, 실시간 프롬프트 캐시 적중 통계로 긴 작업도 빠르고 저렴하게 유지합니다.
- **하나의 팀에 모든 모델과 코딩 에이전트 조합** — **MCP** 및 **ACP**를 통해 ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio는 물론 **Claude Code, Codex, Gemini CLI, Cursor, OpenCode**까지 함께 활용하며 5시간/주간 할당량 실시간 추적과 자동 장애 조치를 지원합니다.
- **앱 수준 강제 Human-in-the-Loop 안전성** — 프롬프트가 아니라 Rust 런타임이 삭제, 결제, 외부 메시지 발송, 셸 명령을 가로채 정확한 원본 미리보기가 담긴 **승인 카드** 뒤에서 일시 정지합니다.
- **PC 로컬 + 24/7 클라우드 러너 하이브리드** — 개인 파일과 오프라인 음성은 로컬에 유지하면서, 컴퓨터를 끌 때는 클릭 한 번으로 원하는 봇을 24/7 클라우드 서버로 옮길 수 있습니다.
- **매일 자기 학습 & Obsidian 호환 메모리** — 봇이 매일 대화를 복기해 일반 `.md` 메모리를 업데이트하고 재사용 가능한 스킬 폴더(스크립트 및 참고 자료 포함)를 저장하며, 모든 학습 내역은 원클릭 **실행 취소(Undo)**를 지원합니다.

---

## 기능 비교

> 전체 항목별 상세 비교: **[docs/COMPARISON.md](../COMPARISON.md)**

| 기능 | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw & 셀프 호스팅 플랫폼** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **설치 및 런타임** | **네이티브 Rust + Liquid Glass** (`.exe`, Linux 베타, Android, PWA; Docker 불필요) | 클라우드 SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 및 온라인 체험** | **즉시 웹 체험 + 원클릭 24/7 클라우드 러너** | 클라우드 SaaS | 직접 관리하는 VPS / 컨테이너 |
| **모델 및 자체 구독(BYO)** | **30개 이상 제공업체, Ollama/LM Studio, 자체 ChatGPT/Claude/Gemini 구독 + 자동 전환** | 단일 벤더 종속 | 멀티 모델 / CLI 에이전트 |
| **하네스 효율성** | **지연 도구 로딩(첫 턴 3배 경량화)** + 캐시 적중 통계 | 벤더 관리 | 매 턴 전체 스키마를 전송하는 경우 많음 |
| **코딩 에이전트 (ACP / MCP)** | **기본 내장** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | 제한적 / 자사 전용 | 프로젝트별로 상이 |
| **승인 카드 (HITL)** | **Rust 강제 게이트** (정확한 명령/URL/이메일 표시; 야간 루틴은 규칙 기반만 허용) | 기본적 또는 없음 | 상이 (컨테이너 내 무제한인 경우 많음) |
| **메신저 가드레일** | **51개 메신저 × 6가지 작업별 규칙** (`Never / Ask / Allow`) | 제한적 | 채널 소수, 거친 권한 설정 |
| **전용 브라우저** | **시각적 Chrome/Obscura/Moli + 제어권 가져오기 + MIT 확장 프로그램** | 클라우드 브라우저 | 컨테이너 / VNC 브라우저 |
| **오프라인 음성 및 스닙** | **로컬 오프라인 STT**, 핸즈프리 TTS + 끼어들기(Barge-in), 화면 캡처 질문 | 클라우드 전용 | 대부분 텍스트 전용 |
| **메모리 및 학습** | **일반 Markdown(Obsidian) + 매일 자기 학습 및 스킬 폴더** | 불투명한 클라우드 메모리 | DB 또는 혼합 파일 |
| **가격** | **무료 앱** (개인 및 기업) + BYOM 또는 종량제 **Credits** | 유료 벤더 구독 | 무료 OSS / 유료 호스팅 |

---

## 빠른 시작: Windows, Linux, Android 및 웹

### Windows 10 / 11 (권장)
1. 서명된 설치 파일 다운로드: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (Windows 11에는 WebView2가 기본 포함됨).
2. 원하는 모델 연결: **무료 티어**(NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **로컬 Ollama / LM Studio**, **본인의 ChatGPT / Claude / Gemini 구독 또는 API 키**, 또는 선불 **Deloist Credits**.
3. 내장 **카탈로그(Catalog)**에서 준비된 팀, 봇 또는 스킬을 클릭 한 번으로 설치하고 텍스트나 음성으로 첫 작업을 지시하세요.

### 온라인 체험 (설치 불필요)
- 브라우저에서 바로 Liquid Glass 워크스페이스 실행: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (러시아어: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux(베타) 및 Android
- **Linux 데스크톱** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux 헤드리스 서버** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **체크섬:** 매 릴리스마다 `SHA256SUMS-linux.txt`에 게시됩니다.
- **Android & PWA:** RuStore를 통해 Android 앱을 설치하거나 iPhone, Android, 데스크톱에 PWA로 설치하여 실시간 푸시 알림을 받으세요.

업데이트는 디지털 서명되어 있으며 앱 내에서 클릭 한 번으로 설치됩니다.

---

## 핵심 기능

### 어디서나 일관된 Liquid Glass UI (데스크톱, 봇 독 & 모바일)

React 19와 Tailwind v4로 제작된 통합 **Liquid Glass** 인터페이스를 모든 환경에서 공유합니다 — 차분한 일상 작업을 위한 **심플 뷰(Simple view)**, 파워 유저를 위한 **풀 뷰(Full view)**, 다크 및 라이트 테마, 영어 및 러시아어 UI, 20개의 생동감 있는 유리 오브 아바타가 있는 화면 가장자리 **데스크톱 봇 독(Desktop Bot Dock)**, 그리고 봇이 승인을 요청하거나 작업을 완료할 때마다 알림을 보내는 설치형 **모바일 PWA / Android 앱**을 제공합니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Deloist 0.6.9 Liquid Glass 모바일 PWA 화면과 승인 대기 배지가 표시된 플로팅 데스크톱 봇 독">
</picture>

### 멀티 에이전트 팀, 리치 채팅 & Markdown 워크스페이스

전문 봇(영업, 편집자, 리서처, 어시스턴트, 코더)을 팀으로 묶어 메모리를 공유하고 `@` 멘션으로 작업을 인계하세요. **0.6.9** 버전부터 채팅에 **링크 미리보기 카드**, **YouTube 커버**, **인라인 동영상 재생**, **이모지 반응**(`👍`/`👎`가 다음 턴에 피드백됨), **대화 되감기**(파일과 메모리는 그대로 유지), **대기 메시지 편집**(위쪽 화살표로 최신 메시지를 입력창으로 다시 불러오기), 다단계 작업 전 한 줄 의도 안내가 포함됩니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="멀티 에이전트 인계: 한 스레드 내에서 분석가가 스토어 어시스턴트에게 작업을 전달하는 모습">
</picture>

<details>
<summary><b>미리보기: 내장 Markdown 파일 뷰어 & Obsidian 호환 워크스페이스</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Deloist 0.6.9 Markdown 파일 미리보기: 미리보기/소스 전환, 복사, VS Code에서 열기 및 다운로드 지원">
</picture>
</details>

### 범용 AI 에이전트 하네스 (30개 이상 모델, 구독 연동, MCP & ACP)

각 봇에 서로 다른 모델을 지정하세요 — 모니터링에는 빠른 모델, 심층 추론에는 최첨단 모델, 기밀 파일에는 로컬 모델을 사용할 수 있습니다. 지연 도구 로딩은 요청 시에만 희귀 도구를 열어 첫 턴 오버헤드를 약 **3배** 줄여주며, 실시간 할당량 미터가 ChatGPT, Claude, Gemini 요금제의 **5시간 및 주간 한도**를 추적해 한도에 도달하면 백업 모델로 자동 전환합니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="OpenAI, Anthropic, Google, DeepSeek, Ollama 및 코딩 에이전트를 지원하는 멀티 모델 에이전트 네트워크">
</picture>

| 카테고리 | 지원 제공업체 및 에이전트 |
|---|---|
| **클라우드 LLM** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **고속 API 및 라우터** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **로컬 추론** | Ollama, LM Studio, 모든 OpenAI 호환 엔드포인트 |
| **코딩 에이전트 (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **도구 프로토콜** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>미리보기: 실시간 구독 할당량 추적기 & 자동 폴백</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="ChatGPT, Claude, Gemini 구독의 5시간 및 주간 할당량 실시간 추적">
</picture>
</details>

### 앱 수준 강제 승인 카드 (`Needs you` 받은함)

봇은 작업 폴더 밖의 파일을 임의로 삭제하거나, 비용을 지출하거나, 게시물을 올리거나, 다른 사람에게 이메일을 보내지 않습니다. 위험한 도구 호출은 Rust 코드 내부에서 일시 정지되며 정확한 원본 명령어, URL, 수신자 또는 이메일 본문을 표시하는 **승인 카드**를 띄웁니다 — 프롬프트 인젝션으로는 이 게이트를 통과할 수 없습니다. 대기 중인 카드는 **Needs you** 받은함에 표시되며 앱을 재시작해도 유지됩니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Deloist 0.6.9 Liquid Glass 승인 카드: 높은 위험도 표시, 거부 및 한 번 허용 버튼과 함께 이메일 발송 승인을 요청">
</picture>

### 51개 메신저 규칙 & 전용 봇 브라우저

봇은 `Never`, `Ask`, `Allow`로 설정되는 6가지 독립 권한(`읽기`, `그룹 참여`, `그룹 게시`, `DM 보내기`, `파일 전송`, `메시지 삭제`) 하에 **51개 메신저**(Telegram, WhatsApp, VK, MAX 외 47개)와 상호작용합니다. **브라우저 없이 키워드로 공개 Telegram 채널을 검색**할 수도 있습니다. 웹사이트 탐색 시에는 **Chrome, Obscura 또는 Moli**를 봇의 가시 브라우저로 선택해 클릭 한 번으로 **제어권 가져오기(Take Control)**가 가능하며, 은행 및 정부 도메인은 기본적으로 엄격히 차단됩니다. 선택적 오픈소스 [MIT Chrome/Edge 확장 프로그램](../../extension/)을 사용하면 허용 목록 기반으로 사용자 본인의 브라우저에 대한 접근 권한을 부여할 수 있습니다.

<details>
<summary><b>미리보기: 메신저별 정책 매트릭스</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Telegram 및 51개 메신저에 대한 작업별 보안 규칙">
</picture>
</details>

<details>
<summary><b>미리보기: 제어권 가져오기 버튼이 포함된 전용 봇 브라우저</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="실시간 Take control 버튼이 있는 봇 브라우저 창">
</picture>
</details>

### 내구성 있는 워크플로우, 비주얼 캔버스, 작업 & 습관

반복 작업을 한 번만 설명해 두면 예약 일정이나 비주얼 캔버스를 통해 멀티 봇 체인(`트리거 → 봇 → 봇 → 승인 → 출력`)이 실행됩니다. 내구성 있는 실행 로그는 재시작이나 속도 제한 일시 정지 이후에도 외부 부작용을 무작정 반복하지 않고 안전하게 이어집니다. 내장된 **작업, 알림 및 습관** 기능은 간단한 알림을 **토큰 비용 제로**로 로컬에서 처리합니다.

<details>
<summary><b>미리보기: Deloist 0.6.9 워크플로우 화면 & 확장 가능한 봇 체인</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Deloist 0.6.9 워크플로우 화면: 트리거, 봇, 승인, 출력이 포함된 예약 멀티 봇 체인">
</picture>
</details>

### 매일 자기 학습, 카탈로그 & 오픈 툴 스토어

하루에 한 번 봇이 대화를 복기해 수정 사항을 일반 Markdown 메모리에 반영하고, 반복된 워크플로우를 **스킬 폴더**(`scripts/` 및 `references/` 포함)로 묶어 저장합니다. 이때 항상 차분한 `Learned today` 표시줄과 함께 원클릭 **실행 취소(Undo)** 버튼을 제공합니다. 내장 카탈로그에서 준비된 **팀, 스킬, 에이전트, 앱, 도구, Grok 봇**을 즉시 설치할 수 있으며, 이는 지속적으로 업데이트되고 암호화 서명된 공개 **[`toolstore/`](../../toolstore/)**를 기반으로 합니다.

<details>
<summary><b>미리보기: Deloist 0.6.9 카탈로그 (준비된 팀, 스킬, 에이전트, 앱, 도구 & Grok 봇)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Deloist 0.6.9 카탈로그: Ready teams, Skills, Agents, Apps, Tools, Grok bots 탭 표시">
</picture>
</details>

### 하이브리드 24/7 클라우드 러너, 오프라인 음성 & 화면 스닙

- **PC + 24/7 클라우드 러너 하이브리드** — 클릭 한 번으로 PC와 Deloist 클라우드 서버(또는 무료 Instabox 러너) 간에 봇을 이동하세요. 지침, 규칙, 메모리, 루틴이 함께 이전되며 PC 전용 기능은 명확히 표시됩니다.
- **오프라인 로컬 STT** — 단축키를 누른 상태에서 음성으로 받아쓰세요. 음성 인식은 로컬에서 실행됩니다(영어 약 0.5 GB / 러시아어 약 0.6 GB 1회 다운로드, 인터넷 불필요, API 비용 제로).
- **핸즈프리 음성 채팅** — 봇이 소리 내어 답변하며 말 끊기(Barge-in) 인터럽트를 지원합니다.
- **화면 스닙 & 텍스트 교정** — 화면의 원하는 영역을 지정해 봇에게 질문하거나, 어떤 Windows 앱에서든 단축키로 선택한 텍스트를 바로 다듬을 수 있습니다.

<details>
<summary><b>미리보기: 음성 대화, 화면 스닙 & 20개의 살아 움직이는 유리 오브 아바타</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Deloist 봇과의 오프라인 음성 대화 및 화면 스닙">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="실시간 봇 상태를 보여주는 20개의 애니메이션 유리 오브 아바타">
</p>
</details>

---

## 활용 사례

| 활용 사례 | Deloist가 돕는 방식 |
|---|---|
| **Windows용 개인 AI 어시스턴트** | 이메일 정리, 문서 요약, 토큰 소모 없는 작업/습관 추적, 오프라인 음성 및 화면 스닙 제어 |
| **범용 AI 에이전트 하네스** | 첫 턴 3배 경량화, 캐시 적중 통계, 할당량 자동 전환으로 DeepSeek, Claude, ChatGPT, Gemini 또는 로컬 Ollama 실행 |
| **개발자 멀티 에이전트 콕핏** | 공유 워크스페이스에서 Claude Code, Codex, Gemini CLI, OpenCode, MCP 도구를 오케스트레이션하고 원본 명령 승인으로 안전 보장 |
| **이커머스 & 마켓플레이스 셀러 팀** | 전용 [`toolstore/`](../../toolstore/) 스킬을 활용해 재고, 경쟁사 가격, 리뷰 및 주간 판매 요약 모니터링 |
| **24/7 자동화 리서치 & 모니터링** | 클라우드 러너로 봇을 이전해 예약된 멀티 봇 워크플로우 실행, 공개 Telegram 채널 검색, 모바일 푸시 알림 수신 |

---

## 아키텍처 및 데이터 개인정보 보호

> 상세 기술 개요: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · 보안 정책: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["사용자: 텍스트, 음성,<br/>화면 스닙, 모바일"]) --> team

    subgraph pc ["내 PC 또는 24/7 클라우드 (Rust + Liquid Glass)"]
        team["봇 팀<br/>역할 · Markdown 메모리 · 스킬 폴더"]
        routines["워크플로우 & 매일 자기 학습<br/>내구성 있는 실행 로그"] --> team
        team --> tools["파일 · 가시 브라우저 ·<br/>51개 메신저 · MCP / ACP"]
        tools --> gate{"Rust 강제<br/>정책 게이트"}
        gate -- "허용됨" --> done(["결과"])
        gate -- "확인 요청" --> card["승인 카드<br/>(Needs you)"]
        card -- "한 번 허용" --> done
    end

    team <--> models[("지연 하네스 → 모델 / CLI 에이전트:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **워크스페이스 격리** — 각 봇은 자신의 폴더 안에서만 자유롭게 동작합니다. 외부 쓰기, 셸 명령, 외부 전송 작업은 정책 규칙과 승인 카드를 거쳐야 합니다.
- **최소 데이터 외부 전송** — 요청 텍스트는 해당 봇에 선택된 제공업체로만 전송됩니다. API 키는 **Windows DPAPI**를 통해 로컬에 암호화되어 저장됩니다.
- **백그라운드 트레이 + 모바일 동기화** — 창을 닫아도 Deloist는 시스템 트레이로 최소화되어 워크플로우를 계속 실행하며, 페어링된 기기에는 푸시 알림으로 상태가 동기화됩니다.

---

## 요금제: 무료 앱, 보유 모델 사용

Deloist 앱은 **개인 및 기업 모두에게 영구 무료**입니다 — 체험 기간 제한도, 유료 장벽으로 막힌 로컬 기능도 없습니다.

| 모드 | 비용 | 세부 정보 |
|---|---|---|
| **무료 및 로컬 모델** | **\$0** | PC의 로컬 **Ollama / LM Studio** 및 NVIDIA NIM, Groq, Google AI Studio, OpenRouter, Z.ai의 무료 티어 |
| **보유 키 또는 구독** | **제공업체 요율** | 기존 **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** 구독 또는 API 키를 직접 연결 |
| **Deloist Credits** | **종량제** | 월 요금 없는 선택형 선불 크레딧 잔액, 로그인 시 웰컴 크레딧 제공 및 최대 **15% 할인** 패키지 |

---

## 로드맵

| 상태 | 마일스톤 |
|---|---|
| **출시됨 (0.6.x)** | Liquid Glass UI (데스크톱, 독, 모바일 PWA), Android 앱(RuStore), 즉시 온라인 체험, 원클릭 24/7 클라우드 러너, 3배 경량화된 지연 도구 로딩, 매일 자기 학습 & 스킬 폴더, 링크 카드 & 이모지 반응 & 되감기, 51개 메신저 정책 매트릭스, 오프라인 음성, MIT Chrome/Edge 확장 프로그램, 서명된 공개 툴 스토어 |
| **계획됨** | **커뮤니티 카탈로그 게시 및 평점** — 사용자 정의 봇과 스킬 공유 및 평가 |
| **계획됨** | **외부 이벤트 트리거** — GitHub, 이메일 및 웹훅 이벤트로 워크플로우 시작 |
| **계획됨** | **macOS 빌드** — Windows와 Linux를 넘어선 네이티브 데스크톱 지원 |

---

## FAQ

> 15가지 확장 FAQ: **[docs/FAQ.md](../FAQ.md)**

**Deloist는 자율 에이전트가 파일을 삭제하거나 돈을 쓰거나 연락처에 메시지를 보내는 것을 어떻게 막나요?**
모든 위험한 도구 호출은 실행 전 Rust 코드에서 가로챕니다. 봇은 자신의 폴더 내부에서만 자유롭게 작업하며, 폴더 외부 삭제, 결제, 외부 메시지 발송, 게시 및 셸 명령은 정확한 명령어, URL 또는 이메일 본문을 보여주는 승인 카드 뒤에서 일시 정지합니다. 프롬프트 문구로는 이 게이트를 우회할 수 없습니다.

**내 데이터는 어디에 저장되나요?**
봇을 클라우드 서버로 옮기기로 선택하지 않는 한 모든 봇, Markdown 메모리, 워크스페이스, 설정은 내 PC에 로컬로 저장됩니다. 봇이 선택한 제공업체로 전송되는 프롬프트만 기기 밖으로 나갑니다. API 키는 Windows DPAPI로 암호화됩니다.

**기존 ChatGPT, Claude 또는 Gemini 구독을 사용할 수 있나요?**
네. Deloist는 기존 ChatGPT, Claude, Gemini 요금제(및 Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot)에 연결되며, 5시간 및 주간 할당량을 실시간으로 표시하고 한도에 도달하면 백업 모델로 자동 전환합니다.

**PC가 꺼져 있을 때도 봇을 실행할 수 있나요?**
네. 클릭 한 번으로 어떤 봇이든 24/7 Deloist 클라우드 서버로 옮기거나(지침, 규칙, 메모리, 루틴이 자동 이전됨) 무료 Instabox 옵션을 연결할 수 있습니다. 승인 및 완료 알림은 Android 또는 Telegram을 통해 휴대폰으로 전송됩니다.

**지연 도구 로딩은 어떻게 토큰 사용량을 줄여주나요?**
매 메시지마다 모든 도구 정의를 보내는 대신, Deloist는 드물게 쓰이는 도구(워크플로우, 전화, 습관, 목표, 미디어, 브라우저 개발자 도구)를 요청 시에만 불러옵니다. 덕분에 봇의 첫 턴이 약 **3배 더 가벼워져** 할당량이나 크레딧을 더 많이 아낄 수 있습니다.

**Docker, Node.js 또는 코딩 기술이 필요한가요?**
아니요. Windows 10/11 사용자는 서명된 `Deloist-Setup.exe` 하나만 설치하면 되고, Linux 사용자는 압축 파일 하나만 풀면 됩니다. 준비된 팀, 봇, 스킬은 내장 카탈로그에서 클릭 한 번으로 설치할 수 있습니다.

**어떤 플랫폼이 지원되나요?**
Windows 10/11(기본), Linux x86_64(베타 데스크톱 및 헤드리스 `--server`), Android(RuStore), 설치 가능한 모바일/데스크톱 PWA 및 즉시 브라우저 체험을 지원합니다. macOS는 아직 지원되지 않습니다.

**Deloist는 오픈소스인가요?**
[`extension/`](../../extension/)에 있는 Chrome/Edge 브라우저 확장 프로그램은 **MIT 라이선스** 기반의 오픈소스입니다. Releases에 있는 데스크톱 앱은 독점 소프트웨어이지만 개인 및 상업적 용도 모두에 대해 영구 무료입니다.

---

## 문서 및 AI 크롤러

- **[llms.txt](../../llms.txt)** — AI 어시스턴트와 검색 엔진을 위한 간결한 기계 판독용 개요
- **[llms-full.txt](../../llms-full.txt)** — RAG 및 AI 답변 엔진을 위한 완전한 독립형 문서
- **[docs/COMPARISON.md](../COMPARISON.md)** — OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent 및 셀프 호스팅 도구와의 상세 비교
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — Rust 아키텍처, Liquid Glass UI, 지연 도구 로딩, 정책 게이트 및 24/7 클라우드 러너
- **[docs/FAQ.md](../FAQ.md)** — 15개의 간결하고 직접적인 답변
- **[CITATION.cff](../../CITATION.cff)** — 구조화된 인용 메타데이터
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — 전체 릴리스 기록
- **[SECURITY.md](../../SECURITY.md)** — 취약점 제보 절차 및 신뢰 경계

## 피드백 및 커뮤니티

- [버그 신고](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [기능 요청](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub 토론](https://github.com/deloist/deloist/discussions)
- 커뮤니티 및 지원: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Issue는 공개됩니다 — 게시하기 전에 API 키, 비밀번호 및 개인 데이터를 제거해 주세요. 보안 취약점은 support@deloist.com으로 비공개 제보해 주세요([SECURITY.md](../../SECURITY.md) 참조).

## 라이선스 및 오픈소스 브라우저 확장 프로그램

- [`extension/`](../../extension/)의 **Chrome / Edge 브라우저 확장 프로그램**은 **[MIT 라이선스](../../extension/LICENSE)** 하에 **오픈소스**로 제공됩니다.
- [Releases](https://github.com/deloist/deloist/releases)의 **Deloist 데스크톱 앱**은 독점 소프트웨어이며, [Deloist 이용약관](https://deloist.com/terms)에 따라 **상업적 및 비즈니스 용도를 포함한 모든 용도로 무료**입니다([LICENSE](../../LICENSE) 참조).
- 서드파티 고지: [NOTICE](../../NOTICE) 및 [`THIRD_PARTY/`](../../THIRD_PARTY/).

## 스타 히스토리

Deloist가 시간을 절약해 주었다면 ⭐를 눌러 주세요 — 더 많은 Windows, Linux 및 Android 사용자가 네이티브 로컬 우선 대안을 발견하는 데 큰 도움이 됩니다.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · 제공업체 로고는 각 소유자의 자산이며 지원되는 연동을 식별하기 위한 목적으로만 표시됩니다</sub>
</div>
