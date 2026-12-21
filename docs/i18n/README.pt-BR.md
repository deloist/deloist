<div align="center">

<img src="../images/bots.webp" width="380" alt="Bots de IA do Deloist: orbes de vidro com olhos brilhantes que sorriem, pensam, pesquisam e dormem">

# Deloist

**Equipe de agentes de IA local-first e harness universal de agentes de IA — desenvolvido em Rust com interface Liquid Glass.**<br>
Aplicativos nativos para **Windows 10/11, Linux (beta), Android e Nuvem 24/7** — a alternativa ao **OpenClaw**, **Grok Bot**, **Claude Duet**, **OpenAI dots**, **Claude Cowork** e **Muse**.

Execute uma equipe persistente de agentes de IA nos **seus próprios modelos e assinaturas** (ChatGPT, Claude, Gemini, DeepSeek, Ollama, Claude Code, Codex, MCP e ACP) — com **primeiros turnos 3× mais leves**, **cartões de aprovação impostos pelo aplicativo**, **regras para 51 mensageiros**, **controle de navegador dedicado**, **autoaprendizado diário**, **voz offline** e **memória em Markdown compatível com Obsidian**.

[![Última versão](https://img.shields.io/github/v/release/deloist/deloist?label=vers%C3%A3o&color=3b82f6)](https://github.com/deloist/deloist/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/deloist/deloist/total?label=downloads&color=f97316)](https://github.com/deloist/deloist/releases)
[![Plataformas](https://img.shields.io/badge/SO-Windows%20%7C%20Linux%20%7C%20Android%20%7C%20Web-0078d4)](#início-rápido-windows-linux-android-e-web)
[![Feito em Rust](https://img.shields.io/badge/feito%20em-Rust-dea584?logo=rust&logoColor=white)](#arquitetura-e-privacidade-de-dados)
[![App gratuito](https://img.shields.io/badge/app-gr%C3%A1tis%20(pessoal%20e%20comercial)-22c55e)](#preços-aplicativo-gratuito-traga-seus-próprios-modelos)
[![GitHub Stars](https://img.shields.io/github/stars/deloist/deloist?style=social)](https://github.com/deloist/deloist/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-deloist__app-26a5e4?logo=telegram&logoColor=white)](https://t.me/deloist_app)
[![X](https://img.shields.io/badge/X-@Deloistbot-111111?logo=x&logoColor=white)](https://x.com/Deloistbot)

**[⬇ Baixar para Windows](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** ·
**[🌐 Testar Online (Sem Instalar)](https://my.deloist.com/cloud)** ·
**[Linux (beta)](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)** ·
[Site oficial](https://deloist.com) ·
[Loja de ferramentas](../../toolstore/) ·
[Changelog](../../CHANGELOG.en.md) ·
[Comparativo](../COMPARISON.md) ·
[Arquitetura](../ARCHITECTURE.md) ·
[FAQ](../FAQ.md) ·
[llms.txt](../../llms.txt) ·
[English](../../README.md) · [Русский](../../README.ru.md) · [All 30 languages](../../README.md#languages)

<sub>[Por que Deloist](#por-que-deloist) · [Comparativo](#comparativo) · [Início rápido](#início-rápido-windows-linux-android-e-web) · [Recursos](#recursos-principais) · [Casos de uso](#casos-de-uso) · [Arquitetura](#arquitetura-e-privacidade-de-dados) · [Preços](#preços-aplicativo-gratuito-traga-seus-próprios-modelos) · [Roadmap](#roadmap) · [FAQ](#faq)</sub>

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/hero-en-dark.webp">
  <img src="../images/hero-en-light.webp" alt="Aplicativo desktop Deloist 0.6.9 Liquid Glass: barra lateral da equipe multiagente, registro de trabalho expandido, resposta em Markdown com reações de emoji e editor limpo">
</picture>

## Por que Deloist

A maioria das ferramentas de agentes de IA força uma escolha ruim: **bots fechados na nuvem** prendem você a um único fornecedor e mantêm seus dados nos servidores deles, enquanto **plataformas auto-hospedadas** exigem Docker, Postgres, Node 24 e configurações frágeis de terminal.

O **Deloist** é um **único aplicativo nativo em Rust** com uma interface moderna **Liquid Glass** (WebView2 no Windows, WebKitGTK no Linux, `--server` headless, PWA móvel e app para Android) que executa uma **equipe multiagente persistente no seu PC — ou 24/7 na nuvem**:

- **Zero sobrecarga de infraestrutura** — instale um único `.exe` assinado (sem Docker, sem peso de Electron, sem Postgres) ou abra o teste instantâneo no navegador sem instalar nada.
- **Harness universal de agentes de IA (primeiro turno 3× mais leve)** — o carregamento tardio de ferramentas (*lazy tool loading*) busca ferramentas raras sob demanda em vez de inflar cada prompt, e estatísticas de cache de prompt em tempo real mantêm execuções longas rápidas e econômicas.
- **Qualquer modelo e agente de código em uma só equipe** — combine ChatGPT, Claude, Gemini, DeepSeek, Grok, Ollama, LM Studio, além de **Claude Code, Codex, Gemini CLI, Cursor e OpenCode** via **MCP** e **ACP**, com acompanhamento em tempo real de cotas de 5 horas/semanais e failover automático.
- **Segurança *human-in-the-loop* imposta pelo aplicativo** — o runtime em Rust (nunca o prompt) pausa exclusões, pagamentos, mensagens enviadas e comandos shell atrás de **Cartões de Aprovação** com prévia exata em formato bruto.
- **PC híbrido + Runner na nuvem 24/7** — mantenha arquivos privados e voz offline localmente, ou mova qualquer bot para um servidor na nuvem 24/7 com um clique quando desligar o computador.
- **Autoaprendizado diário e memória pronta para Obsidian** — os bots revisam as conversas diárias para atualizar a memória em `.md` simples e salvar pastas de habilidades reutilizáveis (com scripts e referências), cada uma com **Desfazer** em um clique.

---

## Comparativo

> Análise completa recurso por recurso: **[docs/COMPARISON.md](../COMPARISON.md)**

| Capacidade | **Deloist 0.6.9** | **Grok Bot / Claude Duet / OpenAI dots / Claude Cowork** | **OpenClaw e Plataformas Auto-hospedadas** *(OpenBot, OpenMausBot, Rakazo, Hermes)* |
|---|---|---|---|
| **Instalação e runtime** | **Rust nativo + Liquid Glass** (`.exe`, Linux beta, Android, PWA; sem Docker) | SaaS na nuvem | Docker + Postgres / Electron + Node 24 |
| **24/7 e teste online** | **Teste web instantâneo + Runner na nuvem 24/7 em 1 clique** | SaaS na nuvem | VPS / contêiner autogerenciado |
| **Modelos e planos próprios** | **30+ provedores, Ollama/LM Studio, planos ChatGPT/Claude/Gemini próprios + failover** | Preso a 1 fornecedor | Multimodelo / agentes CLI |
| **Eficiência do harness** | **Carregamento tardio de ferramentas (1º turno 3× mais leve)** + estatísticas de cache | Gerenciado pelo fornecedor | Costuma enviar todos os schemas a cada turno |
| **Agentes de código (ACP / MCP)** | **Integrados** (Claude Code, Codex, Gemini CLI, OpenCode, Cursor, Copilot, MCP) | Limitado / apenas do fornecedor | Varia por projeto |
| **Cartões de aprovação (HITL)** | **Bloqueio imposto em Rust** (comando/URL/e-mail exato; rotinas noturnas apenas por regras) | Básico ou ausente | Varia (muitas vezes irrestrito em contêiner) |
| **Regras para mensageiros** | **51 mensageiros × 6 regras por ação** (`Nunca / Perguntar / Permitir`) | Limitado | Poucos canais, permissões amplas |
| **Navegador dedicado** | **Chrome/Obscura/Moli visível + Assumir Controle + extensão MIT** | Navegador na nuvem | Navegador em contêiner / VNC |
| **Voz offline e recorte de tela** | **STT local offline**, TTS viva-voz com interrupção, recorte de tela | Apenas na nuvem | Principalmente apenas texto |
| **Memória e aprendizado** | **Markdown simples (Obsidian) + autoaprendizado diário e pastas de habilidades** | Memória opaca na nuvem | Banco de dados ou arquivos mistos |
| **Preço** | **App gratuito** (pessoal e comercial) + BYOM ou **Credits** pré-pagos por uso | Assinatura paga do fornecedor | OSS gratuito / hospedagem paga |

---

## Início rápido: Windows, Linux, Android e Web

### Windows 10 / 11 (recomendado)
1. Baixe o instalador assinado: **[Deloist-Setup.exe](https://github.com/deloist/deloist/releases/latest/download/Deloist-Setup.exe)** (o WebView2 já vem no Windows 11).
2. Conecte qualquer modelo: **camadas gratuitas** (NVIDIA, Groq, Google AI Studio, OpenRouter, Z.ai), **Ollama / LM Studio local**, **sua própria assinatura ou chave de API do ChatGPT / Claude / Gemini**, ou **Deloist Credits** pré-pagos.
3. Instale uma equipe, bot ou habilidade pronta do **Catálogo** com um clique e dê sua primeira tarefa por texto ou voz.

### Testar Online (Sem Instalar)
- Inicie o workspace Liquid Glass diretamente no navegador: **[my.deloist.com/cloud](https://my.deloist.com/cloud)** (em russo: [my.deloist.ru/cloud](https://my.deloist.ru/cloud)).

### Linux (beta) e Android
- **Linux Desktop** (WebKitGTK 4.1): [Deloist-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/Deloist-linux-x86_64.tar.gz)
- **Servidor Linux Headless** (`deloist --server`): [deloist-server-linux-x86_64.tar.gz](https://github.com/deloist/deloist/releases/latest/download/deloist-server-linux-x86_64.tar.gz)
- **Checksums:** publicados em `SHA256SUMS-linux.txt` a cada lançamento.
- **Android e PWA:** instale o app para Android via RuStore, ou instale o Deloist como PWA no iPhone, Android e desktop para receber notificações push em tempo real.

As atualizações são assinadas digitalmente e instaladas com um clique dentro do aplicativo.

---

## Recursos principais

### Interface Liquid Glass em Todo Lugar (Desktop, Dock de Bots e Mobile)

Todo o aplicativo compartilha uma interface **Liquid Glass** unificada construída com React 19 e Tailwind v4 — **visão Simples** para o trabalho diário tranquilo, **visão Completa** para usuários avançados, temas Escuro e Claro, interface em inglês e russo, um **Desktop Bot Dock** lateral com 20 avatares vivos de orbes de vidro e um **PWA móvel / aplicativo Android** instalável que notifica você sempre que um bot precisar de aprovação ou concluir uma tarefa.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/mobile-dock-en-dark.webp">
  <img src="../images/mobile-dock-en-light.webp" alt="Visualização PWA móvel Liquid Glass do Deloist 0.6.9 ao lado do dock flutuante de desktop com selo de aprovação pendente">
</picture>

### Equipe Multiagente, Chat Rico e Workspaces Markdown

Agrupe bots especializados (Vendas, Editor, Pesquisador, Assistente, Programador) em equipes com memória compartilhada e repasses por menção `@`. Desde a versão **0.6.9**, os chats incluem **cartões de prévia de links**, **capas do YouTube**, **reprodução de vídeo inline**, **reações com emoji** (`👍`/`👎` alimentam o próximo turno), **retrocesso de conversa** (mantendo arquivos e memória intactos), **mensagens na fila editáveis** (seta para cima puxa a última de volta para o editor) e uma nota de intenção de uma linha antes de trabalhos com várias etapas.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/team-en-dark.webp">
  <img src="../images/team-en-light.webp" alt="Repasse multiagente: o Analista passa uma tarefa para o assistente da Loja dentro da mesma conversa">
</picture>

<details>
<summary><b>Prévia: visualizador de arquivos Markdown integrado e workspace pronto para Obsidian</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/files-en-dark.webp">
  <img src="../images/files-en-light.webp" alt="Prévia de arquivo Markdown no Deloist 0.6.9 com alternância Prévia/Código-fonte, Copiar, Abrir no VS Code e Baixar">
</picture>
</details>

### Harness Universal de Agentes de IA (30+ Modelos, Assinaturas, MCP e ACP)

Atribua um modelo diferente para cada bot — modelos rápidos para monitoramento, modelos de ponta para raciocínio e modelos locais para arquivos privados. O carregamento tardio de ferramentas reduz a sobrecarga do primeiro turno em cerca de **3×** ao abrir ferramentas raras apenas sob solicitação, e medidores de cota em tempo real acompanham **limites de 5 horas e semanais** dos planos ChatGPT, Claude e Gemini com failover automático para um modelo reserva.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/models-en-dark.webp">
  <img src="../images/models-en-light.webp" alt="Rede de agentes multimodelo com suporte para OpenAI, Anthropic, Google, DeepSeek, Ollama e agentes de código">
</picture>

| Categoria | Provedores e Agentes Suportados |
|---|---|
| **LLMs na Nuvem** | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Grok (xAI), DeepSeek, Mistral, Qwen, Kimi, YandexGPT, GigaChat, Z.ai, Perplexity, Cohere |
| **APIs Rápidas e Roteadores** | OpenRouter, Groq, Cerebras, NVIDIA NIM, Together, Fireworks, Hugging Face |
| **Inferência Local** | Ollama, LM Studio, qualquer endpoint compatível com OpenAI |
| **Agentes de Código (ACP / CLI)** | Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Cline, Kilo Code, Goose, Amp, Qoder |
| **Protocolos de Ferramentas** | MCP (Model Context Protocol), ACP (Agent Client Protocol) |

<details>
<summary><b>Prévia: rastreador de cota de assinatura ao vivo e fallback automático</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/limits-en-dark.webp">
  <img src="../images/limits-en-light.webp" alt="Acompanhamento em tempo real das cotas de 5 horas e semanais para assinaturas do ChatGPT, Claude e Gemini">
</picture>
</details>

### Cartões de Aprovação Impostos pelo App (Caixa de Entrada `Needs you`)

Um bot nunca exclui arquivos fora do seu workspace em silêncio, gasta dinheiro, publica postagens ou envia e-mails sem autorização. Chamadas a ferramentas arriscadas são pausadas dentro do código Rust e exibem um **Cartão de Aprovação** mostrando o comando bruto exato, URL, destinatários ou corpo do e-mail — injeção de prompt não consegue burlar essa barreira. Os cartões pendentes aparecem na caixa de entrada **Needs you** e sobrevivem a reinicializações.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/approvals-en-dark.webp">
  <img src="../images/approvals-en-light.webp" alt="Cartão de aprovação Liquid Glass do Deloist 0.6.9 pedindo permissão para enviar um e-mail com indicador de risco alto e botões Recusar e Permitir uma vez">
</picture>

### Regras para 51 Mensageiros e Navegador Dedicado do Bot

Os bots interagem com **51 mensageiros** (Telegram, WhatsApp, VK, MAX e mais 47) sob 6 permissões independentes (`ler`, `entrar em grupos`, `postar em grupos`, `enviar DM`, `enviar arquivos`, `excluir mensagens`) definidas como `Never`, `Ask` ou `Allow`. Pesquise em **canais públicos do Telegram por palavra-chave sem navegador**. Para sites, escolha **Chrome, Obscura ou Moli** como navegador visível do bot com **Assumir Controle** em um clique — domínios bancários e governamentais são bloqueados por padrão. Uma [extensão MIT de código aberto para Chrome/Edge](../../extension/) opcional concede acesso por lista de permissões ao seu próprio navegador.

<details>
<summary><b>Prévia: matriz de políticas por mensageiro</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/messengers-en-dark.webp">
  <img src="../images/messengers-en-light.webp" alt="Regras de segurança por ação para Telegram e 51 mensageiros">
</picture>
</details>

<details>
<summary><b>Prévia: navegador dedicado do bot com Assumir Controle</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/browser-en-dark.webp">
  <img src="../images/browser-en-light.webp" alt="Janela do navegador do bot com botão ao vivo Take control">
</picture>
</details>

### Fluxos de Trabalho Duráveis, Canvas Visual, Tarefas e Hábitos

Descreva tarefas recorrentes uma vez e execute cadeias multi-bot (`Gatilho → Bot → Bot → Aprovação → Saída`) por agendamento ou em um canvas visual. Logs de execução duráveis sobrevivem a reinicializações e pausas por limite de taxa sem repetir cegamente efeitos colaterais externos. Os recursos integrados de **Tarefas, Lembretes e Hábitos** interpretam lembretes simples localmente com **custo zero de tokens**.

<details>
<summary><b>Prévia: tela de Fluxos de Trabalho do Deloist 0.6.9 e cadeia de bots expansível</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/workflows-en-dark.webp">
  <img src="../images/workflows-en-light.webp" alt="Tela de Fluxos de Trabalho do Deloist 0.6.9 mostrando cadeia multi-bot agendada com gatilho, bots, aprovação e saída">
</picture>
</details>

### Autoaprendizado Diário, Catálogo e Loja Aberta de Ferramentas

Uma vez por dia, os bots revisam suas conversas para transformar correções em memória Markdown simples e empacotar fluxos repetidos em **pastas de habilidades** (com `scripts/` e `references/`), sempre exibindo uma linha discreta `Learned today` com **Desfazer** em um clique. Instale **equipes, habilidades, agentes, apps, ferramentas e bots do Grok** prontos no Catálogo integrado — mantido pelo repositório público **[`toolstore/`](../../toolstore/)**, atualizado continuamente e assinado criptograficamente.

<details>
<summary><b>Prévia: Catálogo do Deloist 0.6.9 (Equipes prontas, Habilidades, Agentes, Apps, Ferramentas e bots do Grok)</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/catalog-en-dark.webp">
  <img src="../images/catalog-en-light.webp" alt="Catálogo do Deloist 0.6.9 mostrando as abas Ready teams, Skills, Agents, Apps, Tools e Grok bots">
</picture>
</details>

### Runner Híbrido na Nuvem 24/7, Voz Offline e Recorte de Tela

- **PC Híbrido + Runner na Nuvem 24/7** — mova qualquer bot entre seu PC e um servidor na nuvem da Deloist (ou o runner gratuito Instabox) com um clique; instruções, regras, memória e rotinas são transferidas junto, enquanto recursos exclusivos de PC são claramente sinalizados.
- **STT local offline** — segure uma tecla de atalho para ditar; o reconhecimento de voz roda localmente (~0,5 GB EN / ~0,6 GB RU em download único, sem internet e sem custo de API).
- **Chat de voz viva-voz** — os bots respondem em voz alta e suportam interrupção enquanto falam.
- **Recorte de tela e correção de texto** — selecione qualquer região da tela para perguntar ao bot sobre ela, ou corrija textos selecionados em qualquer app do Windows via atalho.

<details>
<summary><b>Prévia: conversa por voz, recorte de tela e 20 avatares vivos de orbes de vidro</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../images/voice-en-dark.webp">
  <img src="../images/voice-en-light.webp" alt="Conversa por voz offline e recorte de tela com um bot do Deloist">
</picture>
<br>
<p align="center">
  <img src="../images/orbs.webp" width="560" alt="Vinte avatares animados de orbes de vidro mostrando estados ao vivo dos bots">
</p>
</details>

---

## Casos de uso

| Caso de uso | Como o Deloist ajuda |
|---|---|
| **Assistente pessoal de IA no Windows** | Organiza e-mails, resume documentos, acompanha tarefas/hábitos com zero tokens, controlado por voz offline e recorte de tela |
| **Harness universal de agentes de IA** | Executa DeepSeek, Claude, ChatGPT, Gemini ou Ollama local com 1º turno 3× mais leve, estatísticas de cache e failover de cota |
| **Cockpit multiagente para desenvolvedores** | Orquestra Claude Code, Codex, Gemini CLI, OpenCode e ferramentas MCP em workspaces compartilhados com aprovação de comandos brutos |
| **Equipe para vendedores de e-commerce e marketplaces** | Monitora estoque, preços da concorrência, avaliações e resumos semanais de vendas usando habilidades dedicadas de [`toolstore/`](../../toolstore/) |
| **Pesquisa e monitoramento automatizados 24/7** | Move bots para um runner na nuvem, executa fluxos multi-bot agendados, pesquisa canais públicos do Telegram e envia alertas push no celular |

---

## Arquitetura e privacidade de dados

> Visão técnica detalhada: **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** · Política de segurança: **[SECURITY.md](../../SECURITY.md)**

```mermaid
flowchart LR
    you(["Você: texto, voz,<br/>recorte de tela, celular"]) --> team

    subgraph pc ["Seu PC ou Nuvem 24/7 (Rust + Liquid Glass)"]
        team["Equipe de bots<br/>papéis · memória Markdown · pastas de habilidades"]
        routines["Fluxos e autoaprendizado diário<br/>log de execução durável"] --> team
        team --> tools["Arquivos · navegador visível ·<br/>51 mensageiros · MCP / ACP"]
        tools --> gate{"Portão de políticas<br/>imposto em Rust"}
        gate -- "permitido" --> done(["Resultado"])
        gate -- "perguntar" --> card["Cartão de aprovação<br/>(Needs you)"]
        card -- "Permitir uma vez" --> done
    end

    team <--> models[("Harness tardio → Modelo / agente CLI:<br/>ChatGPT · Claude · Gemini ·<br/>DeepSeek · Ollama · Codex · …")]
    card -.-> you
```

- **Isolamento de workspace** — cada bot opera livremente apenas dentro de sua própria pasta; gravações externas, comandos shell e ações de saída passam por regras de política e cartões de aprovação.
- **Saída mínima de dados** — o texto da solicitação vai apenas para o provedor escolhido para aquele bot. As chaves de API são criptografadas em repouso usando **Windows DPAPI**.
- **Bandeja em segundo plano + sincronização móvel** — fechar a janela minimiza o Deloist para a bandeja do sistema enquanto os fluxos continuam rodando; dispositivos pareados permanecem sincronizados com alertas push.

---

## Preços: aplicativo gratuito, traga seus próprios modelos

O aplicativo Deloist é **gratuito para sempre tanto para uso pessoal quanto empresarial** — sem cronômetro de teste nem recursos locais pagos.

| Modo | Custo | Detalhes |
|---|---|---|
| **Modelos Gratuitos e Locais** | **\$0** | **Ollama / LM Studio** local no seu PC, além de camadas gratuitas da NVIDIA NIM, Groq, Google AI Studio, OpenRouter e Z.ai |
| **Sua Própria Chave ou Assinatura** | **Tarifa do provedor** | Conecte diretamente sua assinatura ou chave de API existente de **ChatGPT, Claude, Gemini, DeepSeek, Grok, GigaChat** |
| **Deloist Credits** | **Pague conforme o uso** | Saldo pré-pago opcional sem mensalidade, créditos de boas-vindas ao entrar e pacotes com até **15% de desconto** |

---

## Roadmap

| Status | Marco |
|---|---|
| **Lançado (0.6.x)** | Interface Liquid Glass (desktop, dock, PWA móvel), app Android (RuStore), teste online instantâneo, Runner na Nuvem 24/7 em 1 clique, carregamento tardio de ferramentas 3× mais leve, autoaprendizado diário e pastas de habilidades, cartões de link, reações com emoji e retrocesso, matriz de políticas para 51 mensageiros, voz offline, extensão MIT Chrome/Edge, Loja de Ferramentas pública assinada |
| **Planejado** | **Publicação e avaliações no catálogo da comunidade** — compartilhe e avalie bots e habilidades personalizados |
| **Planejado** | **Gatilhos de eventos externos** — dispare fluxos de trabalho a partir de eventos do GitHub, e-mail e webhooks |
| **Planejado** | **Compilação para macOS** — suporte nativo para desktop além de Windows e Linux |

---

## FAQ

> FAQ estendido com 15 perguntas: **[docs/FAQ.md](../FAQ.md)**

**Como o Deloist impede que agentes autônomos excluam arquivos, gastem dinheiro ou enviem mensagens para contatos?**
Cada chamada a uma ferramenta arriscada é interceptada no código Rust antes da execução. Dentro da própria pasta, o bot trabalha livremente; exclusões fora dela, pagamentos, mensagens de saída, publicações e comandos shell param atrás de um Cartão de Aprovação que mostra o comando exato, a URL ou o corpo do e-mail. Nenhuma instrução no prompt pode contornar esse bloqueio.

**Onde meus dados ficam armazenados?**
Todos os bots, memórias em Markdown, workspaces e configurações permanecem localmente no seu PC, a menos que você decida mover um bot para um servidor na nuvem. Apenas o prompt enviado ao provedor selecionado do bot sai da sua máquina. As chaves de API são criptografadas via Windows DPAPI.

**Posso usar minha assinatura atual do ChatGPT, Claude ou Gemini?**
Sim. O Deloist se conecta a planos existentes do ChatGPT, Claude e Gemini (além de Claude Code, Codex, Gemini CLI, OpenCode, Cursor e Copilot), exibe cotas de 5 horas e semanais em tempo real e alterna automaticamente para um modelo reserva quando um limite é atingido.

**Posso executar bots com o PC desligado?**
Sim. Mova qualquer bot para um Servidor na Nuvem 24/7 do Deloist com um clique (instruções, regras, memória e rotinas são transferidas automaticamente) ou conecte a opção gratuita Instabox. Alertas de aprovação e conclusão chegam ao seu celular via Android ou Telegram.

**Como o carregamento tardio de ferramentas reduz o consumo de tokens?**
Em vez de enviar todas as definições de ferramentas a cada mensagem, o Deloist carrega ferramentas raras (fluxos de trabalho, telefone, hábitos, metas, mídia, devtools do navegador) apenas sob solicitação. Isso torna o primeiro turno do bot cerca de **3× mais leve** e preserva mais da sua cota ou créditos.

**Preciso de Docker, Node.js ou saber programar?**
Não. Usuários do Windows 10/11 instalam um único `Deloist-Setup.exe` assinado; usuários do Linux extraem um único arquivo. Equipes, bots e habilidades prontos são instalados a partir do Catálogo integrado com um clique.

**Quais plataformas são suportadas?**
Windows 10/11 (principal), Linux x86_64 (desktop beta e `--server` headless), Android (RuStore), PWA instalável para celular/desktop e teste instantâneo no navegador. O macOS ainda não é suportado.

**O Deloist é código aberto?**
A extensão de navegador Chrome/Edge em [`extension/`](../../extension/) é código aberto sob a **Licença MIT**. O aplicativo desktop em Releases é software proprietário, gratuito para sempre para uso pessoal e comercial.

---

## Documentação e Rastreadores de IA

- **[llms.txt](../../llms.txt)** — visão geral concisa legível por máquina para assistentes de IA e mecanismos de busca
- **[llms-full.txt](../../llms-full.txt)** — dossiê completo e autocontido para RAG e motores de resposta de IA
- **[docs/COMPARISON.md](../COMPARISON.md)** — comparativo detalhado com OpenClaw, Grok Bot, Claude Duet, OpenAI dots, Claude Cowork, Hermes Agent e ferramentas auto-hospedadas
- **[docs/ARCHITECTURE.md](../ARCHITECTURE.md)** — arquitetura em Rust, interface Liquid Glass, carregamento tardio de ferramentas, portão de políticas e runner na nuvem 24/7
- **[docs/FAQ.md](../FAQ.md)** — 15 respostas diretas e concisas
- **[CITATION.cff](../../CITATION.cff)** — metadados estruturados para citação
- **[CHANGELOG.en.md](../../CHANGELOG.en.md)** — histórico completo de versões
- **[SECURITY.md](../../SECURITY.md)** — divulgação de vulnerabilidades e limites de confiança

## Feedback e Comunidade

- [Reportar um bug](https://github.com/deloist/deloist/issues/new?template=bug.yml) · [Solicitar um recurso](https://github.com/deloist/deloist/issues/new?template=idea.yml) · [GitHub Discussions](https://github.com/deloist/deloist/discussions)
- Comunidade e suporte: [Telegram (@deloist_app)](https://t.me/deloist_app) · [X (@Deloistbot)](https://x.com/Deloistbot) · support@deloist.com

> [!IMPORTANT]
> As issues são públicas — remova chaves de API, senhas e dados pessoais antes de publicar. Relate vulnerabilidades de segurança em particular para support@deloist.com (consulte [SECURITY.md](../../SECURITY.md)).

## Licença e Extensão de Navegador de Código Aberto

- A **extensão de navegador Chrome / Edge** em [`extension/`](../../extension/) é **código aberto sob a [Licença MIT](../../extension/LICENSE)**.
- O **aplicativo desktop Deloist** em [Releases](https://github.com/deloist/deloist/releases) é software proprietário, **gratuito para qualquer uso, incluindo uso comercial e empresarial**, sob os [termos de uso do Deloist](https://deloist.com/terms) (consulte [LICENSE](../../LICENSE)).
- Atribuições de terceiros: [NOTICE](../../NOTICE) e [`THIRD_PARTY/`](../../THIRD_PARTY/).

## Histórico de Estrelas

Se o Deloist economiza o seu tempo, considere dar uma ⭐ — isso ajuda mais usuários de Windows, Linux e Android a descobrirem uma alternativa nativa e local-first.

[![Star History Chart](https://api.star-history.com/svg?repos=deloist/deloist&type=Date)](https://star-history.com/#deloist/deloist&Date)

<div align="center">
<sub>© 2026 Deloist · <a href="https://deloist.com">deloist.com</a> · <a href="https://deloist.ru">deloist.ru</a> · Os logotipos dos provedores pertencem aos seus respectivos proprietários e são exibidos apenas para identificar integrações suportadas</sub>
</div>
