<div align="center">

<img src="docs/images/bots.webp" width="380" alt="Боты Deloist: стеклянные шары со светящимися глазами — радуются, думают, ищут и засыпают">

# Deloist

**Локальная команда ИИ-агентов и универсальный харнесс — на Rust с интерфейсом Liquid Glass.**<br>
Нативные приложения для **Windows 10/11, Linux (бета), Android и облака 24/7** — альтернатива **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork** и **Muse**.

Запускайте постоянную команду ИИ-ботов на **ваших моделях и подписках** (ChatGPT, Claude, Gemini, DeepSeek, GigaChat, Ollama, Claude Code, Codex, MCP и ACP) — с **первым ходом в 3 раза легче**, **карточками согласия**, **правилами для 51 мессенджера**, **своим браузером**, **ежедневным самообучением**, **офлайн-голосом** и **памятью в Markdown (Obsidian)**.

[![Последняя версия](https://img.shields.io/github/v/release/deloist/deloist?label=%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Скачивания](https://img.shields.io/github/downloads/deloist/deloist/total?label=%D1%81%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B9&color=f97316)](https://github.com/deloist/deloist/releases)
[![Платформы](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#быстрый-старт-windows-linux-android-и-веб)
[![Написано на Rust](https://img.shields.io/badge/Rust-dea584?logo=rust&logoColor=white)](#архитектура-и-приватность-данных)
[![Бесплатно](https://img.shields.io/badge/%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B0-%D0%B1%D0%B5%D1%81%D0%BF%D0%BB%D0%B0%D1%82%D0%BD%D0%BE-22c55e)](#стоимость-бесплатная-программа-свои-модели)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Скачать для Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Попробовать онлайн (без установки)](https://my.deloist.ru/cloud)** ·
**[Linux (бета)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Сайт](https://deloist.ru) ·
[Каталог инструментов](toolstore/) ·
[Что нового](CHANGELOG.md) ·
[Сравнение](docs/COMPARISON.md) ·
[Архитектура](docs/ARCHITECTURE.md) ·
[FAQ](docs/FAQ.md) ·
[llms.txt](llms.txt) ·
[English](README.md) ·
[简体中文](docs/i18n/README.zh-CN.md) ·
[繁體中文](docs/i18n/README.zh-TW.md) ·
[30 языков](README.md#languages)

<sub>[Почему Deloist](#почему-deloist) · [Сравнение](#сравнение) · [Быстрый старт](#быстрый-старт-windows-linux-android-и-веб) · [Возможности](#ключевые-возможности) · [Сценарии](#сценарии-использования) · [Архитектура](#архитектура-и-приватность-данных) · [Стоимость](#стоимость-бесплатная-программа-свои-модели) · [Планы](#планы-развития) · [FAQ](#частые-вопросы-faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-ru-dark.webp">
  <img src="docs/images/hero-ru-light.webp" alt="Окно Deloist 0.6.9 в стиле Liquid Glass: слева команда ботов, справа чат с раскрытым ходом работы, ответом в Markdown и реакциями">
</picture>

## Почему Deloist

Большинство платформ ИИ-агентов ставят перед выбором: **облачные боты** привязывают к одному вендору и держат данные на своих серверах, а **self-hosted-решения** требуют Docker, Postgres, Node 24 и сложной настройки в терминале.

**Deloist** — это **одна нативная программа на Rust** с интерфейсом **Liquid Glass** (WebView2 на Windows, WebKitGTK на Linux, сервер `--server`, мобильный PWA и Android-приложение), в которой живёт **команда ИИ-ботов прямо на вашем ПК — или круглосуточно в облаке**:

- **Без Docker и лишней инфраструктуры** — один подписанный `.exe` без Electron и баз данных, либо мгновенный онлайн-запуск прямо в браузере.
- **Универсальный харнесс (первый ход в 3 раза легче)** — редкие инструменты подгружаются по запросу, а доля попаданий в кэш контекста видна под ответами.
- **Любые модели и кодинг-агенты в одной команде** — ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat, YandexGPT, локальные Ollama и LM Studio, плюс **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** по **MCP** и **ACP** с живыми лимитами и автопереходом на запасную модель.
- **Жёсткие карточки согласия (Human-in-the-Loop)** — сама программа на Rust (а не промпт) останавливает удаление файлов, оплату, отправку писем/сообщений и команды, показывая точное действие.
- **Гибрид ПК + облако 24/7** — приватные файлы и офлайн-голос живут локально, а любого бота можно в один клик перенести на облачный сервер, чтобы он работал при выключенном ПК.
- **Ежедневное самообучение и память в Markdown** — раз в день боты перечитывают диалоги, сохраняют поправки в `.md`-файлы (открываются в Obsidian) и собирают навыки в папки со скриптами и кнопкой «Отменить».

---

## Сравнение

> Подробный разбор по функциям: **[docs/COMPARISON.md](docs/COMPARISON.md)**

| Возможность | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw и self-hosted** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Установка и движок** | **Rust + Liquid Glass** (`.exe`, Linux-бета, Android, PWA; без Docker) | Облачный SaaS | Docker + Postgres / Electron + Node 24 |
| **Облако 24/7 и тест** | **Онлайн-проба без установки + перенос в облако в 1 клик** | Облачный SaaS | Свой VPS / контейнер |
| **Модели и подписки** | **30+ провайдеров, Ollama/LM Studio, свои планы ChatGPT/Claude/Gemini + автопереход** | Привязка к 1 вендору | Мультимодельность / CLI-агенты |
| **Экономия харнесса** | **Отложенная загрузка инструментов (×3 легче)** + кэш контекста | Скрыто вендором | Часто все схемы уходят в каждом ходе |
| **Кодинг-агенты (ACP / MCP)** | **Встроено** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Ограничено | Зависит от проекта |
| **Карточки согласия (HITL)** | **Контроль на уровне Rust** (точная команда/URL/письмо; ночью — только правила) | Базовые или нет | По-разному (часто без ограничений) |
| **Правила мессенджеров** | **51 мессенджер × 6 действий** (`Нельзя` / `Спросить` / `Можно`) | Ограничено | Мало каналов, грубые права |
| **Браузер агента** | **Видимый Chrome/Obscura/Moli + «Взять управление» + MIT-расширение** | Облачный браузер | Контейнер / VNC |
| **Офлайн-голос и снимок** | **Локальное STT без интернета**, голосовой диалог, «Покажи на экране» | Только облако | В основном текст |
| **Память и обучение** | **Markdown (Obsidian) + самообучение каждый день и папки навыков** | Закрытое облако | БД или смешанные файлы |
| **Цена** | **Бесплатно** (личное и бизнес) + свои модели или **кредиты** | Платная подписка вендора | Бесплатно OSS / платный хостинг |

---

## Быстрый старт (Windows, Linux, Android и веб)

### Windows 10 / 11 (основная платформа)
1. Скачайте подписанный установщик: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 встроен в Windows 11).
2. Подключите любую модель: **бесплатные тарифы** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **локальные Ollama / LM Studio**, **свою подписку или ключ ChatGPT / Claude / Gemini / DeepSeek / GigaChat** либо баланс **кредитов Deloist**.
3. Поставьте готовую команду, бота или навык из **Каталога** в один клик и дайте первую задачу текстом или голосом.

### Попробовать онлайн (без установки)
- Откройте интерфейс Liquid Glass прямо в браузере: **[my.deloist.ru/cloud](https://my.deloist.ru/cloud)** (English: [my.deloist.com/cloud](https://my.deloist.com/cloud)).

### Linux (бета) и Android
- **Десктоп-приложение** (нужен WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Сервер без окна** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Контрольные суммы:** публикуются в `SHA256SUMS-linux.txt` в каждом релизе.
- **Android и PWA:** установите приложение Deloist из RuStore или добавьте PWA на iPhone, Android и ПК для мгновенных уведомлений.

Обновления проверяются цифровой подписью и устанавливаются в один клик внутри программы.

---

## Ключевые возможности

### Единый интерфейс Liquid Glass (ПК, док и телефон)

Вся программа переведена на **Liquid Glass** (React 19 + Tailwind v4): **Простой** режим для спокойной повседневной работы и **Полный** — со всеми инструментами в боковой панели. Тёмная и светлая темы, русский и английский языки, плавающий **док ботов** на краю рабочего стола с 20 живыми аватарами, а также **мобильный PWA и Android-приложение** с уведомлениями о карточках согласия и готовых задачах.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/mobile-dock-ru-dark.webp">
  <img src="docs/images/mobile-dock-ru-light.webp" alt="Мобильный интерфейс Deloist 0.6.9 Liquid Glass рядом с доком ботов на рабочем столе">
</picture>

### Команда ботов, богатый чат и работа с Markdown

Собирайте ботов с ролями (продажи, редактор, исследователь, помощник, разработчик) в команды с общей памятью и передачей задач через `@`-упоминания. В **0.6.9** появились **карточки ссылок**, **обложки YouTube и встроенный плеер видео**, **реакции эмодзи** (`👍`/`👎` передаются боту как обратная связь), **перемотка чата к сообщению** (файлы и память сохраняются), **возврат сообщения из очереди в поле ввода** (стрелка ↑) и короткая строка плана перед многошаговой работой.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/team-ru-dark.webp">
  <img src="docs/images/team-ru-light.webp" alt="Аналитик передаёт слово Помощнику селлера прямо в разговоре">
</picture>

<details>
<summary><b>Скриншот: встроенный просмотр Markdown-файлов (Obsidian-совместимые)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/files-ru-dark.webp">
  <img src="docs/images/files-ru-light.webp" alt="Предпросмотр Markdown-файла в Deloist 0.6.9 с переключением Просмотр/Исходник и кнопкой Открыть в VS Code">
</picture>
</details>

### Универсальный харнесс (30+ моделей, подписки, MCP и ACP)

Каждому боту назначается своя модель: быстрые — на мониторинг, сильные — на аналитику, локальные — на приватные документы. Отложенная загрузка редких инструментов делает первый ход **в ~3 раза легче**, а живой трекер показывает остаток подписок **ChatGPT, Claude и Gemini на 5 часов и неделю** с автопереходом на запасную модель.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/models-ru-dark.webp">
  <img src="docs/images/models-ru-light.webp" alt="Сеть ботов на разных моделях и полоса провайдеров">
</picture>

| Категория | Поддерживаемые провайдеры и агенты |
|---|---|
| **Облачные LLM** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **Быстрые API и агрегаторы** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Локально на ПК** | Ollama, LM Studio, любой OpenAI-совместимый эндпоинт |
| **Кодинг-агенты (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Протоколы инструментов** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Скриншот: трекер лимитов подписок ChatGPT, Claude и Gemini</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/limits-ru-dark.webp">
  <img src="docs/images/limits-ru-light.webp" alt="Остаток лимитов ChatGPT, Claude и Gemini на 5 часов и на неделю">
</picture>
</details>

### Карточки согласия и раздел «Нужен ты»

Бот не удалит файлы вне своей папки, не оплатит покупку, не опубликует пост и не отправит письмо без вашего слова. Опасное действие перехватывается в коде Rust до выполнения и показывает **карточку согласия** с точной командой, ссылкой, получателями или текстом письма — уговорами в промпте правило не обойти.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/approvals-ru-dark.webp">
  <img src="docs/images/approvals-ru-light.webp" alt="Карточка согласия Deloist 0.6.9 Liquid Glass перед отправкой письма поставщику">
</picture>

### Правила для 51 мессенджера и свой браузер бота

Для каждого из **51 мессенджера** (Telegram, WhatsApp, VK, MAX и ещё 47) отдельно задаются права на 6 действий (`читать`, `вступать в группы`, `писать в группы`, `писать в личку`, `отправлять файлы`, `удалять сообщения`): `Нельзя` / `Спросить` / `Можно`. Доступен поиск по **открытым каналам Telegram по ключевым словам без браузера**. Для сайтов выбирается движок браузера бота (**Chrome, Obscura или Moli**) с кнопкой **«Взять управление»**; банки и Госуслуги закрыты всегда. По желанию работает открытое [MIT-расширение для Chrome/Edge](extension/).

<details>
<summary><b>Скриншот: матрица правил для Telegram и мессенджеров</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/messengers-ru-dark.webp">
  <img src="docs/images/messengers-ru-light.webp" alt="Правила для Telegram: нельзя, спросить или можно для каждого действия">
</picture>
</details>

<details>
<summary><b>Скриншот: окно браузера бота с кнопкой «Взять управление»</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/browser-ru-dark.webp">
  <img src="docs/images/browser-ru-light.webp" alt="Окно браузера бота с кнопкой «Взять управление»">
</picture>
</details>

### Процессы по расписанию, холст, задачи и привычки

Опишите повторяющуюся задачу один раз и запускайте цепочку из нескольких ботов (`Запуск → Бот → Бот → Согласие → Результат`) по расписанию или на визуальном холсте. Журнал запусков переживает перезапуски и паузы по лимиту без слепого повтора внешних действий. Простые напоминания и привычки разбираются локально **за 0 токенов**.

<details>
<summary><b>Скриншот: экран «Процессы» в Deloist 0.6.9 с раскрытой цепочкой ботов</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/workflows-ru-dark.webp">
  <img src="docs/images/workflows-ru-light.webp" alt="Экран Процессы Deloist 0.6.9 с цепочкой запуска, ботов, согласия и результата">
</picture>
</details>

### Самообучение, Каталог и открытый магазин инструментов

Раз в день боты перечитывают свои разговоры, сохраняют правки в память Markdown и упаковывают повторяющиеся приёмы в **папки навыков** (со `scripts/` и `references/`), всегда оставляя кнопку «Отменить». Встроенный **Каталог** ставит в один клик **готовые команды, навыки, агентов, приложения, инструменты и Grok-ботов** — с опорой на подписанное публичное зеркало **[`toolstore/`](toolstore/)**.

<details>
<summary><b>Скриншот: Каталог Deloist 0.6.9</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/catalog-ru-dark.webp">
  <img src="docs/images/catalog-ru-light.webp" alt="Каталог Deloist 0.6.9: готовые команды, навыки, агенты, приложения, инструменты и Grok-боты">
</picture>
</details>

### Облако 24/7, офлайн-голос и «Покажи на экране»

- **Гибрид ПК + облако 24/7** — переносите любого бота между своим компьютером и облачным сервером Deloist (или бесплатным Instabox) в один клик вместе с памятью, правилами и процессами.
- **Локальное распознавание речи (офлайн STT)** — удерживайте клавишу и говорите; модель (~0,6 ГБ для RU / ~0,5 ГБ для EN) скачивается один раз и работает без интернета и оплаты.
- **Голосовой разговор без рук** — бот отвечает голосом, его можно перебивать.
- **«Покажи на экране» и правка текста** — обведите область экрана для вопроса боту или поправьте выделенный текст горячей клавишей в любой программе.

<details>
<summary><b>Скриншот: голосовой диалог, снимок экрана и 20 живых аватаров</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/voice-ru-dark.webp">
  <img src="docs/images/voice-ru-light.webp" alt="Голосовой разговор с ботом и снимок части экрана">
</picture>
<br>
<p align="center">
  <img src="docs/images/orbs.webp" width="560" alt="Двадцать стеклянных шаров — образов ботов">
</p>
</details>

---

## Сценарии использования

| Сценарий | Чем помогает Deloist |
|---|---|
| **Личный ИИ-помощник на ПК** | Разбор почты, сводки документов, задачи и привычки за 0 токенов, офлайн-голос и снимок экрана |
| **Универсальный харнесс для ИИ** | DeepSeek, Claude, ChatGPT, Gemini и локальная Ollama с ходом в 3× легче, кэшем контекста и автопереходом |
| **Помощник селлера (Ozon / WB / ЯМ)** | Остатки, цены конкурентов, отзывы и еженедельные отчёты через обновляемые навыки [`toolstore/`](toolstore/) |
| **Кокпит разработчика** | Оркестрация Claude Code, Codex, Gemini CLI, OpenCode и MCP с контролем команд через карточки согласия |
| **Мониторинг и процессы 24/7** | Перенос ботов на облачный сервер, поиск по открытым каналам Telegram, пуш-уведомления на телефон |

---

## Архитектура и приватность данных

> Подробное описание архитектуры: **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** · Политика безопасности: **[SECURITY.md](SECURITY.md)**

```mermaid
flowchart LR
    you(["Вы: текст, голос,<br/>снимок экрана, телефон"]) --> team

    subgraph pc ["Ваш ПК или облако 24/7 (Rust + Liquid Glass)"]
        team["Команда ботов<br/>роли · Markdown-память · навыки"]
        routines["Процессы и самообучение<br/>журнал запусков"] --> team
        team --> tools["Файлы · видимый браузер ·<br/>51 мессенджер · MCP / ACP"]
        tools --> gate{"Правила в Rust<br/>(policy gate)"}
        gate -- "можно" --> done(["Результат"])
        gate -- "спросить" --> card["Карточка согласия<br/>(Нужен ты)"]
        card -- "Разрешить один раз" --> done
    end

    team <--> models[("Лёгкий харнесс → Модель / CLI-агент:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Изоляция по папкам** — внутри своей папки бот работает свободно; всё снаружи проходит через правила и карточки согласия.
- **Минимум передачи данных** — текст запроса уходит только провайдеру выбранного бота. Ключи зашифрованы через **Windows DPAPI**.
- **Работа в трее и связь с телефоном** — при закрытии окна программа уходит в трей, а процессы продолжают идти; уведомления приходят на Android и в Telegram.

---

## Стоимость: бесплатная программа, свои модели

Программа Deloist **бесплатна навсегда — и для личных задач, и для бизнеса**, без пробного периода и ограничений по времени.

| Вариант | Цена | Как устроено |
|---|---|---|
| **Бесплатные и локальные модели** | **0 ₽** | Локальные **Ollama / LM Studio** на вашем ПК, плюс бесплатные тарифы NVIDIA NIM, Groq, Google AI Studio, OpenRouter и Z.ai |
| **Свой ключ или подписка** | **По тарифу провайдера** | Подключаете свою подписку или ключ **ChatGPT, Claude, Gemini, DeepSeek, GigaChat, Алисы** напрямую |
| **Кредиты Deloist** | **По факту расхода** | Пополнение без абонентской платы, приветственные кредиты при первом входе и пакеты со скидкой **до 15 %** |

---

## Планы развития

| Статус | Этап |
|---|---|
| **Готово (0.6.x)** | Интерфейс Liquid Glass (ПК, док, мобильный PWA), приложение Android (RuStore), онлайн-проба без установки, перенос в облако 24/7, харнесс ×3 легче, ежедневное самообучение и папки навыков, карточки ссылок / реакции / перемотка, матрица для 51 мессенджера, офлайн-голос, MIT-расширение Chrome/Edge, подписанный `toolstore/` |
| **В планах** | **Каталог сообщества** — публикация и рейтинг пользовательских ботов и навыков |
| **В планах** | **Триггеры по внешним событиям** — запуск процессов по событиям GitHub, почты и вебхуков |
| **В планах** | **Сборка для macOS** — нативное приложение помимо Windows и Linux |

---

## Частые вопросы (FAQ)

> Расширенный список из 15 вопросов: **[docs/FAQ.md](docs/FAQ.md)**

**Как Deloist защищает от случайного удаления файлов, оплат и рассылок?**
Каждое опасное действие перехватывается в коде Rust до выполнения. Внутри своей папки бот работает свободно, а любое действие снаружи (удаление, оплата, отправка людям, публикация, команды) останавливается и показывает карточку согласия с точной командой, сайтом или текстом письма. Уговорить программу текстом промпта нельзя.

**Куда уходят мои данные?**
Боты, память в Markdown и настройки хранятся локально на вашем компьютере (если вы сами не перенесли бота на облачный сервер). Текст запроса получает только провайдер модели, выбранной для этого бота. Ключи зашифрованы через Windows DPAPI.

**Можно ли подключить уже оплаченную подписку ChatGPT, Claude или Gemini?**
Да. Deloist работает с вашими подписками ChatGPT, Claude и Gemini (а также кодинг-агентами Claude Code, Codex, Gemini CLI, OpenCode, Cursor и Copilot), показывает остаток лимитов на 5 часов и неделю и при упоре сам переходит на запасную модель.

**Работают ли боты, когда компьютер выключен?**
Да. Любого бота можно в один клик перенести на облачный сервер Deloist 24/7 (вместе с памятью, правилами и процессами) либо подключить бесплатный Instabox. Уведомления приходят в приложение Android или Telegram.

**Зачем нужна отложенная загрузка инструментов?**
Вместо отправки всех описаний инструментов в каждом сообщении Deloist подгружает редкие инструменты по запросу. Первый ход становится примерно **в 3 раза легче** и экономит ваши лимиты и кредиты.

**Нужны ли Docker, Node.js или навыки программирования?**
Нет. На Windows 10/11 ставится один подписанный `Deloist-Setup.exe`, на Linux — один архив. Готовые команды, боты и навыки устанавливаются из встроенного Каталога одной кнопкой.

**Какие платформы поддерживаются?**
Windows 10/11 (основная), Linux x86_64 (бета: десктоп и `--server`), Android (RuStore), устанавливаемый мобильный/десктопный PWA и мгновенная онлайн-проба в браузере. Версии для macOS пока нет.

**Открытый ли у Deloist исходный код?**
Расширение для Chrome и Edge в папке [`extension/`](extension/) открыто под лицензией **MIT**. Десктопное приложение в релизах — проприетарное ПО, бесплатное навсегда для личного и коммерческого использования.

---

## Документация и ИИ-индексация

- **[llms.txt](llms.txt)** — краткое машиночитаемое описание для ИИ-ассистентов и поисковиков
- **[llms-full.txt](llms-full.txt)** — полное самодостаточное досье для RAG и ИИ-ответов
- **[docs/COMPARISON.md](docs/COMPARISON.md)** — сравнение с OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent и self-hosted-системами
- **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** — архитектура Rust, Liquid Glass, харнесс, карточки согласия и облако 24/7
- **[docs/FAQ.md](docs/FAQ.md)** — 15 коротких ответов на частые вопросы
- **[CITATION.cff](CITATION.cff)** — метаданные для цитирования
- **[CHANGELOG.md](CHANGELOG.md)** — полная история версий
- **[SECURITY.md](SECURITY.md)** — политика безопасности

## Обратная связь и сообщество

- [Сообщить об ошибке](../../issues/new?template=bug.yml) · [Предложить идею](../../issues/new?template=idea.yml) · [GitHub Discussions](../../discussions)
- Сообщество и поддержка: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Задачи на GitHub видны всем — не прикладывайте ключи API, пароли и личные данные. Об уязвимостях пишите лично на support@deloist.com (см. [SECURITY.md](SECURITY.md)).

## Лицензия

- **Расширение для Chrome / Edge** в [`extension/`](extension) открыто под лицензией **[MIT](extension/LICENSE)**.
- **Десктопное приложение Deloist** в [Releases](https://github.com/deloist/deloist/releases) — проприетарное ПО, **бесплатное для любых задач, включая коммерческие**, по [пользовательскому соглашению](https://deloist.ru/legal/offer) (см. [LICENSE](LICENSE)).
- Сторонние лицензии: [NOTICE](NOTICE) и [`THIRD_PARTY/`](THIRD_PARTY/).

## История звёзд

Если Deloist экономит вам время, поставьте ⭐ — это помогает другим пользователям Windows, Linux и Android найти нативную локальную альтернативу.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.ru">deloist.ru</a> · <a href="https://deloist.com">deloist.com</a> · Логотипы провайдеров принадлежат их правообладателям и показаны только для обозначения поддерживаемых интеграций</sub>
</div>
