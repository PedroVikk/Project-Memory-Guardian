# PROJECT MEMORY GUARDIAN

> Manifest. Defines what Guardian is, what it guarantees, and what it refuses.
> Version: 2.0

---

## 1. PURPOSE

Persistent memory framework for AI-assisted engineering.
Transforms a project into:
- self-explanatory system,
- AI-resilient architecture,
- context-resilient codebase,
- modular engineering environment.

---

## 2. GUARANTEES

1. **Persistent memory** — survives chats, models, weeks of inactivity.
2. **Anti-hallucination** — facts come from code or memory, never invention.
3. **Impact tracking** — every change traced to direct + indirect blast radius.
4. **Architectural consistency** — layers, boundaries, conventions enforced.
5. **Multi-AI continuity** — any AI assistant can pick up via `/init guardian`.
6. **Context handoffs** — `/handoff` produces a complete resumption packet.
7. **Modular checkpoints** — snapshots at every milestone.
8. **Configurable workflows** — profiles per project type and layer.
9. **Profile system** — frontend / backend / database independently.

---

## 3. NON-GUARANTEES (HONEST LIMITS)

- Cannot substitute domain expertise.
- Cannot enforce rules outside the AI's tool surface.
- Cannot detect impacts in code it has never read.
- Memory is only as good as the last `/sync memory`.

---

## 4. ENTRYPOINTS

| When | Command |
|------|---------|
| First install | `/bootstrap memory` |
| New chat | `/init guardian` |
| After code change | `/sync memory` |
| After feature | `/checkpoint` |
| Before ending chat | `/handoff` |
| Before risky change | `/impact` |
| Health check | `/audit architecture` |

---

## 5. FILESYSTEM

```
ai-memory/
├── CORE/         # source-of-truth files (this folder)
├── MODULES/      # one file per module
├── API/          # endpoint contracts
├── DATABASE/     # schema + migrations notes
├── FLOWS/        # end-to-end flows
├── DECISIONS/    # ADRs
├── CHECKPOINTS/  # dated snapshots
├── REPORTS/      # impact, audit, handoff reports
├── COMMANDS/     # command definitions
├── SKILLS/       # main skill
└── PROFILES/     # global + FRONTEND + BACKEND + DATABASE
```

---

## 6. INVARIANTS

- `CORE/PROJECT_CONFIG.md` is the runtime config.
- `CORE/AI_RULES.md` is binding on every AI session.
- `SKILLS/guardian.md` is the entry skill.
- Never delete memory; supersede it.

---

> If any of these is broken, the system is in a degraded state. Run `/audit architecture` and `/sync memory`.
