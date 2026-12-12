# Algorithms & Data Structures — ระดับ Senior / Tech Lead

ใช้เมื่อ: เลือก data structure, วิเคราะห์/ประมาณ performance, ออกแบบ algorithm, แก้ปัญหาที่ scale

## Mindset ของ Senior
- Big-O คือเครื่องมือ "คิดก่อนเขียน" ไม่ใช่คำตอบสุดท้าย — optimize เฉพาะจุดที่ profiler ชี้เท่านั้น
- ที่ scale จริง สิ่งที่ชนะมักเป็น: จำนวน I/O round-trip, network hop, cache locality, serialization — ไม่ใช่ Big-O ของ CPU
- เลือก data structure ให้ตรง access pattern ก่อน (read-heavy? range query? ordering? concurrency?) แล้ว algorithm จะง่ายเอง
- ถามขนาด input ทุกครั้ง: n = 1,000 → O(n²) ก็พอ; n = 10⁷+ → ต้องคิด external/parallel/probabilistic
- Batching + vectorization ชนะ micro-optimization บ่อยที่สุด (ลด round-trip ต่อ record)

## Complexity Analysis
- Big-O (upper bound) / Θ (tight) / Ω (lower); ตัด constant และ lower-order term ออก — แต่ตอน n เล็ก constant สำคัญ (เช่น insertion sort ชนะ quicksort ตอน n < ~16)
- Amortized analysis: dynamic array append O(1) amortized, hash table resize O(1) amortized — ระวัง spike ตอน resize
- Master theorem: T(n) = aT(n/b) + f(n) → เทียบ f(n) กับ n^(log_b a): เท่ากัน → Θ(n^log_b a · log n), f โตเร็วกว่าเมื่อ polynomial เกิน → Θ(f)
- Space: รวม stack ของ recursion; recursion ลึก > ~10⁴ ระดับเสี่ยง stack overflow → แปลง iterative / explicit stack / tail-call (ถ้าภาษา optimize)
- จำ class: O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)

## Latency Numbers (ตัวเลขที่ต้องจำในหัว)
| Event | เวลาโดยประมาณ |
|---|---|
| L1 cache reference | ~1 ns |
| L2 cache / branch mispredict | ~4 / ~3 ns |
| Main memory reference | ~100 ns |
| Read 1MB sequential จาก RAM / SSD | ~15 µs / ~0.1–1 ms |
| Read 4K random จาก SSD | ~20–150 µs |
| HDD seek | ~5–10 ms |
| Round-trip ใน datacenter เดียวกัน | ~0.5 ms |
| Cross-region round-trip | ~100–150 ms |
- ผลสรุป: network call = หลายพันเท่าของ RAM access → ลดจำนวน call ก่อน optimize อย่างอื่น; sequential HDD โหลดได้เร็วแต่ random seek แพงมาก → B-tree มีอยู่เพราะ disk

## Core Data Structures (เลือกตาม access pattern)
| Structure | ใช้เมื่อ | Cost | กับดัก |
|---|---|---|---|
| Array / vector | index access, iteration, cache-friendly | get O(1), insert กลาง O(n) | insert/delete กลาง array แพง |
| Linked list | ต้อง splice กลางคันบ่อย, node มีชีวิตยาว | insert/delete O(1) ถ้ามี pointer | pointer chasing = cache miss; จริง ๆ ใช้น้อยมาก, deque มักดีกว่า |
| Deque / ring buffer | queue, sliding window, ring log | ปลายทั้งสอง O(1) | ขนาดคงที่ของ ring buffer |
| Hash table | lookup แบบไม่สน ordering | avg O(1), worst O(n) | load factor (resize), key hash ต้องดี, ordered iteration ไม่ได้; adversarial keys → hash flooding DoS → ต้อง keyed/SipHash |
| Sorted map (RB/AVL) | range query + ordering + O(log n) | ทุก op O(log n) | ช้ากว่า hash เป็นค่าคงที่ |
| Heap / PQ | top-k, scheduling, Dijkstra, median (2 heaps) | push/pop O(log n), peek O(1), heapify O(n) | ไม่ได้ ordering เต็ม, ลบกลางคันต้อง lazy-delete |
| Trie / radix tree | autocomplete, prefix match, IP routing | O(L) ตามความยาว key | memory บวม; radix tree compress แก้ได้ |
| B+tree | disk-backed index, DB | O(log n) แต่ fanout สูง → depth 3–4 พอสำหรับหลักพันล้าน record | เขียนหนักมาก → LSM ดีกว่า |
| LSM tree | write-heavy (RocksDB, Cassandra, time-series) | write O(log n)-ish sequential | compaction กัด CPU/IO; read amplification; range scan ดี |
| Union-Find (DSU) | connectivity, Kruskal, group merging | near O(α(n)) amortized | ต้อง path compression + union by rank ครบ |
| Segment tree / Fenwick | range sum/min + update | O(log n) ทั้งคู่; segment + lazy รองรับ range update | Fenwick เฉพาะ invertible op; segment ซับซ้อนกว่า |
| Skip list | sorted structure + concurrent-friendly | expected O(log n) | ใช้ใน Redis zset, LevelDB memtable |
| Bloom filter | "อาจมี/แน่ไม่มี" ก่อน hit disk/network | O(k), memory ~10 bits/item ที่ FP 1% | false positive มี, ลบไม่ได้ (counting bloom ได้) |
| Count-Min sketch | frequency โดยประมาณ ณ scale | O(k), overestimate เท่านั้น | ผิดเชิงบวกเสมอ |
| HyperLogLog | count distinct ณ scale | KB-level memory สำหรับพันล้าน | error ~1–2% |
| t-digest / DDSketch | quantile (p99) ณ scale | ต่ำกว่าเก็บทุก sample มาก | ประมาณการ |
| LRU / LFU / ARC | cache eviction | O(1) (hash + doubly linked) | LFU มี aging problem; scan-resistant workload → ARC/2Q/SLRU |
| Graph (adjacency list vs matrix) | list: sparse, ไล่เพื่อนบ้าน; matrix: dense, O(1) edge check | — | list = ค่าเริ่มต้นเสมอ |

## Sorting & Searching
- ใช้ built-in ก่อนเสมอ: Timsort (stable, โกงได้กับเกือบ-sorted ข้อมูล; Python/Java), pdqsort (Rust/C++; unstable, ใช้ insertion sort ใน leaf)
- Stable vs unstable: sort หลาย key ต้อง stable (sort ทีละ key จากท้ายมาหน้า)
- Comparison sort ต่ำกว่า Ω(n log n) ไม่ได้; ทะลุได้เมื่อรู้ structure ของ key: counting O(n+k), radix O(d·(n+k)), bucket (uniform distribution) — ใช้เมื่อ key range จำกัด/จำนวนมาก
- External sort (ข้อมูล > RAM): chunk sort ใน RAM → k-way merge ด้วย heap — พื้นฐานของ merge join, MapReduce shuffle
- Binary search: ค่าคลาสสิกที่ต้องแม่น (mid = lo + (hi-lo)/2, invariant, exit condition); ต่อยอด: lower/upper bound, binary search บนคำตอบ (predicate monotonic → หา boundary) — ใช้กับ "ค่าขั้นต่ำที่ทำให้..." เช่น capacity, deadline
- หา element ใน unsorted array ที่จะค้นหลายครั้ง → build hash set/index ก่อน ดีกว่า scan ซ้ำ

## Graph Algorithms
- Traversal: BFS (shortest path แบบ unweighted, level-order), DFS (cycle detect, path enumeration, backtracking)
- Topological sort (Kahn หรือ DFS post-order): ใช้กับ dependency ทั้งหมด — build order, task scheduling, migration order; มี cycle = dependency วน
- Shortest path: Dijkstra (weight ≥ 0, heap, O((V+E) log V)); Bellman-Ford (negative edge ได้, detect negative cycle = arbitrage); 0-1 BFS (deque); Floyd-Warshall (all-pairs, V เล็ก); A* (มี heuristic admissible → ยัง optimal, pathfinding/game); bidirectional search (แหล่ง+ปลายทางชัด → ประหยัด exponential)
- MST: Kruskal (sort edges + DSU), Prim (heap) — network design, clustering
- SCC (Tarjan/Kosaraju, O(V+E)): condensation graph = DAG; ใช้หา "กลุ่มวน" ใน dependency
- Connectivity / grouping: Union-Find บ่อยกว่า BFS ใน streaming/incremental workload
- Max-flow (Ford-Fulkerson/Dinic): assignment, scheduling ที่มี capacity — รู้ว่ามันมีอยู่ + แปลงโจทย์เป็น flow ให้ได้

## Dynamic Programming vs Greedy
- ออกแบบ DP: (1) นิยาม state = ข้อมูลน้อยที่สุดที่ต้องรู้เพื่อต่อยอด (2) transition (3) base case (4) order of evaluation; memoization (top-down) ตอน state บาง ๆ / tabulation (bottom-up) ตอนต้องการ space-optimize
- แพตเทิร์นที่เจอจริง: 1D (Kadane max-subarray, house robber), grid (unique paths), knapsack/subset-sum/partition, LCS + edit distance (Levenshtein = spell check), interval DP (matrix chain, burst balloons), bitmask DP (TSP n ≤ ~22), tree DP (สถานะต่อ subtree), digit DP, DP on DAG (longest path = critical path ของ schedule)
- Greedy ใช้ได้เมื่อ "พิสูจน์ได้" (exchange argument): interval scheduling (เลือกจบก่อน), Huffman, fractional knapsack — greedy ที่ "ดูเหมือนถูก" แต่ไม่มี proof คือบั๊กรอเกิด; ถ้าไม่แน่ใจ ใช้ DP

## String Algorithms
- KMP O(n+m), Z-function, Rabin-Karp (rolling hash, multi-pattern/dedup/plagiarism)
- งานจริงส่วนใหญ่: ใช้ regex engine, DB trigram index (pg_trgm), Lucene/Elastic analyzer — เขียน KMP เองเมื่อจำเป็นจริง
- Levenshtein/fuzzy: bounded edit distance (band) หรือ BK-tree / SymSpell สำหรับ dictionary-scale

## Randomized & Probabilistic
- Fisher-Yates shuffle (uniform) — bug คลาสสิก: สุ่ม j ใน 0..n-1 ทุกรอบ = bias
- Reservoir sampling: สุ่ม k จาก stream ที่รู้ขนาดไม่ได้, O(k) memory
- Monte Carlo estimate (π, volume, tail latency estimate)
- Consistent hashing + virtual nodes: sharding/replica placement ที่ rebalance น้อยที่สุด (Dynamo, Cassandra, memcached client); rendezvous hashing (n เล็ก, ง่าย); jump hash (uniform, O(1))
- Heuristics เมื่อ exact แพงเกิน: greedy + local search, simulated annealing — ยอมรับให้ชัดว่า "คำตอบโดยประมาณ/ดีพอ"

## Concurrency Algorithms
- Rate limiter: token bucket (ยอม burst, ค่าเริ่มต้นดี), leaky bucket (smooth output), fixed window (มี boundary burst), sliding window log (แม่นตาม memory), sliding window counter (compromise) — distributed version ต้องมี shared store (Redis + Lua) หรือ accept approximation
- Retry: exponential backoff + full jitter (sleep = random(0, min(cap, base·2^attempt))) — retry แบบไม่ jitter = synchronized retry storm
- Producer-consumer / bounded queue = backpressure หัวใจของระบบที่โหลดสูง; queue เต็ม → ตัดสินใจ: block / drop / shed
- Thread pool sizing: CPU-bound ≈ cores (+1); IO-bound ≈ cores × (1 + wait/compute) — วัด wait/compute จริง
- Optimistic concurrency (version/CAS + retry) vs pessimistic (lock / SELECT FOR UPDATE): optimistic ดีเมื่อ contention ต่ำ; pessimistic เมื่อ conflict เกิดบ่อยหรือต้อง serialize
- Lock granularity/แตกปัญหา: deadlock (cycle) → ล็อกตามลำดับเดียวกันทั้งระบบ; lock convoy; atomic primitives (CAS) + immutable data ลด lock

## Production Recipes (เจอจริงบ่อย)
- Top-K จาก stream: min-heap ขนาด k (exact, O(n log k)) / Count-Min (approx)
- Dedup ที่ RAM จำไม่ได้: bloom filter หรือ hash-bucket ลง disk
- Nearest neighbor: 1-2 มิติ → R-tree/KD-tree; geo → geohash/H3/S2 (ระวัง edge ของ cell — ค้นเพื่อนบ้าน cell ด้วย); vector high-dim → HNSW/IVF-PQ (ANN)
- Text search/rank: inverted index + BM25 (TF saturation + length norm); hybrid dense+BM25 → cross-encoder rerank สำหรับคุณภาพสูง
- Diff/versioning: Myers diff (git); rolling hash block checksum (rsync)
- Scheduling: next-run computation แบบ lazy (compute next, heap of due jobs), อย่าไล่ poll ทุก job
- Percentile ณ scale: t-digest/DDSketch — ไม่เก็บทุก request
- Serialization เป็น cost จริง: JSON encode/decode บวม CPU — batch ใหญ่ + binary format (protobuf/msgpack) เมื่อ throughput สำคัญ
- Cache locality: array-of-structs ดีตอนอ่านทั้ง record, struct-of-arrays ดีตอน iterate field เดียว; hot loop ที่ chase pointer (linked list/tree) แพงบน modern CPU

## กับดักที่เจอบ่อย
- N+1 query = O(n) network round-trips แม้แต่ละ query เร็ว — นี่คือ O(n²)-ish ที่ profiler ฝั่ง DB มักเจอก่อน
- O(n²) ที่ซ่อนใน `in list`, nested loop, string concat ใน loop (ใช้ builder/join)
- Hash table worst case O(n) กับ adversarial keys (DoS ได้) → keyed hash
- Float equality (ใช้ epsilon) / integer overflow (mid = lo + (hi-lo)/2)
- Premature indexing/partitioning ก่อนรู้ query pattern — index ที่ไม่มีใครใช้ยังจ่าย write cost
- เขียน algorithm เองที่ library มีอยู่ (crypto, sort, shuffle) — แทบทุกครั้งแพ้ library

## Quick Decision Table (ปัญหา → สิ่งแรกที่ควรนึกถึง)
| ปัญหา | นึกถึง |
|---|---|
| ค้นหาบ่อย | hash set/map ก่อน |
| top-k / k ตัวที่ใหญ่สุด | heap ขนาด k |
| range + update | Fenwick/segment tree |
| dependency/order | topological sort |
| shortest path | BFS (unweighted) / Dijkstra (weighted) |
| จัดกลุ่ม/merge | union-find |
| ค่าต่ำสุดที่ทำให้ X จริง | binary search on answer |
| ตัดสินใจเลือก/ไม่เลือกสะสมค่า | DP (knapsack family) |
| count distinct ณ scale | HyperLogLog |
| "มีไหม" ณ scale | Bloom filter |
| shard/rebalance น้อย | consistent hashing |
| จำกัดอัตรา | token bucket + jitter |
| หาใกล้สุด | spatial index (geo/vector ANN) |
| งานหนักแปลก ๆ ที่ exact แพง | heuristics + ยอมรับ approximation |
