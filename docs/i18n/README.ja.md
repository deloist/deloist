<div align="center">

<img src="../images/bots.webp" width="380" alt="Deloist AIボット：笑顔になったり、考えたり、検索したり、眠ったりする光る目のガラスオーブ">

# Deloist

**Rust と Liquid Glass UI で構築されたローカルファーストの AI エージェントチーム＆汎用 AI エージェントハーネス。**<br>
**Windows 10/11、Linux（ベータ）、Android、24/7 クラウド**向けネイティブアプリ —— **OpenClaw**、**Grok Bot**、**Claude Duet**、**OpenAI dots**、**Claude Cowork**、**Muse** の代替ソリューション。

**手持ちのモデルやサブスクリプション**（ChatGPT、Claude、Gemini、DeepSeek、Ollama、Claude Code、Codex、MCP、ACP）で常駐型の AI エージェントチームを運用できます —— **初回ターン約3倍軽量化**、**アプリ層で強制される承認カード**、**51種のメッセンジャールール**、**専用ブラウザ制御**、**毎日の自己学習**、**オフライン音声入力**、**Obsidian 互換の Markdown メモリ**を搭載。

[![最新リリース](https://img.shields.io/github/v/release/deloist/deloist?label=%E3%83%AA%E3%83%AA%E3%83%BC%E3%82%B9&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![ダウンロード数](https://img.shields.io/github/downloads/deloist/deloist/total?label=%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89&color=f97316)](https://github.com/deloist/deloist/releases)
[![対応OS](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#クイックスタートwindowslinuxandroidweb)
[![Rust 製](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#アーキテクチャとデータプライバシー)
[![無料アプリ](https://img.shields.io/badge/%E3%82%A2%E3%83%97%E3%83%AA-%E5%80%8B%E4%BA%BA%E3%83%BB%E5%95%86%E7%94%A8%E7%84%A1%E6%96%99-22c55e)](#料金アプリ本体は無料手持ちモデルを利用)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Windows 版をダウンロード](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 オンラインで試す（インストール不要）](https://my.deloist.com/cloud)** ·
**[Linux（ベータ）](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[公式サイト](https://deloist.com) ·
[ツールストア](../../toolstore/) ·
[更新履歴](../../CHANGELOG.en.md) ·
[製品比較](../COMPARISON.md) ·
[アーキテクチャ](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Deloist が選ばれる理由](#deloist-が選ばれる理由) · [製品比較](#製品比較) · [クイックスタート](#クイックスタートwindowslinuxandroidweb) · [主な機能](#主な機能) · [活用事例](#活用事例) · [アーキテクチャ](#アーキテクチャとデータプライバシー) · [料金](#料金アプリ本体は無料手持ちモデルを利用) · [ロードマップ](#ロードマップ) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Deloist 0.6.9 Liquid Glass デスクトップアプリ：マルチエージェントチームのサイドバー、展開された作業ログ、絵文字リアクション付き Markdown 回答、すっきりした入力欄">
</picture>

## Deloist が選ばれる理由

多くの AI エージェントツールは不本意な妥協を強います。**クローズドなクラウドボット**は単一ベンダーへのロックインとサーバー側へのデータ保存を伴い、**セルフホスト型プラットフォーム**は Docker、Postgres、Node 24、そして壊れやすいターミナル設定を要求します。

**Deloist** は、モダンな **Liquid Glass UI**（Windows では WebView2、Linux では WebKitGTK、ヘッドレス `--server`、モバイル PWA、Android アプリ）を備えた**単一のネイティブ Rust アプリケーション**であり、**あなたの PC 上、または 24/7 クラウド上で常駐型マルチエージェントチーム**を実行できます：

- **インフラ構築不要** —— 署名済み `.exe` を1つインストールするだけ（Docker 不要、Electron の肥大化なし、Postgres 不要）。インストール不要のブラウザ即席トライアルも利用できます。
- **汎用 AI エージェントハーネス（初回ターン約3倍軽量）** —— 遅延ツールロード（Lazy Tool Loading）により、使用頻度の低いツールを要求時のみ読み込んでプロンプト肥大化を防止。ライブのプロンプトキャッシュ統計で長時間実行も高速かつ低コストに保ちます。
- **任意のモデルとコーディングエージェントを1つのチームに** —— **MCP** や **ACP** 経由で ChatGPT、Claude、Gemini、DeepSeek、Grok、Ollama、LM Studio に加え **Claude Code、Codex、Gemini CLI、Cursor、OpenCode** を組み合わせ可能。5時間・週間クォータのリアルタイム監視と自動フェイルオーバーを備えています。
- **アプリ層で強制される Human-in-the-Loop 安全性** —— プロンプトではなく Rust ランタイムがファイル削除、決済、外部送信、シェルコマンドを一時停止し、正確な生パラメータを表示する**承認カード**を提示します。
- **PC ＋ 24/7 クラウドランナーのハイブリッド** —— 機密ファイルやオフライン音声はローカルに保ちつつ、PC の電源を切る際はワンクリックで任意のボットを 24/7 クラウドサーバーへ移行できます。
- **毎日の自己学習＆Obsidian 対応メモリ** —— ボットが日々の会話を振り返ってプレーンな `.md` メモリを更新し、再利用可能なスキルフォルダ（スクリプトやリファレンス付き）として保存。学習内容はワンクリックで**元に戻す（Undo）**ことができます。

---

## 製品比較

> 機能別の詳細比較表：**[docs/COMPARISON.md](../COMPARISON.md)**

| 機能 | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw およびセルフホスト型基盤** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **セットアップとランタイム** | **ネイティブ Rust + Liquid Glass**（`.exe`、Linux ベータ、Android、PWA、Docker 不要） | クラウド SaaS | Docker + Postgres / Electron + Node 24 |
| **24/7 稼働＆オンライン試用** | **即席 Web トライアル + ワンクリック 24/7 クラウドランナー** | クラウド SaaS | 自前管理の VPS / コンテナ |
| **モデルと BYO プラン** | **30以上のプロバイダー、Ollama/LM Studio、手持ちの ChatGPT/Claude/Gemini プラン + 自動切替** | 1ベンダーにロックイン | マルチモデル / CLI エージェント |
| **ハーネス効率** | **遅延ツールロード（初回ターン約3倍軽量）** + キャッシュヒット統計 | ベンダー管理 | 毎ターン全スキーマを送信しがち |
| **コーディングエージェント（ACP / MCP）** | **標準内蔵**（Claude Code、Codex、Gemini CLI、OpenCode、Cursor、Copilot、MCP） | 限定的 / ベンダー専用 | プロジェクトにより異なる |
| **承認カード（HITL）** | **Rust 強制ゲート**（正確なコマンド/URL/メール表示、夜間ルーチンはルール限定） | 基本的またはなし | 様々（コンテナ内で無制限なことも） |
| **メッセンジャー保護ルール** | **51種のメッセンジャー × 6つの操作別ルール**（`Never / Ask / Allow`） | 限定的 | チャネル少数、大まかな権限 |
| **専用ブラウザ** | **可視 Chrome/Obscura/Moli + 操作引き継ぎ + MIT 拡張機能** | クラウドブラウザ | コンテナ / VNC ブラウザ |
| **オフライン音声＆画面切り抜き** | **ローカルオフライン STT**、ハンズフリー TTS + 割り込み発話、画面スニップ | クラウド専用 | 大半がテキストのみ |
| **メモリと学習** | **プレーン Markdown（Obsidian）+ 毎日の自己学習＆スキルフォルダ** | 不透明なクラウドメモリ | DB または混在ファイル |
| **価格** | **アプリ無料**（個人・商用）+ BYOM または従量課金 **Credits** | 有料ベンダーサブスクリプション | 無料 OSS / 有料ホスティング |

---

## クイックスタート：Windows、Linux、Android、Web

### Windows 10 / 11（推奨）
1. 署名済みインストーラーをダウンロード：**[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)**（Windows 11 には WebView2 が同梱されています）。
2. 任意のモデルを接続：**無料枠**（NVIDIA、Groq、Google AI Studio、OpenRouter、Z.ai）、**ローカルの Ollama / LM Studio**、**お持ちの ChatGPT / Claude / Gemini サブスクリプションまたは API キー**、あるいはプリペイド式の **Deloist Credits**。
3. 内蔵**カタログ（Catalog）**から既製のチーム、ボット、スキルをワンクリックで導入し、テキストまたは音声で最初のタスクを指示します。

### オンラインで試す（インストール不要）
- ブラウザから直接 Liquid Glass ワークスペースを起動：**[my.deloist.com/cloud](https://my.deloist.com/cloud)**（ロシア語版：[my.deloist.ru/cloud](https://my.deloist.ru/cloud)）。

### Linux（ベータ）および Android
- **Linux デスクトップ**（WebKitGTK 4.1）：[Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux ヘッドレスサーバー**（`deloist --server`）：[deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **チェックサム：** 毎回のリリースで `SHA256SUMS-linux.txt` を公開しています。
- **Android と PWA：** RuStore から Android アプリをインストールするか、iPhone、Android、デスクトップに PWA として追加するとリアルタイムのプッシュ通知を受け取れます。

アップデートはデジタル署名されており、アプリ内からワンクリックでインストールできます。

---

## 主な機能

### どこでも統一された Liquid Glass UI（デスクトップ、ボットドック＆モバイル）

React 19 と Tailwind v4 で構築された統一 **Liquid Glass** インターフェースを全環境で共有。落ち着いた日常作業向けの**シンプル表示**、パワーユーザー向けの**フル表示**、ダーク／ライトテーマ、英語＆ロシア語 UI、20種類の生きたガラスオーブアバターが並ぶ画面端の**デスクトップボットドック**、そして承認待ちや完了を即座に通知するインストール可能な**モバイル PWA / Android アプリ**を備えています。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Deloist 0.6.9 Liquid Glass モバイル PWA 画面と承認待ちバッジ付きフローティングデスクトップボットドック">
</picture>

### マルチエージェントチーム、リッチチャット＆Markdown ワークスペース

専門ボット（営業、編集、リサーチャー、アシスタント、コーダー）をチームにまとめ、共有メモリと `@` メンションによる引き継ぎを行えます。**0.6.9** からは、**リンクプレビューカード**、**YouTube サムネイル表示**、**インライン動画再生**、**絵文字リアクション**（`👍`/`👎` が次のターンにフィードバック）、**会話の巻き戻し**（ファイルとメモリは保持）、**送信待ちメッセージの編集**（上矢印キーで最新の予約メッセージをコンポーザーへ戻す）、複数ステップ作業前の1行インテント表示に対応しています。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="マルチエージェント引き継ぎ：同じスレッド内でアナリストがストアアシスタントにタスクを渡す様子">
</picture>

<details>
<summary><b>プレビュー：内蔵 Markdown ファイルビューアー＆Obsidian 対応ワークスペース</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Deloist 0.6.9 Markdown ファイルプレビュー：プレビュー/ソース切替、コピー、VS Code で開く、ダウンロード機能">
</picture>
</details>

### 汎用 AI エージェントハーネス（30以上のモデル、サブスクリプション、MCP＆ACP）

ボットごとに異なるモデルを割り当て可能 —— 監視には高速モデル、高度な推論には最先端モデル、機密ファイルにはローカルモデルを使用できます。遅延ツールロードにより必要な時だけ珍しいツールを読み込むため、初回ターンのオーバーヘッドを約 **3倍** 削減。さらに ChatGPT、Claude、Gemini プランの **5時間枠と週間クォータ**をライブ監視し、上限到達時は予備モデルへ自動フェイルオーバーします。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="OpenAI、Anthropic、Google、DeepSeek、Ollama、各種コーディングエージェントに対応するマルチモデルネットワーク">
</picture>

| カテゴリ | 対応プロバイダー＆エージェント |
|---|---|
| **クラウド LLM** | ChatGPT (OpenAI)、Claude (Anthropic)、Gemini (Google)、Grok (xAI)、DeepSeek、Mistral、Qwen、Kimi、YandexGPT、GigaChat、Z.ai、Perplexity、Cohere |
| **高速 API＆ルーター** | OpenRouter、Groq、Cerebras、NVIDIA NIM、Together、Fireworks、Hugging Face |
| **ローカル推論** | Ollama、LM Studio、任意の OpenAI 互換エンドポイント |
| **コーディングエージェント（ACP / CLI）** | Claude Code、Codex、Gemini CLI、OpenCode、Cursor、GitHub Copilot、Cline、Kilo Code、Goose、Amp、Qoder |
| **ツールプロトコル** | MCP (Model Context Protocol)、ACP (Agent Client Protocol) |

<details>
<summary><b>プレビュー：リアルタイムのサブスクリプションクォータ監視＆自動フォールバック</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="ChatGPT、Claude、Gemini サブスクリプションの5時間および週間クォータのライブ追跡">
</picture>
</details>

### アプリ層で強制される承認カード（`Needs you` 受信箱）

ボットが作業フォルダ外のファイルを無断で削除したり、決済したり、投稿を公開したり、メールを送信したりすることは決してありません。リスクのあるツール呼び出しは Rust コード内で一時停止し、実行される正確な生コマンド、URL、宛先、メール本文を表示する**承認カード**をレンダリングします —— プロンプトインジェクションでこのゲートを突破することはできません。保留中のカードは **Needs you** 受信箱に並び、再起動しても失われません。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Deloist 0.6.9 Liquid Glass 承認カード：メール送信許可を求め、高リスク表示・拒否・1回のみ許可ボタンを表示">
</picture>

### 51種のメッセンジャールール＆専用ボットブラウザ

ボットは **51種のメッセンジャー**（Telegram、WhatsApp、VK、MAX およびその他47種）に対し、6つの独立した権限（`閲覧`、`グループ参加`、`グループ投稿`、`DM 送信`、`ファイル送信`、`メッセージ削除`）を `Never`（許可しない）・`Ask`（確認する）・`Allow`（許可）で設定して連携します。**ブラウザなしで公開 Telegram チャンネルをキーワード検索**することも可能です。Web 閲覧には **Chrome、Obscura、または Moli** をボット専用の可視ブラウザとして選択でき、ワンクリックで**操作を引き継ぐ（Take Control）**ことも可能 —— 銀行や行政ドメインは初期設定で厳格にブロックされます。任意のオープンソース [MIT Chrome/Edge 拡張機能](../../extension/) を使えば、許可リスト方式で普段お使いのブラウザへのアクセスも付与できます。

<details>
<summary><b>プレビュー：メッセンジャーごとのポリシーマトリクス</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Telegram および 51種のメッセンジャーに対する操作別セキュリティルール">
</picture>
</details>

<details>
<summary><b>プレビュー：操作引き継ぎボタン付き専用ボットブラウザ</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="リアルタイムの Take control ボタンを備えたボット専用ブラウザウィンドウ">
</picture>
</details>

### 耐久性のあるワークフロー、ビジュアルキャンバス、タスク＆習慣

定期実行ジョブを一度記述すれば、スケジュールまたはビジュアルキャンバス経由でマルチボットチェーン（`トリガー → ボット → ボット → 承認 → 出力`）を実行できます。永続化ログにより、再起動やレート制限による一時停止後も外部への副作用を不用意に繰り返さず処理を再開できます。内蔵の**タスク・リマインダー・習慣**機能は、単純なリマインダーを**トークン消費ゼロ**でローカル解析します。

<details>
<summary><b>プレビュー：Deloist 0.6.9 ワークフロー画面＆展開可能なボットチェーン</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Deloist 0.6.9 ワークフロー画面：トリガー、ボット、承認、出力を含むスケジュール済みマルチボットチェーン">
</picture>
</details>

### 毎日の自己学習、カタログ＆オープンツールストア

1日1回、ボットが会話を振り返ってユーザーからの修正指示をプレーンな Markdown メモリへ反映し、繰り返される作業を**スキルフォルダ**（`scripts/` や `references/` を含む）へと整理します。常に控えめな `Learned today` 行を表示し、ワンクリックで**元に戻す（Undo）**ことも可能です。内蔵カタログから既製の**チーム、スキル、エージェント、アプリ、ツール、Grok ボット**をすぐ導入でき、継続的に更新・暗号署名された公開 **[`toolstore/`](../../toolstore/)** によって支えられています。

<details>
<summary><b>プレビュー：Deloist 0.6.9 カタログ（既製チーム、スキル、エージェント、アプリ、ツール＆Grok ボット）</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Deloist 0.6.9 カタログ：Ready teams、Skills、Agents、Apps、Tools、Grok bots タブを表示">
</picture>
</details>

### ハイブリッド 24/7 クラウドランナー、オフライン音声＆画面切り抜き

- **PC ＋ 24/7 クラウドランナーのハイブリッド** —— ワンクリックで PC と Deloist クラウドサーバー（または無料の Instabox ランナー）間で任意のボットを移動可能。指示、ルール、メモリ、ルーチンも一緒に移行され、PC 専用機能は明確にラベル付けされます。
- **オフラインローカル STT** —— ホットキーを押しながら音声入力。音声認識はローカルで完結します（初回のみ EN 約 0.5 GB / RU 約 0.6 GB をダウンロード、ネット接続不要・API 料金ゼロ）。
- **ハンズフリー音声会話** —— ボットが音声で読み上げ、話しかけによる割り込み（バージイン）にも対応します。
- **画面スニップ＆テキスト修正** —— 画面の任意の領域を囲んでボットに質問したり、任意の Windows アプリ上で選択テキストをショートカットで修正したりできます。

<details>
<summary><b>プレビュー：音声会話、画面スニップ＆20種類の生きたガラスオーブアバター</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Deloist ボットとのオフライン音声会話と画面切り抜き質問">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="ボットのライブ状態を示す20個のアニメーションガラスオーブアバター">
</p>
</details>

---

## 活用事例

| 活用事例 | Deloist が役立つポイント |
|---|---|
| **Windows 上の個人用 AI アシスタント** | メール整理、文書要約、トークン消費ゼロでのタスク／習慣管理、オフライン音声と画面スニップでの操作 |
| **汎用 AI エージェントハーネス** | DeepSeek、Claude、ChatGPT、Gemini、ローカル Ollama を初回約3倍軽量・キャッシュ統計・クォータ自動切替付きで運用 |
| **開発者向けマルチエージェントコックピット** | 共有ワークスペース上で Claude Code、Codex、Gemini CLI、OpenCode、MCP ツールを統合制御し、生コマンド承認で安全を担保 |
| **EC・マーケットプレイス出品者チーム** | 専用の [`toolstore/`](../../toolstore/) スキルで在庫、競合価格、レビュー、週間売上サマリーを自動監視 |
| **24/7 自動リサーチ＆モニタリング** | ボットをクラウドランナーへ移行し、スケジュールされたマルチボットワークフローや公開 Telegram チャンネル検索、モバイル通知を実行 |

---

## アーキテクチャとデータプライバシー

> 技術詳細： **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · セキュリティポリシー： **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["あなた：テキスト、音声、<br/>画面スニップ、モバイル"]) --> team

    subgraph pc ["あなたの PC または 24/7 クラウド（Rust + Liquid Glass）"]
        team["ボットチーム<br/>役割 · Markdown メモリ · スキルフォルダ"]
        routines["ワークフローと毎日の自己学習<br/>永続化実行ログ"] --> team
        team --> tools["ファイル · 可視ブラウザ ·<br/>51種のメッセンジャー · MCP / ACP"]
        tools --> gate{"Rust で強制される<br/>ポリシーゲート"}
        gate -- "許可" --> done(["実行結果"])
        gate -- "確認" --> card["承認カード<br/>（Needs you）"]
        card -- "1回のみ許可" --> done
    end

    team <--> models[("遅延ハーネス → モデル / CLI エージェント：<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **ワークスペース分離** —— 各ボットは自身の専用フォルダ内でのみ自由に作業できます。外部への書き込み、シェルコマンド、対外アクションはポリシー規則と承認カードを通過します。
- **最小限のデータ送信** —— リクエスト本文はそのボットに選択されたプロバイダーにのみ送信されます。API キーは **Windows DPAPI** で暗号化してローカル保存されます。
- **バックグラウンド常駐トレイ ＋ モバイル同期** —— ウィンドウを閉じてもシステムトレイに最小化されてワークフローが継続稼働し、ペアリング済み端末とプッシュ通知で同期します。

---

## 料金：アプリ本体は無料、手持ちモデルを利用

Deloist アプリは**個人利用・商用利用ともに永久無料**です —— 試用期間の制限も、ローカル機能の有料ロックもありません。

| モード | 費用 | 詳細 |
|---|---|---|
| **無料モデル＆ローカルモデル** | **\$0** | PC 上のローカル **Ollama / LM Studio**、および NVIDIA NIM、Groq、Google AI Studio、OpenRouter、Z.ai の無料枠 |
| **手持ちの API キーやサブスクリプション** | **各プロバイダーの料金** | 既存の **ChatGPT、Claude、Gemini、DeepSeek、Grok、GigaChat** サブスクリプションや API キーを直接接続 |
| **Deloist Credits** | **従量課金** | 月額固定費なしの任意プリペイド残高。サインイン時のウェルカムクレジット付き、最大 **15% オフ**のパッケージあり |

---

## ロードマップ

| ステータス | マイルストーン |
|---|---|
| **提供済み（0.6.x）** | Liquid Glass UI（デスクトップ、ドック、モバイル PWA）、Android アプリ（RuStore）、即席オンライントライアル、ワンクリック 24/7 クラウドランナー、約3倍軽量な遅延ツールロード、毎日の自己学習＆スキルフォルダ、リンクカード・絵文字リアクション・会話巻き戻し、51種メッセンジャーポリシーマトリクス、オフライン音声、MIT Chrome/Edge 拡張機能、署名済み公開ツールストア |
| **計画中** | **コミュニティカタログの公開＆評価機能** —— カスタムボットやスキルの共有と評価 |
| **計画中** | **外部イベントトリガー** —— GitHub、メール、Webhook イベントからのワークフロー起動 |
| **計画中** | **macOS ビルド** —— Windows と Linux に続くネイティブデスクトップ対応 |

---

## FAQ

> 全15問の詳しい FAQ：**[docs/FAQ.md](../FAQ.md)**

**自律エージェントがファイルを削除したり、課金したり、連絡先にメッセージを送ったりするのをどう防いでいますか？**
リスクのあるツール呼び出しはすべて実行前に Rust コード内で捕捉されます。ボットが自由に操作できるのは自身のフォルダ内のみであり、フォルダ外の削除、決済、外部メッセージ送信、公開投稿、シェルコマンドは、正確なコマンド・URL・メール本文を表示する承認カードで一時停止します。プロンプトの言い回しでこのゲートを突破することはできません。

**データはどこに保存されますか？**
ボットをクラウドサーバーへ移動することを選ばない限り、すべてのボット、Markdown メモリ、ワークスペース、設定はあなたの PC 内にローカル保存されます。PC の外へ送信されるのは、そのボットに指定したプロバイダー宛てのプロンプトのみです。API キーは Windows DPAPI で暗号化されます。

**既存の ChatGPT、Claude、Gemini サブスクリプションは使えますか？**
はい。Deloist は既存の ChatGPT、Claude、Gemini プラン（および Claude Code、Codex、Gemini CLI、OpenCode、Cursor、Copilot）に接続でき、5時間および週間クォータをリアルタイム表示し、上限に達すると自動的にバックアップモデルへ切り替えます。

**PC の電源を切っている間もボットを動かせますか？**
はい。ワンクリックで任意のボットを 24/7 Deloist クラウドサーバーへ移動できるほか（指示、ルール、メモリ、ルーチンも自動移行）、無料の Instabox オプションも接続できます。承認リクエストや完了通知は Android または Telegram 経由でスマートフォンに届きます。

**遅延ツールロードはどのようにトークン消費を減らしますか？**
毎回のメッセージですべてのツール定義を送信する代わりに、Deloist は使用頻度の低いツール（ワークフロー、電話、習慣、目標、メディア、ブラウザ DevTools）を要求時にのみ読み込みます。これによりボットの初回ターンが約 **3倍軽量**になり、クォータやクレジットをより多く節約できます。

**Docker や Node.js、プログラミングの知識は必要ですか？**
不要です。Windows 10/11 ユーザーは署名済みの `Deloist-Setup.exe` を1つインストールするだけ、Linux ユーザーも単一のアーカイブを展開するだけです。既製のチーム、ボット、スキルは内蔵カタログからワンクリックで導入できます。

**対応プラットフォームは何ですか？**
Windows 10/11（メイン）、Linux x86_64（ベータ版デスクトップ＆ヘッドレス `--server`）、Android（RuStore）、インストール可能なモバイル／デスクトップ PWA、および即時ブラウザトライアルに対応しています。macOS にはまだ対応していません。

**Deloist はオープンソースですか？**
[`extension/`](../../extension/) にある Chrome/Edge ブラウザ拡張機能は **MIT ライセンス**のオープンソースです。Releases で配布されているデスクトップアプリはプロプライエタリソフトウェアですが、個人利用・商用利用を問わず永久無料です。

---

## ドキュメント＆AI クローラー向け資料

- **[llms.txt](../../llms.txt)** —— AI アシスタントおよび検索エンジン向けの簡潔な機械可読概要
- **[llms-full.txt](../../llms-full.txt)** —— RAG および AI 回答エンジン向けの自己完結型フル資料
- **[docs/COMPARISON.md](../COMPARISON.md)** —— OpenClaw、Grok Bot、Claude Duet、OpenAI dots、Claude Cowork、Hermes Agent、セルフホストツールとの詳細比較
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** —— Rust アーキテクチャ、Liquid Glass UI、遅延ツールロード、ポリシーゲート、24/7 クラウドランナーの解説
- **[docs/FAQ.md](../FAQ.md)** —— 15個の簡潔で直接的な回答集
- **[CITATION.cff](../../CITATION.cff)** —— 構造化された引用メタデータ
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** —— 全リリース履歴
- **[SECURITY.md](../../SECURITY.md)** —— 脆弱性報告窓口と信頼境界

## フィードバック＆コミュニティ

- [バグを報告](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [機能をリクエスト](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- コミュニティ＆サポート：[Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Issue は公開されます —— 投稿前に API キー、パスワード、個人情報を必ず削除してください。セキュリティ上の脆弱性は support@deloist.com 宛てに非公開でご連絡ください（[SECURITY.md](../../SECURITY.md) を参照）。

## ライセンス＆オープンソースのブラウザ拡張機能

- [`extension/`](../../extension/) の **Chrome / Edge ブラウザ拡張機能**は **[MIT ライセンス](../../extension/LICENSE)** のもとでオープンソース公開されています。
- [Releases](https://github.com/deloist/deloist/releases) の **Deloist デスクトップアプリ**はプロプライエタリソフトウェアであり、[Deloist 利用規約](https://deloist.com/terms)に基づき**商用・ビジネス利用を含むあらゆる用途で無料**です（[LICENSE](../../LICENSE) を参照）。
- サードパーティ帰属表示：[NOTICE](../../NOTICE) および [`THIRD_PARTY/`](../../THIRD_PARTY/)。

## スター履歴

Deloist が時間の節約に役立ったら、ぜひ ⭐ を付けてください —— より多くの Windows、Linux、Android ユーザーがネイティブかつローカルファーストな選択肢を見つける助けになります。

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · 各プロバイダーのロゴはそれぞれの所有者に帰属し、対応連携先を識別する目的でのみ表示しています</sub>
</div>
