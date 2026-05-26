# Project Memory Guardian

[![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)](https://github.com/PedroVikk/Project-Memory-Guardian)
[![Plugin](https://img.shields.io/badge/Claude%20Code-plugin-orange.svg)](https://docs.claude.com/en/docs/claude-code/plugins)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](#)

> **Versão 2.0** — plugin de memória persistente para Claude Code. Anti-alucinação, rastreamento de impacto, checkpoints e perfis arquiteturais para engenharia assistida por IA.
>
> 🇧🇷 **Português abaixo** · 🇺🇸 [English version below](#-english-version)

---

# 🇧🇷 Versão em Português

Transforma qualquer projeto em ambiente de engenharia **autoexplicativo, resiliente a IA, resiliente a contexto e modular** que sobrevive a resets de chat, troca de IA e longos períodos de inatividade.

## Sumário

- [Instalação](#instalação)
- [Como funciona](#como-funciona)
- [Início rápido](#início-rápido)
- [Comandos](#comandos)
- [Perfis](#perfis)
- [Configuração](#configuração)
- [Workflow diário](#workflow-diário)
- [Anti-alucinação](#protocolo-anti-alucinação)
- [Rastreamento de impacto](#rastreamento-de-impacto)
- [Estrutura do repositório](#estrutura-do-repositório)

---

## Instalação

### Via marketplace (recomendado)

Dentro do Claude Code, em qualquer projeto:

```
/plugin marketplace add PedroVikk/Project-Memory-Guardian
/plugin install project-memory-guardian@Project-Memory-Guardian
```

Para atualizar mais tarde:

```
/plugin marketplace update Project-Memory-Guardian
```

### Manual (marketplace local)

```powershell
git clone https://github.com/PedroVikk/Project-Memory-Guardian.git C:\plugins\guardian
```

No Claude Code:

```
/plugin marketplace add C:\plugins\guardian
/plugin install project-memory-guardian@Project-Memory-Guardian
```

### Primeira vez no projeto-alvo

```
/bootstrap-memory     # wizard de 10 perguntas + analisa repo + gera checkpoint
/init-guardian        # carrega skill no início de cada chat
```

---

## Como funciona

Guardian tem duas camadas:

1. **Plugin** (este repo) — slash commands + skill `guardian` que o Claude Code carrega.
2. **Template `ai-memory/`** — estrutura de pastas + arquivos `.md` que `/bootstrap-memory` copia para dentro do projeto-alvo. Vira a base de conhecimento persistente daquele projeto.

Qualquer assistente de IA (Claude, Copilot, Cursor, ChatGPT, ...) que ler `ai-memory/` consegue retomar o projeto com contexto completo — arquitetura, convenções, estado atual, riscos abertos, trabalho pendente.

### Garantias
- **Memória persistente** — sobrevive a chats, modelos, semanas de silêncio.
- **Anti-alucinação** — fatos vêm do código real ou da memória; nunca inventados.
- **Rastreamento de impacto** — toda mudança rastreada nos eixos direto, indireto, arquitetural, contrato, API, DB, auth, evento, dependência.
- **Consistência arquitetural** — regras de camada, convenções e idioma aplicados.
- **Continuidade multi-IA** — qualquer assistente assume via `/init-guardian`.
- **Handoffs de contexto** — `/handoff` empacota documento completo de retomada.
- **Checkpoints modulares** — snapshots de marcos em `ai-memory/CHECKPOINTS/`.
- **Workflows configuráveis** — perfis por tipo de projeto e por camada (frontend/backend/database).

---

## Início rápido

| Quando | Comando | O que faz |
|--------|---------|-----------|
| 1ª vez no projeto | `/bootstrap-memory` | Wizard + analisa repo + 1º checkpoint |
| Início de cada chat | `/init-guardian` | Carrega skill, config, regras, estado |
| Após mudança | `/sync-memory` | Reconcilia memória com código |
| Após feature/marco | `/checkpoint [slug]` | Snapshot datado |
| Antes de mudança arriscada | `/impact` | Análise de raio de impacto |
| Antes de encerrar chat | `/handoff [slug]` | Pacote de retomada |
| Health check periódico | `/audit-architecture` | Desvios + anti-padrões |

---

## Comandos

| Comando | Argumento | Propósito |
|---------|-----------|-----------|
| [`/init-guardian`](commands/init-guardian.md) | — | Ritual de início de chat |
| [`/bootstrap-memory`](commands/bootstrap-memory.md) | — | Wizard único de setup |
| [`/sync-memory`](commands/sync-memory.md) | — | Reconcilia memória com código |
| [`/checkpoint`](commands/checkpoint.md) | `[slug]` | Snapshot de marco |
| [`/impact`](commands/impact.md) | `[descrição\|paths]` | Raio de impacto (9 eixos) |
| [`/handoff`](commands/handoff.md) | `[slug]` | Pacote de retomada de fim de chat |
| [`/audit-architecture`](commands/audit-architecture.md) | — | Desvios + anti-padrões |
| [`/use-profile`](commands/use-profile.md) | `<nome>` | Aplica perfil global |
| [`/use-layer-profile`](commands/use-layer-profile.md) | `<layer> <nome>` | Aplica perfil de camada |
| [`/create-profile`](commands/create-profile.md) | `<escopo> <nome>` | Cria novo perfil |
| [`/export-config`](commands/export-config.md) | — | Empacota config + perfis (YAML) |
| [`/import-config`](commands/import-config.md) | `<caminho>` | Carrega pacote de config |

---

## Perfis

### Global
| Perfil | Quando usar |
|--------|-------------|
| [mobile-startup](ai-memory/PROFILES/mobile-startup.md) | Mobile ship-fast, abstrações enxutas |
| [enterprise-backend](ai-memory/PROFILES/enterprise-backend.md) | Backend longevo, vários times, contratos estritos |
| [indie-game](ai-memory/PROFILES/indie-game.md) | Jogo pequeno, velocidade de iteração primeiro |
| [saas-platform](ai-memory/PROFILES/saas-platform.md) | SaaS multi-tenant, billing/limites, API versionada |
| [ai-product](ai-memory/PROFILES/ai-product.md) | Núcleo LLM/ML, versionamento de prompt, evals |
| [clean-architecture](ai-memory/PROFILES/clean-architecture.md) | Clean/Hexagonal estrita, domínio no centro |
| [minimal](ai-memory/PROFILES/minimal.md) | Scripts, protótipos, repos descartáveis |

### Frontend
[flutter-clean](ai-memory/PROFILES/FRONTEND/flutter-clean.md) · [react-modern](ai-memory/PROFILES/FRONTEND/react-modern.md) · [mobile-minimal](ai-memory/PROFILES/FRONTEND/mobile-minimal.md) · [game-ui](ai-memory/PROFILES/FRONTEND/game-ui.md)

### Backend
[node-clean](ai-memory/PROFILES/BACKEND/node-clean.md) · [nest-enterprise](ai-memory/PROFILES/BACKEND/nest-enterprise.md) · [microservices](ai-memory/PROFILES/BACKEND/microservices.md) · [realtime-server](ai-memory/PROFILES/BACKEND/realtime-server.md)

### Database
[postgres-scalable](ai-memory/PROFILES/DATABASE/postgres-scalable.md) · [mongodb-flex](ai-memory/PROFILES/DATABASE/mongodb-flex.md) · [redis-cache](ai-memory/PROFILES/DATABASE/redis-cache.md) · [event-store](ai-memory/PROFILES/DATABASE/event-store.md)

Criar novo: `/create-profile <global|frontend|backend|database> <nome>`.

---

## Configuração

Config de runtime em `ai-memory/CORE/PROJECT_CONFIG.md` (gerado por `/bootstrap-memory`). Controla:

- idioma de documentação, idioma de código, política de comentários
- perfil global ativo + perfis por camada ativos
- rigidez arquitetural (Flexível / Moderada / Estrita / Extrema)
- nível de anti-alucinação (Básico / Alto / Paranoico)
- checkpoints automáticos, handoff automático, rastreamento de impacto, rastreamento de débito técnico
- regras customizadas

Modificado por `/use-profile`, `/use-layer-profile`, `/import-config`, ou edição direta.

---

## Workflow diário

```
INÍCIO DE CHAT      → /init-guardian
PLANEJAR MUDANÇA    → /impact
CODAR               → (trabalho)
APÓS MUDANÇA        → /sync-memory
APÓS FEATURE        → /checkpoint
PERIODICAMENTE      → /audit-architecture
FIM DE CHAT         → /handoff
```

---

## Protocolo anti-alucinação

Codificado em `ai-memory/CORE/AI_RULES.md`. IA NUNCA inventa endpoints, tabelas, serviços, dependências ou regras de negócio. Em caso de incerteza, marca:

```
UNKNOWN — TODO INVESTIGATE
  context: <o que estava sendo respondido>
  needed: <info que resolveria>
  candidates: <onde procurar>
```

Toda afirmação rastreável até código real ou memória persistente.

---

## Rastreamento de impacto

Toda mudança analisada em nove eixos:

`direto` · `indireto` · `arquitetural` · `contrato` · `API` · `database` · `auth` · `websocket/evento` · `dependência`

Saídas em `ai-memory/REPORTS/impact-<data>-<slug>.md`.

---

## Estrutura do repositório

```
.
├── .claude-plugin/
│   ├── plugin.json          manifesto do plugin
│   └── marketplace.json     manifesto do marketplace
├── commands/                12 slash commands nativos do Claude Code
├── skills/
│   └── guardian/SKILL.md    skill principal (carrega em sessões Guardian)
├── ai-memory/               TEMPLATE — copiado pro projeto-alvo no bootstrap
│   ├── CORE/                manifesto, config, regras, estado
│   ├── MODULES/             um arquivo por módulo
│   ├── API/                 contratos públicos (HTTP, gRPC, CLI, eventos)
│   ├── DATABASE/            schemas + notas de migração
│   ├── FLOWS/               fluxos críticos ponta-a-ponta
│   ├── DECISIONS/           ADRs
│   ├── CHECKPOINTS/         snapshots datados de marcos
│   ├── REPORTS/             saídas de impact / audit / handoff
│   ├── COMMANDS/            docs internos dos comandos (referência)
│   ├── SKILLS/guardian.md   doc interno da skill (referência)
│   └── PROFILES/            perfis global + FRONTEND/ + BACKEND/ + DATABASE/
└── README.md
```

> `commands/` e `skills/` são a superfície do plugin (lidas pelo Claude Code).
> `ai-memory/` é template instalado no projeto-alvo via `/bootstrap-memory`.

---

## Objetivo final

Fazer o projeto permanecer compreensível mesmo após resets de contexto, troca de IA, longa inatividade e grande crescimento arquitetural.

Sistema autoexplicativo. Arquitetura modular pronta para IA. Ambiente de engenharia persistente.

---

## Contribuir

PRs bem-vindos. Para criar/ajustar profiles, edite `ai-memory/PROFILES/`. Para criar/ajustar comandos, edite `commands/` (frontmatter YAML + corpo Markdown).

Autor: **PedroVikk** · Repo: https://github.com/PedroVikk/Project-Memory-Guardian

---
---

# 🇺🇸 English Version

Turns any project into a **self-explanatory, AI-resilient, context-resilient, modular** engineering environment that survives chat resets, AI swaps, and long inactivity.

## Table of Contents

- [Installation](#installation)
- [How It Works](#how-it-works)
- [Quick Start](#quick-start)
- [Commands](#commands)
- [Profiles](#profiles)
- [Configuration](#configuration)
- [Daily Workflow](#daily-workflow)
- [Anti-Hallucination](#anti-hallucination-protocol)
- [Impact Tracking](#impact-tracking)
- [Repository Layout](#repository-layout)

---

## Installation

### Via marketplace (recommended)

Inside Claude Code, in any project:

```
/plugin marketplace add PedroVikk/Project-Memory-Guardian
/plugin install project-memory-guardian@Project-Memory-Guardian
```

To update later:

```
/plugin marketplace update Project-Memory-Guardian
```

### Manual (local marketplace)

```powershell
git clone https://github.com/PedroVikk/Project-Memory-Guardian.git C:\plugins\guardian
```

In Claude Code:

```
/plugin marketplace add C:\plugins\guardian
/plugin install project-memory-guardian@Project-Memory-Guardian
```

### First time in target project

```
/bootstrap-memory     # 10-question wizard + repo analysis + first checkpoint
/init-guardian        # loads skill at start of every chat
```

---

## How It Works

Guardian has two layers:

1. **Plugin** (this repo) — slash commands + `guardian` skill loaded by Claude Code.
2. **`ai-memory/` template** — folder tree + markdown files that `/bootstrap-memory` copies into the target project. Becomes the persistent knowledge base for that project.

Any AI assistant (Claude, Copilot, Cursor, ChatGPT, ...) that reads `ai-memory/` resumes the project with full context — architecture, conventions, current state, open risks, pending work.

### Guarantees
- **Persistent memory** — survives chats, models, weeks of silence.
- **Anti-hallucination** — facts come from real code or memory; never invented.
- **Impact tracking** — every change traced across direct, indirect, architectural, contract, API, DB, auth, event, dependency axes.
- **Architectural consistency** — layer rules, conventions, language posture enforced.
- **Multi-AI continuity** — any assistant picks up via `/init-guardian`.
- **Context handoffs** — `/handoff` packages a complete resumption document.
- **Modular checkpoints** — milestone snapshots under `ai-memory/CHECKPOINTS/`.
- **Configurable workflows** — profiles per project type and per layer.

---

## Quick Start

| When | Command | What it does |
|------|---------|--------------|
| First time in project | `/bootstrap-memory` | Wizard + repo analysis + first checkpoint |
| Start of every chat | `/init-guardian` | Loads skill, config, rules, state |
| After change | `/sync-memory` | Reconcile memory with code |
| After feature/milestone | `/checkpoint [slug]` | Dated snapshot |
| Before risky change | `/impact` | Blast-radius analysis |
| Before ending chat | `/handoff [slug]` | Resumption packet |
| Periodic health check | `/audit-architecture` | Drift + anti-patterns |

---

## Commands

| Command | Argument | Purpose |
|---------|----------|---------|
| [`/init-guardian`](commands/init-guardian.md) | — | Start of chat ritual |
| [`/bootstrap-memory`](commands/bootstrap-memory.md) | — | One-time setup wizard |
| [`/sync-memory`](commands/sync-memory.md) | — | Reconcile memory with code |
| [`/checkpoint`](commands/checkpoint.md) | `[slug]` | Milestone snapshot |
| [`/impact`](commands/impact.md) | `[description\|paths]` | Blast-radius (9 axes) |
| [`/handoff`](commands/handoff.md) | `[slug]` | End-of-chat resumption packet |
| [`/audit-architecture`](commands/audit-architecture.md) | — | Drift + anti-pattern audit |
| [`/use-profile`](commands/use-profile.md) | `<name>` | Apply global profile |
| [`/use-layer-profile`](commands/use-layer-profile.md) | `<layer> <name>` | Apply layer profile |
| [`/create-profile`](commands/create-profile.md) | `<scope> <name>` | Author a new profile |
| [`/export-config`](commands/export-config.md) | — | Bundle config + profiles (YAML) |
| [`/import-config`](commands/import-config.md) | `<path>` | Load a config bundle |

---

## Profiles

### Global
| Profile | Use when |
|---------|----------|
| [mobile-startup](ai-memory/PROFILES/mobile-startup.md) | Ship-fast mobile, lean abstractions |
| [enterprise-backend](ai-memory/PROFILES/enterprise-backend.md) | Long-lived backend, many teams, strict contracts |
| [indie-game](ai-memory/PROFILES/indie-game.md) | Small game project, iteration speed first |
| [saas-platform](ai-memory/PROFILES/saas-platform.md) | Multi-tenant SaaS, billing/limits, versioned API |
| [ai-product](ai-memory/PROFILES/ai-product.md) | LLM/ML core, prompt versioning, evals |
| [clean-architecture](ai-memory/PROFILES/clean-architecture.md) | Strict Clean/Hexagonal, domain-centric |
| [minimal](ai-memory/PROFILES/minimal.md) | Scripts, prototypes, throwaway repos |

### Frontend
[flutter-clean](ai-memory/PROFILES/FRONTEND/flutter-clean.md) · [react-modern](ai-memory/PROFILES/FRONTEND/react-modern.md) · [mobile-minimal](ai-memory/PROFILES/FRONTEND/mobile-minimal.md) · [game-ui](ai-memory/PROFILES/FRONTEND/game-ui.md)

### Backend
[node-clean](ai-memory/PROFILES/BACKEND/node-clean.md) · [nest-enterprise](ai-memory/PROFILES/BACKEND/nest-enterprise.md) · [microservices](ai-memory/PROFILES/BACKEND/microservices.md) · [realtime-server](ai-memory/PROFILES/BACKEND/realtime-server.md)

### Database
[postgres-scalable](ai-memory/PROFILES/DATABASE/postgres-scalable.md) · [mongodb-flex](ai-memory/PROFILES/DATABASE/mongodb-flex.md) · [redis-cache](ai-memory/PROFILES/DATABASE/redis-cache.md) · [event-store](ai-memory/PROFILES/DATABASE/event-store.md)

Create new: `/create-profile <global|frontend|backend|database> <name>`.

---

## Configuration

Runtime config lives in `ai-memory/CORE/PROJECT_CONFIG.md` (generated by `/bootstrap-memory`). Controls:

- documentation language, code language, comment policy
- active global profile + active per-layer profiles
- architectural strictness (Flexible / Moderate / Strict / Extreme)
- anti-hallucination level (Basic / High / Paranoid)
- automatic checkpoints, automatic handoff, impact tracking, debt tracking
- custom rules

Modified by `/use-profile`, `/use-layer-profile`, `/import-config`, or direct edit.

---

## Daily Workflow

```
START CHAT      → /init-guardian
PLAN CHANGE     → /impact
CODE            → (work)
AFTER CHANGE    → /sync-memory
AFTER FEATURE   → /checkpoint
PERIODICALLY    → /audit-architecture
END CHAT        → /handoff
```

---

## Anti-Hallucination Protocol

Codified in `ai-memory/CORE/AI_RULES.md`. The AI must NEVER invent endpoints, tables, services, dependencies, or business rules. When uncertain, it marks:

```
UNKNOWN — TODO INVESTIGATE
  context: <what was being answered>
  needed: <info that would resolve it>
  candidates: <where to look>
```

All claims trace back to real code or persistent memory.

---

## Impact Tracking

Every change analyzed across nine axes:

`direct` · `indirect` · `architectural` · `contract` · `API` · `database` · `auth` · `websocket/event` · `dependency`

Outputs land in `ai-memory/REPORTS/impact-<date>-<slug>.md`.

---

## Repository Layout

```
.
├── .claude-plugin/
│   ├── plugin.json          plugin manifest
│   └── marketplace.json     marketplace manifest
├── commands/                12 native Claude Code slash commands
├── skills/
│   └── guardian/SKILL.md    main skill (loads in Guardian sessions)
├── ai-memory/               TEMPLATE — copied to target project on bootstrap
│   ├── CORE/                manifest, config, rules, state
│   ├── MODULES/             one file per module
│   ├── API/                 public contracts (HTTP, gRPC, CLI, events)
│   ├── DATABASE/            schemas + migration notes
│   ├── FLOWS/               end-to-end critical flows
│   ├── DECISIONS/           ADRs
│   ├── CHECKPOINTS/         dated milestone snapshots
│   ├── REPORTS/             impact / audit / handoff outputs
│   ├── COMMANDS/            in-project command docs (reference)
│   ├── SKILLS/guardian.md   in-project skill doc (reference)
│   └── PROFILES/            global + FRONTEND/ + BACKEND/ + DATABASE/
└── README.md
```

> `commands/` and `skills/` are the plugin surface (loaded by Claude Code).
> `ai-memory/` is the template installed into the target project via `/bootstrap-memory`.

---

## Final Objective

Make the project remain understandable even after context resets, AI swaps, long inactivity, and large architectural growth.

A self-explanatory system. A modular AI-ready architecture. A persistent engineering environment.

---

## Contributing

PRs welcome. Edit `ai-memory/PROFILES/` to add/adjust profiles. Edit `commands/` (YAML frontmatter + Markdown body) to add/adjust slash commands.

Author: **PedroVikk** · Repo: https://github.com/PedroVikk/Project-Memory-Guardian
