# Software Architecture Design — ระดับ Tech Lead

ใช้เมื่อ: ออกแบบระบบใหม่/ใหญ่, เลือก architectural style, ตัดสินใจ distributed systems, migration, review สถาปัตยกรรม

## 0. นิยามและบทบาท
- Architecture = ชุดการตัดสินใจ "ที่เปลี่ยนยาก" + โครงสร้างที่ทำให้การเปลี่ยนที่เหลือง่าย — ไม่ใช่ diagram สวย ๆ
- งานของ tech lead คือบริหาร tradeoff ระหว่าง quality attributes ให้ตรง business constraint และ "ทำให้การเปลี่ยนที่ถูกคาดว่าจะเกิด ทำได้ถูก+ปลอดภัย+เร็ว"
- Conway's Law: ระบบสะท้อนโครงสร้างการสื่อสารขององค์กร — อยากได้ architecture แบบไหน ต้องจัดทีม/ownership ให้ตรง (Team Topologies: stream-aligned team, platform team, enabling team)
- Architect คนดีคนเดินดิน: อ่านโค้ดจริง, ลงมือทำ walking skeleton, วัดผลจริง — ไม่ใช่คนวาด box

## 1. Quality Attributes (NFR) — หัวใจของการตัดสินใจ
ทุกการออกแบบคือการเลือก attribute ที่จะให้ชนะ + ยอมรับตัวที่เสีย

| Attribute | วัดด้วย | วิธีบรรลุหลัก ๆ | Tradeoff ที่ยอม |
|---|---|---|---|
| Performance (latency) | p50/p95/p99 ต่อ operation | cache, batching, index, async, ลด hop | cost, complexity |
| Throughput | req/s, msg/s | horizontal scale, partition, batch | latency, consistency |
| Availability | % uptime (99% = 3.65 วันล่อง/ปี; 99.9% = 8.8 ชม.; 99.99% = 52 นาที; 99.999% = 5 นาที) | redundancy, isolation, graceful degradation | cost โตเร็วมากต่อเลข 9 แต่ละตัว |
| Scalability | load ที่รองรับโดย perf ไม่ตก | stateless, sharding, partition, queue | consistency, ops cost |
| Durability | ความเสี่ยงข้อมูลหาย | replication, backup+PITR, multi-AZ/region | write latency |
| Security | ผล threat model, การทดสอบ | least privilege, defense in depth, encryption | friction, latency |
| Maintainability | lead time ในการเปลี่ยน feature | boundaries ชัด, tests, CI, docs | ใช้เวลาแรกมากขึ้น |
| Testability | ความง่ายในการเทสแต่ละชั้น | DI, seams, pure logic, contract tests | โครงสร้างซับซ้อนขึ้นบ้าง |
| Observability | ความเร็วในการวินิจฉัย | logs/metrics/traces มาตรฐาน | overhead เล็กน้อย |
| Cost (FinOps) | cost/request, cost/customer | right-sizing, serverless, spot, caching | ความ flexibility |
| Portability | ค่าใช้จ่ายออกจาก vendor | abstraction ที่ขอบ, standard API | พลาด feature เฉพาะ platform |
- ไม่มีระบบไหนชนะทุก attribute — ให้ stakeholders จัดอันดับ (และจดไว้ใน ADR)
- Fitness functions: ทำ quality ที่ตัดสินใจไว้เป็นเทสอัตโนมัติ (boundary test, latency budget test, dependency rule test) เพื่อไม่ให้ architecture ค่อย ๆ ผุ

## 2. กระบวนการออกแบบ (ทำเป็นนิสัย)
1. เก็บ requirements + constraints: scale จริง (QPS, ขนาดข้อมูล, growth), SLO ที่ business ยอม, ขนาดทีม, deadline, compliance
2. Back-of-envelope: คำนวณคร่าว QPS (peak = 2–5× avg), storage ต่อปี, bandwidth, cache size — ใช้ตัวเลข latency ใน algorithms.md
3. เขียน context diagram ก่อน (C4 Level 1–2): ใครใช้, ระบบอะไรอยู่รอบ ๆ, ข้อมูลไหลทางไหน
4. เสนอ 2–3 ทางเลือก + tradeoff matrix — อย่านำเสนอทางเดียว (ทางเดียว = ไม่ได้คิด)
5. Prototype จุดเสี่ยงที่สุดก่อน (walking skeleton: end-to-end บาง ๆ ที่วิ่งจริง) — ประเมินด้วยข้อมูลจริง ไม่ใช่ความเชื่อ
6. ตัดสินใจ + บันทึก ADR → สื่อสาร + จัด ownership → ตั้ง fitness functions
- Queueing intuition: ที่ utilization เกิน ~70–80% latency พุ่ง non-linear (M/M/1) — อย่าวางแผนรองรับถึง 100% ของ capacity; Little's Law: L = λW (จำนวนงานในระบบ = อัตราเข้า × เวลาที่ใช้)
- ประมาณเวลา: ให้ range (optimistic/likely/pessimistic, PERT: (O+4N+P)/6) + บอกความไม่แน่นอน — ตัวเลขเดียวคือการหลอก

## 3. เอกสาร: C4 Model + ADR + RFC
- C4: Context (คน+ระบบภายนอก) → Container (process/deployable) → Component (module ภายใน) → Code (เมื่อจำเป็น) — วาดแค่ level ที่ตัดสินใจอยู่ พร้อมบอก "จุดที่เปลี่ยนยาก"
- ADR (Architecture Decision Record) สั้น ๆ: สถานการณ์ / ทางเลือก / ทางที่เลือก + เหตุผล / ผลที่ยอมรับ / สถานะ — จุดประสงค์คือให้คนปี 3 ปีหลังเข้าใจ "ทำไม" ไม่ใช่ทำพิธี
- RFC process สำหรับงานใหญ่: โพสต์ก่อนตัดสิน, เปิดวิจารณ์, กำหนดผู้ตัดสิน (DACI: Driver/Approver/Contributor/Informed)
- Docs as code: mermaid/diagrams อยู่ใน repo, review เหมือนโค้ด

## 4. Architectural Styles (เลือกตาม constraint ไม่ใช่ fashion)
- **Layered**: ง่าย คุ้นเคย; กับดัก: ชั้น pass-through + "database-driven design"; พอสำหรับ app เล็กจริง ๆ
- **Modular Monolith** = ค่าเริ่มต้นของปี 2026: deployable เดียว + ขอบเขต module เด็ดขาด (แต่ละ module มี public interface เท่านั้น, ห้ามแตะตารางของกัน, dependency เป็น DAG และเช็คใน CI ด้วย tooling เช่น ArchUnit/Spring Modulith/dependency-cruiser) — ได้ boundary discipline ของ microservices โดยไม่จ่ายค่า network/ops; ใช้ hexagonal/DDD ภายใน module ที่ logic ซับซ้อน
- **Microservices** — ใช้เมื่อจริง: (1) หลายทีมต้อง deploy อิสระและ pipeline ติดกันเป็น bottleneck (2) module ไหน load profile ต่างจริง (encode, search, GPU inference) (3) platform maturity (CI/CD, observability, on-call) มีอยู่แล้ว; red flags ว่ากำลังทำผิด: จำนวน services ≈ จำนวน devs, release ต้อง lockstep กัน, ส่วนใหญ่ call กันเป็นลูกโซ่ (distributed monolith)
- **Hexagonal / Ports & Adapters / Clean / Onion**: domain core ไม่รู้จัก infra, dependency ชี้เข้าใน — ใช้กับ service ที่ business logic ซับซ้อน; กับ CRUD ล้วน ๆ ใช้แบบเบา ๆ พอ อย่า ceremony
- **Event-Driven**: services คุยผ่าน events; ต้องตัดสินใจ: event vs command, at-least-once (ค่าเริ่มต้น) → consumer ต้อง idempotent, schema evolution (additive only), ordering รับประกันได้แค่ภายใน partition/key, replayability; ดีกับ decoupling + spiky load; แพ้ที่: debugging flow, ความต่างของ eventual consistency
- **CQRS**: แยกโมเดลเขียน (invariant ชัด) กับโมเดลอ่าน (query-optimized/read model) — ใช้เมื่อ read/write รูปร่างต่างจริง (feed, search, reporting); ราคา: eventual consistency ที่ต้องอธิบายกับผู้ใช้, sync read model
- **Event Sourcing**: เก็บ events เป็น source of truth, state = projection; ใช้เมื่อ: audit ทุก change เป็น requirement, ต้องตอบ temporal question, domain เหมาะกับ aggregate ชัด; ราคา: versioning schema events, rebuild projections, ความคิดใหม่ทั้งทีม — อย่าใช้เพราะเท่
- **Serverless**: event-driven/bursty ได้ดี, ops น้อย; ระวัง: cold start, vendor coupling, ต้นทุนช่วง steady high load, จำกัดเวลา execution
- **Micro-frontends / Space-based / Pipes&Filters**: ใช้เมื่อเจอโจทย์เฉพาะ (หลายทีมหน้าบ้าน / spiky in-memory scale / stream processing)
- **Hybrid คือของจริงในโลก**: "core modular monolith + satellite services ตามที่มีเหตุผลชี้ชื่อได้" — extract เมื่อตอบได้ว่า service แรกคือตัวไหนและเพราะอะไร (scaling profile / deploy cadence / isolation: compliance, GPU, reliability ต่างขั้ว)

## 5. DDD (Domain-Driven Design) — เครื่องมือตั้งขอบเขต
- Strategic: bounded context = ขอบเขตที่ model + language หนึ่งชุดใช้ได้; หา domain แท้ (core) แล้วลงทุนที่ตรงนั้น, supporting/generic ใช้ของสำเร็จ/ง่าย ๆ; context mapping: shared kernel (ใช้น้อย), customer-supplier, conformist, open host + published language, ACL
- Ubiquitous language: ชื่อ class/field/endpoint = ภาษาที่ business ใช้ — ถ้า PO ไม่เข้าใจโค้ดชื่อ คือสัญญาณแปลภาษาผิด
- Tactical: **Aggregate = ขอบเขต consistency และ transaction** — เล็กที่สุดที่ invariant ต้องการ, อ้างกันด้วย ID ไม่ใช่ object ref ข้าม aggregate, เขียนผ่าน aggregate root เท่านั้น; value object (immutable, validated); domain event (บันทึกเหตุการณ์ที่เกิด); domain service สำหรับ logic ข้าม aggregate
- Skill ที่แยก mid กับ senior จริง ๆ คือการตัด aggregate/bounded context ให้พอดี — ใหญ่ไป = lock contention + merge hell; เล็กไป = consistency ไปตายระหว่าง aggregate

## 6. Data Architecture
- **การเลือก store**: SQL (Postgres/MySQL) = ค่าเริ่มต้นเกือบทุกงาน; หาเหตุผลก่อน NoSQL — key-value (cache/session/counter), document (schema flexible + อ่านทั้ง doc), wide-column (write มหาศาล, time-series), graph (traverse ลึกหลายชั้น), vector (similarity/semantic search), search engine (full-text/facets), time-series DB (metrics)
- **Scale การอ่าน**: index ที่ถูก query, read replicas (ระวัง replication lag — read-your-own-writes ให้ไป primary/ตาม session), cache (ดู §8)
- **Scale การเขียน**: sharding — shard key ตัดสินทุกอย่าง (high cardinality, กระจายสม่ำเสมอ, query จะต้องพก key ด้วยเกือบทุกครั้ง); hot key → สุ่ม suffix/ซ้อน 2 ชั้น; cross-shard transaction แพงมาก → ออกแบบให้ตัดสินใจของธุรกิจอยู่ใน shard เดียว
- **Indexing เป็นเรื่อง architecture**: composite index เรียง column ตาม equality→range, covering index, write amplification (ทุก index = ภาษีเขียน), ประเมิน plan จริง (EXPLAIN) ใน ADR เรื่อง performance
- **Consistency ข้าม service**: หลีกเลี่ยง 2PC (blocking, เปราะ); ใช้ **Saga** (local txn + compensation; orchestration = coordinator ชัด ตาม flow ง่าย / choreography = event แพร่ ยืดหยุ่น แต่ flow มองยาก) + **Transactional Outbox** (เขียน data+outbox ใน txn เดียว, poller/CDC เช่น Debezium ค่อย publish — แก้ dual-write) + **Idempotency key** (ซื้อขาดซ้ำได้) + compensating transaction ต้องธุรกิจยอมรับได้
- **Consistency models เลือกต่อ operation ไม่ใช่ต่อระบบ**: linearizable (แพงสุด, การเงิน/lock), sequential, causal, read-your-writes (session pinning), eventual (โซเชียล/counter/analytics) — เขียนใน ADR ว่า flow ไหนต้องอะไร
- **Pipeline**: ETL/ELT, CDC สำหรับ sync แบบเกือบ real-time; batch (spark/dbt) vs stream (Kafka/Flink) — สายครอบครัวเดียว (kappa) ง่ายกว่ารักษากว่า lambda (สองสายคู่ขนาน); lakehouse สำหรับ analytics ที่ใหญ่
- **Ownership**: database per service ตามความสามารถของทีม; shared DB ข้าม service = coupling ที่ซ่อนอยู่และตัดสินใจแทนกันไม่ได้

## 7. Distributed Systems Essentials (ต้องแม่น)
- **8 Fallacies of Distributed Computing**: เครือข่ายเชื่อถือได้ / latency เป็นศูนย์ / bandwidth ไม่จำกัด / เครือข่ายปลอดภัย / topology ไม่เปลี่ยน / มี admin คนเดียว / transport ฟรี / เครือข่ายเหมือนกันหมด — ทุกข้อคือประเภท failure ที่ต้อง design
- **CAP**: partition เกิดแน่ → เลือก CP หรือ AP ต่อระบบ; PACELC เติมว่าแม้ไม่มี partition ก็ยังลาก latency แลก consistency; FLP: ใน async system ไม่มี deterministic consensus → จึงต้องมี timeout/randomization (Raft/Paxos)
- **Consensus** (ระดับ concept): leader election ด้วย randomized timeout, log replication ยืนยันด้วย quorum (majority); ใช้ผ่าน etcd/ZooKeeper/Consul สำหรับ coordination พวก config/lock/election — **อย่า** ใช้ consensus DB ทำ app data ประจำวัน (แพง)
- **เวลา**: นาฬิกาทางกายภาพเบี่ยงเบย (NTP ~ms) — อย่าเรียงลำดับเหตุการณ์ด้วย timestamp ข้ามเครื่อง; Lamport clock เรียงได้เฉพาะ happened-before, vector clock หา concurrency ได้, HLC (CockroachDB) แก้ใกล้เคียง
- **Failure toolkit (มาตรฐานที่ต้องมีครบ)**: timeout ทุก call (และ propagate deadline), retry จำกัด + exponential backoff + jitter (retry เฉพาะ idempotent), circuit breaker (closed/open/half-open), bulkhead (แยก pool ตาม dependency), rate limiting, load shedding (ปฏิเสธงานถ้ำเกินก่อนระบบถล่มทั้งหมด), graceful degradation (คืนของบางส่วนดีกว่าพังทั้งหมด), hedged request (ส่งซ้ำหลัง p95 ผ่านไป — ลด tail latency), DLQ + poison message handling, thundering herd (jitter, single-flight, cache warm), split brain + zombie → lease + fencing token (token ลำดับเดียวที่เขียนได้)
- **Delivery semantics**: at-most-once (หายได้), at-least-once (ซ้ำได้ → consumer idempotent — ค่าเริ่มต้นจริง), "exactly-once" ในทางปฏิบัติ = at-least-once + dedup/idempotency (effectively-once)
- **Resilience ops**: SLO/SLI/error budget (budget หมด → หยุด ship feature มาแก้ reliability), MTTR สำคัญกว่า MTBF ในทางปฏิบัติ, chaos engineering (inject failure ใน staging→prod แบบมี blast radius limit), จำกัด blast radius ด้วย cell/shard isolation

## 8. Scalability Playbook
- **App tier stateless** + LB: L4 (เร็ว, ไม่เห็น payload) vs L7 (route ตาม path/header); algorithm: round-robin, least-connections (เหมาะ request สั้นยาวไม่เท่ากัน), consistent hashing (sticky โดยไม่ต้อง session store)
- **Cache layers**: browser → CDN → app cache → DB buffer; กลยุทธ์: cache-aside (ค่าเริ่มต้น, รองรับ miss ได้ธรรมชาติ), read-through, write-through (consistent แต่เขียนแพง), write-back (เร็ว แต่ข้อมูลหายได้ตอนตาย — ต้องยอม), write-around; invalidation ยากที่สุด: TTL เป็นฐาน + purge ตาม event จุดสำคัญ; กัน **cache stampede**: single-flight/mutex per key, stale-while-revalidate, probabilistic early expiry; มอง hit-ratio เป็นตัวเงิน
- **Async processing**: งานหนัก > วินาที → รับงาน → คืน job ID → worker ค่อยทำ (poll/webhook/SSE ตามผล); queue แยก scaling ของ ingest กับ processing; backpressure + DLQ; อย่ายัด queue ถ้างานสั้น (sync + ตอบเลยง่ายกว่า)
- **DB scale path มาตรฐาน**: 1) index + ปรับ query 2) read replica + cache 3) vertical พัก 4) partition/shard 5) denormalize/materialized view 6) แยก workload (OLTP vs analytics) — ทำทีละขั้นเมื่อวัดแล้ว bottleneck จริง
- **Multi-region**: active-active (คุณภาพสูงสุด, ต้องแก้ conflict/consistency), active-passive (failover ในไม่กี่นาที), pilot light, backup-restore; RTO/RPO เป็นตัวตัดสินต้นทุน; geo-routing ที่ DNS/CDN
- **Capacity**: วาง headroom ~2× peak; load test ก่อน event ใหญ่; มี kill switch สำหรับ feature หนัก

## 9. API & Integration Architecture
- **REST**: model ให้ resource ตรง domain, ใช้ HTTP semantics จริง (status codes, idempotency ของ method, ETag/If-None-Match, conditional request), pagination แบบ cursor (เสถียรกว่า offset เมื่อข้อมูลขยับ), versioning: additive ก่อนเสมอ / URL version เมื่อ breaking + sunset header, error มาตรฐาน RFC 9457 problem+json, **Idempotency-Key** สำหรับ POST ที่เสี่ยงซ้ำ (payment/order)
- **gRPC/Protobuf**: internal high-throughput, streaming, typed contracts; browser ต้องผ่าน gRPC-Web/Connect proxy
- **GraphQL**: เหมาะกับ BFF/client-shaped query หลากหลาย; ราคา: N+1 resolver (ต้อง DataLoader/batching), caching ยากกว่า, cost/quota ต้องกันเอง, authZ ต้องลงระดับ field+data layer
- **WebSockets/SSE/Long-poll**: realtime → WebSocket (2 ทาง, ต้อง scale ด้วย pubsub), SSE (ทางเดียว, ง่ายกว่า), long-poll (fallback); ทุกทางต้องคิด reconnect + resume + backoff
- **Webhooks**: ฝั่งส่ง retry พร้อม signature + timestamp; ฝั่งรับต้อง idempotent + verify signature; ให้ event catalog + payload version
- **API Gateway/BFF**: gateway รวม cross-cutting (auth, rate limit, TLS); BFF ต่อ client รูปร่างต่าง ๆ — อย่าให้ gateway มี business logic
- **สัญญา**: contract testing (consumer/provider เช่น Pact), backwards compat rules (add fields ได้, ห้ามรีนาม/ลบ/แก้ semantic), deprecation มี timeline ชัด

## 10. Security Architecture (สรุป; เชิงลึกอยู่กับ security-lead)
- AuthN: OIDC/OAuth2 ผ่าน provider มาตรฐาน, Authorization Code + PKCE สำหรับ SPA/mobile, ไม่เขียน auth เอง; session vs JWT: JWT stateless แต่ revocation ยาก → short-lived + refresh + denylist, session แบบ server-side ควบคุมได้ง่ายกว่าเมื่อต้อง log out ทันที
- AuthZ: RBAC (โครงสร้าง role ชัด) → ABAC (policy ตาม attribute) → ReBAC (relationship เช่นเพื่อน/ลำดับชั้น org, เช่น Zanzibar-style); ตัดสินใจจุด enforce: gateway + service + data layer
- Secrets: ไม่มี secret ใน repo/env ธรรมดา — vault/secret manager + rotation; ข้อมูล: จำแนกชั้นข้อมูล, encrypt at rest/in transit, PII minimization, data residency
- วิธีคิด: STRIDE threat modeling ต่อ trust boundary, least privilege, defense in depth, สมมติว่า internal network ไม่ปลอดภัย (zero trust)

## 11. Observability & Operations
- 3 เสา: logs (เหตุการณ์, structured), metrics (aggregate, ถูก), traces (เส้นทางข้าม service — OpenTelemetry + W3C trace context); ส่ง correlation/request ID ทุกขั้น
- เลือก alert ตาม symptom ของผู้ใช้ (RED: rate/errors/duration ต่อ service; USE: utilization/saturation/errors ต่อ resource) ไม่ใช่ตาม cause เดา ๆ; sampling อย่างมีน้ำใจ (tail sampling), ระวัง metric cardinality explosion
- Health checks: liveness (ตายจริง → restart) แยกจาก readiness (ยัง init/degraded → อย่า route มา) และ startup probe; graceful shutdown: หยุดรับ → drain in-flight → ปิด (SIGTERM handling)
- Deployment: canary (traffic % + วัด metric ก่อนขยาย), blue-green (rollback เร็ว, infra 2 เท่า), rolling, ring/gradual rollout, shadow/dark traffic สำหรับ migration; rollback ต้องซ้อมจริง — deployment ที่ rollback ไม่ได้คือของเสี่ยงสุด; feature flag = kill switch (และ flag ที่ค้าง 6 เดือน = debt)
- Incident: runbook ต่อ alert ที่พังได้จริง, postmortem ไร้ความผิดพลาดเป็นบุคคล (blameless) + action item ติดตามจนจบ

## 12. Migration & Modernization
- **Strangler Fig**: route ทีละ capability ไปที่ระบบใหม่จนของเก่าเหลือเปลือก — มี routing seam (gateway/edge) เป็นเงื่อนไข
- **Expand-Contract** (ดู swe.md): ทางคู่ขนาน → ย้าย traffic มี metric เทียบ → ถอนของเก่า; big-bang ต้องมี rollback ที่ซ้อมแล้วเท่านั้น
- Branch by abstraction, parallel run + shadow traffic, database refactoring ทีละขั้น (เพิ่ม column ใหม่ → dual write → backfill → สลับอ่าน → ลบเก่า)
- Anti-Corruption Layer กันโมเดล legacy รั่ว; ทุก migration มี: เกณฑ์เสร็จ, metric ตรวจ, แผนถอย
- Deprecation: ประกาศ + timeline + migration guide + metric นับผู้ใช้เก่าจนเหลือศูนย์ค่อยลบ

## 13. Tech Debt & Evolution
- จัดชั้น debt (Fowler quadrant): ตั้งใจ/ไม่ตั้งใจ × รอบคอบ/เสี่ยง — debt ที่ตั้งใจ-รอบคอบพร้อม trigger เงื่อนไข ("แก้เมื่อ 10k req/s") คือเครื่องมือ ไม่ใช่ความล้มเหลว
- จ่าย debt เมื่อแตะโค้ดนั้นอยู่แล้ว (boy scout แบบมีขอบเขต) — ห้าม refactor เพียวลอย; วัดค่า interest: เวลาที่เสียซ้ำ ๆ ต่อ sprint
- Fitness functions + CI เป็นกระจกเช็คว่า architecture ไม่ผุ (dependency rule, coupling metrics, boundary tests, perf budget)
- Dependency/runtimes: upgrade ตามกำหนดเวียน (อย่าสะสม 3 ปี), security patch ไว้ลำดับต้น, monorepo vs polyrepo เลือกตามทีม+tooling (monorepo = atomic change + tooling หนัก; polyrepo = isolation + version drift)

## 14. Tech Lead Skills ที่เป็น "สถาปัตยกรรมองค์กร"
- เขียน RFC/ADR สั้นชัด → รีวิวแบบเปิด → ตัดสินใจและรับผิดชอบคำตอบ; ใช้ DACI กำหนดว่าใครตัดสิน
- เจรจา scope: ตัด scope แบบรักษาคุณภาพเส้นวิกฤต (walking skeleton → slice vertical thin end-to-end); "no" ต้องมาพร้อม alternative + ต้นทุน
- ตัดสินใจเร็วตามขนาดการย้อนกลับ: decision ย้อนกลับง่าย (two-way door) ให้ทำเร็ว; ย้อนยาก (one-way door) ให้ใช้เวลา + ADR
- สอนผ่าน design review: ถาม "เกิด failure แล้วยังไง / เปลี่ยนแล้วแตะที่ไหน / วัดยังไงว่าดี" — ฝึก juniors ให้ตอบ 3 คำถามนี้เป็นนิสัย
- ทีม: ownership ต่อ domain ชัด (team ที่รับผิดชอบ รับทั้ง build และ run), platform/paved road ลด cognitive load

## 15. โน้ตยุค 2026+
- **Modular monolith เป็น default**; microservices เฉพาะเมื่อมีเหตุผลที่พูดชื่อได้; บังคับขอบเขตด้วย tooling ใน CI ไม่ใช่ข้อตกลงปากเปล่า
- **Platform Engineering / IDP**: golden path, template, self-service — ทีมเล็กก็ควรมี "road ที่ถนัดของเราเอง" แม้ไม่ใช่ platform team
- **AI-native architecture** (เชิงลึกอยู่กับ ai-engineering.md): LLM gateway (routing/fallback/budget/cache), RAG pipeline (chunk → embed → hybrid retrieve dense+BM25 → rerank → assemble context มี budget + citation), agentic RAG = retrieval เป็น tool; agent = model + harness (tools/memory/state/sandbox/evals) — ให้ส่วน deterministic (validation, permission, workflow) ล้อมส่วน stochastic; eval เป็น CI; ถ้า inference ต้อง scale ด้วย GPU ต่างจาก app → เป็นเหตุผล extract service ที่แท้จริง
- **FinOps**: cost ต่อ request/ลูกค้า เป็น NFR, budget alarm, right-sizing, spot สำหรับ batch — คุย cost กับ business ได้เท่ากับคุย availability
- **Supply chain**: lockfile, SBOM, signed build, dependency scanning เป็นส่วนของ "architecture ที่ปลอดภัย"

## Quick Decision Table
| โจทย์ | มองอะไรก่อน |
|---|---|
| ระบบใหม่ ทีม < ~20 คน | modular monolith + hexagonal ภายใน module |
| deploy ติดขัดระหว่างทีมจริง | extract service ตามทีม/cadence (microservices) |
| read หนักมาก | cache strategy + read replica + CDN |
| write หนักมาก | sharding/CQRS + LSM/time-series store |
| consistency ข้าม service | saga + outbox + idempotency (เลี่ยง 2PC) |
| audit ทุกการเปลี่ยน | event sourcing / audit log ระดับ DB |
| spiky/งานหนักตอน | queue + worker + load shedding |
| legacy ใหญ่ต้องเปลี่ยนค่อย ๆ | strangler fig + ACL + expand-contract |
| realtime | WebSocket/SSE + pubsub scale |
| latency ต้องต่ำเว็บทั่วโลก | CDN/edge + multi-region + geo routing |
| สองทางเลือกกำลังดี้กัน | แปลงเป็น tradeoff matrix + prototype จุดเสี่ยง |
