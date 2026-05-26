# DATABASE PROFILE — mongodb-flex

> MongoDB used pragmatically. Schema-on-read with explicit validation; aggregations as first-class.

---

## MODELING RULES
- Document = aggregate. Embed what is read together; reference what is shared.
- One collection per aggregate root.
- Bounded array sizes (avoid unbounded embedded arrays).
- `_id` strategy explicit (ObjectId vs UUID vs natural).
- `createdAt`, `updatedAt` on every doc.

## MIGRATIONS
- Schema migrations via `migrate-mongo` (or equivalent).
- Use JSON Schema validators (`validator` on collection).
- Online migrations batched; never block on a full-collection update.
- Backward-compatible reads (handle old + new shape during rollout).

## INDEXING
- Index every queried field.
- Compound indexes follow ESR rule (Equality, Sort, Range).
- TTL indexes on ephemeral collections (sessions, logs).
- `explain('executionStats')` checked for any new query.

## NAMING CONVENTIONS
- collections: camelCase plural — `users`, `orderItems`.
- fields: camelCase — `userId`, `createdAt`.
- indexes: `<field>_<dir>` or `<a>_<b>_compound`.

## SCALABILITY RULES
- Shard key picked deliberately (high cardinality, even distribution, queries align).
- Hot doc updates avoided; bucket pattern for time-series.
- Reads from secondaries only for eventually-consistent paths.
- Aggregation pipelines reviewed for `$lookup` cost.

## FORBIDDEN PATTERNS
- Unbounded `$lookup` joins.
- Storing relational graphs deeply embedded.
- Querying without an index (full collection scan).
- Hidden schema drift (no validator + no app-side schema).
- Using Mongo as a queue.
