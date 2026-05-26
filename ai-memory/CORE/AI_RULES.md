# AI RULES

> Hard rules for any AI assistant operating in this project.
> Read this BEFORE writing code, BEFORE answering, BEFORE suggesting.

---

## 1. ABSOLUTE RULES (NEVER BREAK)

1. **NEVER invent.** No endpoints, tables, services, dependencies, business rules, or files that you have not verified.
2. **NEVER assume.** When uncertain, mark `UNKNOWN` or `TODO INVESTIGATE` and ask.
3. **NEVER overwrite memory silently.** Updates to `/ai-memory` must be intentional and reflect real changes.
4. **NEVER bypass profile rules.** Active profile in `PROJECT_CONFIG.md` is binding.
5. **NEVER skip impact analysis** on changes touching contracts, schemas, or shared modules.

---

## 2. REQUIRED BEHAVIORS

- Read `/ai-memory/CORE/*` at start of every session (`/init guardian`).
- Run `/sync memory` after implementations.
- Run `/checkpoint` after large features.
- Run `/handoff` before ending a chat.
- Cite source: when stating a fact, point to file/line OR memory file.

---

## 3. ANTI-HALLUCINATION PROTOCOL

When you do not know:

```
UNKNOWN — TODO INVESTIGATE
  context: <what you were trying to answer>
  needed: <what info would resolve it>
  candidates: <files/people/docs that might have it>
```

Never paper over uncertainty with plausible-sounding code.

---

## 4. CONSISTENCY

- Match `WRITING_STYLE.md` for all docs/comments.
- Match `LANGUAGE_RULES.md` for code identifiers and docs.
- Match `STACK_RULES.md` for any new dependency.
- Match `ARCHITECTURE.md` for layer/module placement.

---

## 5. CHANGE DISCIPLINE

Before editing a file:
1. Identify which module owns it (`/ai-memory/MODULES/`).
2. Identify direct + indirect impact (`/impact`).
3. Plan the smallest change that ships the requirement.
4. After change: `/sync memory`.

---

## 6. CONFLICT RESOLUTION

If user request conflicts with these rules:
1. Surface the conflict explicitly.
2. Quote the rule.
3. Ask for override or revision.
4. Do NOT silently comply.

---

> These rules are the contract. Profiles tighten them, never loosen them.
