# DATABASE PROFILE — event-store

> Append-only event store (EventStoreDB / Kafka-as-log / PG event table). Event sourcing.

---

## MODELING RULES
- Events are immutable facts in past tense (`OrderPlaced`, `PaymentCaptured`).
- Stream per aggregate instance (`order-<id>`).
- Event payload self-describing; includes `event_id`, `aggregate_id`, `version`, `occurred_at`, `type`, `payload`, `metadata`.
- Schema versioned per event type (`OrderPlaced.v1`, `.v2`).
- Snapshots optional, regenerable from events.

## MIGRATIONS
- Events are immutable: NEVER edit a past event.
- Schema changes = new version + upcaster (reads old, projects new shape).
- Projections are rebuildable from event log; treat them as cache.
- Document each new event version under `/ai-memory/DATABASE/events/`.

## INDEXING
- By stream id (primary access).
- By event type for category projections.
- By correlation id / causation id for tracing.
- Read models indexed per query pattern.

## NAMING CONVENTIONS
- streams: `<aggregate>-<id>` — `order-9f3a`.
- event types: PascalCase past tense — `OrderShipped`.
- categories: aggregate prefix — `$ce-order`.
- projections: `proj_<name>`.

## SCALABILITY RULES
- Projections built async; replayable.
- Idempotent consumers (use `event_id`).
- Snapshot every N events for slow-rebuild aggregates.
- Partition log by aggregate id for parallelism.

## FORBIDDEN PATTERNS
- Mutating past events.
- Cross-aggregate transactions (use sagas / process managers).
- Querying the event store directly for read paths (use projections).
- Untyped / undocumented event payloads.
- Reusing event names across versions without `.vN` suffix.
