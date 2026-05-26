# DATABASE PROFILE — postgres-scalable

> PostgreSQL for systems that must scale. Disciplined schemas, conservative migrations, observable queries.

---

## MODELING RULES
- 3NF by default; denormalize only with explicit justification (ADR).
- Surrogate primary keys (`bigint` or `uuid`); natural keys via unique constraints.
- `created_at`, `updated_at` on every row.
- Soft delete (`deleted_at`) only where business demands; otherwise hard delete.
- Enums via lookup tables for evolvable sets; PG `enum` for stable sets.

## MIGRATIONS
- Tooling: `sqitch` / `flyway` / `prisma migrate` / framework-native — pick one.
- One change per migration.
- Always backward-compatible (expand → migrate → contract pattern).
- No `DROP COLUMN` until all readers updated and verified.
- Long-running changes batched (`UPDATE ... WHERE id BETWEEN ...`).

## INDEXING
- Index every FK.
- Index columns in `WHERE`, `ORDER BY`, `JOIN ON` of hot queries.
- Use partial indexes for skewed predicates.
- Use covering / `INCLUDE` indexes when read-heavy.
- Validate with `EXPLAIN ANALYZE`; record findings in `/ai-memory/DATABASE/`.

## NAMING CONVENTIONS
- tables: snake_case, plural — `users`, `order_items`.
- columns: snake_case — `user_id`, `created_at`.
- indexes: `ix_<table>_<cols>`.
- FKs: `fk_<table>_<ref_table>`.
- unique constraints: `uq_<table>_<cols>`.

## SCALABILITY RULES
- All list endpoints paginated (`LIMIT` + cursor preferred over offset).
- Read-heavy workloads → replicas + explicit read routing.
- Long transactions banned in user request path.
- `SELECT *` forbidden in app code.
- Connection pool sized per instance; documented limit.

## FORBIDDEN PATTERNS
- Application-side joins replacing DB joins (N+1).
- Unbounded queries.
- Schema changes without migration file.
- `ALTER TABLE ... DROP` on production without expand-contract.
- Triggers carrying business logic (use app layer).
- Storing JSON when relational fits.
