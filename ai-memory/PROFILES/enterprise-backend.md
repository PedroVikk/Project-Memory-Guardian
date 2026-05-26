# PROFILE — enterprise-backend

> Long-lived backend serving many teams. Strict contracts, deep observability, defensive design.

---

## ARCHITECTURE
- Layered: `controller / service / repository / domain`.
- Hexagonal where external integrations exist.
- DTOs at every boundary. No leaking entities to HTTP.
- Dependency injection mandatory.

## ANTI-HALLUCINATION
- Level: PARANOID.
- No endpoint, table, or DTO field referenced without source file path.

## CONVENTIONS
- One service per use case.
- Repositories own all DB access.
- Errors typed; no untyped throws across boundaries.
- Logs structured (JSON), trace-id propagated.

## WORKFLOW
1. ADR for any new module / contract.
2. Define DTO + types.
3. Implement service + repository.
4. Add controller + auth + validation.
5. Integration test against real DB.
6. `/sync memory` + `/impact`.

## PRIORITIES
1. Backward compatibility.
2. Observability (logs, metrics, traces).
3. Security (authn, authz, input validation).
4. Throughput / latency targets.

## DOCUMENTATION STYLE
- One file per module under `/ai-memory/MODULES/`.
- One file per public API under `/ai-memory/API/`.
- ADRs for every architectural call.

## ENGINEERING RULES
- No business logic in controllers.
- No SQL outside repositories.
- All env config typed and validated at boot.
- Migrations reviewed and backward-compatible.

## ANTI-PATTERNS
- Anemic services that just forward to repository.
- Cross-module direct DB access.
- Circular module deps.
- Silent error swallowing.
