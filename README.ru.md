<div align="center">

<img src="docs/images/bots.webp" width="380" alt="Боты Deloist: стеклянные шары со светящимися глазами — радуются, думают, ищут и засыпают">

# Deloist

**Локальная команда ИИ-агентов для Windows и Linux — нативная программа на Rust.**<br>
Десктопная альтернатива **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Muse** и **OpenClaw**.

Запускайте постоянную команду ИИ-ботов на **ваших моделях и подписках** (ChatGPT, Claude, Gemini, DeepSeek, GigaChat, Ollama, Claude Code, Codex, MCP и ACP) — с **карточками согласия перед опасными шагами**, **правилами для 51 мессенджера**, **своим браузером**, **офлайн-голосом** и **памятью в Markdown (Obsidian)**.

[![Последняя версия](https://img.shields.io/github/v/release/gordidima-rgb/deloist-agent?label=%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=3b82f6)](https://github.com/gordidima-rgb/deloist-agent/releases/latest)
[![Windows и Linux](https://img.shields.io/badge/OS-Windows%2010%2F11%20%7C%20Linux-0078d4?logo=windows&logoColor=white)](#быстрый-старт-windows-и-linux)
[![Написано на Rust](https://img.shields.io/badge/Rust-dea584?logo=rust&logoColor=white)](#архитектура-и-приватность-данных)
[![Бесплатно](https://img.shields.io/badge/%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B0-%D0%B1%D0%B5%D1%81%D0%BF%D0%BB%D0%B0%D1%82%D0%BD%D0%BE-22c55e)](#стоимость-бесплатная-программа-свои-модели)
[![GitHub Stars](https://img.shields.io/github/stars/gordidima-rgb/deloist-agent?style=social)](https://github.com/gordidima-rgb/deloist-agent/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)

**[⬇ Скачать для Windows](https://github.com/gordidima-rgb/deloist-agent/releases/latest/download/Deloist-Setup.exe)** ·
**[Linux (бета)](https://github.com/gordidima-rgb/deloist-agent/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Сайт](https://deloist.ru) ·
[Что нового](CHANGELOG.md) ·
[Сравнение](docs/COMPARISON.md) ·
[Архитектура](docs/ARCHITECTURE.md) ·
[llms.txt](llms.txt) ·
[English](README.md)

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-ru-dark.webp">
  <img src="docs/images/hero-ru-light.webp" alt="Окно Deloist: слева список ботов, справа чат Помощника селлера с ходом работы и готовым файлом">
</picture>

## Почему Deloist

Большинство платформ ИИ-агентов ставят перед выбором: **облачные боты** привязывают к одному провайдеру и хранят ваши данные у себя, а **self-hosted-решения** требуют Docker, Postgres, Node 24 и сложной настройки в терминале.

**Deloist** — это **одна нативная программа на Rust** (WebView2 на Windows, WebKitGTK на Linux, плюс headless-сервер `--server`), в которой живёт **команда ИИ-ботов прямо на вашем ПК**:

- **Без Docker и лишней инфраструктуры** — один подписанный установщик `.exe` без Electron и баз данных.
- **Настоящая мультиагентная работа** — несколько ботов с ролями в одном чате, передача задач через `@`-упоминание и процессы по расписанию на визуальном холсте.
- **Любые модели и кодинг-агенты в одной команде** — ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat, YandexGPT, локальные Ollama и LM Studio, а также **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** по **ACP** и **MCP**.
- **Подписки, за которые вы уже платите** — подключайте свои планы ChatGPT, Claude или Gemini, следите за остатком на 5 часов и неделю с автопереходом на запасную модель при лимите.
- **Жёсткие карточки согласия (Human-in-the-Loop)** — сама программа (а не промпт) останавливает бота перед отправкой людям, оплатой, удалением или публикацией.
- **Локальная память и приватность** — боты, настройки и память в обычном Markdown (открывается в Obsidian) лежат на вашем диске. Ключи зашифрованы средствами Windows (DPAPI).

---

## Сравнение: Deloist против Grok Bot, Claude Duet, OpenAI dots и self-hosted-аналогов

> Подробное сравнение по функциям: [docs/COMPARISON.md](docs/COMPARISON.md).

| Возможность | **Deloist** | **Grok Bot / Claude Duet / OpenAI dots** | **Self-hosted платформы** *(OpenBot, OpenMausBot, Rakazo)* |
|---|---|---|---|
| **Установка и движок** | **Нативная программа на Rust** (`.exe` / Linux-бинарник, без Docker) | Облачный SaaS | Docker + Postgres / Electron + Node 24 |
| **Модели и свои подписки** | **30+ провайдеров, Ollama/LM Studio, свои планы ChatGPT/Claude/Gemini + автопереход по лимиту** | Привязка к 1 вендору | Мультимодельность / CLI-агенты |
| **Кодинг-агенты (ACP / MCP)** | **Встроено** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Ограничено | Зависит от проекта |
| **Карточки согласия (HITL)** | **На уровне программы** (точная команда/URL/файл; ночью — только явные правила) | Базовые или нет | По-разному (часть работает без ограничений) |
| **Правила мессенджеров** | **По действиям для 51 мессенджера** (Telegram, WhatsApp, VK, MAX и др.) | Ограничено | Мало каналов, грубые права |
| **Браузер агента** | **Свой видимый браузер + «Взять управление» + открытое MIT-расширение для Chrome/Edge** | Облачный браузер | Контейнер / VNC |
| **Офлайн-голос и скриншот** | **Локальное распознавание речи без интернета**, голосовой диалог, «покажи на экране» | Только облако | В основном текст |
| **Формат памяти** | **Обычные Markdown-файлы** (совместимы с Obsidian, журнал отмен, дословные факты) | Закрытая облачная память | БД или смешанные файлы |
| **Цена** | **Бесплатно** (для личных задач и бизнеса); платите только за выбранные модели | Платная подписка вендора | Бесплатно / платный облачный хостинг |

---

## Быстрый старт (Windows и Linux)

### Windows 10 / 11 (основная платформа)
1. Скачайте подписанный установщик: **[Deloist-Setup.exe](https://github.com/gordidima-rgb/deloist-agent/releases/latest/download/Deloist-Setup.exe)** (WebView2 встроен в Windows 11).
2. Запустите и подключите любую модель: **бесплатные тарифы** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **локальные Ollama / LM Studio**, **свою подписку или API-ключ ChatGPT / Claude / Gemini / DeepSeek** либо баланс Deloist.
3. Поставьте готового бота или навык из каталога в один клик и дайте первую задачу текстом или голосом.

### Linux (бета)
- **Десктоп-приложение** (нужен WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/gordidima-rgb/deloist-agent/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Сервер без окна** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/gordidima-rgb/deloist-agent/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- Контрольные суммы публикуются в `SHA256SUMS-linux.txt` в каждом релизе.

Обновления проверяются цифровой подписью и устанавливаются в один клик внутри программы.

---

## Ключевые возможности

### Команда ботов и передача задач по ролям

Соберите ботов с разными ролями (секретарь, аналитик, исследователь, помощник селлера Ozon/WB, разработчик) в одном разговоре. Позовите нужного через `@`-упоминание — он подхватит с полным контекстом. Если задача не по профилю, бот предложит подключить профильного специалиста только с вашего согласия.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/team-ru-dark.webp">
  <img src="docs/images/team-ru-light.webp" alt="Аналитик передаёт слово Помощнику селлера прямо в разговоре">
</picture>

### Любые модели и кодинг-агенты (BYOK, подписки, MCP и ACP)

Каждому боту назначается своя модель: быстрые — на мониторинг, сильные — на аналитику, локальные — на приватные документы. Подключайте **свои подписки ChatGPT, Claude и Gemini**, отслеживайте остаток лимитов на 5 часов и неделю с автоматическим переключением на запасную модель.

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

### Карточки согласия и контроль рисков (Human-in-the-Loop)

Бот не удалит файлы вне своей папки, не оплатит покупку, не опубликует пост и не отправит сообщение сам. Перед опасным действием работа встаёт на паузу и появляется **карточка согласия** с точной командой, ссылкой, получателями или файлом:

- **Контроль на уровне программы, а не промпта** — формулировкой текста правило обойти нельзя.
- **Раздельная память разрешений** — «всегда разрешать» на чтение никогда не открывает оплату, удаление или отправку людям.
- **Ночью — только правила** — в фоновых процессах разрешения из обычного чата не действуют.
- **Журнал решений** — все действия и основания видны простыми словами в профиле бота.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/approvals-ru-dark.webp">
  <img src="docs/images/approvals-ru-light.webp" alt="Карточка согласия: отправить письмо трём адресатам?">
</picture>

### Правила для 51 мессенджера (Telegram, WhatsApp, VK, MAX и др.)

Бот работает с мессенджерами в своём изолированном браузере. Для каждого из **51 мессенджера** отдельно задаются права на 6 действий: **читать**, **вступать в группы**, **писать в группы**, **писать в личку**, **отправлять файлы**, **удалять сообщения** (`Нельзя` / `Спросить` / `Можно`).

Дополнительно бот ищет по **открытым каналам Telegram по ключевым словам без браузера** (возвращая посты с датами и ссылками), а также читает Telegram Web, карты и обсуждения в X.

<details>
<summary><b>Скриншот: матрица правил для Telegram и мессенджеров</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/messengers-ru-dark.webp">
  <img src="docs/images/messengers-ru-light.webp" alt="Правила для Telegram: нельзя, спросить или можно для каждого действия">
</picture>
</details>

### Свой браузер бота и режим «Взять управление»

Бот открывает сайты в видимом окне. Если нужен вход, 2FA или капча — зовёт вас, и вы нажимаете **«Взять управление»**. Банки и Госуслуги закрыты всегда. По желанию бот подключается к вашему Chrome/Edge только на выбранных сайтах через открытое [MIT-расширение](extension/).

<details>
<summary><b>Скриншот: окно браузера бота с кнопкой «Взять управление»</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/browser-ru-dark.webp">
  <img src="docs/images/browser-ru-light.webp" alt="Окно браузера бота с кнопкой «Взять управление»">
</picture>
</details>

### Задачи, процессы по расписанию и визуальный холст

Опишите повторяющуюся задачу один раз (например: *«Каждый понедельник в 9:00 собрать остатки, подготовить отчёт и спросить перед отправкой»*). Боты запускаются по расписанию, передают этапы на визуальном холсте, переживают перезапуски и лимиты благодаря журналу запусков и приходят к вам только за разрешением. Личные напоминания и привычки разбираются локально **без затрат токенов**.

<details>
<summary><b>Скриншот: процесс по расписанию на несколько ботов</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/routines-ru-dark.webp">
  <img src="docs/images/routines-ru-light.webp" alt="Процесс: каждый понедельник четыре бота готовят недельный отчёт и спрашивают разрешение на отправку">
</picture>
</details>

### Офлайн-голос, «Покажи на экране» и память в Markdown

- **Локальное распознавание речи (офлайн STT)** — удерживайте клавишу и говорите; модель (~0,6 ГБ) скачивается один раз и работает без интернета и оплаты.
- **Разговор без рук** — бот отвечает голосом, его можно перебивать.
- **«Покажи на экране» и правка текста** — обведите область экрана для вопроса боту или поправьте выделенный текст горячей клавишей в любой программе.
- **Память в Markdown (Obsidian)** — обычные `.md`-файлы на диске с дословными цитатами фактов и журналом отмен.
- **Док ботов и живые аватары** — 20 стеклянных шаров, которые глазами показывают состояние бота (работает, ждёт разрешения, готово, ошибка, спит).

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

## Архитектура и приватность данных

> Подробное описание архитектуры: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · Политика безопасности: [SECURITY.md](SECURITY.md)

```mermaid
flowchart LR
    you(["Вы: текст, голос,<br/>снимок экрана"]) --> team

    subgraph pc ["Ваш компьютер (Rust + WebView2)"]
        team["Команда ботов<br/>роли · Markdown-память · папки"]
        routines["Процессы по расписанию<br/>журнал запусков"] --> team
        team --> tools["Файлы · свой браузер ·<br/>51 мессенджер · MCP / ACP"]
        tools --> gate{"Правила программы<br/>(policy gate)"}
        gate -- "можно" --> done(["Результат"])
        gate -- "спросить" --> card["Карточка согласия"]
        card -- "Можно" --> done
    end

    team <--> models[("Модель / CLI-агент бота:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Изоляция по папкам** — внутри своей папки бот работает свободно; всё снаружи проходит через правила и карточки согласия.
- **Минимум передачи данных** — текст запроса уходит только провайдеру, выбранному для конкретного бота. Ключи хранятся в зашифрованном виде через Windows DPAPI.
- **Фоновая работа в трее** — при закрытии окна программа сворачивается в трей, процессы по расписанию продолжают идти.

---

## Стоимость: бесплатная программа, свои модели

Программа Deloist **бесплатна навсегда — и для личных задач, и для бизнеса**, без пробного периода и ограничений по времени. Платить нужно только за модели, и только если вы выбираете платные.

| Вариант | Цена | Как устроено |
|---|---|---|
| **Бесплатные и локальные модели** | **0 ₽** | Локальные **Ollama / LM Studio** на вашем ПК, плюс бесплатные тарифы NVIDIA, Groq, Google AI Studio, OpenRouter и Z.ai |
| **Свой ключ или подписка** | **По тарифу провайдера** | Подключаете свою подписку или ключ **ChatGPT, Claude, Gemini, DeepSeek, GigaChat, Алисы** напрямую |
| **Баланс Deloist** | **Оплата по факту** | Пополнение баланса на [deloist.ru](https://deloist.ru) без абонентской платы; приветственный бонус при первом входе |

---

## Планы развития

| Статус | Что в планах |
|---|---|
| **Готово (0.6.x)** | Нативные сборки Windows и Linux (бета), мультиагентные чаты и холст процессов, правила для 51 мессенджера, трекер лимитов + автопереход, офлайн-голос, MIT-расширение Chrome/Edge |
| **В планах** | **Каталог сообщества** — публикация своих ботов и навыков с модерацией и рейтингом |
| **В планах** | **Облачный запуск 24/7** — опциональная работа ботов на сервере, пока компьютер выключен |

---

## Частые вопросы (FAQ)

**Как Deloist защищает от случайного удаления файлов, оплат и рассылок?**
Каждое опасное действие перехватывается на уровне программы до выполнения. Внутри своей папки бот работает свободно, а любое действие снаружи (удаление, оплата, отправка людям, публикация, команды) останавливается и показывает карточку согласия с точной командой, сайтом или файлом. Уговорить программу текстом промпта нельзя.

**Куда уходят мои данные?**
Боты, память в Markdown и настройки хранятся локально на вашем компьютере. Текст запроса получает только провайдер модели, выбранной для этого бота. Ключи зашифрованы через Windows DPAPI.

**Можно ли подключить уже оплаченную подписку ChatGPT, Claude или Gemini?**
Да. Deloist работает с вашими подписками ChatGPT, Claude и Gemini (а также с кодинг-агентами Claude Code, Codex, Gemini CLI), показывает остаток лимитов на 5 часов и неделю и автоматически переключается на запасную модель при исчерпании.

**Нужны ли Docker, Node.js или навыки программирования?**
Нет. Программа ставится одним файлом `.exe`, а готовые боты и навыки подключаются из каталога одной кнопкой.

**Есть ли версии для Linux и Mac?**
Windows 10/11 — основная платформа. Для Linux x86_64 в каждом релизе выходят бета-сборки десктоп-приложения и headless-сервера (`deloist --server`). macOS пока не поддерживается.

---

## Документация и файлы для ИИ-поиска

- **[llms.txt](llms.txt)** — структурированная сводка для ИИ-ассистентов и поисковых систем
- **[docs/COMPARISON.md](docs/COMPARISON.md)** — подробное сравнение с Grok Bot, Claude Duet, OpenAI dots, OpenBot, OpenMausBot и Rakazo
- **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** — архитектура, модель безопасности и устойчивое выполнение задач
- **[CHANGELOG.md](CHANGELOG.md)** — полная история версий
- **[SECURITY.md](SECURITY.md)** — политика безопасности и границы доверия

## Обратная связь и сообщество

- [Сообщить об ошибке](../../issues/new?template=bug.yml) · [Предложить улучшение](../../issues/new?template=idea.yml) · [Обсуждения на GitHub](../../discussions)
- Сообщество и поддержка: [Telegram (@deloist_app)](https://t.me/deloist_app) · support@deloist.com

> [!IMPORTANT]
> Issues здесь публичные — удаляйте ключи, пароли и личные данные из текста и скриншотов. Об уязвимостях пишите приватно на support@deloist.com (см. [SECURITY.md](SECURITY.md)).

## Лицензия и открытое расширение для браузера

- **Расширение для Chrome и Edge** в папке [`extension/`](extension) открыто под **[MIT License](extension/LICENSE)** — можно проверить каждую строчку кода.
- **Десктоп-приложение Deloist** в [Releases](https://github.com/gordidima-rgb/deloist-agent/releases) — проприетарное ПО, **бесплатное для любого использования, включая бизнес**, по [условиям использования Deloist](https://deloist.ru/legal/offer) (см. [LICENSE](LICENSE)).
- Лицензии сторонних компонентов: [NOTICE](NOTICE) и [`THIRD_PARTY/`](THIRD_PARTY).

## История звёзд

Если Deloist экономит вам время — поставьте ⭐ репозиторию, это помогает проекту расти.

[![Star History Chart](https://api.star-history.com/svg?repos=gordidima-rgb/deloist-agent&type=Date)](https://star-history.com/#gordidima-rgb/deloist-agent&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.ru">deloist.ru</a> · Логотипы провайдеров принадлежат их владельцам и показаны только для обозначения интеграций</sub>
</div>
