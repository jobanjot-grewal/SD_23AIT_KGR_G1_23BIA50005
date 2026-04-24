# Low-Level Design — Music Streaming Platform

---

## 1. Database Schema

### PostgreSQL — Relational / Transactional Data

```sql
-- ─────────────────────────────────────────────
-- USERS & AUTH
-- ─────────────────────────────────────────────

CREATE TABLE users (
    user_id       UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    email         VARCHAR(255)  NOT NULL UNIQUE,
    username      VARCHAR(64)   NOT NULL UNIQUE,
    password_hash VARCHAR(255),                        -- NULL for OAuth-only accounts
    display_name  VARCHAR(128),
    avatar_url    TEXT,
    country_code  CHAR(2)       NOT NULL DEFAULT 'US',
    birth_date    DATE,
    is_verified   BOOLEAN       NOT NULL DEFAULT FALSE,
    created_at    TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE TABLE oauth_providers (
    id            BIGSERIAL     PRIMARY KEY,
    user_id       UUID          NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    provider      VARCHAR(32)   NOT NULL,              -- 'google', 'facebook'
    provider_uid  VARCHAR(255)  NOT NULL,
    UNIQUE (provider, provider_uid)
);

CREATE TABLE refresh_tokens (
    token_hash    VARCHAR(64)   PRIMARY KEY,
    user_id       UUID          NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    device_id     VARCHAR(128),
    expires_at    TIMESTAMPTZ   NOT NULL,
    revoked       BOOLEAN       NOT NULL DEFAULT FALSE,
    created_at    TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

-- ─────────────────────────────────────────────
-- SUBSCRIPTIONS & BILLING
-- ─────────────────────────────────────────────

CREATE TABLE subscription_plans (
    plan_id       SMALLINT      PRIMARY KEY,
    name          VARCHAR(32)   NOT NULL,              -- 'free', 'premium', 'family'
    price_cents   INT           NOT NULL,
    currency      CHAR(3)       NOT NULL DEFAULT 'USD',
    features      JSONB         NOT NULL DEFAULT '{}'
);

CREATE TABLE subscriptions (
    subscription_id UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID        NOT NULL REFERENCES users(user_id),
    plan_id         SMALLINT    NOT NULL REFERENCES subscription_plans(plan_id),
    status          VARCHAR(16) NOT NULL DEFAULT 'active', -- active, cancelled, past_due
    current_period_start TIMESTAMPTZ NOT NULL,
    current_period_end   TIMESTAMPTZ NOT NULL,
    stripe_subscription_id VARCHAR(128),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ─────────────────────────────────────────────
-- MUSIC CATALOG
-- ─────────────────────────────────────────────

CREATE TABLE artists (
    artist_id     UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    name          VARCHAR(255)  NOT NULL,
    bio           TEXT,
    image_url     TEXT,
    country_code  CHAR(2),
    genres        TEXT[]        NOT NULL DEFAULT '{}',
    monthly_listeners BIGINT    NOT NULL DEFAULT 0,
    created_at    TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE TABLE albums (
    album_id      UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    title         VARCHAR(255)  NOT NULL,
    artist_id     UUID          NOT NULL REFERENCES artists(artist_id),
    album_type    VARCHAR(16)   NOT NULL DEFAULT 'album', -- album, single, ep, compilation
    release_date  DATE          NOT NULL,
    cover_url     TEXT,
    label         VARCHAR(128),
    total_tracks  SMALLINT,
    created_at    TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE TABLE tracks (
    track_id      UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    title         VARCHAR(255)  NOT NULL,
    album_id      UUID          NOT NULL REFERENCES albums(album_id),
    artist_id     UUID          NOT NULL REFERENCES artists(artist_id),
    track_number  SMALLINT      NOT NULL,
    disc_number   SMALLINT      NOT NULL DEFAULT 1,
    duration_ms   INT           NOT NULL,
    explicit      BOOLEAN       NOT NULL DEFAULT FALSE,
    isrc          VARCHAR(12)   UNIQUE,                -- International Standard Recording Code
    genres        TEXT[]        NOT NULL DEFAULT '{}',
    lyrics_url    TEXT,
    audio_file_key TEXT         NOT NULL,              -- S3 object key (base, no bitrate)
    play_count    BIGINT        NOT NULL DEFAULT 0,
    is_playable   BOOLEAN       NOT NULL DEFAULT TRUE,
    created_at    TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_tracks_album ON tracks(album_id);
CREATE INDEX idx_tracks_artist ON tracks(artist_id);

-- ─────────────────────────────────────────────
-- PLAYLISTS
-- ─────────────────────────────────────────────

CREATE TABLE playlists (
    playlist_id   UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id      UUID          NOT NULL REFERENCES users(user_id),
    name          VARCHAR(255)  NOT NULL,
    description   TEXT,
    cover_url     TEXT,
    is_public     BOOLEAN       NOT NULL DEFAULT TRUE,
    is_collaborative BOOLEAN    NOT NULL DEFAULT FALSE,
    follower_count INT          NOT NULL DEFAULT 0,
    created_at    TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE TABLE playlist_tracks (
    playlist_id   UUID          NOT NULL REFERENCES playlists(playlist_id) ON DELETE CASCADE,
    track_id      UUID          NOT NULL REFERENCES tracks(track_id),
    position      INT           NOT NULL,
    added_by      UUID          REFERENCES users(user_id),
    added_at      TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    PRIMARY KEY (playlist_id, track_id)
);

CREATE TABLE user_library (
    user_id       UUID          NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    entity_type   VARCHAR(16)   NOT NULL, -- 'track', 'album', 'playlist', 'artist', 'podcast'
    entity_id     UUID          NOT NULL,
    saved_at      TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, entity_type, entity_id)
);

-- ─────────────────────────────────────────────
-- SOCIAL
-- ─────────────────────────────────────────────

CREATE TABLE follows (
    follower_id   UUID          NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    followee_id   UUID          NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    created_at    TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    PRIMARY KEY (follower_id, followee_id)
);

CREATE INDEX idx_follows_followee ON follows(followee_id);
```

---

### Apache Cassandra — High-Throughput / Time-Series Data

```sql
-- Play history per user (time-series, write-heavy)
CREATE TABLE music.play_history (
    user_id       UUID,
    played_at     TIMESTAMP,
    track_id      UUID,
    duration_ms   INT,        -- how long user actually listened
    context_type  TEXT,       -- 'playlist', 'album', 'radio', 'search'
    context_id    UUID,
    device_type   TEXT,
    PRIMARY KEY ((user_id), played_at, track_id)
) WITH CLUSTERING ORDER BY (played_at DESC)
  AND default_time_to_live = 7776000; -- 90 days hot; older moved to cold storage

-- Royalty stream events (aggregated per track per day)
CREATE TABLE music.royalty_daily (
    track_id      UUID,
    report_date   DATE,
    stream_count  COUNTER,
    PRIMARY KEY (track_id, report_date)
) WITH CLUSTERING ORDER BY (report_date DESC);

-- Active play session per device (current queue state)
CREATE TABLE music.play_sessions (
    session_id    UUID         PRIMARY KEY,
    user_id       UUID,
    device_id     TEXT,
    track_id      UUID,
    position_ms   INT,
    queue         LIST<UUID>,
    shuffle_on    BOOLEAN,
    repeat_mode   TEXT,        -- 'none', 'track', 'context'
    updated_at    TIMESTAMP
) WITH default_time_to_live = 86400; -- 24-hour session TTL
```

---

### Redis — Ephemeral / Cache Data

```
# JWT session / user state
session:{user_id}              → {plan, device_id, permissions}   TTL 3600s

# Rate limiting (sliding window counter)
rate:{user_id}:api             → INT (request count)              TTL 60s
rate:{ip}:auth                 → INT (failed login attempts)      TTL 300s

# Search autocomplete suggestion cache
autocomplete:{prefix}          → JSON list of suggestions          TTL 300s

# Personalized home feed (pre-computed)
feed:{user_id}                 → JSON feed payload                 TTL 1800s

# Trending tracks (global + per country)
trending:global                → ZSET track_id → score
trending:country:{cc}          → ZSET track_id → score
```

---

## 2. Class Design / Entities

### Core Domain Entities

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                    DOMAIN MODEL                                         │
└─────────────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────┐       ┌──────────────────────┐      ┌──────────────────────────┐
│        User          │       │       Track           │      │         Artist           │
├──────────────────────┤       ├──────────────────────┤      ├──────────────────────────┤
│ - userId: UUID       │       │ - trackId: UUID       │      │ - artistId: UUID         │
│ - email: String      │       │ - title: String       │      │ - name: String           │
│ - username: String   │       │ - durationMs: Int     │      │ - bio: String            │
│ - displayName: String│       │ - explicit: Boolean   │      │ - genres: List<String>   │
│ - countryCode: String│       │ - isrc: String        │      │ - imageUrl: String       │
│ - subscription:      │       │ - audioFileKey: String│      │ - monthlyListeners: Long │
│     Subscription     │       │ - isPlayable: Boolean │      └───────────┬──────────────┘
│ - createdAt: Instant │       │ - artist: Artist      │                  │ 1
└──────────┬───────────┘       │ - album: Album        │                  │
           │ 1                 │ - genres: List<String>│      ┌───────────▼──────────────┐
           │                   └──────────┬────────────┘      │         Album            │
           │                              │ N                  ├──────────────────────────┤
           │          ┌───────────────────▼────┐              │ - albumId: UUID          │
           │          │      Playlist           │              │ - title: String          │
           │          ├────────────────────────┤              │ - albumType: AlbumType   │
           │          │ - playlistId: UUID      │              │ - releaseDate: LocalDate  │
           │  1       │ - name: String          │              │ - coverUrl: String       │
           └──────────┤ - owner: User           │              │ - totalTracks: Int       │
                      │ - isPublic: Boolean     │              └──────────────────────────┘
                      │ - isCollaborative: Bool │
                      │ - tracks: List<Track>   │      ┌──────────────────────────────────┐
                      └────────────────────────┘      │        PlaySession               │
                                                       ├──────────────────────────────────┤
┌──────────────────────────┐                          │ - sessionId: UUID                │
│      Subscription        │                          │ - userId: UUID                   │
├──────────────────────────┤                          │ - deviceId: String               │
│ - subscriptionId: UUID   │                          │ - currentTrack: Track            │
│ - plan: SubscriptionPlan │                          │ - positionMs: Int                │
│ - status: SubStatus      │                          │ - queue: List<Track>             │
│ - periodStart: Instant   │                          │ - shuffleOn: Boolean             │
│ - periodEnd: Instant     │                          │ - repeatMode: RepeatMode         │
└──────────────────────────┘                          │ - updatedAt: Instant             │
                                                       └──────────────────────────────────┘

┌──────────────────────────┐      ┌──────────────────────────┐
│       Podcast            │      │     PodcastEpisode        │
├──────────────────────────┤      ├──────────────────────────┤
│ - podcastId: UUID        │      │ - episodeId: UUID         │
│ - title: String          │1    N│ - title: String           │
│ - publisher: String      ├──────► - durationMs: Int         │
│ - description: Text      │      │ - publishedAt: Instant    │
│ - coverUrl: String       │      │ - audioFileKey: String    │
│ - episodes: List<Episode>│      │ - listenPosition: Int     │
└──────────────────────────┘      └──────────────────────────┘
```

### Enumerations

```
enum SubscriptionPlan  { FREE, PREMIUM, FAMILY, STUDENT }
enum SubStatus         { ACTIVE, CANCELLED, PAST_DUE, TRIALING }
enum AlbumType         { ALBUM, SINGLE, EP, COMPILATION }
enum RepeatMode        { NONE, TRACK, CONTEXT }
enum ContextType       { PLAYLIST, ALBUM, ARTIST_RADIO, SEARCH, RECOMMENDATION }
enum DeviceType        { WEB, IOS, ANDROID, DESKTOP, SMART_TV, SMART_SPEAKER }
```

### Service Interface Contracts (Java-style pseudocode)

```java
// ─── Catalog Service ───────────────────────────────────────
interface CatalogService {
    Track       getTrack(UUID trackId);
    Album       getAlbum(UUID albumId);
    Artist      getArtist(UUID artistId);
    Page<Track> getAlbumTracks(UUID albumId, Pageable page);
    StreamUrl   getStreamUrl(UUID trackId, String deviceId, int bitrateKbps);
}

// ─── Playback Service ──────────────────────────────────────
interface PlaybackService {
    PlaySession startPlayback(UUID userId, UUID trackId, PlayContext context);
    void        updatePosition(UUID sessionId, int positionMs);
    void        skipTrack(UUID sessionId, SkipDirection direction);
    PlaySession syncSession(UUID userId, String deviceId);
    void        endPlayback(UUID sessionId);
}

// ─── Playlist Service ──────────────────────────────────────
interface PlaylistService {
    Playlist        createPlaylist(UUID userId, CreatePlaylistRequest req);
    Playlist        getPlaylist(UUID playlistId, UUID requestingUserId);
    Page<Playlist>  getUserPlaylists(UUID userId, Pageable page);
    void            addTrack(UUID playlistId, UUID trackId, UUID addedBy);
    void            removeTrack(UUID playlistId, UUID trackId);
    void            reorderTracks(UUID playlistId, List<UUID> orderedTrackIds);
}

// ─── Search Service ────────────────────────────────────────
interface SearchService {
    SearchResults   search(String query, SearchFilters filters, Pageable page);
    List<String>    autocomplete(String prefix, int limit);
}

// ─── Recommendation Service ────────────────────────────────
interface RecommendationService {
    List<Track>     getDiscoverWeekly(UUID userId);
    List<Track>     getDailyMix(UUID userId, int mixNumber);
    List<Track>     getRadio(UUID seedTrackId, int limit);
    HomeFeed        getHomeFeed(UUID userId);
}
```

---

*Last updated: System Design Case Study v1.0*
