# System Design Knowledge Base
*Synthesized from: Scaler Academy 7-hour System Design Course + DesignGurus Framework*

---

## 1. THE 5-STEP INTERVIEW FRAMEWORK

### Step 1 — Gather Requirements (1–3 min)
- Restate the problem in your own words even if it seems clear.
- Ask: What features are in scope? Personalization? Analytics? Expiry? Rate limits?
- Identify: Functional requirements (features) + Non-functional requirements (availability, latency, consistency).

### Step 2 — Estimate Scale
| Metric | How to Calculate |
|---|---|
| Daily Active Users (DAU) | Given or assumed |
| Write users | DAU × write% (typical: 10%) |
| Read users | DAU × read% (typical: 90%) |
| Daily storage | write_users × record_size_KB |
| Yearly storage | daily × 365 |
| QPS | requests/day ÷ 86,400 (≈ ÷ 10^5) |

- Storage < 1TB → single machine may suffice (no mandatory sharding).
- Read QPS > 10K → consider caching and/or read replicas.
- Write QPS > 1K → consider write sharding.

### Step 3 — Define Design Goals
- **CAP trade-off:** Consistency vs. Availability under partition?
- **Latency:** Real-time (< 100ms) vs. batch (seconds acceptable)?
- **Consistency level:** Strong vs. eventual?

### Step 4 — Design for Single Server First
1. **Schema** — always start with RDBMS (never jump directly to NoSQL — red flag).
2. **APIs** — define REST endpoints, request/response shapes.
3. **Business logic** — describe the core algorithm.
4. Identify the bottleneck before adding distributed complexity.

### Step 5 — Scale to Target Numbers
- Add sharding, replication, caching, load balancing, CDN, message queues as needed.
- Return to requirements and validate every feature is covered.

---

## 2. RELATIONAL DATA MODELING

### Rules
- **List features first → identify entities (nouns) and relationships (verbs).**
- Start with RDBMS. Move to NoSQL only when justified.
- Avoid storing lists inside a column — forces table scans (`LIKE %value%`).

### Relationship Patterns
| Type | Modeling | Example |
|---|---|---|
| One-to-Many | FK on the "many" side | User → Posts |
| Many-to-Many | Junction/mapping table | User ↔ Skills |
| Self-referential M:M | Same table with two FKs + status column | User → User (followers: `follower_id`, `followee_id`, `is_accepted`) |
| Generic "likes" | `entity_id` + `entity_type` column | Avoids separate like tables per entity type |

### Key Decisions (LinkedIn example)
- Skills → separate `skills` table + `user_skills` mapping table.
- Education vs. Company → separate tables (different attributes prevent null-heavy columns).
- Images → store URI (S3/CDN URL), never binary in DB.
- Connections → one row per pair with `is_accepted` boolean (saves 50% space vs. two rows).

---

## 3. SCALING STRATEGIES

### Vertical vs. Horizontal
| | Vertical | Horizontal |
|---|---|---|
| Meaning | Bigger machine | More machines |
| Ceiling | Hardware limits | Effectively infinite |
| SPOF | Yes | No (with LB) |
| Complexity | Low | Higher |

### DNS and Geo-Routing
- DNS maps domain → IP. Caching propagates slowly (hours to days).
- Put a Load Balancer between DNS and app servers — DNS records rarely need changing.
- Geo-based routing: route users to nearest datacenter IP.

---

## 4. LOAD BALANCING

### Layer 4 vs. Layer 7
| | L4 (Transport) | L7 (Application) |
|---|---|---|
| Routes by | IP + Port | Headers, URL path, method |
| Speed | Faster | Slightly slower |
| Visibility | Low | Full request visible |

### Routing Algorithms
| Algorithm | Description | Weakness |
|---|---|---|
| Round Robin | 1-2-3-1-2-3 | Ignores capacity |
| Weighted Round Robin | Weight ∝ server capacity | Manual config |
| Least Connections | Route to server with fewest open connections | Ignores capacity |
| Least Response Time | Connections + avg response time | Most overhead |
| IP/URL Hash | Deterministic → same client → same server | Required for stateful systems |

### Benefits
1. Eliminates SPOF (active/standby with floating static IP).
2. Enables rolling deploys without DNS changes.
3. Places app servers in private network (only LB is internet-facing).
4. Handles TLS termination.

---

## 5. STATELESS VS. STATEFUL SYSTEMS

| | Stateless | Stateful |
|---|---|---|
| Session state | Stored externally (DB/Redis) | In-process memory |
| Scale | Trivial (any server handles any request) | Hard (must route to same server) |
| Failure resilience | High | Low (state lost on crash) |
| Latency | Higher (network IO per request) | Lower |
| Use when | Most systems | Short-lived, extreme latency needs (game match state) |

---

## 6. CONSISTENT HASHING

### Problem with Modulo Hashing
- `key % N` — when N changes, almost all keys remap. Fraction remapped ≈ `1 - min(M,N)/max(M,N)`.

### Consistent Hashing Solution
- Place servers and keys on a **circular ring** (0 → 10^18).
- Key's server = first server found going **clockwise** from the key's hash.
- Adding/removing a server only affects the keys in that server's arc.

### Virtual Nodes (Labels)
- Each server gets multiple positions on the ring (e.g., A0–A9, B0–B9, C0–C9).
- More powerful server → more labels → proportionally more load.
- Ensures even distribution and weighted routing.

### Used In
- Kafka, Cassandra partition routing.
- Sticky-session load balancing for stateful services.
- Uber's dispatch/cap-finder service.

---

## 7. CACHING

### Core Concepts
- **Cache Hit:** Data found in cache → fast.
- **Cache Miss:** Not in cache → fetch from DB, load into cache.
- Cache is always smaller than the source of truth.

### Update Strategies
| Strategy | Mechanism | Use When |
|---|---|---|
| Write-Through | Write to cache AND DB; return success only after both succeed | Strong consistency required |
| Cache Invalidation | On DB write, delete the cached entry; re-fetch on next read | Decoupled, eventual consistency |
| Write-Behind (Lazy) | Write to cache, async DB sync | High write throughput; risk of data loss |
| Cache-Aside | App checks cache first; on miss, reads DB and populates cache | Most common pattern |

### In Interviews — Always Specify
1. What is the **cache key**?
2. What is the **cache value**?
3. What **type** of cache (client-side, Redis, CDN, DB query cache)?
4. What is the **invalidation strategy**?
- Vague "use Redis/caching" without these = red flag.

### Redis
- In-memory, single-threaded (event-driven). Sub-5ms latency. Millions of QPS per instance.

---

## 8. CAP THEOREM + PACELC

### CAP Theorem
- **C**onsistency: Every read returns the most recent write.
- **A**vailability: Every request gets a response.
- **P**artition Tolerance: System survives network partitions between nodes.
- **Rule:** When a partition occurs, choose C or A — you cannot have both.

### PACELC Extension
- **No partition (Else):** Choose between **L**atency and **C**onsistency.
- High consistency → higher latency (wait for all replicas to confirm write).
- Low consistency → lower latency (write-and-return, eventual sync).

### Eventual Consistency
- AP systems synchronize after partition resolves.
- Suitable when temporary stale data is acceptable (timelines, URL reads).

### CAP Choices by System
| System | Choice | Rationale |
|---|---|---|
| URL shortener | AP (eventual) | Availability critical for viral links |
| Typeahead | AP (eventual) | Slightly stale top-K results are fine |
| Uber booking | CP (strong) | Double-booking is catastrophic |
| Tinder swipes | AP (eventual) | Profile update delay tolerable |
| Twitter timeline | AP (eventual) | Missing one tweet temporarily is fine |
| Financial transactions | CP (strong) | Data loss is unacceptable |

---

## 9. DATABASE SELECTION GUIDE

| Need | Technology | Reason |
|---|---|---|
| Fast key-value lookup | **Redis** | Sub-5ms, in-memory |
| Large, write-heavy, growing | **Cassandra** | Distributed, append-optimized, no joins |
| Relational, transactional | **PostgreSQL / MySQL** | ACID, joins, FK integrity |
| Images/videos | **S3 + CDN** | Blob storage + edge caching |
| Full-text search | **Elasticsearch (Lucene)** | Inverted index, distributed shards |
| Stream processing | **Kafka + Spark/Storm** | High-throughput event pipeline |
| Geospatial | **Google S2 / Geohash / PostGIS** | Converts 2D coords to 1D indexable keys |
| Time-series | **InfluxDB / Cassandra** | Append-only, time-ordered |

---

## 10. CASE STUDY — URL SHORTENER

### Scale
- 1M DAU, 10% writers = 100K writes/day.
- 1 KB/record → 100 MB/day → ~36 GB/year → one machine can hold it.

### APIs
- `POST /shorten` — body: `{url, expiry}` → returns short code.
- `GET /{code}` → 301/302 redirect to long URL.

### Schema
```
url_mappings(short_url PK, long_url, user_id, created_at, expires_at)
```

### Short Code Generation
| Approach | Problem |
|---|---|
| Auto-increment ID | Sequential → guessable (enumeration attack) |
| MD5/SHA-256 | 32 chars — too long; truncation causes collisions |
| UUID | 32 chars — unnecessarily long |
| **Base-62** | 62 chars (a-z, A-Z, 0-9). 62^6 ≈ 56B codes ✓ |

**Best approach:** Pre-generate Base-62 codes → load into HashSet (shuffle removes guessability) → distribute batches of ~1M codes per app server.

**Expiry policy:** Always ask the interviewer. Expiry bounds storage growth — key insight.

---

## 11. CASE STUDY — TYPEAHEAD / GOOGLE SEARCH AUTOCOMPLETE

### Data Structure: Trie
- Each node = one character. Terminal nodes store `frequency`.
- Naive top-K search = O(N) subtree traversal per query.

### Optimization 1: Min-Heap at Each Node
- Store a **Min-Heap of size K** (top-K references) at each trie node.
- O(1) top-K lookup at any prefix.

### Optimization 2: Reduce Write Load
- **HashMap aggregation:** Buffer click counts in memory; flush to trie only when count exceeds threshold (reduces writes ~1000x).
- **Sampling:** Record 1 in 100 clicks — popular terms still surface via large numbers.

### Optimization 3: Sharding
- Shard by 2–3 char prefix → assign to servers via consistent hashing.
- Each shard: Master-Slave replicated.

### Client Optimization
- **Debouncing:** Wait ~300–600ms after last keystroke before firing request. Reduces API calls dramatically.

### Persistence
- Trie lives in RAM. No native DB supports tries — serialize as objects to disk.

---

## 12. CASE STUDY — TINDER / DATING APP

### Services
```
Client → API Gateway → Profile Service
                     → Swipe Service
                     → Recommendation Service
                     → Chat Service
                     → Image Service (S3 + CDN)
```

### Recommendation: Filtering
- **Hard preferences (filter):** Age, location, gender orientation — apply as DB WHERE conditions.
- **Soft preferences (rank):** Interests, hobbies — apply as ranking signals after filtering.

### Location Querying
- Single-column SQL index on lat or lon is insufficient (two-dimensional problem).
- **Best approach: Geo Sharding + Quad Trees.**
  - Divide map into grids → shard by grid ID via consistent hashing.
  - Quad Trees: merge low-density cells, split high-density cells → equal load per shard.

### Cross-Timezone Resource Sharing
- India and US have non-overlapping peak hours → reuse same shards across timezones (except EU — data residency laws).

### Chat
- **WebSocket** (persistent TCP) + **XMPP** protocol (peer-to-peer symmetric).
- Chat service stores `user_id → connection_id` mapping.
- Flow: Sender → Chat Service → verify match (Swipe Service) → look up receiver's connection ID → deliver.

### Auth: JWT tokens (never passwords in transit). Gateway validates before routing.

---

## 13. CASE STUDY — UBER

### Scale
- 100M MAU, 10M rides/day (~100 QPS).
- 1M drivers/day, location ping every 4–5 seconds.

### Communication
- HTTP: booking requests, profile CRUD (synchronous).
- WebSocket: driver location pings, ride notifications (async, persistent TCP).

### Key Services

#### Map Service
- (lat, long) → Chunk ID via **Google S2** (sphere → hierarchical cells).
- ETA via road distance (not Euclidean). Price estimation.

#### Location Service
- **Redis:** Latest driver location. ~25 MB for 1M drivers. Fast O(1) reads.
- **Cassandra:** Historical location trail. Append-only, unbounded growth.
- Historical uses: route disputes, ML training, fraud detection.

#### Cap Finder / Dispatch
- `chunk_id → [driver_ids]` mapping.
- Implemented as consistent hashing ring of servers.
- **Gossip Protocol** for inter-server coordination when chunk responsibilities change.
- Flow: User location → chunk ID → nearby chunk IDs → dispatch servers → WebSocket ping to drivers.

#### Trip Service
- Active trips: **SQL** (high-frequency reads, sub-second latency).
- Completed trips: archived to **Cassandra** via Cron job.

#### Payment Service
- Triggered on trip status = `ended`.
- Fare = f(distance, time, surge) → external payment gateway.

### ML Applications
- Preferred pickup points (aggregate historical pings).
- Fraud detection (incentive trip patterns).
- Predictive dispatch (pre-notify nearby drivers).

### Observability: All services → Kafka → ELK Stack (Elasticsearch, Logstash, Kibana).

---

## 14. CASE STUDY — TWITTER / X

### Scale
- 300M DAU. 6K tweet writes/sec. 600K timeline reads/sec → **read-heavy**.

### Schema
```
users(user_id PK, ...)
tweets(tweet_id PK, user_id FK, content, created_at)
followers(follower_id, followee_id)  -- unidirectional
```

### Read Optimization
- Store user + tweet data in both **PostgreSQL** (durability) + **Redis** (read QPS).

### Home Timeline — Fan-out on Write
- When a user tweets → inject tweet ID into each follower's home timeline list in Redis.
- O(1) read per timeline request.

### Fan-out Problem: Celebrities
- Celebrity with 50M followers → 50M Redis writes per tweet → too slow.
- **Hybrid strategy:**
  - Regular users (< N followers): fan-out on write.
  - Celebrities (> N followers): fan-out on read — merge celebrity tweets at request time.

### Search — Inverted Index (EarlyBird / Lucene)
- Tokenize tweets → `word → [tweet_ids]` mapping.
- **Scatter-Gather:** Query distributed to all EarlyBird shards; results merged and re-ranked.

---

## 15. LOW-LEVEL DESIGN (LLD) PATTERNS

### Builder Pattern
- Use when objects have many optional fields or must be validated on construction.
- Make constructor `private`; only Builder can instantiate.
- Steps: `new Builder().setX().setY().build()`.

### Separation of Concerns
- Each class handles one responsibility.
- Example (Tic-Tac-Toe): `Board` handles grid logic, `Game` handles turns/win detection, `Player` is a plain entity.

### Extensibility Principles
- Parameterize hardcoded values (board size, player count).
- Use generic types/interfaces over concrete classes.
- Design for n-players, n×n board from the start.

### Testing
- Test both success and failure paths.
- `expect(() => fn()).toThrow()` for error paths.
- Tests act as regression guards during refactoring.

---

## 16. FORMULAS REFERENCE

| Calculation | Formula |
|---|---|
| Daily storage | `write_users × record_size` |
| Yearly storage | `daily_storage × 365` |
| QPS | `requests_per_day ÷ 86,400` |
| Base-62 space | `62^n` (n = code length) |
| Active trips | `QPS × avg_trip_duration_seconds` |
| Driver location table | `num_drivers × 16 bytes ≈ 25 MB for 1M drivers` |
| Modulo hash redistribution | `≈ 1 - min(M,N)/max(M,N)` |

---

## 17. COMMON RED FLAGS IN INTERVIEWS

1. Jumping directly to NoSQL without justification.
2. Saying "use caching" without specifying key, value, type, invalidation strategy.
3. Using UUID/MD5/SHA as short codes without reasoning about length and collisions.
4. Auto-increment primary key when the natural key enables better lookup.
5. Denormalizing everything into one table (NoSQL mindset on relational problems).
6. Not asking clarifying questions at the start.
7. Not validating all requirements at the end.
8. Ignoring single points of failure in the architecture.
9. Not estimating scale before choosing technologies.
10. Proposing strong consistency everywhere without considering latency cost.

---

## 18. BATCH VS. STREAM PROCESSING

| | Batch | Stream |
|---|---|---|
| When to use | Periodic, post-hoc processing | Real-time, continuous data |
| Latency | High (minutes to hours) | Low (milliseconds to seconds) |
| Examples | Salary processing, IRCTC reconciliation, match leaderboard | Fraud detection, live sentiment, real-time dashboards |
| Tools | Hadoop, Spark batch, Cron jobs | Kafka, Spark Streaming, Apache Storm, Flink |
