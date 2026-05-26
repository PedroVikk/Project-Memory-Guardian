# PROFILE — ai-product

> Product whose core value comes from an LLM or ML model. Prompt/model versioning, eval, cost discipline.

---

## ARCHITECTURE
- Clear boundary: `model layer` vs `application layer`.
- All model calls go through a single client (retries, timeouts, logging).
- Prompts versioned in code or in a registry (never inline strings outside the prompt module).
- Evals as first-class CI.

## ANTI-HALLUCINATION
- Level: PARANOID.
- Model behavior claims sourced from eval results, not memory.

## CONVENTIONS
- One prompt = one file with id, version, template, expected I/O schema.
- Tools / function calls declared centrally.
- Streaming responses handled by dedicated module.
- Token usage logged per request.

## WORKFLOW
1. Define eval before changing a prompt.
2. Change prompt.
3. Run eval suite.
4. Compare metrics (quality, cost, latency).
5. Ship if regression-free. ADR if behavior shift.

## PRIORITIES
1. Output quality on eval suite.
2. Cost per request.
3. Latency (p50, p95).
4. Safety (refusal accuracy, PII handling).

## DOCUMENTATION STYLE
- `/ai-memory/MODULES/prompts.md` — registry index.
- `/ai-memory/MODULES/evals.md` — eval suite map.
- ADRs for model swaps, provider changes, prompt redesigns.

## ENGINEERING RULES
- No raw API keys in code.
- Provider client is mockable for tests.
- Tool definitions match real implementations (no orphan tools).
- Prompt token count budgeted.

## ANTI-PATTERNS
- Inline prompt strings scattered through codebase.
- Untested prompt changes shipped on vibe.
- Silent fallback to a cheaper model without metric tracking.
- No cap on max tokens / cost per request.
