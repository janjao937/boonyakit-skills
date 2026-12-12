# Design Patterns — ระดับ Senior / Tech Lead

ใช้เมื่อ: ออกแบบโครงสร้างโค้ด, เลือก class/module structure, refactor, สื่อสาร design กับทีม

## Mindset ของ Senior
- Pattern = vocabulary สื่อสาร + solution ที่พิสูจน์แล้ว — ไม่ใช่ checklist ต้องครบ
- ใช้ pattern เมื่อเจอ pain จริง; ปกติโค้ดดีเกิดจาก "refactor มาหา pattern" ไม่ใช่ "design pattern ตั้งแต่แรก"
- ภาษายุคใหม่กลืน pattern ไปหลายตัว: lambda/first-class function = Strategy/Command/Template Method, DI container = Factory/Singleton, sealed type + pattern matching ลดความจำเป็นของ Visitor/State — เลือก language feature ก่อน ceremony เสมอ
- ทุก pattern จ่ายค่า complexity เป็นค่ารายวัน — ต้องคุ้มกับ variability ที่มันซื้อมา
- YAGNI อยู่เหนือ pattern: ไม่มี second implementation จริง = ยังไม่ต้องมี abstraction

## SOLID (ใช้เป็นเข็มทิศ ไม่ใช่กฎเหล็ก)
| หลัก | แก่น | การใช้ผิดที่พบบ่อย |
|---|---|---|
| SRP | 1 class = 1 เหตุผลในการเปลี่ยน (แก่นคือ "reason to change" ไม่ใช่ "ทำได้ 1 อย่าง") | แตกเป็น micro-classes จน flow อ่านไม่ออก |
| OCP | ขยายได้โดยไม่แก้โค้ดเดิม (ผ่าน Strategy/Decorator/เพิ่ม impl ใหม่) | สร้าง abstraction เผื่อ ณ จุดที่ไม่เคยเปลี่ยน |
| LSP | subtype ต้องซื่อสัตย์กับ contract ของ supertype (precondition ไม่เข้มขึ้น, postcondition ไม่อ่อนลง) | square/rectangle, collection ที่ override add ให้ throw |
| ISP | interface เล็กและตรง client ที่ใช้ | interface explosion — 1 method/interface ทุกอัน |
| DIP | โค้ดธุรกิจพึ่ง abstraction; รายละเอียด (DB, HTTP) ถูก inject เข้ามา | สร้าง interface เดียวต่อ 1 class เสมอ = ceremony ล้วน |
- Composition over inheritance: ชนะจริงในทางปฏิบัติ — inheritance เก็บไว้กับ "is-a ที่แท้จริง + contract นิ่ง" เท่านั้น
- ทีมเล็ก/โปรเจกต์สั้น/prototype: ผ่อน SOLID — ความเร็วในการเปลี่ยนสำคัญกว่าความ extendable ในอนาคตที่ไม่มา

## Creational
- **Singleton**: ส่วนใหญ่เป็น anti-pattern ที่สวมเสื้อ pattern — hidden global state, test ยาก, coupling แฝง ผ่าน static access; แทนด้วย DI container ที่ scope=singleton ได้ผลเท่ากันโดยเทสได้; ยกเว้นที่ยอมรับได้: process-wide infra ที่แท้จริง (config store, logger bootstrap)
- **Factory Method vs Abstract Factory**: Factory Method = 1 hierarchy ของ product, subclass เลือก concrete; Abstract Factory = family ของ products ที่ต้อง match กัน (เช่น UI kit ทั้ง set ต่อ platform); ถามตัวเองว่ามี "ครอบครัว" จริงไหม ก่อนเลือก Abstract Factory
- **Builder**: constructor มี optional หลายตัว / ต้องสร้าง immutable object หลาย field / ต้อง validate ตอน build; fluent builder ช่วย readability; ภาษาที่มี named/keyword args มักไม่ต้องใช้
- **Prototype**: clone แพงหรือ clone เป็น UX (แก้จาก template) — ระวัง deep-copy แบบผิวเผิน
- **Object Pool**: connection pool, thread pool, HTTP client pool — pool ทุก resource ที่สร้างแพง; ต้องจัดการ lease/return/leak detection

## Structural
- **Adapter**: รับของ 3rd party ให้เป็น interface ของเรา — จุดเดียวที่ vendor-specific อยู่; เขียน adapter ตอน wrap API ภายนอกเสมอ (เปลี่ยน vendor ได้โดยไม่แตะ domain)
- **Facade**: หน้าต่างเดียวของ subsystem ที่ซับซ้อน; BFF ก็คือ facade ระดับระบบ; สร้างเมื่อ caller ต้องรู้ 3+ ขั้นตอนเพื่อทำธุรกิจ 1 อย่าง
- **Decorator**: ต่อ behavior แบบ stack ได้ (logging → metrics → retry → caching รอบ interface เดียว) — middleware ทุก framework คือ decorator
- **Proxy vs Decorator**: intent ต่าง — proxy "ควบคุมการเข้าถึง" (virtual/lazy, remote, protection, caching), decorator "เพิ่มพฤติกรรม"; service mesh/sidecar คือ proxy ระดับ infrastructure
- **Composite**: โครงสร้างต้นไม้ที่ leaf กับ group ใช้ interface เดียว (UI tree, org/permission tree, expression tree)
- **Bridge**: แยก 2 แกนการเปลี่ยน (abstraction × implementation) ไม่ให้คูณกันเป็น class explosion — ใช้น้อยแต่ตอบโจทย์ cross-product จริง
- **Flyweight**: แชร์ state immutable ที่ซ้ำ (glyph, cell style); กับดัก: ซับซ้อนไปเองถ้าไม่มี duplication จริงจัง

## Behavioral
- **Strategy**: สลับ algorithm/policy ณ runtime (pricing, retry policy, routing); modern: function/lamba/injected bean ก็พอ ไม่ต้อง class ทุกอัน; แทน switch/if-chain ที่โตทุก requirement
- **Observer / Pub-Sub**: decouple ผู้แจ้ง-ผู้ฟัง; ในกระบวนการเดียว = event bus/listener (ระวัง memory leak จาก unsubscribe ลืม, ordering, error isolation ระหว่าง listener); ข้าม service = message broker (ดู architecture.md); ทองกฎ: event ให้พูด "เกิดอะไรขึ้น" ไม่ใช่ "ทำอะไรสิ"
- **Command**: request เป็น object → queue, undo/redo, audit log, batch; เมื่อ operation ต้องพก context + ต้อง replay ได้
- **State**: FSM ที่แท้จริง (order lifecycle, payment, connection) — เมื่อ state ≥ 3 และ transition มีกฎ ให้ใช้ state machine (library หรือ table-driven) ดีกว่า if-else รังรัง; transition ที่ผิดกฎต้อง fail ชัด ๆ
- **Template Method**: เหมาะกับ framework hook; ใน app code แทนที่ได้ด้วย Strategy + composition (แก้ง่ายกว่า)
- **Chain of Responsibility**: middleware/pipeline (auth → rate-limit → validate → handler); ใช้เมื่อขั้นตอนเรียงเป็นเส้นและแต่ละขั้นอาจตัดจบ request
- **Mediator**: ห้าม objects คุยตรงกันจนตาข่ายพันกัน — ให้ hub รับส่ง; อย่าให้ Mediator กลายเป็น God Object
- **Memento**: snapshot ย้อนคืนได้ (undo, draft save) — แยก snapshot storage ออกจาก object จริง
- **Visitor**: เพิ่ม operation ใหม่ให้ hierarchy ที่นิ่ง (AST, export เป็นหลาย format); ภาษาที่มี sealed type + exhaustive pattern matching แทนได้โดยไม่ต้อง double dispatch
- **Iterator**: ภาษาใหม่มีในตัว; เขียน custom iterator ตอน lazy/stream จริง
- **Null Object**: คืน object "ทำอะไรไม่เป็น" แทน null เมื่อ caller ต้อง if-null ทุกจุด — ระวังซ่อน bug ของ "ควรมีแต่ไม่มี"

## Concurrency Patterns
- **Producer-Consumer + bounded queue**: decouple ความเร็ว 2 ฝั่ง + เป็น backpressure; ตัดสินใจ overflow policy ชัด ๆ (block / drop / shed + metric)
- **Thread/Worker Pool**: ขนาดตาม workload (CPU vs IO — ดู algorithms.md); pool แยกตาม dependency สำคัญ (bulkhead)
- **Read-Write Lock**: อ่านเยอะเขียนน้อย; ระวัง writer starvation — ถ้า contention จริงจัง ลอง immutable + swap reference
- **Double-checked locking**: เสียเวลา — ภาษา modern มี lazy static/init ที่ถูกต้อง; ถ้าต้องเขียนเอง ต้องเข้าใจ memory model ของภาษานั้นจริง ๆ
- **Immutable object / snapshot**: state ที่แชร์ข้าม thread ให้ immutable ตั้งแต่ design — ลบ lock จำนวนมากได้
- **Actor model**: state + mailbox ต่อ actor, ไม่แชร์ memory — เหมาะกับ stateful coordination (session, device, game entity)
- **CSP / channels**: สื่อสารผ่าน channel (Go) — "Don't communicate by sharing memory; share memory by communicating"
- **Structured concurrency**: task มี scope ชัด, cancel แบบ tree — ลด goroutine/thread หลุด
- **Optimistic vs Pessimistic locking**: optimistic (version column, CAS) ค่าเริ่มต้น; pessimistic เมื่อ conflict สูงหรือ invariant ต้อง serialize เด็ดขาด

## Enterprise / Distributed Design Patterns (รายละเอียดระบบอยู่ใน architecture.md)
- **Idempotent Consumer**: ทุก handler ของ message ต้องซื้อขาดซ้ำได้อย่างปลอดภัย (dedup table / version check)
- **Transactional Outbox**: เขียน business data + outbox ใน transaction เดียว แล้วมี poller/CDC ค่อย publish — รักษา dual-write ไม่ให้เหลื่อม
- **Saga**: workflow ข้าม service ด้วย local transactions + compensations; orchestration (coordinator ชัด, ตาม flow ง่าย) vs choreography (เหตุการณ์แพร่, ยืดหยุ่น แต่ flow มองไม่เห็นเมื่อโต)
- **Circuit Breaker**: อย่า retry เข้าไปใน breaker ที่เปิดอยู่; ให้ fallback + metric
- **Anti-Corruption Layer**: กันโมเดลของ legacy/vendor ลุยลง domain ของเรา — แปลที่ขอบเดียว
- **Repository / Unit of Work**: ยอมรับข้อถกเฉียง — บน ORM ที่แข็งแรงแล้ว Repository บางทีเป็น ceremony; ใช้ตอน (1) domain ซับซ้อนจริง (2) ต้องสลับ persistence จริง (3) testability ต้องการ seam — ไม่ใช่เพราะหนังสือสั่ง
- **DTO**: ขอบเขตใดก็ตามที่ serialization/versioning ต่างกัน (API, queue) ให้มี DTO; ห้ามโยน entity ของ domain ออกนอกกรงโดยตรง

## Functional / Modern Patterns
- **Option/Result แทน exception ที่ไม่ตั้งใจ**: error ที่คาดหมายได้ (not found, invalid input) เป็นค่าที่ type บังคับจัดการ; exception เก็บไว้กับ bug/unexpected
- **Immutability-first**: default ให้ immutable; mutable ต้องมีเหตุผล — ช่วยทั้ง concurrency, cache, reasoning
- **Sealed types + exhaustive matching**: model "ชุดกรณีที่ปิด" ให้ compiler บังคับ handle ทุกกรณี (แทน boolean flag หลายตัว)
- **Event Sourcing / CQRS**: เก็บเหตุการณ์เป็นแหล่งความจริง + แยกโมเดลอ่าน — ใช้เมื่อ audit/temporal จริงจัง (รายละเอียด: architecture.md)
- **Pure function ให้มากที่สุด**: logic ที่คำนวณได้โดยไม่แตะ I/O ให้แยกออก — test ง่าย, parallel ได้

## Anti-Patterns (จำชื่อไว้เตือนทีมได้)
- **God Object / God Service**: class ที่แก้อะไรก็ต้องแตะ; test ต้อง mock 7 dependencies — สัญญาณต้อง split ตาม reason-to-change
- **Anemic Domain Model**: object มีแต่ field กับ getter/setter, logic หมดอยู่ใน "Manager/Service" — กับ CRUD ทำได้ แต่กับ domain ซับซ้อนคือหายนะ
- **Service Locator**: dependency ซ่อนใน container ที่เรียกที่ไหนก็ได้ = dependency มองไม่เห็นจาก constructor; ใช้ DI แบบ inject ชัดแทน
- **Golden Hammer**: ใช้เครื่องมือเดียวกับทุกปัญหา
- **Inner Platform Effect**: สร้าง "mini-language/framework" config จนเกินเดิม — generic เกินความจำเป็น
- **Abstraction Leak / Law of Demeter violation**: `a.getB().getC().doX()` — caller รู้โครงสร้างลึกเกิน; ต้อง expose method ที่ตอบ intent
- **Premature Abstraction**: ตัด duplication ตั้งแต่ครั้งที่ 1-2 → abstraction ผิดตำแหน่ง; ใช้ rule of three
- **Patternitis**: ใช้ pattern เพราะรู้จัก ไม่ใช่เพราะเจอปัญหา — "อธิบาย design ต้องวาด flowchart 30 นาที" = เกิน
- **Layered CRUD Overkill**: Repository + UoW + Service + DTO × 4 ชั้น เพื่อ pass-through CRUD — ตัดชั้นที่ไม่ตัดสินใจอะไร
- **Magic**: string ที่เป็น enum, number ที่เป็นค่า config, behavior ที่ต้องอ่าน 3 ไฟล์ข้าม module จึงเข้าใจ
- **Distributed Monolith / Big Ball of Mud**: ดู architecture.md

## วิธีเลือก Pattern (heuristics ตัดสินใจเร็ว)
1. หา variability ก่อน: "อะไรจะเปลี่ยน?" → เปลี่ยนทุก sprint = Strategy/plugin; เปลี่ยนปีละครั้ง = if-else ก็พอ
2. หา boundary ที่ต้อง shield: ภายนอก/legacy/vendor = Adapter/ACL; subsystem ยุ่ง = Facade
3. เลือก pattern เล็กสุดที่แก้ปัญหาได้ — ค่า complexity จ่ายต่อเนื่อง
4. Language feature ก่อน pattern ceremony (lambda, closure, record, pattern matching, DI)
5. Pattern ที่มองไม่เห็นเหตุผลใน 5 วินาที → เขียน ADR สั้น ๆ หรือ comment บอก intent
6. เทสตรง seam (adapter/strategy/facade) — จุดที่ pattern อยู่คือจุดที่ mock ควรอยู่
7. Signal ว่า design ดี: เปลี่ยน dependency แตะแค่ adapter / จำนวน "mental hops" ลดลง / เทสอยู่ที่ขอบ E2E บาง ๆ

## Quick Mapping (ปัญหา → pattern แรกที่ควรนึกถึง)
| ปัญหา | นึกถึง |
|---|---|
| switch/if โตเรื่อย ๆ ตาม requirement | Strategy |
| constructor มี param 8 ตัว optional | Builder |
| wrap 3rd party / เปลี่ยน vendor | Adapter |
| caller ต้องเรียก 4 ชั้นเพื่อธุรกิจ 1 อย่าง | Facade |
| เพิ่ม cross-cutting (log/metric/retry/cache) รอบ interface | Decorator |
| lazy load / access control / remote | Proxy |
| state ≥ 3 + transition มีกฎ | State (FSM) |
| event แจ้งหลายผู้ฟัง, ไม่รู้จบที่ไหน | Observer/Pub-Sub |
| operation ต้อง queue/undo/audit | Command |
| pipeline ของ middleware | Chain of Responsibility |
| "แก้อะไรก็พังข้าง ๆ" ใน object ก้อนเดียว | split ตาม SRP (anti-God Object) |
| vendor/legacy model รั่วเข้า domain | Anti-Corruption Layer |
| เขียน DB + publish message พร้อมกัน | Transactional Outbox |
| เรียกใช้ซ้ำแล้วพัง (payment ซ้ำ) | Idempotency key |
