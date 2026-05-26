# PROFILE — clean-architecture

> Strict Clean Architecture / Hexagonal. Domain at the center, dependencies point inward.

---

## ARCHITECTURE
- Layers: `domain → application → infrastructure → presentation`.
- Dependency rule: outer layers depend on inner; never the reverse.
- Domain is pure (no framework, no IO).
- Use cases (application) orchestrate domain.
- Adapters (infrastructure) implement domain-defined ports.
- Presentation (controllers, CLI, UI) consumes use cases.

## ANTI-HALLUCINATION
- Level: PARANOID.

## CONVENTIONS
- One use case per file.
- Ports = interfaces in domain or application.
- Adapters live in infrastructure, implement ports.
- DTOs at every boundary crossing.
- Errors are domain types, mapped to transport at presentation edge.

## WORKFLOW
1. Define / update domain entities + invariants.
2. Define / update ports.
3. Write use case (pure, framework-free).
4. Implement adapters.
5. Wire in presentation layer.
6. ADR if a new port or layer rule emerges.

## PRIORITIES
1. Testability of domain in isolation.
2. Independence from frameworks.
3. Independence from DB / external services.
4. Independence from UI.

## DOCUMENTATION STYLE
- One file per use case under `/ai-memory/MODULES/use-cases/`.
- One file per port + its adapters.
- ADRs for layer-rule changes.

## ENGINEERING RULES
- Domain imports nothing outside domain.
- Application imports only domain.
- Infrastructure may import application + domain.
- Presentation may import application; never infrastructure directly.

## ANTI-PATTERNS
- Framework annotations in domain.
- ORM models used as domain entities.
- Use cases calling other use cases (compose at presentation, or via domain services).
- Adapters with business logic.
