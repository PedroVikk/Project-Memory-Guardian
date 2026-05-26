# DATABASE PROFILE — redis-cache

> Redis as cache / ephemeral store. Not source of truth.

---

## MODELING RULES
- Redis stores derived state, not authoritative data.
- Every key has a documented purpose and owner.
- Every key has a TTL unless deliberately persistent (documented).
- Value size bounded; large blobs go elsewhere.

## MIGRATIONS
- Schema is the key naming convention; changes require:
  - new key prefix,
  - dual-write during rollout,
  - flip readers,
  - delete old prefix.
- Document migrations in `/ai-memory/DATABASE/redis-migrations.md`.

## INDEXING
- Use sorted sets (ZSET) for ranked / time-ordered access.
- Use streams (XADD) for append-only event flow.
- Secondary lookups via explicit index keys (e.g., `user:by-email:<email>`).
- RediSearch when query patterns demand full-text / secondary fields.

## NAMING CONVENTIONS
- pattern: `<namespace>:<entity>:<id>[:<attr>]`
- examples: `session:abc123`, `user:42:profile`, `rate:ip:1.2.3.4`
- colons separate; never use `/` or spaces.

## SCALABILITY RULES
- `KEYS` forbidden in production code. Use `SCAN`.
- Pipelining for bulk ops.
- Cluster mode: hash tag (`{tag}`) for keys that must co-locate.
- Set max memory + eviction policy (`allkeys-lru` or domain-appropriate).
- Monitor cache hit ratio; alert on regression.

## FORBIDDEN PATTERNS
- Treating Redis as the only copy of important data.
- Unbounded data structures (no TTL, no cap).
- `KEYS *` in hot paths.
- Long-running `MULTI/EXEC` blocking other clients.
- Using as primary queue without persistence / ack guarantees (use streams + consumer groups).
