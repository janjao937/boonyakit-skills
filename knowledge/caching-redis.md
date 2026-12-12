# Caching & Redis — deep reference

Read only when the task designs or debugs caching, Redis usage, or
cache-related latency/correctness bugs.

## 0. When caching helps (and when it lies)
- Helps: read-heavy, expensive-to-compute, tolerance for slight staleness.
- Lies: write-heavy paths (invalidation dominates), correctness-critical data
  without staleness budget, "cache it because it's slow" without measuring.
- Every cache answers three questions first: **What do I do on miss? How do I
  invalidate? What staleness can the business tolerate?** No answers = no cache.

## 1. Layers (top to bottom)
Browser/HTTP cache → CDN → app-local (in-process) → shared cache (Redis) →
DB buffer pool. Each layer needs its own TTL + invalidation story.

## 2. Patterns — pick per access shape
- **Cache-aside** (default): app reads cache → miss → read DB → fill cache.
  Simple, misses acceptable, stale on TTL.
- **Read-through**: cache library owns DB access. Cleaner app code, coupled setup.
- **Write-through**: write cache + DB synchronously — consistent, slower writes.
- **Write-back**: write cache only, flush later — fast, loses data on crash;
  only when loss is acceptable.
- **Write-around**: write DB, let reads fill cache — avoids polluting cache
  with write-once data.
- Invalidation: TTL as the baseline + explicit purge on the few
  correctness-critical events (price change, permission change).

## 3. Stampede & hot keys
- **Cache stampede**: hot key expires → N concurrent misses hammer the DB.
  Guards: per-key mutex/single-flight, stale-while-revalidate, probabilistic
  early expiry, jittered TTLs (never uniform).
- **Hot key**: split reads (suffix randomization, read from N copies) or
  replicate. Monitor key access distribution, not just hit ratio.

## 4. Key design
- Namespace keys: `user:{id}:profile:v2` — version prefix lets you invalidate
  wholesale by bumping the version (no mass delete).
- Never cache a whole ORM entity graph — cache DTOs sized to the read need.
- Big values (>10s of KB) = network + memory cost; shard or trim.
- Always set TTL. No-TTL entries are the #1 cause of "memory full".

## 5. Redis — data structures, right use
| Structure | Use | Beware |
|---|---|---|
| String | cache blob, counter (`INCR`), lock (`SET NX EX`) | big strings |
| Hash | object with field-level get (HGET one field) | `HGETALL` on huge hash = O(N) |
| List | simple queue (`LPUSH`+`BRPOP`) | no ack; use Streams for real queues |
| Set | unique tags, permissions, `SINTER` recommendations | `SMEMBERS` on big set |
| Sorted Set | leaderboards, rate limiter (score=timestamp), delay queue | range scans cost |
| Stream | durable event log + consumer groups + ack (`XADD`/`XREADGROUP`) | trim with MAXLEN |
| HyperLogLog | unique visitors at ~1% error | approximate only |
| Bitmap | daily-active flags, feature toggles | bit math on read paths |

## 6. Redis — operational decisions
- **Eviction**: cache + sessions → `allkeys-lru` (or lfu); anything that must
  not vanish (queues, locks, rate counters) → `noeviction` + maxmemory
  monitoring, and **separate instances** — eviction killing a queue is silent data loss.
- **Persistence**: RDB = snapshot, fast, has gaps; AOF `everysec` = ≤1s loss.
  Enable when data must survive restart (queues, locks); pure cache → skip.
- **Pub/Sub vs Streams**: pub/sub = fire-and-forget, no replay; Streams =
  durable + consumer groups + retries. Anything business-critical → Streams.
- **Distributed lock**: `SET key token NX EX ttl` + release via Lua comparing
  token (never bare DEL). Prefer idempotency + optimistic concurrency over
  locks when the logic allows.
- **Cluster**: 16384 slots; multi-key ops need hash tags `{user1}:a` +
  `{user1}:b`; cross-slot transactions don't exist without co-location.
  Sentinel = HA for one master; Cluster = horizontal scale.
- **Latency discipline**: single-threaded command execution — one O(N)
  command (`KEYS`, huge `HGETALL`, `SMEMBERS`) blocks everyone. Use `SCAN`
  (not KEYS), pipelining for batches, `UNLINK` (not DEL) for big keys,
  `--bigkeys` audit.

## 7. Pitfall checklist
- [ ] Every cached entry has a TTL (+ invalidation story for critical keys)
- [ ] Stampede guard on hot keys; TTLs jittered
- [ ] Keys versioned for wholesale invalidation
- [ ] Caching DTOs, not ORM graphs; values size-bounded
- [ ] Cache and must-not-evict data in separate Redis instances / policies
- [ ] No O(N) commands on the request path; SCAN not KEYS
- [ ] Hit ratio AND invalidation correctness monitored — stale serving is a bug users don't report
- [ ] Persistence choice matches durability need (cache vs queue vs lock)
- [ ] Clock/timezone not baked into cached values (cache invalidates on deploy)
