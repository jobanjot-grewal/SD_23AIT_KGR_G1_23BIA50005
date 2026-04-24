# Scaling Strategy — Music Streaming Platform

---

## 1. Load Balancing

### Global Traffic Distribution — DNS + Anycast
At the outermost edge, **latency-based DNS routing** (Route 53 / Cloudflare) resolves requests to the nearest regional cluster (e.g., US-East, EU-West, AP-Southeast). Users are automatically routed to the lowest-latency region.

```
User (India) → DNS resolves api.musicplatform.com → AP-Southeast region
User (US)    → DNS resolves api.musicplatform.com → US-East region
```

### CDN — Audio Segment Load Balancing
Audio accounts for ~95% of all data transferred. CDN PoPs (200+) absorb this traffic before it ever reaches origin servers. Cache hit rate target: **> 90%** for popular tracks. Long-tail tracks are fetched from S3 origin and then cached at the PoP.

### Application Load Balancer (L7)
Within each region, an **Application Load Balancer** (AWS ALB or GCP HTTPS LB) sits in front of the API Gateway. It performs:

- **Round-robin with health checks** — unhealthy instances removed within 10 seconds.
- **Sticky sessions** — disabled; all services are stateless (session state in Redis).
- **TLS termination** — offloaded at ALB; services communicate over mTLS via Istio.
- **Path-based routing** — `/stream/*` routes to the Audio Streaming Service cluster; `/api/*` routes to the API Gateway cluster.

### API Gateway — Rate Limiting as Load Protection
The Kong API Gateway enforces per-user and per-IP rate limits using a Redis-backed sliding window counter. This prevents a single client from overwhelming downstream services:

- Free users: 100 API requests/minute.
- Premium users: 1,000 API requests/minute.
- Upload/ingestion pipeline: separate quota.

### Service-to-Service — Kubernetes + Envoy Sidecar
Internally, services run on **Kubernetes**. Each pod has an Envoy sidecar (Istio service mesh) that handles:

- Client-side load balancing using **least-connections** algorithm.
- Automatic retries (2 retries with 50 ms / 100 ms backoff) for 5xx responses.
- Circuit breaker: open circuit when error rate > 50% over 10-second window; half-open after 30 seconds.

### Horizontal Pod Autoscaling (HPA)
Each microservice has HPA configured:

| Service | Scale Trigger | Min Replicas | Max Replicas |
|---|---|---|---|
| Catalog Service | CPU > 60% | 3 | 50 |
| Playback Service | Req/sec > 500/pod | 5 | 200 |
| Search Service | CPU > 70% | 3 | 30 |
| Recommendation Service | CPU > 60% | 2 | 20 |
| Stream Service | Active connections > 1000/pod | 10 | 500 |

---

## 2. Caching Strategy

### Layer 1 — CDN Cache (Audio & Static Assets)
Audio files are transcoded to HLS/DASH and stored as small segments (~10 seconds each) in S3. The CDN caches these segments aggressively:

- **Cache-Control:** `public, max-age=31536000` (1 year) — audio segments are immutable once created.
- **Cover art / images:** `public, max-age=604800` (7 days).
- **Cache key:** includes track_id + quality tier (96/160/320 kbps) + segment_number.
- **Invalidation:** triggered by the Catalog Service on takedown; CDN purge API call.
- **Expected cache hit rate:** > 95% for top 10,000 tracks; ~60% overall.

### Layer 2 — Redis Application Cache
Redis Cluster (6 nodes, 3 primary + 3 replicas) handles read-heavy application data:

| Key Pattern | Content | TTL | Invalidation |
|---|---|---|---|
| `feed:{user_id}` | Home feed JSON | 30 min | On new follow/listen event (Kafka consumer) |
| `track:{track_id}` | Track metadata | 1 hour | On catalog update |
| `album:{album_id}` | Album + tracks | 1 hour | On catalog update |
| `autocomplete:{prefix}` | Search suggestions | 5 min | Rolling expiry |
| `trending:global` | Top 200 tracks (ZSET) | 15 min | Recomputed by cron job |
| `trending:country:{cc}` | Top 100 per country (ZSET) | 15 min | Recomputed by cron job |
| `session:{user_id}` | Auth session + plan | 1 hour | On logout / plan change |
| `rate:{user_id}:api` | Request count | 60 sec | Auto-expiry |

**Cache-Aside Pattern** is used for all application caches:
1. Service checks Redis; if hit → return cached value.
2. If miss → query PostgreSQL/Cassandra → write to Redis with TTL → return value.

**Write-Through** is used for session data: on JWT issue, write to both PostgreSQL and Redis simultaneously.

### Layer 3 — In-Process / JVM Cache (Catalog Service)
The Catalog Service maintains a local **Caffeine cache** (LRU, max 10,000 entries) for the hottest track and album objects. This eliminates Redis round-trips for the top 0.01% of content, reducing latency for popular tracks to < 1 ms.

### Recommendation Pre-Computation
Daily and Weekly recommendations are expensive to compute in real time. Instead:

1. An offline **Spark ML** job runs nightly, computing recommendations for all active users.
2. Results are written to Redis (`feed:{user_id}`) and a Cassandra table.
3. On request, the Recommendation Service reads from Redis (< 1 ms) and returns instantly.
4. For new users (< 5 plays), fallback to global trending + genre-based rules.

### Cache Stampede Prevention
On TTL expiry for a popular key (e.g., trending chart), multiple pods would simultaneously miss the cache and query the DB — the "thundering herd" problem. Mitigations:

- **Probabilistic early expiration:** re-compute the cache slightly before expiry using XFetch algorithm.
- **Mutex lock:** first thread to miss acquires a Redis lock and recomputes; others wait and then read the refreshed value.

---

## 3. Database Scaling

### PostgreSQL — Relational / Transactional Data

**Vertical scaling first:** Primary database nodes run on 64-vCPU, 256 GB RAM instances to maximize single-node throughput.

**Read replicas:** 3 read replicas per region. All read-heavy queries (user profile lookups, playlist fetches, catalog reads that miss cache) are routed to replicas. Writes always go to the primary.

```
Writes  →  Primary (1)
Reads   →  Replica A / Replica B / Replica C  (round-robin)
```

**Connection pooling:** PgBouncer sits between services and Postgres, maintaining a fixed pool of DB connections and serving many application threads. Prevents connection exhaustion at scale.

**Partitioning:** The `play_history` and large audit tables are range-partitioned by month. Old partitions are moved to cheaper cold storage (Redshift) after 90 days.

**Multi-region active-passive:** Primary region (US-East) handles all writes via synchronous replication to a standby primary. In case of region failure, the standby is promoted with < 60 seconds RPO.

---

### Apache Cassandra — High-Throughput / Time-Series Data

Cassandra is the primary store for play events, royalty counters, and session state — all write-heavy, append-only workloads.

**Cluster topology:**
- 3 data centers (US-East, EU-West, AP-Southeast)
- 6 nodes per DC (18 total)
- Replication factor: 3 (one copy per DC)
- Consistency level: `LOCAL_QUORUM` for writes; `LOCAL_ONE` for reads (accepting eventual consistency for play history)

**Horizontal scaling:** Add nodes to a DC; Cassandra automatically rebalances tokens. No downtime required. Target: each node handles < 30,000 writes/second.

**Data modeling principles:**
- Partition keys chosen to distribute writes evenly across nodes (e.g., `user_id` for play history — avoids hot partitions).
- Wide rows for time-series data: `play_history` partitioned by `user_id`, clustered by `played_at DESC` for efficient "latest plays" reads.
- `COUNTER` type for royalty tallies — Cassandra handles concurrent increments without distributed locks.

---

### Elasticsearch — Search Index

**Cluster:** 15 nodes (3 master-eligible, 12 data nodes).

**Sharding:** The `tracks` index is split into 12 primary shards (1 shard per data node, avoiding hotspots), 1 replica per shard → 24 shards total. This allows 12× parallel search across all data nodes.

**Scaling writes (ingestion):** New tracks flow via Kafka → an Elasticsearch indexer consumer. Bulk indexing (500 docs/request) minimizes overhead. Index refresh interval set to 5 seconds (not real-time) to reduce segment merge overhead.

**Scaling reads:** Search queries are distributed across all 12 shard copies. A new query from the search service goes to the coordinating node → fan out to 12 shard queries → merge results → return. Adding nodes increases parallelism linearly.

---

### Object Storage (S3) — Audio Files

S3 is inherently horizontally scalable with no configuration. Scaling considerations:

- **Prefix randomization:** Audio file keys are prefixed with the first 4 chars of a hash (e.g., `a3f2/track-uuid/160kbps/`). This distributes objects across S3's internal partitions, preventing throughput throttling on a single prefix.
- **Transfer Acceleration:** Enabled for upload (label ingestion). Uploads go to the nearest AWS edge location and travel AWS backbone to the S3 bucket.
- **Multi-part upload:** Audio files > 100 MB are uploaded in 50 MB parts in parallel, maximizing upload throughput.
- **Cross-region replication:** All audio objects replicated to EU and AP buckets for low-latency CDN origin access.

---

### Database Scaling Summary

| Store | Scaling Approach | Read Strategy | Write Strategy |
|---|---|---|---|
| PostgreSQL | Read replicas + partitioning | Route to replicas; cache in Redis | Primary only; connection pool |
| Cassandra | Horizontal nodes per DC | LOCAL_ONE (eventual) | LOCAL_QUORUM; bulk writes |
| Elasticsearch | Sharding + replica shards | Distributed fan-out | Bulk indexing via Kafka |
| Redis | Cluster mode (hash slots) | Any replica | Primary per slot |
| S3 | Managed; prefix randomization | CDN origin reads | Multi-part parallel upload |

---

## 4. Overall Capacity Estimates

| Metric | Target | How Achieved |
|---|---|---|
| Concurrent streams | 10M | CDN absorbs 95%; Playback Service auto-scales |
| API requests/sec | 500K | API GW + HPA; Redis caches reduce DB load by ~80% |
| Audio storage | ~200 PB | S3 cross-region; 5 quality tiers per track |
| Search QPS | 50K | Elasticsearch 15-node cluster; autocomplete in Redis |
| Play events/sec | 5M writes/sec | Cassandra multi-DC cluster; Kafka buffering |
| DB write throughput | 100K TPS | PgBouncer + connection pooling; CQRS pattern |

---

*Last updated: System Design Case Study v1.0*
