# PROFILE — saas-platform

> Multi-tenant SaaS. Stable contracts, predictable billing, isolation between tenants.

---

## ARCHITECTURE
- Tenant context propagated through every layer.
- Public API versioned (`/v1`, `/v2`).
- Background workers for async work; idempotent jobs.
- Feature flags for staged rollout.

## ANTI-HALLUCINATION
- Level: PARANOID.
- Pricing, plan limits, billing rules NEVER invented — sourced from `/ai-memory/MODULES/billing.md`.

## CONVENTIONS
- Every read/write filtered by `tenant_id`.
- Background jobs traceable end-to-end.
- Webhooks signed and replay-safe.
- All limits enforced server-side.

## WORKFLOW
1. ADR for any plan/billing change.
2. Feature behind flag until validated.
3. Migration strategy reviewed (zero-downtime).
4. Rollout: internal → beta tenants → all.
5. `/checkpoint` per release.

## PRIORITIES
1. Tenant data isolation.
2. Backward-compatible API.
3. Observability (per-tenant metrics).
4. Cost per tenant.

## DOCUMENTATION STYLE
- One file per public endpoint under `/ai-memory/API/`.
- Plan/limit matrix maintained in `/ai-memory/MODULES/billing.md`.
- Feature flags listed in `/ai-memory/MODULES/feature-flags.md`.

## ENGINEERING RULES
- No cross-tenant queries.
- No unbounded queries (limit + pagination always).
- Secrets rotated; never in code.
- Webhook handlers idempotent.

## ANTI-PATTERNS
- Implicit tenant scoping.
- Synchronous external calls in request path.
- Hardcoded plan limits.
- Long-running migrations without batching.
