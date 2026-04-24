# API Design — Music Streaming Platform

Base URL: `https://api.musicplatform.com/v1`  
Auth: `Authorization: Bearer <JWT>` on all protected endpoints.  
Format: All request/response bodies are `application/json`.

---

## 1. Authentication

### POST `/auth/register`
Register a new user.

**Request**
```json
{
  "email": "user@example.com",
  "username": "cooluser99",
  "password": "Str0ng!Pass",
  "display_name": "Cool User",
  "birth_date": "1995-06-15",
  "country_code": "US"
}
```

**Response `201 Created`**
```json
{
  "user_id": "a1b2c3d4-...",
  "username": "cooluser99",
  "email": "user@example.com",
  "access_token": "eyJhbGci...",
  "refresh_token": "dGhpcyBp...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

**Error Responses**

| Status | Code | Description |
|---|---|---|
| `400` | `VALIDATION_ERROR` | Missing/invalid fields |
| `409` | `EMAIL_ALREADY_EXISTS` | Email already registered |
| `409` | `USERNAME_TAKEN` | Username not available |

---

### POST `/auth/login`
Authenticate with email and password.

**Request**
```json
{
  "email": "user@example.com",
  "password": "Str0ng!Pass",
  "device_id": "device-uuid-xyz"
}
```

**Response `200 OK`**
```json
{
  "access_token": "eyJhbGci...",
  "refresh_token": "dGhpcyBp...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "user": {
    "user_id": "a1b2c3d4-...",
    "username": "cooluser99",
    "display_name": "Cool User",
    "plan": "premium"
  }
}
```

**Error Responses**

| Status | Code | Description |
|---|---|---|
| `401` | `INVALID_CREDENTIALS` | Wrong email or password |
| `429` | `TOO_MANY_ATTEMPTS` | Rate limit exceeded |

---

### POST `/auth/refresh`
Exchange a refresh token for a new access token.

**Request**
```json
{ "refresh_token": "dGhpcyBp..." }
```

**Response `200 OK`**
```json
{
  "access_token": "eyJhbGci...",
  "expires_in": 3600
}
```

---

### DELETE `/auth/logout`
Revoke the current refresh token.  
**Response `204 No Content`**

---

## 2. Users

### GET `/users/me`
Get the authenticated user's profile.

**Response `200 OK`**
```json
{
  "user_id": "a1b2c3d4-...",
  "username": "cooluser99",
  "display_name": "Cool User",
  "avatar_url": "https://cdn.example.com/avatars/a1b2.jpg",
  "country_code": "US",
  "subscription": {
    "plan": "premium",
    "status": "active",
    "renews_at": "2025-08-01T00:00:00Z"
  },
  "followers_count": 142,
  "following_count": 87,
  "created_at": "2023-01-10T08:30:00Z"
}
```

---

### PATCH `/users/me`
Update profile fields.

**Request** (all fields optional)
```json
{
  "display_name": "New Name",
  "avatar_url": "https://cdn.example.com/avatars/new.jpg"
}
```

**Response `200 OK`** — returns updated user object.

---

### GET `/users/{user_id}`
Get a public user profile.

**Response `200 OK`**
```json
{
  "user_id": "...",
  "username": "otheruser",
  "display_name": "Other User",
  "avatar_url": "...",
  "followers_count": 500,
  "following_count": 200,
  "public_playlists": [{ "playlist_id": "...", "name": "My Favs" }]
}
```

---

### POST `/users/{user_id}/follow`
Follow a user.  
**Response `204 No Content`**

### DELETE `/users/{user_id}/follow`
Unfollow a user.  
**Response `204 No Content`**

---

## 3. Catalog

### GET `/tracks/{track_id}`
Get track details.

**Response `200 OK`**
```json
{
  "track_id": "t1b2c3d4-...",
  "title": "Blinding Lights",
  "duration_ms": 200040,
  "explicit": false,
  "isrc": "USUG11904319",
  "play_count": 3800000000,
  "genres": ["pop", "synth-pop"],
  "artist": {
    "artist_id": "...",
    "name": "The Weeknd",
    "image_url": "..."
  },
  "album": {
    "album_id": "...",
    "title": "After Hours",
    "cover_url": "https://cdn.example.com/covers/ahours.jpg",
    "release_date": "2020-03-20"
  }
}
```

**Error Responses**

| Status | Code | Description |
|---|---|---|
| `404` | `TRACK_NOT_FOUND` | Track does not exist |
| `451` | `UNAVAILABLE_FOR_LEGAL_REASONS` | Track not available in user's region |

---

### GET `/albums/{album_id}`
Get album with its track listing.

**Response `200 OK`**
```json
{
  "album_id": "...",
  "title": "After Hours",
  "album_type": "album",
  "release_date": "2020-03-20",
  "cover_url": "...",
  "total_tracks": 14,
  "artist": { "artist_id": "...", "name": "The Weeknd" },
  "tracks": [
    {
      "track_id": "...",
      "track_number": 1,
      "title": "Alone Again",
      "duration_ms": 236000
    }
  ]
}
```

---

### GET `/artists/{artist_id}`
Get artist details and top tracks.

**Response `200 OK`**
```json
{
  "artist_id": "...",
  "name": "The Weeknd",
  "bio": "Abel Makkonen Tesfaye...",
  "image_url": "...",
  "genres": ["rnb", "pop"],
  "monthly_listeners": 111000000,
  "top_tracks": [ { "track_id": "...", "title": "Blinding Lights" } ],
  "albums": [ { "album_id": "...", "title": "After Hours", "release_date": "2020-03-20" } ]
}
```

---

## 4. Streaming

### GET `/tracks/{track_id}/stream`
Get a signed, time-limited audio stream URL.  
Requires active subscription for full quality; free users limited to 96 kbps.

**Query Params**

| Param | Type | Default | Description |
|---|---|---|---|
| `bitrate` | int | `160` | Requested bitrate kbps (96, 160, 320) |
| `format` | string | `hls` | `hls` or `dash` |
| `device_id` | string | required | Client device identifier |

**Response `200 OK`**
```json
{
  "stream_url": "https://cdn.example.com/hls/t1b2c3d4/manifest.m3u8?token=xyz",
  "expires_at": "2025-07-24T12:15:00Z",
  "drm": {
    "widevine_license_url": "https://license.example.com/widevine",
    "fairplay_license_url": "https://license.example.com/fairplay"
  },
  "session_id": "session-uuid"
}
```

**Error Responses**

| Status | Code | Description |
|---|---|---|
| `402` | `SUBSCRIPTION_REQUIRED` | Feature requires premium |
| `403` | `MAX_DEVICES_REACHED` | Offline device limit exceeded |
| `404` | `TRACK_NOT_FOUND` | Track not found |

---

### POST `/sessions/{session_id}/position`
Update current playback position (heartbeat every 10 s).

**Request**
```json
{
  "position_ms": 95000,
  "track_id": "t1b2c3d4-..."
}
```

**Response `204 No Content`**

---

## 5. Playlists

### GET `/playlists/{playlist_id}`
Get a playlist with tracks. Paginated.

**Query Params:** `offset` (default 0), `limit` (default 50, max 100)

**Response `200 OK`**
```json
{
  "playlist_id": "...",
  "name": "Workout Bangers",
  "description": "Gets me going every time.",
  "cover_url": "...",
  "owner": { "user_id": "...", "username": "cooluser99" },
  "is_public": true,
  "is_collaborative": false,
  "total_tracks": 34,
  "follower_count": 1200,
  "tracks": {
    "total": 34,
    "offset": 0,
    "limit": 50,
    "items": [
      {
        "position": 1,
        "added_at": "2025-03-15T10:22:00Z",
        "added_by": { "user_id": "...", "username": "cooluser99" },
        "track": { "track_id": "...", "title": "Eye of the Tiger", "duration_ms": 245000 }
      }
    ]
  }
}
```

---

### POST `/playlists`
Create a new playlist.

**Request**
```json
{
  "name": "My New Playlist",
  "description": "Optional description",
  "is_public": true,
  "is_collaborative": false
}
```

**Response `201 Created`** — returns playlist object.

---

### PATCH `/playlists/{playlist_id}`
Update playlist metadata.

**Request**
```json
{
  "name": "Renamed Playlist",
  "is_public": false
}
```

**Response `200 OK`** — returns updated playlist.

---

### DELETE `/playlists/{playlist_id}`
Delete a playlist (owner only).  
**Response `204 No Content`**

---

### POST `/playlists/{playlist_id}/tracks`
Add tracks to a playlist.

**Request**
```json
{
  "track_ids": ["t1b2c3-...", "t4d5e6-..."],
  "position": 3
}
```

**Response `201 Created`**
```json
{ "snapshot_id": "abc123", "total_tracks": 36 }
```

---

### DELETE `/playlists/{playlist_id}/tracks`
Remove tracks from a playlist.

**Request**
```json
{ "track_ids": ["t1b2c3-..."] }
```

**Response `200 OK`**
```json
{ "snapshot_id": "abc124", "total_tracks": 35 }
```

---

## 6. Search

### GET `/search`
Full-text search across tracks, albums, artists, and playlists.

**Query Params**

| Param | Type | Default | Description |
|---|---|---|---|
| `q` | string | required | Search query |
| `type` | string | `track,album,artist` | Comma-separated types |
| `limit` | int | `20` | Results per type (max 50) |
| `offset` | int | `0` | Pagination offset |
| `market` | string | user's country | ISO 3166-1 alpha-2 |

**Response `200 OK`**
```json
{
  "tracks": {
    "total": 480,
    "offset": 0,
    "limit": 20,
    "items": [ { "track_id": "...", "title": "Blinding Lights", "artist": "The Weeknd" } ]
  },
  "albums": { "total": 12, "items": [ { "album_id": "...", "title": "After Hours" } ] },
  "artists": { "total": 3, "items": [ { "artist_id": "...", "name": "The Weeknd" } ] },
  "playlists": { "total": 200, "items": [ { "playlist_id": "...", "name": "Weeknd Vibes" } ] }
}
```

---

### GET `/search/autocomplete`
Returns autocomplete suggestions.

**Query Params:** `q` (required), `limit` (default 5, max 10)

**Response `200 OK`**
```json
{
  "suggestions": [
    { "text": "The Weeknd", "type": "artist" },
    { "text": "Blinding Lights", "type": "track" },
    { "text": "Weekend", "type": "track" }
  ]
}
```

---

## 7. Recommendations

### GET `/recommendations/home`
Personalized home feed sections.

**Response `200 OK`**
```json
{
  "sections": [
    {
      "section_id": "recently-played",
      "title": "Recently Played",
      "items": [ { "type": "playlist", "playlist_id": "...", "name": "Daily Mix 1" } ]
    },
    {
      "section_id": "discover-weekly",
      "title": "Made For You",
      "items": [ { "type": "playlist", "playlist_id": "...", "name": "Discover Weekly" } ]
    }
  ]
}
```

---

### GET `/recommendations/radio`
Infinite radio based on a seed track or artist.

**Query Params:** `seed_track_id` or `seed_artist_id` (one required), `limit` (default 50)

**Response `200 OK`**
```json
{
  "seed": { "type": "track", "track_id": "..." },
  "tracks": [ { "track_id": "...", "title": "Save Your Tears", "artist": "The Weeknd" } ]
}
```

---

## 8. Standard Error Format

All errors follow this envelope:

```json
{
  "error": {
    "status": 404,
    "code": "TRACK_NOT_FOUND",
    "message": "The requested track does not exist.",
    "request_id": "req-abc123",
    "timestamp": "2025-07-24T12:00:00Z"
  }
}
```

### Standard HTTP Status Codes Used

| Status | Meaning |
|---|---|
| `200 OK` | Successful GET / PATCH |
| `201 Created` | Successful POST (resource created) |
| `204 No Content` | Successful DELETE or action with no body |
| `400 Bad Request` | Malformed request / validation failure |
| `401 Unauthorized` | Missing or invalid JWT |
| `402 Payment Required` | Premium subscription required |
| `403 Forbidden` | Authenticated but not authorized for resource |
| `404 Not Found` | Resource does not exist |
| `409 Conflict` | Duplicate resource or state conflict |
| `429 Too Many Requests` | Rate limit exceeded; `Retry-After` header set |
| `451 Unavailable For Legal Reasons` | Content geoblocked |
| `500 Internal Server Error` | Unexpected server error |
| `503 Service Unavailable` | Downstream dependency down; `Retry-After` set |

---

## 9. Pagination Pattern

All list endpoints support offset-based pagination:

**Query Params:** `offset` (default 0), `limit` (default 20, max 100)

**Response envelope:**
```json
{
  "total": 340,
  "offset": 0,
  "limit": 20,
  "next": "/v1/playlists?offset=20&limit=20",
  "previous": null,
  "items": [ ... ]
}
```

---

*Last updated: System Design Case Study v1.0*
