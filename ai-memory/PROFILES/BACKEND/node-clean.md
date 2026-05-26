# BACKEND PROFILE — node-clean

> Node.js (Express / Fastify) with clean separation. Pragmatic, typed, testable.

---

## API ARCHITECTURE
- Layers: `routes → controllers → services → repositories`.
- Routes only wire HTTP → controller.
- Controllers validate input, call service, format response.
- Services own business logic.
- Repositories own DB access.

## SERVICES
- One service per use case OR one per aggregate (pick a stance, document it).
- Pure where possible; side effects via injected deps.

## REPOSITORIES
- One per aggregate / table cluster.
- Return domain types, not raw ORM rows.

## SECURITY
- Authn middleware on protected routes.
- Authz checks inside service (closest to business rule).
- Input validation (Zod / Joi / Valibot) at controller boundary.
- Rate limiting at edge.
- Helmet + CORS configured explicitly.

## DTO RULES
- Request DTO = validated input type.
- Response DTO = explicit shape, no entity leak.
- No automatic ORM-to-JSON serialization.

## EVENT SYSTEMS
- Domain events emitted from services.
- Async handlers via queue (BullMQ / SQS) — never inline blocking.
- Handlers idempotent.

## OBSERVABILITY
- Pino / Winston structured logs.
- Request ID + trace ID propagated.
- Prometheus metrics on key paths.
- Error reporting (Sentry) wired.

## ANTI-PATTERNS
- Business logic in controllers.
- Direct DB calls from controllers.
- Throwing untyped errors across layers.
- `any` in service signatures.
- Synchronous external calls without timeout.
