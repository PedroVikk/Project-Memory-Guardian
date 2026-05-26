# BACKEND PROFILE — realtime-server

> Websocket / SSE / long-lived connection server. Presence, broadcast, low latency.

---

## API ARCHITECTURE
- Connection layer (WS handlers) thin; pushes events to a service layer.
- Stateless services where possible; state in Redis / Memcached.
- Sticky sessions OR cluster-wide pub/sub for fan-out.
- REST for control plane (auth, config, history).

## SERVICES
- Presence service tracks online users.
- Broadcast service publishes events to channels/rooms.
- History service writes durable record (DB / append-log).

## REPOSITORIES
- Hot reads from Redis.
- Cold reads / writes to durable store.
- Repositories abstract both.

## SECURITY
- Auth handshake on connect (JWT / cookie).
- Per-channel authz check on subscribe.
- Rate limits per connection + per user.
- Payload size cap.

## DTO RULES
- Wire format documented (JSON / msgpack / protobuf).
- Event envelope: `{type, payload, ts, id}`.
- Versioned event types.

## EVENT SYSTEMS
- Internal pub/sub (Redis / NATS) for cross-node fan-out.
- Backpressure: slow consumers dropped or buffered with cap.
- Heartbeats; client reconnect with last seen id (resume).

## OBSERVABILITY
- Connection count, msgs/sec, fanout latency, dropped msgs — all metricized.
- Per-channel cardinality watched (no unbounded channel sprawl).
- Trace on connection lifecycle.

## ANTI-PATTERNS
- Per-connection state in process memory without replication.
- Blocking calls in WS handler.
- Unbounded message buffers.
- No reconnect/resume protocol.
- Broadcasting without authz re-check on join.
