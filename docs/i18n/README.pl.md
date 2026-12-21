<div align="center">

<img src="../images/bots.webp" width="380" alt="Boty AI Deloist: szklane kule ze świecącymi oczami, które się uśmiechają, myślą, szukają i śpią">

# Deloist

**Zespół agentów AI działający local-first i uniwersalny harness dla agentów AI — zbudowany w Rust z interfejsem Liquid Glass.**<br>
Natywne aplikacje dla **Windows 10/11, Linux (beta), Android i Chmury 24/7** — alternatywa dla **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork** i **Muse**.

Uruchamiaj trwały zespół agentów AI na **własnych modelach i subskrypcjach** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP i ACP) — z **3× lżejszym pierwszym krokiem**, **kartami zatwierdzeń wymuszanymi przez aplikację**, **51 regułami dla komunikatorów**, **dedykowaną kontrolą przeglądarki**, **codziennym samouczeniem**, **głosem offline** i **pamięcią Markdown zgodną z Obsidian**.

[![Najnowsze wydanie](https://img.shields.io/github/v/release/deloist/deloist?label=release&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Pobrania](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![Platformy](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#szybki-start-windows-linux-android-i-web)
[![Zbudowano w Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust&logoColor=white)](#architektura-i-prywatność-danych)
[![Darmowa aplikacja](https://img.shields.io/badge/app-free%20(personal%20%26%20business)-22c55e)](#cennik-darmowa-aplikacja-własne-modele)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Pobierz dla Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Wypróbuj online (bez instalacji)](https://my.deloist.com/cloud)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Strona WWW](https://deloist.com) ·
[Tool Store](../../toolstore/) ·
[Lista zmian](../../CHANGELOG.en.md) ·
[Porównanie](../COMPARISON.md) ·
[Architektura](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Dlaczego Deloist](#dlaczego-deloist) · [Porównanie](#porównanie) · [Szybki start](#szybki-start-windows-linux-android-i-web) · [Możliwości](#kluczowe-możliwości) · [Zastosowania](#przykłady-zastosowań) · [Architektura](#architektura-i-prywatność-danych) · [Cennik](#cennik-darmowa-aplikacja-własne-modele) · [Plan rozwoju](#plan-rozwoju) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Aplikacja desktopowa Deloist 0.6.9 Liquid Glass: panel boczny zespołu wielu agentów, rozwinięty dziennik pracy, odpowiedź Markdown z reakcjami emoji i przejrzyste pole wpisywania">
</picture>

## Dlaczego Deloist

Większość narzędzi dla agentów AI zmusza do złego kompromisu: **zamknięte boty chmurowe** uzależniają Cię od jednego dostawcy i trzymają Twoje dane na jego serwerach, natomiast **platformy self-hosted** wymagają Dockera, Postgresa, Node 24 i kruchych konfiguracji w terminalu.

**Deloist** to **jedna natywna aplikacja w Rust** z nowoczesnym interfejsem **Liquid Glass UI** (WebView2 na Windows, WebKitGTK na Linuksie, tryb headless `--server`, mobilna aplikacja PWA oraz aplikacja na Androida), która uruchamia **trwały zespół wielu agentów na Twoim komputerze — lub 24/7 w chmurze**:

- **Zero narzutu infrastrukturalnego** — zainstaluj jeden podpisany plik `.exe` (bez Dockera, bez ciężkiego Electrona, bez Postgresa) albo otwórz natychmiastową wersję próbną w przeglądarce bez żadnej instalacji.
- **Uniwersalny harness agentów AI (3× lżejszy pierwszy krok)** — leniwe ładowanie narzędzi (lazy tool loading) pobiera rzadkie narzędzia dopiero na żądanie zamiast rozdymać każdy prompt, a statystyki pamięci podręcznej promptów na żywo sprawiają, że długie sesje są szybkie i tanie.
- **Dowolny model i agent programistyczny w jednym zespole** — łącz ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio oraz **Claude Code, Codex, Gemini CLI, Cursor, OpenCode** przez **MCP** i **ACP**, z bieżącym śledzeniem limitów 5-godzinnych i tygodniowych oraz automatycznym przełączaniem awaryjnym.
- **Bezpieczeństwo human-in-the-loop wymuszane przez aplikację** — środowisko uruchomieniowe Rust (nigdy sam prompt) zatrzymuje usuwanie plików, płatności, wiadomości wychodzące i polecenia powłoki za **kartami zatwierdzeń** z dokładnym podglądem surowych danych.
- **Hybryda PC + Cloud Runner 24/7** — trzymaj prywatne pliki i rozpoznawanie mowy offline lokalnie albo jednym kliknięciem przenieś dowolnego bota na serwer w chmurze 24/7, gdy komputer jest wyłączony.
- **Codzienne samouczenie i pamięć gotowa dla Obsidian** — boty codziennie analizują rozmowy, aktualizują zwykłą pamięć `.md` i zapisują wielokrotnego użytku foldery umiejętności (ze skryptami i dokumentacją referencyjną), a każdą zmianę można **cofnąć** jednym kliknięciem.

---

## Porównanie

> Pełne zestawienie funkcja po funkcji: **[docs/COMPARISON.md](../COMPARISON.md)**

| Możliwość | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw i platformy self-hosted** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Instalacja i środowisko** | **Natywny Rust + Liquid Glass** (`.exe`, Linux beta, Android, PWA; bez Dockera) | SaaS w chmurze | Docker + Postgres / Electron + Node 24 |
| **24/7 i wersja online** | **Natychmiastowy test w przeglądarce + 1-klik 24/7 Cloud Runner** | SaaS w chmurze | Własny VPS / kontener |
| **Modele i własne plany** | **30+ dostawców, Ollama/LM Studio, własne plany ChatGPT/Claude/Gemini + failover** | Przywiązanie do 1 dostawcy | Wiele modeli / agenci CLI |
| **Wydajność harnessu** | **Leniwe ładowanie narzędzi (3× lżejszy pierwszy krok)** + statystyki cache hit | Zarządzane przez dostawcę | Często wysyła pełne schematy w każdej turze |
| **Agenci programistyczni (ACP / MCP)** | **Wbudowane** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Ograniczone / tylko jeden dostawca | Zależnie od projektu |
| **Karty zatwierdzeń (HITL)** | **Bramka wymuszana przez Rust** (dokładne polecenie/URL/e-mail; rutyny nocne tylko wg reguł) | Podstawowe lub brak | Różnie (często bez ograniczeń w kontenerze) |
| **Zabezpieczenia komunikatorów** | **51 komunikatorów × 6 reguł na akcję** (`Nigdy / Pytaj / Zezwól`) | Ograniczone | Niewiele kanałów, zgrubne uprawnienia |
| **Dedykowana przeglądarka** | **Widoczny Chrome/Obscura/Moli + Przejmij kontrolę + rozszerzenie MIT** | Przeglądarka chmurowa | Przeglądarka w kontenerze / VNC |
| **Głos offline i wycinek ekranu** | **Lokalne STT offline**, TTS bez użycia rąk + przerywanie, wycinek ekranu | Tylko w chmurze | Głównie sam tekst |
| **Pamięć i uczenie się** | **Zwykły Markdown (Obsidian) + codzienne samouczenie i foldery umiejętności** | Niejawna pamięć w chmurze | Baza danych lub mieszane pliki |
| **Cena** | **Darmowa aplikacja** (prywatnie i biznesowo) + własne modele lub **Credits** pay-as-you-go | Płatne subskrypcje dostawców | Darmowe OSS / płatny hosting |

---

## Szybki start (Windows, Linux, Android i Web)

### Windows 10 / 11 (zalecane)
1. Pobierz podpisany instalator: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 jest wbudowane w Windows 11).
2. Podłącz dowolny model: **darmowe plany** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **lokalne Ollama / LM Studio**, **własną subskrypcję lub klucz API ChatGPT / Claude / Gemini** albo przedpłacone **Deloist Credits**.
3. Zainstaluj gotowy zespół, bota lub umiejętność z **Katalogu** jednym kliknięciem i zleć pierwsze zadanie tekstem lub głosem.

### Wypróbuj online (bez instalacji)
- Uruchom przestrzeń roboczą Liquid Glass bezpośrednio w przeglądarce: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (wersja rosyjska: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (beta) i Android
- **Linux Desktop** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Linux Headless Server** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Sumy kontrolne:** publikowane w pliku `SHA256SUMS-linux.txt` przy każdym wydaniu.
- **Android i PWA:** zainstaluj aplikację Android z RuStore lub zainstaluj Deloist jako PWA na iPhonie, Androidzie i komputerze, aby otrzymywać powiadomienia push na żywo.

Aktualizacje są podpisane cyfrowo i instalowane jednym kliknięciem wewnątrz aplikacji.

---

## Kluczowe możliwości

### Interfejs Liquid Glass wszędzie (Desktop, Dok botów i Mobile)

Cała aplikacja korzysta z jednego, spójnego interfejsu **Liquid Glass** zbudowanego w React 19 i Tailwind v4 — **widoku prostego** do spokojnej codziennej pracy, **widoku pełnego** dla zaawansowanych użytkowników, motywów ciemnego i jasnego, interfejsu po angielsku i rosyjsku, bocznego **doku botów na pulpicie** z 20 żywymi awatarami w formie szklanych kul oraz instalowalnej **mobilnej aplikacji PWA / Android**, która powiadamia Cię, gdy bot potrzebuje zatwierdzenia lub zakończy zadanie.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Widok mobilnej aplikacji PWA Deloist 0.6.9 Liquid Glass obok pływającego doku botów na pulpicie ze znacznikiem oczekującego zatwierdzenia">
</picture>

### Zespół wielu agentów, bogaty czat i przestrzenie robocze Markdown

Łącz wyspecjalizowane boty (Sprzedaż, Redaktor, Badacz, Asystent, Programista) w zespoły ze wspólną pamięcią i przekazywaniem zadań przez wzmianki `@`. Od wersji **0.6.9** czaty oferują **karty podglądu linków**, **okładki YouTube**, **odtwarzanie wideo w wątku**, **reakcje emoji** (`👍`/`👎` wpływają na kolejną turę), **przewijanie rozmowy wstecz** (zachowuje pliki i pamięć), **edytowalne wiadomości w kolejce** (Strzałka w górę przywraca ostatnią do pola wpisywania) oraz jednowierszową notatkę o intencji przed zadaniami wieloetapowymi.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Przekazanie zadania między agentami: Analityk przekazuje zadanie asystentowi Store w jednym wątku">
</picture>

<details>
<summary><b>Podgląd: wbudowana przeglądarka plików Markdown i przestrzeń robocza gotowa dla Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Podgląd pliku Markdown w Deloist 0.6.9 z przełącznikiem Podgląd/Źródło, Kopiuj, Otwórz w VS Code i Pobierz">
</picture>
</details>

### Uniwersalny harness agentów AI (30+ modeli, subskrypcje, MCP i ACP)

Przypisz każdemu botowi inny model — szybkie modele do monitorowania, czołowe modele do rozumowania, modele lokalne do prywatnych plików. Leniwe ładowanie narzędzi zmniejsza narzut pierwszego kroku o **~3×**, otwierając rzadkie narzędzia dopiero na żądanie, a liczniki limitów na żywo śledzą **limity 5-godzinne i tygodniowe** planów ChatGPT, Claude i Gemini z automatycznym przełączeniem na model zapasowy.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Wielomodelowa sieć agentów obsługująca OpenAI, Anthropic, Google, DeepSeek, Ollama oraz agentów programistycznych">
</picture>

| Kategoria | Obsługiwani dostawcy i agenci |
|---|---|
| **Chmurowe LLM** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **Szybkie API i routery** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Wnioskowanie lokalne** | Ollama, LM Studio, dowolny punkt końcowy zgodny z OpenAI |
| **Agenci programistyczni (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Protokoły narzędzi** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Podgląd: monitor limitów subskrypcji na żywo i automatyczny fallback</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Śledzenie na żywo 5-godzinnych i tygodniowych limitów dla subskrypcji ChatGPT, Claude i Gemini">
</picture>
</details>

### Karty zatwierdzeń wymuszane przez aplikację (Skrzynka „Wymaga Ciebie”)

Bot nigdy po cichu nie usuwa plików poza swoją przestrzenią roboczą, nie wydaje pieniędzy, nie publikuje wpisów ani nie wysyła e-maili. Ryzykowne wywołania narzędzi zatrzymują się w kodzie Rust i wyświetlają **kartę zatwierdzenia** z dokładnym surowym poleceniem, adresem URL, odbiorcami lub treścią wiadomości — prompt injection nie może obejść tej bramki. Oczekujące karty trafiają do skrzynki **Wymaga Ciebie** i przetrwają restart aplikacji.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Karta zatwierdzenia Deloist 0.6.9 Liquid Glass z prośbą o wysłanie e-maila, wskaźnikiem Wysokie ryzyko oraz przyciskami Odrzuć i Zezwól raz">
</picture>

### Reguły dla 51 komunikatorów i dedykowana przeglądarka bota

Boty współpracują z **51 komunikatorami** (Telegram, WhatsApp, VK, MAX i 47 innych) w ramach 6 niezależnych uprawnień (`czytanie`, `dołączanie do grup`, `pisanie w grupach`, `wiadomości prywatne`, `wysyłanie plików`, `usuwanie wiadomości`) ustawianych na `Nigdy`, `Pytaj` lub `Zezwól`. Przeszukuj **publiczne kanały Telegrama po słowach kluczowych bez przeglądarki**. Dla stron internetowych wybierz **Chrome, Obscura lub Moli** jako widoczną przeglądarkę bota z przyciskiem **Przejmij kontrolę** — domeny bankowe i rządowe są domyślnie twardo zablokowane. Opcjonalne otwarte [rozszerzenie MIT dla Chrome/Edge](../../extension/) daje kontrolowany dostęp do Twojej własnej przeglądarki.

<details>
<summary><b>Podgląd: macierz reguł dla komunikatorów</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Reguły bezpieczeństwa dla poszczególnych akcji w Telegramie i 51 komunikatorach">
</picture>
</details>

<details>
<summary><b>Podgląd: dedykowana przeglądarka bota z przyciskiem Przejmij kontrolę</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Okno przeglądarki bota z aktywnym przyciskiem Przejmij kontrolę">
</picture>
</details>

### Trwałe przepływy pracy, wizualna kanwa, zadania i nawyki

Opisz powtarzalne zadania raz i uruchamiaj wielobotowe łańcuchy (`Wyzwalacz → Bot → Bot → Zatwierdzenie → Wynik`) według harmonogramu lub na wizualnej kanwie. Trwałe dzienniki wykonań przetrwają restarty oraz pauzy wynikające z limitów zapytań bez ślepego powtarzania skutków ubocznych na zewnątrz. Wbudowane **Zadania, Przypomnienia i Nawyki** rozpoznają proste przypomnienia lokalnie przy **zerowym koszcie tokenów**.

<details>
<summary><b>Podgląd: ekran Przepływy pracy (Workflows) w Deloist 0.6.9 i rozwijany łańcuch botów</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Ekran Workflows w Deloist 0.6.9 pokazujący zaplanowany łańcuch wielu botów z wyzwalaczem, botami, zatwierdzeniem i wynikiem">
</picture>
</details>

### Codzienne samouczenie, Katalog i otwarty Tool Store

Raz dziennie boty przeglądają swoje rozmowy, zamieniają poprawki w zwykłą pamięć Markdown i pakują powtarzalne procesy w **foldery umiejętności** (ze skryptami `scripts/` i plikami `references/`), zawsze pokazując dyskretną linię `Nauczono dziś` z przyciskiem **Cofnij** jednym kliknięciem. Instaluj gotowe **zespoły, umiejętności, agentów, aplikacje, narzędzia i boty Grok** z wbudowanego Katalogu — wspieranego przez stale aktualizowany, kryptograficznie podpisany publiczny **[`toolstore/`](../../toolstore/)**.

<details>
<summary><b>Podgląd: Katalog Deloist 0.6.9 (Gotowe zespoły, Umiejętności, Agenci, Aplikacje, Narzędzia i boty Grok)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Katalog Deloist 0.6.9 z kartami Gotowe zespoły, Umiejętności, Agenci, Aplikacje, Narzędzia i boty Grok">
</picture>
</details>

### Hybrydowy Cloud Runner 24/7, głos offline i wycinek ekranu

- **Hybryda PC + Cloud Runner 24/7** — jednym kliknięciem przenoś dowolnego bota między swoim komputerem a serwerem chmurowym Deloist (lub darmowym runnerem Instabox); instrukcje, reguły, pamięć i rutyny przenoszą się razem z nim, a funkcje dostępne wyłącznie na PC są wyraźnie oznaczone.
- **Lokalne rozpoznawanie mowy offline (STT)** — przytrzymaj skrót klawiszowy, aby dyktować; rozpoznawanie mowy działa lokalnie (~0,5 GB EN / ~0,6 GB RU jednorazowe pobranie, zero internetu, zero opłat API).
- **Rozmowa głosowa bez użycia rąk** — boty odpowiadają na głos i obsługują przerywanie w trakcie wypowiedzi (barge-in).
- **Wycinek ekranu i poprawa tekstu** — zaznacz dowolny obszar ekranu, aby zapytać o niego bota, albo popraw zaznaczony tekst skrótem klawiszowym w dowolnej aplikacji Windows.

<details>
<summary><b>Podgląd: rozmowa głosowa, wycinek ekranu i 20 żywych awatarów szklanych kul</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Rozmowa głosowa offline i wycinek ekranu z botem Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Dwadzieścia animowanych awatarów szklanych kul pokazujących stany botów na żywo">
</p>
</details>

---

## Przykłady zastosowań

| Zastosowanie | Jak pomaga Deloist |
|---|---|
| **Osobisty asystent AI w Windows** | Sortowanie poczty, streszczanie dokumentów, śledzenie zadań/nawyków przy zerowym zużyciu tokenów, sterowanie głosem offline i wycinkiem ekranu |
| **Uniwersalny harness agentów AI** | Uruchamianie DeepSeek, Claude, ChatGPT, Gemini lub lokalnej Ollamy z 3× lżejszym pierwszym krokiem, statystykami cache hit i przełączaniem awaryjnym limitów |
| **Kokpit wielu agentów dla programistów** | Orkiestracja Claude Code, Codex, Gemini CLI, OpenCode i narzędzi MCP we wspólnych przestrzeniach roboczych z zatwierdzaniem surowych poleceń |
| **Zespół dla sprzedawców e-commerce i marketplace** | Monitorowanie stanów magazynowych, cen konkurencji, opinii i tygodniowych raportów sprzedaży dzięki dedykowanym umiejętnościom [`toolstore/`](../../toolstore/) |
| **Zautomatyzowany research i monitoring 24/7** | Przenoszenie botów na cloud runner, uruchamianie zaplanowanych wielobotowych przepływów pracy, przeszukiwanie publicznych kanałów Telegrama i powiadomienia push na telefon |

---

## Architektura i prywatność danych

> Szczegółowy przegląd techniczny: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Polityka bezpieczeństwa: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Ty: tekst, głos,<br/>wycinek ekranu, telefon"]) --> team

    subgraph pc ["Twój PC lub Chmura 24/7 (Rust + Liquid Glass)"]
        team["Zespół botów<br/>role · pamięć Markdown · foldery umiejętności"]
        routines["Przepływy i codzienne samouczenie<br/>trwały dziennik wykonań"] --> team
        team --> tools["Pliki · widoczna przeglądarka ·<br/>51 komunikatorów · MCP / ACP"]
        tools --> gate{"Bramka polityk<br/>wymuszana przez Rust"}
        gate -- "dozwolone" --> done(["Wynik"])
        gate -- "pytaj" --> card["Karta zatwierdzenia<br/>(Wymaga Ciebie)"]
        card -- "Zezwól raz" --> done
    end

    team <--> models[("Leniwy harness → Model / agent CLI:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Izolacja przestrzeni roboczej** — każdy bot działa swobodnie wyłącznie w swoim własnym folderze; zapisy na zewnątrz, polecenia powłoki i akcje wychodzące przechodzą przez reguły polityk i karty zatwierdzeń.
- **Minimalny wyciek danych na zewnątrz** — treść zapytania trafia wyłącznie do dostawcy wybranego dla danego bota. Klucze API są szyfrowane lokalnie za pomocą **Windows DPAPI**.
- **Praca w zasobniku + synchronizacja mobilna** — zamknięcie okna minimalizuje Deloist do zasobnika systemowego, podczas gdy przepływy nadal działają; sparowane urządzenia pozostają zsynchronizowane dzięki powiadomieniom push.

---

## Cennik: darmowa aplikacja, własne modele

Aplikacja Deloist jest **darmowa na zawsze zarówno do użytku prywatnego, jak i komercyjnego** — bez limitu czasu wersji próbnej i bez płatnych blokad lokalnych funkcji.

| Tryb | Koszt | Szczegóły |
|---|---|---|
| **Darmowe i lokalne modele** | **$0** | Lokalne **Ollama / LM Studio** na Twoim PC oraz darmowe plany NVIDIA NIM, Groq, Google AI Studio, OpenRouter i Z.ai |
| **Własny klucz lub subskrypcja** | **Stawka dostawcy** | Podłącz bezpośrednio swoją istniejącą subskrypcję lub klucz API **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** |
| **Deloist Credits** | **Pay-as-you-go** | Opcjonalne saldo przedpłacone bez opłaty miesięcznej, kredyty powitalne po zalogowaniu oraz pakiety ze zniżką do **15%** |

---

## Plan rozwoju

| Status | Kamień milowy |
|---|---|
| **Wydano (0.6.x)** | Interfejs Liquid Glass (desktop, dok, mobilna PWA), aplikacja Android (RuStore), natychmiastowa próba online, 1-klik 24/7 Cloud Runner, 3× lżejsze leniwe ładowanie narzędzi, codzienne samouczenie i foldery umiejętności, karty linków, reakcje emoji i przewijanie rozmów, macierz reguł 51 komunikatorów, głos offline, rozszerzenie MIT dla Chrome/Edge, podpisany publiczny Tool Store |
| **Planowane** | **Publikowanie i oceny w katalogu społeczności** — udostępnianie i ocenianie własnych botów oraz umiejętności |
| **Planowane** | **Zewnętrzne wyzwalacze zdarzeń** — uruchamianie przepływów ze zdarzeń GitHub, e-maili i webhooków |
| **Planowane** | **Wersja dla macOS** — natywne wsparcie desktopowe poza Windows i Linuxem |

---

## FAQ

> Rozszerzone FAQ z 15 pytaniami: **[docs/FAQ.md](../FAQ.md)**

**Jak Deloist powstrzymuje autonomiczne agenty przed usuwaniem plików, wydawaniem pieniędzy lub pisaniem do kontaktów?**
Każde ryzykowne wywołanie narzędzia jest przechwytywane w kodzie Rust przed wykonaniem. Wewnątrz własnego folderu bot pracuje swobodnie; usuwanie plików poza nim, płatności, wiadomości wychodzące, publikacje oraz polecenia powłoki zatrzymują się za kartą zatwierdzenia pokazującą dokładne polecenie, adres URL lub treść e-maila. Żadne sformułowanie w prompcie nie ominie tej bramki.

**Gdzie przechowywane są moje dane?**
Wszystkie boty, pamięć Markdown, przestrzenie robocze i ustawienia pozostają lokalnie na Twoim komputerze, chyba że sam zdecydujesz się przenieść bota na serwer w chmurze. Twój komputer opuszcza wyłącznie prompt wysyłany do wybranego dostawcy danego bota. Klucze API są szyfrowane przez Windows DPAPI.

**Czy mogę korzystać z mojej obecnej subskrypcji ChatGPT, Claude lub Gemini?**
Tak. Deloist łączy się z istniejącymi planami ChatGPT, Claude i Gemini (a także Claude Code, Codex, Gemini CLI, OpenCode, Cursor i Copilot), wyświetla na żywo limity 5-godzinne i tygodniowe oraz automatycznie przełącza się na model zapasowy po osiągnięciu limitu.

**Czy mogę uruchamiać boty, gdy mój komputer jest wyłączony?**
Tak. Przenieś dowolnego bota na serwer chmurowy Deloist 24/7 jednym kliknięciem (instrukcje, reguły, pamięć i rutyny przenoszą się automatycznie) albo podłącz darmową opcję Instabox. Powiadomienia o zatwierdzeniach i ukończeniu zadań docierają na telefon przez Androida lub Telegrama.

**Jak leniwe ładowanie narzędzi zmniejsza zużycie tokenów?**
Zamiast wysyłać wszystkie definicje narzędzi przy każdej wiadomości, Deloist ładuje rzadkie narzędzia (przepływy pracy, telefon, nawyki, cele, multimedia, narzędzia deweloperskie przeglądarki) dopiero na żądanie. Dzięki temu pierwsza tura bota jest około **3× lżejsza**, co oszczędza Twój limit lub kredyty.

**Czy potrzebuję Dockera, Node.js lub umiejętności programowania?**
Nie. Użytkownicy Windows 10/11 instalują jeden podpisany plik `Deloist-Setup.exe`; użytkownicy Linuksa rozpakowują jedno archiwum. Gotowe zespoły, boty i umiejętności instalują się z wbudowanego Katalogu jednym kliknięciem.

**Jakie platformy są obsługiwane?**
Windows 10/11 (główna), Linux x86_64 (wersja beta na pulpit i headless `--server`), Android (RuStore), instalowalna aplikacja PWA na urządzenia mobilne i komputery oraz natychmiastowa wersja próbna w przeglądarce. macOS nie jest jeszcze obsługiwany.

**Czy Deloist ma otwarty kod źródłowy?**
Rozszerzenie przeglądarki dla Chrome/Edge w [`extension/`](../../extension/) jest oprogramowaniem open source na **licencji MIT**. Aplikacja desktopowa w Releases jest oprogramowaniem własnościowym, darmowym na zawsze zarówno do użytku osobistego, jak i komercyjnego.

---

## Dokumentacja i crawlerzy AI

- **[llms.txt](../../llms.txt)** — zwięzły opis czytelny maszynowo dla asystentów AI i wyszukiwarek
- **[llms-full.txt](../../llms-full.txt)** — kompletne, samodzielne dossier dla systemów RAG i silników odpowiedzi AI
- **[docs/COMPARISON.md](../COMPARISON.md)** — szczegółowe porównanie z OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent i narzędziami self-hosted
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — architektura Rust, Liquid Glass UI, leniwe ładowanie narzędzi, bramka polityk i Cloud Runner 24/7
- **[docs/FAQ.md](../FAQ.md)** — 15 zwięzłych, bezpośrednich odpowiedzi
- **[CITATION.cff](../../CITATION.cff)** — ustrukturyzowane metadane do cytowania
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — pełna historia wydań
- **[SECURITY.md](../../SECURITY.md)** — zgłaszanie podatności i granice zaufania

## Opinie i społeczność

- [Zgłoś błąd](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Zaproponuj funkcję](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- Społeczność i wsparcie: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Zgłoszenia Issues są publiczne — przed wysłaniem usuń klucze API, hasła i dane osobowe. Podatności bezpieczeństwa zgłaszaj prywatnie na adres support@deloist.com (zobacz [SECURITY.md](../../SECURITY.md)).

## Licencja i rozszerzenie przeglądarki open source

- **Rozszerzenie przeglądarki Chrome / Edge** w [`extension/`](../../extension/) jest **oprogramowaniem open source na [licencji MIT](../../extension/LICENSE)**.
- **Aplikacja desktopowa Deloist** w [Releases](https://github.com/deloist/deloist/releases) jest oprogramowaniem własnościowym, **darmowym do każdego zastosowania, w tym komercyjnego i biznesowego**, na podstawie [warunków korzystania z Deloist](https://deloist.com/terms) (zobacz [LICENSE](../../LICENSE)).
- Informacje o komponentach podmiotów trzecich: [NOTICE](../../NOTICE) i [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Historia gwiazdek

Jeśli Deloist oszczędza Twój czas, rozważ przyznanie ⭐ — pomoże to większej liczbie użytkowników Windows, Linuksa i Androida odkryć natywną alternatywę działającą local-first.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Logotypy dostawców należą do ich odpowiednich właścicieli i są wyświetlane wyłącznie w celu wskazania obsługiwanych integracji</sub>
</div>
