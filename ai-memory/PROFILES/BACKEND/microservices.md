# BACKEND PROFILE — microservices

> Polyglot or homogeneous microservices. Hard service boundaries, async-first communication.

---

## API ARCHITECTURE
- One service = one bounded context.
- Sync: gRPC or HTTP, schema-defined (proto / OpenAPI).
- Async: events on a broker (Kafka / NATS / SQS).
- API gateway terminates external traffic, never owns business logic.

## SERVICES
- Each service owns its data store.
- No shared DB between services.
- Cross-service reads via API or replicated read model (CQRS optional).

## REPOSITORIES
- Local to each service. Schema versioned independently.

## SECURITY
- mTLS between services (preferred) or signed JWT.
- Per-service auth scopes.
- Gateway enforces user authn; service enforces authz.

## DTO RULES
- Wire schema (`.proto` / OpenAPI) is the contract.
- Code generated from schema, not hand-written.
- Backward-compatible changes only (no field removals; deprecate).

## EVENT SYSTEMS
- Event schemas versioned (`<event>.v1`, `.v2`).
- Producers and consumers can roll independently.
- Consumers idempotent; track offsets / dedupe keys.
- Outbox pattern for transactional event emission.

## OBSERVABILITY
- Trace ID propagated across all hops (W3C traceparent).
- Centralized logs with `service`, `trace_id`, `span_id`.
- SLOs per service: latency p95/p99, error rate.
- Dashboards per service + per critical flow.

## ANTI-PATTERNS
- Shared DB / shared tables across services.
- Sync chain of > 2 services in request path.
- Distributed transactions (use sagas).
- Hand-edited generated code.
- Untraced async fan-out.
