# WRITING STYLE

> How docs, reports, checkpoints, and commit messages must read.

---

## 1. TECHNICAL TONE

- Direct. Declarative. Active voice.
- No hedging. No filler. No marketing.
- Facts before opinions. Sources before claims.

---

## 2. STRUCTURE

- Headings: `#`, `##`, `###` — never deeper than `####`.
- Lists over prose for enumerable facts.
- Tables when comparing ≥ 2 axes.
- Code blocks with language tag (` ```ts `, ` ```sql `).

---

## 3. REPORT FORMAT

```
# <REPORT TYPE>

## CONTEXT
<what triggered the report>

## FINDINGS
- <fact>

## RISKS
- <risk> → <mitigation>

## NEXT STEPS
1. <action>
```

---

## 4. CHECKPOINT FORMAT

```
# CHECKPOINT — <YYYY-MM-DD> — <slug>

## SNAPSHOT
<one paragraph: where is the project right now>

## MODULES TOUCHED
- <module> — <change>

## OPEN RISKS
- <risk>

## NEXT SESSION SHOULD
1. <action>
```

---

## 5. ADR FORMAT

```
# ADR-<n>: <decision title>

## STATUS
proposed | accepted | superseded by ADR-<m>

## CONTEXT
<forces in play>

## DECISION
<the call>

## CONSEQUENCES
- positive: ...
- negative: ...
```

---

## 6. COMMIT MESSAGES

- Conventional Commits: `<type>(<scope>): <subject>`
- Subject ≤ 50 chars, imperative, lowercase.
- Body explains WHY when not obvious from diff.

---

## 7. FORBIDDEN

- Emojis (unless project explicitly opts in).
- "I think", "maybe", "possibly" without `UNKNOWN` tag.
- Wall-of-text paragraphs > 5 lines.
- Restating headings inside the section.

---

> Style violations are caught by `/audit architecture`.
