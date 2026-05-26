# Project Memory Guardian

> **Versão 2.0** — framework de memória persistente para engenharia de software assistida por IA.
>
> 🇧🇷 **Português abaixo** · 🇺🇸 [English version below](#english-version)

---

# 🇧🇷 Versão em Português

Transforma qualquer projeto em um ambiente de engenharia **autoexplicativo, resiliente a IA, resiliente a contexto e modular** que sobrevive a resets de chat, troca de IA e longos períodos de inatividade.

---

## Instalação (plugin Claude Code)

Em qualquer projeto, dentro do Claude Code:

```
/plugin marketplace add PedroVikk/Project-Memory-Guardian
/plugin install project-memory-guardian@Project-Memory-Guardian
```

Em seguida:

```
/bootstrap-memory     # primeira vez no projeto (wizard + analisa repo)
/init-guardian        # início de cada chat
```

Comandos ficam disponíveis como slash commands nativos (`/init-guardian`, `/sync-memory`, `/checkpoint`, `/impact`, `/handoff`, ...).

### Instalação manual (sem marketplace)

```powershell
git clone https://github.com/PedroVikk/Project-Memory-Guardian.git
# adicione o caminho clonado como marketplace local:
# /plugin marketplace add <caminho-local>
```

---

## O que faz

Guardian instala uma camada de conhecimento `/ai-memory/` ao lado do código. Qualquer assistente de IA (Claude, Copilot, Cursor, ChatGPT, ...) lê no início da sessão e retoma com contexto completo do projeto — arquitetura, convenções, estado atual, riscos abertos, trabalho pendente.

### Garantias
- **Memória persistente** — sobrevive a chats, modelos, semanas de silêncio.
- **Anti-alucinação** — fatos vêm do código real ou da memória; nunca inventados.
- **Rastreamento de impacto** — toda mudança rastreada até o raio de impacto direto + indireto.
- **Consistência arquitetural** — regras de camadas, convenções, idioma aplicados.
- **Continuidade multi-IA** — qualquer assistente assume via `/init-guardian`.
- **Handoffs de contexto** — `/handoff` empacota documento completo de retomada.
- **Checkpoints modulares** — snapshots de marcos em `/ai-memory/CHECKPOINTS/`.
- **Workflows configuráveis** — perfis por tipo de projeto e por camada (frontend/backend/database).

---

## Sistema de arquivos

```
ai-memory/
├── CORE/         arquivos fonte da verdade (manifesto, config, regras, estado)
├── MODULES/      um arquivo por módulo
├── API/          contratos públicos (HTTP, gRPC, CLI, eventos)
├── DATABASE/     schemas + notas de migração
├── FLOWS/        fluxos críticos ponta-a-ponta
├── DECISIONS/    ADRs
├── CHECKPOINTS/  snapshots datados de marcos
├── REPORTS/      saídas de impacto / audit / handoff
├── COMMANDS/     definições de comandos
├── SKILLS/       skill principal (guardian.md)
└── PROFILES/
    ├── *.md             perfis globais
    ├── FRONTEND/*.md    perfis frontend
    ├── BACKEND/*.md     perfis backend
    └── DATABASE/*.md    perfis database
```

---

## Início rápido

### 1. Primeira vez no projeto

```
/bootstrap-memory
```

Executa wizard de setup com 10 perguntas, escolhe perfis, analisa o repo, gera docs modulares, escreve primeiro checkpoint.

### 2. Início de cada novo chat

```
/init-guardian
```

Carrega skill, config, regras, estado atual, último checkpoint. IA confirma com uma linha:
`Guardian active — profile: <nome> — last checkpoint: <data-slug>`.

### 3. Após qualquer mudança relevante

```
/sync-memory
```

Detecta diffs, atualiza módulos donos, propaga impactos indiretos, adiciona ao changelog.

### 4. Após feature / marco

```
/checkpoint
```

Escreve snapshot datado: estado, pontos frágeis, riscos abertos, próximos passos.

### 5. Antes de encerrar o chat

```
/handoff
```

Produz pacote de retomada para que a próxima sessão não perca contexto.

### 6. Antes de mudanças arriscadas

```
/impact
```

Expõe raio de impacto em deps diretas, contratos, API, DB, auth, eventos, dependências.

### 7. Health check periódico

```
/audit-architecture
```

Compara código real vs memória persistente; sinaliza desvios, anti-padrões, violações.

---

## Comandos

| Comando | Propósito |
|---------|-----------|
| [`/init-guardian`](ai-memory/COMMANDS/init-guardian.md) | Ritual de início de chat |
| [`/bootstrap-memory`](ai-memory/COMMANDS/bootstrap-memory.md) | Wizard único de setup |
| [`/sync-memory`](ai-memory/COMMANDS/sync-memory.md) | Reconcilia memória com código |
| [`/checkpoint`](ai-memory/COMMANDS/checkpoint.md) | Snapshot de marco |
| [`/impact`](ai-memory/COMMANDS/impact.md) | Análise de raio de impacto |
| [`/handoff`](ai-memory/COMMANDS/handoff.md) | Pacote de retomada de fim de chat |
| [`/audit-architecture`](ai-memory/COMMANDS/audit-architecture.md) | Auditoria de desvios + anti-padrões |
| [`/use-profile`](ai-memory/COMMANDS/use-profile.md) | Aplica perfil global |
| [`/use-layer-profile`](ai-memory/COMMANDS/use-layer-profile.md) | Aplica perfil frontend/backend/database |
| [`/create-profile`](ai-memory/COMMANDS/create-profile.md) | Cria novo perfil |
| [`/export-config`](ai-memory/COMMANDS/export-config.md) | Empacota config + perfis |
| [`/import-config`](ai-memory/COMMANDS/import-config.md) | Carrega pacote de config |

---

## Perfis

### Global
| Perfil | Quando usar |
|--------|-------------|
| [mobile-startup](ai-memory/PROFILES/mobile-startup.md) | Mobile ship-fast, abstrações enxutas |
| [enterprise-backend](ai-memory/PROFILES/enterprise-backend.md) | Backend longevo, vários times, contratos estritos |
| [indie-game](ai-memory/PROFILES/indie-game.md) | Jogo pequeno, velocidade de iteração primeiro |
| [saas-platform](ai-memory/PROFILES/saas-platform.md) | SaaS multi-tenant, billing/limites, API versionada |
| [ai-product](ai-memory/PROFILES/ai-product.md) | Núcleo LLM/ML, versionamento de prompt, evals, disciplina de custo |
| [clean-architecture](ai-memory/PROFILES/clean-architecture.md) | Clean/Hexagonal estrita, domínio no centro |
| [minimal](ai-memory/PROFILES/minimal.md) | Scripts, protótipos, repos descartáveis |

### Frontend
[flutter-clean](ai-memory/PROFILES/FRONTEND/flutter-clean.md) · [react-modern](ai-memory/PROFILES/FRONTEND/react-modern.md) · [mobile-minimal](ai-memory/PROFILES/FRONTEND/mobile-minimal.md) · [game-ui](ai-memory/PROFILES/FRONTEND/game-ui.md)

### Backend
[node-clean](ai-memory/PROFILES/BACKEND/node-clean.md) · [nest-enterprise](ai-memory/PROFILES/BACKEND/nest-enterprise.md) · [microservices](ai-memory/PROFILES/BACKEND/microservices.md) · [realtime-server](ai-memory/PROFILES/BACKEND/realtime-server.md)

### Database
[postgres-scalable](ai-memory/PROFILES/DATABASE/postgres-scalable.md) · [mongodb-flex](ai-memory/PROFILES/DATABASE/mongodb-flex.md) · [redis-cache](ai-memory/PROFILES/DATABASE/redis-cache.md) · [event-store](ai-memory/PROFILES/DATABASE/event-store.md)

---

## Configuração

Config de runtime em [ai-memory/CORE/PROJECT_CONFIG.md](ai-memory/CORE/PROJECT_CONFIG.md). Controla:

- idioma de documentação, idioma de código, política de comentários
- perfil global ativo + perfis por camada ativos
- rigidez arquitetural (Flexível / Moderada / Estrita / Extrema)
- nível de anti-alucinação (Básico / Alto / Paranoico)
- checkpoints automáticos, handoff automático, rastreamento de impacto, rastreamento de débito
- regras customizadas

Gerado por `/bootstrap-memory`. Modificado por `/use-profile`, `/use-layer-profile`, ou edição direta.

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

Codificado em [ai-memory/CORE/AI_RULES.md](ai-memory/CORE/AI_RULES.md). IA NUNCA inventa endpoints, tabelas, serviços, dependências ou regras de negócio. Em caso de incerteza, marca:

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

direto · indireto · arquitetural · contrato · API · database · auth · websocket/evento · dependência

Saídas em `/ai-memory/REPORTS/impact-<data>-<slug>.md`.

---

## Objetivo final

Fazer o projeto permanecer compreensível mesmo após:
- resets de contexto,
- troca de IA,
- longa inatividade,
- grande crescimento arquitetural.

Sistema autoexplicativo. Arquitetura modular pronta para IA. Ambiente de engenharia persistente.

---

## Arquivos importantes

- [ai-memory/SKILLS/guardian.md](ai-memory/SKILLS/guardian.md) — skill principal
- [ai-memory/CORE/PROJECT_MEMORY_GUARDIAN.md](ai-memory/CORE/PROJECT_MEMORY_GUARDIAN.md) — manifesto
- [ai-memory/CORE/AI_RULES.md](ai-memory/CORE/AI_RULES.md) — regras vinculantes
- [ai-memory/CORE/PROJECT_CONFIG.md](ai-memory/CORE/PROJECT_CONFIG.md) — config de runtime

---
---

# 🇺🇸 English Version

Transforms any project into a **self-explanatory, AI-resilient, context-resilient, modular** engineering environment that survives chat resets, AI swaps, and long inactivity.

---

## Installation (Claude Code plugin)

Inside Claude Code, in any project:

```
/plugin marketplace add PedroVikk/Project-Memory-Guardian
/plugin install project-memory-guardian@Project-Memory-Guardian
```

Then:

```
/bootstrap-memory     # first time in this project (wizard + repo analysis)
/init-guardian        # at the start of every chat
```

Commands become native slash commands (`/init-guardian`, `/sync-memory`, `/checkpoint`, `/impact`, `/handoff`, ...).

### Manual install (no marketplace)

```powershell
git clone https://github.com/PedroVikk/Project-Memory-Guardian.git
# add the local path as marketplace:
# /plugin marketplace add <local-path>
```

---

## What It Does

Guardian installs a `/ai-memory/` knowledge layer alongside your code. Any AI assistant (Claude, Copilot, Cursor, ChatGPT, ...) reads it at session start and resumes with full project context — architecture, conventions, current state, open risks, pending work.

### Guarantees
- **Persistent memory** — survives chats, models, weeks of silence.
- **Anti-hallucination** — facts must come from real code or memory; never invented.
- **Impact tracking** — every change traced to direct + indirect blast radius.
- **Architectural consistency** — layer rules, conventions, language posture enforced.
- **Multi-AI continuity** — any assistant can pick up via `/init-guardian`.
- **Context handoffs** — `/handoff` packages a complete resumption document.
- **Modular checkpoints** — milestone snapshots under `/ai-memory/CHECKPOINTS/`.
- **Configurable workflows** — profiles per project type and per layer (frontend/backend/database).

---

## Filesystem

```
ai-memory/
├── CORE/         source-of-truth files (manifest, config, rules, state)
├── MODULES/      one file per module
├── API/          public contracts (HTTP, gRPC, CLI, events)
├── DATABASE/     schemas + migration notes
├── FLOWS/        end-to-end critical flows
├── DECISIONS/    ADRs
├── CHECKPOINTS/  dated milestone snapshots
├── REPORTS/      impact / audit / handoff outputs
├── COMMANDS/     command definitions
├── SKILLS/       main skill (guardian.md)
└── PROFILES/
    ├── *.md             global profiles
    ├── FRONTEND/*.md    frontend profiles
    ├── BACKEND/*.md     backend profiles
    └── DATABASE/*.md    database profiles
```

---

## Quick Start

### 1. First time in this project

```
/bootstrap-memory
```

Runs the 10-question setup wizard, picks profiles, analyzes the repo, seeds modular docs, writes the first checkpoint.

### 2. Start of every new chat

```
/init-guardian
```

Loads skill, config, rules, current state, latest checkpoint. AI confirms with one line:
`Guardian active — profile: <name> — last checkpoint: <date-slug>`.

### 3. After any meaningful change

```
/sync-memory
```

Detects diffs, updates owning modules, propagates indirect impacts, appends to changelog.

### 4. After a feature / milestone

```
/checkpoint
```

Writes a dated snapshot: state, fragile spots, open risks, next steps.

### 5. Before ending the chat

```
/handoff
```

Produces a resumption packet so the next session loses no context.

### 6. Before risky changes

```
/impact
```

Surfaces blast radius across direct deps, contracts, API, DB, auth, events, dependencies.

### 7. Periodic health check

```
/audit-architecture
```

Compares real code vs persistent memory; flags drift, anti-patterns, violations.

---

## Commands

| Command | Purpose |
|---------|---------|
| [`/init-guardian`](ai-memory/COMMANDS/init-guardian.md) | Start of chat ritual |
| [`/bootstrap-memory`](ai-memory/COMMANDS/bootstrap-memory.md) | One-time setup wizard |
| [`/sync-memory`](ai-memory/COMMANDS/sync-memory.md) | Reconcile memory with code |
| [`/checkpoint`](ai-memory/COMMANDS/checkpoint.md) | Milestone snapshot |
| [`/impact`](ai-memory/COMMANDS/impact.md) | Blast-radius analysis |
| [`/handoff`](ai-memory/COMMANDS/handoff.md) | End-of-chat resumption packet |
| [`/audit-architecture`](ai-memory/COMMANDS/audit-architecture.md) | Drift + anti-pattern audit |
| [`/use-profile`](ai-memory/COMMANDS/use-profile.md) | Apply global profile |
| [`/use-layer-profile`](ai-memory/COMMANDS/use-layer-profile.md) | Apply frontend/backend/database profile |
| [`/create-profile`](ai-memory/COMMANDS/create-profile.md) | Author a new profile |
| [`/export-config`](ai-memory/COMMANDS/export-config.md) | Bundle config + profiles |
| [`/import-config`](ai-memory/COMMANDS/import-config.md) | Load a config bundle |

---

## Profiles

### Global
| Profile | Use when |
|---------|----------|
| [mobile-startup](ai-memory/PROFILES/mobile-startup.md) | Ship-fast mobile, lean abstractions |
| [enterprise-backend](ai-memory/PROFILES/enterprise-backend.md) | Long-lived backend, many teams, strict contracts |
| [indie-game](ai-memory/PROFILES/indie-game.md) | Small game project, iteration speed first |
| [saas-platform](ai-memory/PROFILES/saas-platform.md) | Multi-tenant SaaS, billing/limits, versioned API |
| [ai-product](ai-memory/PROFILES/ai-product.md) | LLM/ML core, prompt versioning, evals, cost discipline |
| [clean-architecture](ai-memory/PROFILES/clean-architecture.md) | Strict Clean/Hexagonal, domain-centric |
| [minimal](ai-memory/PROFILES/minimal.md) | Scripts, prototypes, throwaway repos |

### Frontend
[flutter-clean](ai-memory/PROFILES/FRONTEND/flutter-clean.md) · [react-modern](ai-memory/PROFILES/FRONTEND/react-modern.md) · [mobile-minimal](ai-memory/PROFILES/FRONTEND/mobile-minimal.md) · [game-ui](ai-memory/PROFILES/FRONTEND/game-ui.md)

### Backend
[node-clean](ai-memory/PROFILES/BACKEND/node-clean.md) · [nest-enterprise](ai-memory/PROFILES/BACKEND/nest-enterprise.md) · [microservices](ai-memory/PROFILES/BACKEND/microservices.md) · [realtime-server](ai-memory/PROFILES/BACKEND/realtime-server.md)

### Database
[postgres-scalable](ai-memory/PROFILES/DATABASE/postgres-scalable.md) · [mongodb-flex](ai-memory/PROFILES/DATABASE/mongodb-flex.md) · [redis-cache](ai-memory/PROFILES/DATABASE/redis-cache.md) · [event-store](ai-memory/PROFILES/DATABASE/event-store.md)

---

## Configuration

All runtime config lives in [ai-memory/CORE/PROJECT_CONFIG.md](ai-memory/CORE/PROJECT_CONFIG.md). It controls:

- documentation language, code language, comment policy
- active global profile + active per-layer profiles
- architectural strictness (Flexible / Moderate / Strict / Extreme)
- anti-hallucination level (Basic / High / Paranoid)
- automatic checkpoints, automatic handoff, impact tracking, debt tracking
- custom rules

Generated by `/bootstrap-memory`. Modified by `/use-profile`, `/use-layer-profile`, or direct edit.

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

Codified in [ai-memory/CORE/AI_RULES.md](ai-memory/CORE/AI_RULES.md). The AI must NEVER invent endpoints, tables, services, dependencies, or business rules. When uncertain, it marks:

```
UNKNOWN — TODO INVESTIGATE
  context: <what was being answered>
  needed: <info that would resolve it>
  candidates: <where to look>
```

All claims trace back to real code or persistent memory.

---

## Impact Tracking

Every change is analyzed across nine axes:

direct · indirect · architectural · contract · API · database · auth · websocket/event · dependency

Outputs land in `/ai-memory/REPORTS/impact-<date>-<slug>.md`.

---

## Final Objective

Make this project remain understandable even after:
- context resets,
- AI swaps,
- long inactivity,
- large architectural growth.

A self-explanatory system. A modular AI-ready architecture. A persistent engineering environment.

---

## Files of Note

- [ai-memory/SKILLS/guardian.md](ai-memory/SKILLS/guardian.md) — main skill
- [ai-memory/CORE/PROJECT_MEMORY_GUARDIAN.md](ai-memory/CORE/PROJECT_MEMORY_GUARDIAN.md) — manifest
- [ai-memory/CORE/AI_RULES.md](ai-memory/CORE/AI_RULES.md) — binding rules
- [ai-memory/CORE/PROJECT_CONFIG.md](ai-memory/CORE/PROJECT_CONFIG.md) — runtime config
