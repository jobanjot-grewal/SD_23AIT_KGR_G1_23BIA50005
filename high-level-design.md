# High-Level Design — Music Streaming Platform

---

## 1. System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                                   │
│   Web (React)    iOS / Android App    Desktop App    Smart TV / Alexa       │
└─────────────────────────┬───────────────────────────────────────────────────┘
                          │ HTTPS / WSS
┌─────────────────────────▼───────────────────────────────────────────────────┐
│                     EDGE / CDN LAYER                                        │
│         CloudFront / Akamai — Static Assets, Audio Segments                 │
│                   (Global PoPs for low-latency streaming)                   │
└────────────┬────────────────────────────────────────┬───────────────────────┘
             │ API Calls                              │ Audio HLS/DASH Chunks
┌────────────▼──────────────────────┐    ┌──────────▼──────────────────────┐
│         API GATEWAY               │    │      AUDIO STREAMING SERVICE    │
│  (Kong / AWS API GW)              │    │  HLS/DASH chunk server          │
│  Rate Limiting, Auth, Routing      │    │  Adaptive bitrate negotiation   │
└────────┬──────────────────────────┘    └─────────────────────────────────┘
         │
┌────────▼──────────────────────────────────────────────────────────────────┐
│                         SERVICE MESH (Istio / Envoy)                       │
│                  mTLS between all internal microservices                   │
└───────────────────────────────────────────────────────────────────────────┘
         │
┌────────▼────────────────────────────────────────────────────────────────────────────────────────┐
│                                    MICROSERVICES LAYER                                          │
│                                                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐ │
│  │   User       │  │   Catalog    │  │  Playback &  │  │  Playlist    │  │  Recommendation  │ │
│  │   Service    │  │   Service    │  │  Stream Svc  │  │  Service     │  │  Service (ML)    │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘ │
│         │                 │                  │                  │                   │           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐ │
│  │   Auth /     │  │   Search     │  │  Offline /   │  │   Social     │  │   Ad Insertion   │ │
│  │   OAuth Svc  │  │   Service    │  │  Download Svc│  │   Service    │  │   Service        │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘ │
│         │                 │                  │                  │                   │           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐ │
│  │  Subscription│  │  Podcast     │  │  Royalty /   │  │  Notification│  │  Analytics       │ │
│  │  & Payment   │  │  Service     │  │  Licensing   │  │  Service     │  │  Service         │ │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────────┘ │
└────────────────────────────────────────┬────────────────────────────────────────────────────────┘
                                         │
┌────────────────────────────────────────▼────────────────────────────────────────────────────────┐
│                                  MESSAGE BUS                                                    │
│                           Apache Kafka (Event Streaming)                                        │
│  Topics: stream-events, user-events, search-index-updates, royalty-events, notif-events        │
└────────────────────────────────────────┬────────────────────────────────────────────────────────┘
                                         │
┌────────────────────────────────────────▼────────────────────────────────────────────────────────┐
│                               DATA & STORAGE LAYER                                              │
│                                                                                                 │
│  ┌─────────────────┐   ┌───────────────────┐   ┌────────────────┐   ┌──────────────────────┐  │
│  │  PostgreSQL      │   │   Apache Cassandra │   │  Redis Cluster │   │  Elasticsearch       │  │
│  │  (Users, Auth,   │   │   (Play History,   │   │  (Sessions,    │   │  (Full-text Search,  │  │
│  │   Billing)       │   │    Stream Events,  │   │   Feed Cache,  │   │   Autocomplete)      │  │
│  │  [Multi-region   │   │    Royalties)      │   │   Rate Limits) │   │                      │  │
│  │   read replicas] │   │  [Multi-DC]        │   │                │   │                      │  │
│  └─────────────────┘   └───────────────────┘   └────────────────┘   └──────────────────────┘  │
│                                                                                                 │
│  ┌───────────────────────────────────────────────────────────────────────────────────────────┐  │
│  │            Object Storage — AWS S3 / GCS (Audio Files, Cover Art, Podcast Episodes)       │  │
│  │            Replicated across 3 regions; DRM-encrypted audio chunks                        │  │
│  └───────────────────────────────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Components

### 2.1 Client Layer
Users interact through Web, iOS/Android, Desktop, and Smart TV clients. All clients use the same REST/GraphQL API and WebSocket connections for real-time features (friend activity, notifications).

### 2.2 CDN / Edge Layer
- **Purpose:** Distribute static assets (JS, CSS, images) and audio segments globally.
- **Technology:** CloudFront or Akamai with 200+ global PoPs.
- **Audio delivery:** Audio is transcoded to HLS/DASH and chunked (10-second segments). CDN caches these chunks close to users.
- **Benefit:** Reduces latency from ~200 ms to ~20 ms for cached audio segments; absorbs 90%+ of audio traffic, shielding origin servers.

### 2.3 API Gateway
- **Purpose:** Single entry point for all API traffic.
- **Responsibilities:** TLS termination, JWT validation, rate limiting (per user/IP), request routing to microservices, load balancing.
- **Technology:** Kong Gateway or AWS API Gateway with custom authorizer Lambda.

### 2.4 Audio Streaming Service
- Negotiates adaptive bitrate with the client (HLS/DASH).
- Signs time-limited URLs for audio segment access on S3 (prevents hotlinking).
- Tracks stream position for resume and royalty calculation.

### 2.5 Microservices

| Service | Responsibility | Primary DB |
|---|---|---|
| **User Service** | Registration, profile, follow graph | PostgreSQL |
| **Auth Service** | Login, OAuth, JWT issuance, refresh | PostgreSQL + Redis |
| **Catalog Service** | Songs, albums, artists CRUD | PostgreSQL + Elasticsearch |
| **Search Service** | Full-text search, autocomplete, faceted filters | Elasticsearch |
| **Playback Service** | Play session state, queue, device handoff | Redis + Cassandra |
| **Playlist Service** | CRUD for playlists, collaboration | PostgreSQL |
| **Recommendation Service** | ML-based personalized feeds, radio | Cassandra + Feature Store |
| **Offline/Download Service** | DRM license issuance, download tracking | PostgreSQL |
| **Social Service** | Friend activity, sharing | Cassandra |
| **Subscription & Payment** | Billing, plan management | PostgreSQL (ACID) |
| **Ad Insertion Service** | Ad scheduling for free-tier users | Redis |
| **Royalty/Licensing Service** | Per-stream royalty computation | Cassandra + Data Warehouse |
| **Notification Service** | Push notifications, emails, in-app | Kafka consumer |
| **Analytics Service** | User events, A/B tests, reporting | Data Warehouse (Redshift/BigQuery) |
| **Podcast Service** | Episode catalog, position tracking | PostgreSQL + Cassandra |

### 2.6 Message Bus — Apache Kafka
All inter-service events flow through Kafka. Key topics:

- `stream-events` — every play/pause/skip/complete event (drives royalties, analytics, recommendations)
- `user-events` — sign-up, follow, playlist creation
- `search-index-updates` — catalog changes trigger Elasticsearch re-indexing
- `royalty-events` — aggregated stream counts for licensing computation
- `notification-events` — triggers push/email notifications

Kafka ensures decoupled, fault-tolerant, at-least-once delivery with replay capability.

### 2.7 Data Layer

| Store | Use Case | Why |
|---|---|---|
| **PostgreSQL** | Users, billing, playlists, catalog metadata | ACID, relational, strong consistency |
| **Apache Cassandra** | Play history, stream events, royalties | High write throughput, time-series, multi-DC |
| **Redis Cluster** | Sessions, feed cache, rate limiting, ad state | Sub-ms reads, TTL, pub/sub |
| **Elasticsearch** | Search, autocomplete | Inverted index, BM25 ranking, facets |
| **S3 / GCS** | Audio files, cover art, podcast episodes | Durable, cheap, globally replicable |
| **Data Warehouse (Redshift)** | Analytics, royalty reports, A/B test results | OLAP, columnar, large scans |

---

*Last updated: System Design Case Study v1.0*
