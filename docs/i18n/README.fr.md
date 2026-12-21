<div align="center">

<img src="../images/bots.webp" width="380" alt="Bots IA de Deloist : orbes de verre aux yeux lumineux qui sourient, réfléchissent, cherchent et dorment">

# Deloist

**Équipe d'agents IA local-first & harnais universel d'agents IA — conçu en Rust avec interface Liquid Glass.**<br>
Applications natives pour **Windows 10/11, Linux (bêta), Android & Cloud 24/7** — l'alternative à **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork** et **Muse**.

Exécutez une équipe persistante d'agents IA sur **vos propres modèles et abonnements** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP & ACP) — avec **des premiers tours 3× plus légers**, **des cartes d'approbation imposées par l'application**, **des règles pour 51 messageries**, **un contrôle de navigateur dédié**, **un auto-apprentissage quotidien**, **une voix hors ligne** et **une mémoire Markdown compatible Obsidian**.

[![Dernière version](https://img.shields.io/github/v/release/deloist/deloist?label=version&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Téléchargements](https://img.shields.io/github/downloads/deloist/deloist/total?label=t%C3%A9l%C3%A9chargements&color=f97316)](https://github.com/deloist/deloist/releases)
[![Plateformes](https://img.shields.io/badge/OS-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#démarrage-rapide--windows-linux-android-et-web)
[![Conçu en Rust](https://img.shields.io/badge/con%C3%A7u%20en-Rust-dea584?logo=rust&logoColor=white)](#architecture-et-confidentialité-des-données)
[![App gratuite](https://img.shields.io/badge/app-gratuite%20(perso%20%26%20pro)-22c55e)](#tarifs--application-gratuite-apportez-vos-propres-modèles)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Télécharger pour Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Essayer en ligne (Sans installation)](https://my.deloist.com/cloud)** ·
**[Linux (bêta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Site web](https://deloist.com) ·
[Boutique d'outils](../../toolstore/) ·
[Journal des modifications](../../CHANGELOG.en.md) ·
[Comparatif](../COMPARISON.md) ·
[Architecture](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Pourquoi Deloist](#pourquoi-deloist) · [Comparatif](#comparatif) · [Démarrage rapide](#démarrage-rapide--windows-linux-android-et-web) · [Fonctionnalités](#fonctionnalités-clés) · [Cas d'usage](#cas-dusage) · [Architecture](#architecture-et-confidentialité-des-données) · [Tarifs](#tarifs--application-gratuite-apportez-vos-propres-modèles) · [Feuille de route](#feuille-de-route) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Application de bureau Deloist 0.6.9 Liquid Glass : barre latérale d'équipe multi-agents, journal d'activité développé, réponse Markdown avec réactions emoji et zone de saisie épurée">
</picture>

## Pourquoi Deloist

La plupart des outils d'agents IA imposent un mauvais compromis : les **bots cloud fermés** vous enferment chez un seul fournisseur et conservent vos données sur ses serveurs, tandis que les **plateformes auto-hébergées** exigent Docker, Postgres, Node 24 et des configurations en ligne de commande fragiles.

**Deloist** est une **application native unique en Rust** dotée d'une interface moderne **Liquid Glass** (WebView2 sous Windows, WebKitGTK sous Linux, mode `--server` sans interface, PWA mobile et application Android) qui exécute une **équipe multi-agents persistante sur votre PC — ou 24/7 dans le cloud** :

- **Zéro infrastructure à gérer** — installez un seul `.exe` signé (pas de Docker, pas de lourdeur Electron, pas de Postgres) ou lancez l'essai instantané dans votre navigateur sans rien installer.
- **Harnais universel d'agents IA (premier tour 3× plus léger)** — le chargement paresseux des outils (*lazy tool loading*) récupère les outils rares à la demande au lieu d'alourdir chaque prompt, et les statistiques en direct du cache de prompt maintiennent les longues exécutions rapides et abordables.
- **N'importe quel modèle et agent de code dans une seule équipe** — associez ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio, ainsi que **Claude Code, Codex, Gemini CLI, Cursor et OpenCode** via **MCP** et **ACP**, avec suivi en direct des quotas sur 5 heures/semaine et basculement automatique.
- **Sécurité *human-in-the-loop* imposée par l'application** — le runtime Rust (jamais le prompt) met en pause les suppressions, paiements, messages sortants et commandes shell derrière des **Cartes d'approbation** affichant l'aperçu brut exact.
- **PC hybride + Cloud Runner 24/7** — gardez vos fichiers privés et la voix hors ligne en local, ou transférez n'importe quel bot sur un serveur cloud 24/7 en un clic lorsque votre ordinateur est éteint.
- **Auto-apprentissage quotidien & mémoire compatible Obsidian** — les bots relisent les conversations du jour pour mettre à jour une mémoire `.md` simple et enregistrer des dossiers de compétences réutilisables (avec scripts et références), chacun doté d'un bouton **Annuler** en un clic.

---

## Comparatif

> Comparaison complète fonctionnalité par fonctionnalité : **[docs/COMPARISON.md](../COMPARISON.md)**

| Capacité | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw & Plateformes auto-hébergées** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Installation & runtime** | **Rust natif + Liquid Glass** (`.exe`, Linux bêta, Android, PWA ; sans Docker) | SaaS cloud | Docker + Postgres / Electron + Node 24 |
| **24/7 & essai en ligne** | **Essai web instantané + Cloud Runner 24/7 en 1 clic** | SaaS cloud | VPS / conteneur autogéré |
| **Modèles & forfaits BYO** | **30+ fournisseurs, Ollama/LM Studio, forfaits ChatGPT/Claude/Gemini perso + failover** | Verrouillé sur 1 fournisseur | Multi-modèle / agents CLI |
| **Efficacité du harnais** | **Chargement paresseux des outils (1er tour 3× plus léger)** + stats de cache | Géré par le fournisseur | Envoie souvent tous les schémas à chaque tour |
| **Agents de code (ACP / MCP)** | **Intégrés** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Limité / fournisseur unique | Variable selon le projet |
| **Cartes d'approbation (HITL)** | **Garde-fou imposé par Rust** (commande/URL/e-mail exact ; routines nocturnes par règles uniquement) | Basique ou absent | Variable (souvent sans restriction en conteneur) |
| **Garde-fous messageries** | **51 messageries × 6 règles par action** (`Jamais / Demander / Autoriser`) | Limité | Peu de canaux, permissions grossières |
| **Navigateur dédié** | **Chrome/Obscura/Moli visible + Prendre le contrôle + extension MIT** | Navigateur cloud | Navigateur conteneur / VNC |
| **Voix hors ligne & capture** | **STT local hors ligne**, TTS mains libres avec interruption, capture d'écran | Cloud uniquement | Principalement texte seul |
| **Mémoire & apprentissage** | **Markdown brut (Obsidian) + auto-apprentissage quotidien & dossiers de compétences** | Mémoire cloud opaque | Base de données ou fichiers mixtes |
| **Tarif** | **App gratuite** (perso & pro) + BYOM ou **Credits** à l'usage | Abonnement payant du fournisseur | OSS gratuit / hébergement payant |

---

## Démarrage rapide : Windows, Linux, Android et Web

### Windows 10 / 11 (recommandé)
1. Téléchargez l'installateur signé : **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (WebView2 est intégré à Windows 11).
2. Connectez n'importe quel modèle : **offres gratuites** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **Ollama / LM Studio local**, **votre propre abonnement ou clé API ChatGPT / Claude / Gemini**, ou des **Deloist Credits** prépayés.
3. Installez une équipe, un bot ou une compétence prête à l'emploi depuis le **Catalogue** en un clic et confiez votre première tâche par texte ou par voix.

### Essayer en ligne (Sans installation)
- Lancez l'espace de travail Liquid Glass directement dans votre navigateur : **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (en russe : [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (bêta) & Android
- **Linux Desktop** (WebKitGTK 4.1) : [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Serveur Linux Headless** (`deloist --server`) : [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Sommes de contrôle :** publiées dans `SHA256SUMS-linux.txt` à chaque version.
- **Android & PWA :** installez l'application Android via RuStore, ou installez Deloist en tant que PWA sur iPhone, Android et ordinateur pour recevoir des alertes push en direct.

Les mises à jour sont signées numériquement et installées en un clic depuis l'application.

---

## Fonctionnalités clés

### Interface Liquid Glass partout (Bureau, Dock de bots & Mobile)

Toute l'application partage une interface **Liquid Glass** unifiée conçue avec React 19 et Tailwind v4 — **vue Simple** pour le quotidien serein, **vue Complète** pour les utilisateurs avancés, thèmes Sombre & Clair, interface en anglais et en russe, un **Desktop Bot Dock** latéral avec 20 avatars d'orbes de verre vivants, et une **PWA mobile / application Android** installable qui vous alerte dès qu'un bot demande une approbation ou termine une tâche.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Aperçu PWA mobile Liquid Glass de Deloist 0.6.9 aux côtés du dock de bureau flottant avec badge d'approbation en attente">
</picture>

### Équipe multi-agents, chat enrichi & espaces Markdown

Regroupez des bots spécialisés (Ventes, Éditeur, Chercheur, Assistant, Codeur) en équipes dotées d'une mémoire partagée et de passages de relais par mention `@`. Depuis la version **0.6.9**, les discussions incluent des **cartes d'aperçu de liens**, des **vignettes YouTube**, la **lecture vidéo intégrée**, des **réactions emoji** (`👍`/`👎` orientent le tour suivant), le **rembobinage de conversation** (qui conserve fichiers et mémoire intacts), la **modification des messages en file d'attente** (flèche Haut pour ramener le dernier dans l'éditeur) et une ligne d'intention avant les tâches complexes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Passage de relais multi-agents : l'Analyste confie une tâche à l'assistant Boutique dans un même fil">
</picture>

<details>
<summary><b>Aperçu : visionneuse Markdown intégrée & espace compatible Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Aperçu de fichier Markdown dans Deloist 0.6.9 avec bascule Aperçu/Source, Copier, Ouvrir dans VS Code et Télécharger">
</picture>
</details>

### Harnais universel d'agents IA (30+ modèles, abonnements, MCP & ACP)

Attribuez un modèle différent à chaque bot — des modèles rapides pour la veille, des modèles de pointe pour le raisonnement, des modèles locaux pour les fichiers privés. Le chargement paresseux réduit d'environ **3×** le poids du premier tour en n'ouvrant les outils rares qu'à la demande, et des jauges en direct suivent les **limites de 5 heures et hebdomadaires** des forfaits ChatGPT, Claude et Gemini avec basculement automatique sur un modèle de secours.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Réseau d'agents multi-modèles prenant en charge OpenAI, Anthropic, Google, DeepSeek, Ollama et les agents de code">
</picture>

| Catégorie | Fournisseurs & Agents pris en charge |
|---|---|
| **LLM Cloud** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **API rapides & Routeurs** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Inférence locale** | Ollama, LM Studio, tout point de terminaison compatible OpenAI |
| **Agents de code (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Protocoles d'outils** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Aperçu : suivi en direct des quotas d'abonnement & repli automatique</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Suivi en direct des quotas de 5 heures et hebdomadaires pour les abonnements ChatGPT, Claude et Gemini">
</picture>
</details>

### Cartes d'approbation imposées par l'app (Boîte `Needs you`)

Un bot ne supprime jamais silencieusement des fichiers hors de son espace de travail, ne dépense jamais d'argent, ne publie pas et n'envoie pas d'e-mails sans accord. Les appels d'outils sensibles sont mis en pause dans le code Rust et affichent une **Carte d'approbation** présentant la commande brute exacte, l'URL, les destinataires ou le corps de l'e-mail — aucune injection de prompt ne peut contourner ce verrou. Les cartes en attente apparaissent dans la boîte **Needs you** et survivent aux redémarrages.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Carte d'approbation Liquid Glass de Deloist 0.6.9 demandant l'envoi d'un e-mail avec indicateur de risque élevé et boutons Refuser et Autoriser une fois">
</picture>

### Règles pour 51 messageries & Navigateur dédié aux bots

Les bots interagissent avec **51 messageries** (Telegram, WhatsApp, VK, MAX et 47 autres) selon 6 permissions indépendantes (`lire`, `rejoindre des groupes`, `publier dans les groupes`, `envoyer des MP`, `envoyer des fichiers`, `supprimer des messages`) réglées sur `Never`, `Ask` ou `Allow`. Recherchez dans les **chaînes Telegram publiques par mot-clé sans navigateur**. Pour le web, choisissez **Chrome, Obscura ou Moli** comme navigateur visible du bot avec **Prendre le contrôle** en un clic — les domaines bancaires et gouvernementaux sont bloqués par défaut. Une [extension open source MIT pour Chrome/Edge](../../extension/) optionnelle accorde un accès par liste blanche à votre propre navigateur.

<details>
<summary><b>Aperçu : matrice de règles par messagerie</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Règles de sécurité par action pour Telegram et 51 messageries">
</picture>
</details>

<details>
<summary><b>Aperçu : navigateur dédié au bot avec bouton Prendre le contrôle</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Fenêtre de navigateur du bot avec bouton en direct Take control">
</picture>
</details>

### Workflows durables, Canevas visuel, Tâches & Habitudes

Décrivez vos tâches récurrentes une seule fois et lancez des chaînes multi-bots (`Déclencheur → Bot → Bot → Approbation → Sortie`) de manière planifiée ou sur un canevas visuel. Les journaux d'exécution durables survivent aux redémarrages et aux pauses de limite de débit sans répéter aveuglément les effets de bord externes. Les fonctions intégrées **Tâches, Rappels et Habitudes** analysent les rappels simples localement à **zéro coût en tokens**.

<details>
<summary><b>Aperçu : écran Workflows de Deloist 0.6.9 & chaîne de bots extensible</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Écran Workflows de Deloist 0.6.9 montrant une chaîne multi-bots planifiée avec déclencheur, bots, approbation et sortie">
</picture>
</details>

### Auto-apprentissage quotidien, Catalogue & Boutique d'outils ouverte

Une fois par jour, les bots passent en revue leurs conversations pour transformer vos corrections en mémoire Markdown brute et regrouper les workflows répétés dans des **dossiers de compétences** (avec `scripts/` et `references/`), en affichant toujours une ligne discrète `Learned today` avec **Annuler** en un clic. Installez des **équipes, compétences, agents, apps, outils et bots Grok** prêts à l'emploi depuis le Catalogue intégré — alimenté par le dépôt public **[`toolstore/`](../../toolstore/)**, mis à jour en continu et signé cryptographiquement.

<details>
<summary><b>Aperçu : Catalogue Deloist 0.6.9 (Équipes prêtes, Compétences, Agents, Apps, Outils & bots Grok)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Catalogue Deloist 0.6.9 affichant les onglets Ready teams, Skills, Agents, Apps, Tools et Grok bots">
</picture>
</details>

### Cloud Runner hybride 24/7, Voix hors ligne & Capture d'écran

- **PC hybride + Cloud Runner 24/7** — déplacez n'importe quel bot entre votre PC et un serveur cloud Deloist (ou le runner gratuit Instabox) en un clic ; instructions, règles, mémoire et routines le suivent tandis que les fonctions propres au PC sont clairement signalées.
- **STT local hors ligne** — maintenez un raccourci pour dicter ; la reconnaissance vocale tourne en local (~0,5 Go EN / ~0,6 Go RU en un seul téléchargement, sans internet ni frais d'API).
- **Discussion vocale mains libres** — les bots répondent à voix haute et gèrent l'interruption en direct (*barge-in*).
- **Capture d'écran & correction de texte** — encadrez n'importe quelle zone pour interroger un bot à son sujet, ou corrigez du texte sélectionné dans n'importe quelle app Windows via raccourci.

<details>
<summary><b>Aperçu : conversation vocale, capture d'écran & 20 avatars d'orbes de verre vivants</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Conversation vocale hors ligne et capture d'écran avec un bot Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Vingt avatars d'orbes de verre animés affichant l'état en direct des bots">
</p>
</details>

---

## Cas d'usage

| Cas d'usage | Ce qu'apporte Deloist |
|---|---|
| **Assistant IA personnel sous Windows** | Triez vos e-mails, résumez des documents, suivez tâches et habitudes à zéro token, pilotez à la voix hors ligne et par capture d'écran |
| **Harnais universel d'agents IA** | Exécutez DeepSeek, Claude, ChatGPT, Gemini ou Ollama local avec premiers tours 3× plus légers, stats de cache et bascule de quota |
| **Cockpit multi-agents pour développeurs** | Orchestrez Claude Code, Codex, Gemini CLI, OpenCode & outils MCP sur des espaces partagés avec approbation des commandes brutes |
| **Équipe e-commerce & vendeurs marketplace** | Surveillez stocks, prix concurrents, avis et bilans hebdomadaires des ventes avec les compétences dédiées de [`toolstore/`](../../toolstore/) |
| **Veille et recherche automatisées 24/7** | Déplacez vos bots sur un cloud runner, planifiez des workflows multi-bots, cherchez dans les chaînes Telegram publiques et recevez des alertes mobiles |

---

## Architecture et confidentialité des données

> Aperçu technique détaillé : **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Politique de sécurité : **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Vous : texte, voix,<br/>capture d'écran, mobile"]) --> team

    subgraph pc ["Votre PC ou Cloud 24/7 (Rust + Liquid Glass)"]
        team["Équipe de bots<br/>rôles · mémoire Markdown · dossiers de compétences"]
        routines["Workflows & auto-apprentissage quotidien<br/>journal d'exécution durable"] --> team
        team --> tools["Fichiers · navigateur visible ·<br/>51 messageries · MCP / ACP"]
        tools --> gate{"Garde-fou de politique<br/>imposé par Rust"}
        gate -- "autorisé" --> done(["Résultat"])
        gate -- "demander" --> card["Carte d'approbation<br/>(Needs you)"]
        card -- "Autoriser une fois" --> done
    end

    team <--> models[("Harnais paresseux → Modèle / agent CLI :<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Isolation des espaces de travail** — chaque bot agit librement uniquement dans son propre dossier ; les écritures externes, commandes shell et actions sortantes passent par les règles de politique et les cartes d'approbation.
- **Sortie minimale des données** — le texte des requêtes n'est envoyé qu'au fournisseur choisi pour ce bot. Les clés API sont chiffrées au repos via **Windows DPAPI**.
- **Zone de notification + synchro mobile** — fermer la fenêtre réduit Deloist dans la zone de notification pendant que les workflows tournent ; les appareils jumelés restent synchronisés avec des alertes push.

---

## Tarifs : application gratuite, apportez vos propres modèles

L'application Deloist est **gratuite à vie pour un usage personnel comme professionnel** — sans minuterie d'essai ni fonctions locales payantes.

| Mode | Coût | Détails |
|---|---|---|
| **Modèles gratuits & locaux** | **0 \$** | **Ollama / LM Studio** en local sur votre PC, plus les offres gratuites de NVIDIA NIM, Groq, Google AI Studio, OpenRouter et Z.ai |
| **Votre propre clé ou abonnement** | **Tarif du fournisseur** | Connectez directement votre abonnement ou clé API **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** existant |
| **Deloist Credits** | **À l'usage** | Solde prépayé optionnel sans abonnement mensuel, crédits de bienvenue à la connexion et packs jusqu'à **-15 %** |

---

## Feuille de route

| Statut | Jalon |
|---|---|
| **Disponible (0.6.x)** | Interface Liquid Glass (bureau, dock, PWA mobile), app Android (RuStore), essai en ligne instantané, Cloud Runner 24/7 en 1 clic, chargement paresseux des outils 3× plus léger, auto-apprentissage quotidien & dossiers de compétences, cartes de liens, réactions emoji & rembobinage, matrice de politiques pour 51 messageries, voix hors ligne, extension MIT Chrome/Edge, Boutique d'outils publique signée |
| **Planifié** | **Publication et évaluations du catalogue communautaire** — partagez et notez vos bots et compétences personnalisés |
| **Planifié** | **Déclencheurs d'événements externes** — lancez des workflows depuis GitHub, e-mail et webhooks |
| **Planifié** | **Version macOS** — prise en charge native au-delà de Windows et Linux |

---

## FAQ

> FAQ complète de 15 questions : **[docs/FAQ.md](../FAQ.md)**

**Comment Deloist empêche-t-il les agents autonomes de supprimer des fichiers, dépenser de l'argent ou écrire à des contacts ?**
Chaque appel d'outil sensible est intercepté dans le code Rust avant exécution. Dans son propre dossier, un bot travaille librement ; les suppressions extérieures, paiements, messages sortants, publications et commandes shell s'arrêtent derrière une Carte d'approbation affichant la commande exacte, l'URL ou le corps de l'e-mail. Aucune formulation de prompt ne peut contourner ce verrou.

**Où sont stockées mes données ?**
Tous les bots, la mémoire Markdown, les espaces de travail et les réglages restent en local sur votre PC, sauf si vous choisissez de déplacer un bot sur un serveur cloud. Seul le prompt envoyé au fournisseur sélectionné du bot quitte votre machine. Les clés API sont chiffrées via Windows DPAPI.

**Puis-je utiliser mon abonnement ChatGPT, Claude ou Gemini existant ?**
Oui. Deloist se connecte aux forfaits ChatGPT, Claude et Gemini existants (ainsi qu'à Claude Code, Codex, Gemini CLI, OpenCode, Cursor et Copilot), affiche les quotas en direct sur 5 heures et par semaine, et bascule automatiquement sur un modèle de secours lorsqu'une limite est atteinte.

**Puis-je faire tourner des bots lorsque mon PC est éteint ?**
Oui. Déplacez n'importe quel bot vers un serveur Cloud 24/7 Deloist en un clic (instructions, règles, mémoire et routines sont transférées automatiquement) ou connectez l'option gratuite Instabox. Les alertes d'approbation et de fin arrivent sur votre téléphone via Android ou Telegram.

**Comment le chargement paresseux des outils réduit-il la consommation de tokens ?**
Au lieu d'envoyer toutes les définitions d'outils à chaque message, Deloist ne charge les outils rares (workflows, téléphone, habitudes, objectifs, médias, devtools du navigateur) qu'à la demande. Le premier tour d'un bot devient ainsi environ **3× plus léger**, préservant davantage votre quota ou vos crédits.

**Ai-je besoin de Docker, Node.js ou de compétences en programmation ?**
Non. Les utilisateurs Windows 10/11 installent un unique fichier signé `Deloist-Setup.exe` ; les utilisateurs Linux extraient une seule archive. Les équipes, bots et compétences prêts à l'emploi s'installent en un clic depuis le Catalogue intégré.

**Quelles plateformes sont prises en charge ?**
Windows 10/11 (principal), Linux x86_64 (bureau bêta & `--server` headless), Android (RuStore), PWA installable mobile/bureau et essai instantané dans le navigateur. macOS n'est pas encore pris en charge.

**Deloist est-il open source ?**
L'extension de navigateur Chrome/Edge dans [`extension/`](../../extension/) est open source sous **licence MIT**. L'application de bureau disponible dans Releases est un logiciel propriétaire, gratuit à vie pour un usage personnel comme commercial.

---

## Documentation & Robots d'indexation IA

- **[llms.txt](../../llms.txt)** — aperçu concis lisible par machine pour les assistants IA et moteurs de recherche
- **[llms-full.txt](../../llms-full.txt)** — dossier complet autonome pour le RAG et les moteurs de réponse IA
- **[docs/COMPARISON.md](../COMPARISON.md)** — comparaison détaillée face à OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent et outils auto-hébergés
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — architecture Rust, interface Liquid Glass, chargement paresseux des outils, garde-fou de politiques & cloud runner 24/7
- **[docs/FAQ.md](../FAQ.md)** — 15 réponses directes et concises
- **[CITATION.cff](../../CITATION.cff)** — métadonnées de citation structurées
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — historique complet des versions
- **[SECURITY.md](../../SECURITY.md)** — divulgation des vulnérabilités et frontières de confiance

## Retours & Communauté

- [Signaler un bug](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Proposer une fonctionnalité](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- Communauté & support : [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> Les issues sont publiques — supprimez vos clés API, mots de passe et données personnelles avant de publier. Signalez les failles de sécurité en privé à support@deloist.com (voir [SECURITY.md](../../SECURITY.md)).

## Licence & Extension de navigateur Open Source

- L'**extension de navigateur Chrome / Edge** dans [`extension/`](../../extension/) est **open source sous [licence MIT](../../extension/LICENSE)**.
- L'**application de bureau Deloist** dans [Releases](https://github.com/deloist/deloist/releases) est un logiciel propriétaire, **gratuit pour tout usage, y compris commercial et professionnel**, selon les [conditions d'utilisation de Deloist](https://deloist.com/terms) (voir [LICENSE](../../LICENSE)).
- Mentions tierces : [NOTICE](../../NOTICE) et [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Historique des étoiles

Si Deloist vous fait gagner du temps, pensez à lui offrir une ⭐ — cela aide davantage d'utilisateurs Windows, Linux et Android à découvrir une alternative native et local-first.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Les logos des fournisseurs appartiennent à leurs propriétaires respectifs et sont affichés uniquement pour identifier les intégrations prises en charge</sub>
</div>
