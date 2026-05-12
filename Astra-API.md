# Astra Local Integration API

The Local Integration API lets local tools (for example, a VS Code extension) read Astra playback state and optionally send basic transport commands.

## Scope

What this API is for:
- Read now-playing state
- Subscribe to now-playing updates in real time
- Fetch current track artwork
- Optionally send basic controls

What this API is not:
- Not a remote/public API
- Not an in-app plugin framework
- Not a general library/file-management API

## Security model

- Disabled by default
- Loopback only (`127.0.0.1`)
- Bearer token required on all endpoints
- Track IDs are opaque and may include local path-like values; do not display them directly
- Artwork is served through an authenticated endpoint by default, with optional inline artwork on now-playing snapshots
- Controls require a separate toggle

## Enable in Astra

1. Open `Settings -> Integrations -> Local API`
2. Enable `Local Integration API`
3. Copy:
   - `Local API Endpoint` (for example `http://127.0.0.1:38401`)
   - `Local API Key`
4. Optional: enable `External Playback Controls` if you want `POST /v1/control`

Top bar status:
- `API` = API active
- `API+CTL` = API active with controls enabled

## Base URL and authentication

- Default endpoint: `http://127.0.0.1:38401`
- Port is user-editable in settings
- Send this header on every request:

```http
Authorization: Bearer <your_api_key>
```

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/v1/now-playing` | Read the latest now-playing snapshot |
| `GET` | `/v1/events` | Subscribe to now-playing updates via SSE |
| `GET` | `/v1/artwork/current` | Fetch current-track cover art bytes |
| `POST` | `/v1/control` | Send optional playback control commands |

## GET /v1/now-playing

Returns the latest playback snapshot as JSON.

Query parameters:

- `inlineArtwork=1` (optional): include `currentTrack.artworkDataUrl` as a data URL when artwork is available. Without this, use `currentTrack.artworkUrl`.

### Example

```bash
curl -s \
  -H "Authorization: Bearer $TOKEN" \
  "$BASE/v1/now-playing"
```

### Example response

```json
{
  "playbackState": "playing",
  "currentTime": 42.13,
  "duration": 218.56,
  "queueLength": 37,
  "outputDeviceLabel": "MacBook Pro Speakers",
  "visualizerLineColor": "#38bdf8",
  "currentTrack": {
    "id": "E:\\Music\\Jamule & Chilla - 13.mp3",
    "title": "13",
    "artist": "Jamule & Chilla",
    "artists": ["Jamule", "Chilla"],
    "album": "13",
    "albumArtists": ["Jamule", "Chilla"],
    "isFavorite": false,
    "artworkUrl": "http://127.0.0.1:38401/v1/artwork/current?trackId=E%3A%5CMusic%5CJamule%20%26%20Chilla%20-%2013.mp3",
    "artworkDataUrl": null
  },
  "updatedAt": 1730000000000
}
```

### Fields

- `playbackState`: `stopped | playing | paused | loading`
- `currentTime`: seconds
- `duration`: seconds
- `queueLength`: integer count
- `outputDeviceLabel`: string or `null`
- `visualizerLineColor`: hex-like color string
- `currentTrack`: object or `null`
  - `id`: opaque track identifier. It may contain a local path-like value; clients should treat it as an identifier, not display text.
  - `title`: track title string
  - `artist`: backward-compatible display artist string. For parsed multi-value tags, Astra joins names with its normal display format, for example `Jamule & Chilla`.
  - `artists`: array of contributing artist names from parsed multi-value tags. Always present when `currentTrack` is present; falls back to `[artist]` when no parsed array is available.
  - `album`: album title string
  - `albumArtists`: array of parsed album artist names. Always present when `currentTrack` is present; may be empty when album artist data is unavailable.
  - `isFavorite`: boolean favorite state
  - `artworkUrl`: authenticated URL for current-track artwork, or `null` if no artwork is available
  - `artworkDataUrl`: artwork as a data URL when `inlineArtwork=1` is requested and artwork is available; otherwise `null`
- `updatedAt`: Unix timestamp (ms)

## GET /v1/events (SSE)

Server-Sent Events stream for real-time updates.

- Event name: `now-playing`
- Data payload: same schema as `GET /v1/now-playing`
- Sends an initial snapshot immediately on connect
- Sends periodic heartbeat comments

### Example

```bash
curl -N \
  -H "Authorization: Bearer $TOKEN" \
  "$BASE/v1/events"
```

Example stream shape:

```text
event: now-playing
data: {...json...}
```

## GET /v1/artwork/current

Returns current track artwork as image bytes.

Query parameter:

- `trackId` (optional): if provided and does not match the current track ID, returns `404`.

### Example

```bash
curl -s \
  -H "Authorization: Bearer $TOKEN" \
  "$BASE/v1/artwork/current" \
  --output cover.bin
```

If your `/v1/now-playing` response includes `currentTrack.artworkUrl`, prefer using that URL directly.

Response behavior:

- `200 OK` with image bytes (`Content-Type` set to the image mime type)
- `401 Unauthorized` if token is missing/invalid
- `404 Not found` if artwork is unavailable or `trackId` mismatches current track

## POST /v1/control

Sends optional playback commands.

Requires `External Playback Controls` to be enabled in Astra settings.

### Request body

```json
{ "command": "play" }
```

### Valid commands

- `play`
- `pause`
- `next`
- `previous`
- `toggle-favorite` (toggles favorite state for the current track)

### Example

```bash
curl -s -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"command":"toggle-favorite"}' \
  "$BASE/v1/control"
```

### Success response

```json
{ "ok": true, "command": "toggle-favorite" }
```

Notes:
- `toggle-favorite` does not accept a path or track ID.
- If no current track is loaded, request is accepted but no favorite state changes.

## Error responses

Common status codes:

- `401 Unauthorized`: missing/invalid token
- `403 Forbidden`: controls are disabled (control endpoint)
- `404 Not found`: invalid path, artwork unavailable, or `trackId` mismatch
- `413 Request body too large`: control payload too large
- `429 Control rate limit exceeded`: too many control requests
- `503 Too many active stream clients`: SSE client cap reached

Error body format:

```json
{ "error": "Unauthorized" }
```

## Limits

- SSE client limit: `8`
- Control rate limit: `120` requests/minute
- Control request body max: `1024` bytes
- Max accepted embedded artwork size for exposure: `8 MiB`

## Quick test

```bash
BASE="http://127.0.0.1:38401"
TOKEN="paste_key_here"

echo "Now playing:"
curl -s -H "Authorization: Bearer $TOKEN" "$BASE/v1/now-playing"
echo

echo "Cover art:"
curl -s -H "Authorization: Bearer $TOKEN" "$BASE/v1/artwork/current" --output cover.bin
echo "Wrote cover.bin"

echo "Toggle favorite (controls must be enabled):"
curl -s -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"command":"toggle-favorite"}' \
  "$BASE/v1/control"
echo
```

## Notes for extension authors

- There is no unauthenticated discovery endpoint by design.
- Let users provide endpoint + key manually.
- Store credentials in secure extension storage.
- Handle reconnection for:
  - Astra restart
  - Port changes
  - Key regeneration
- Use `GET /v1/now-playing` for initial sync and `/v1/events` for live updates.
- If `currentTrack.artworkUrl` is present, fetch it with the same bearer token. Use `inlineArtwork=1` only when a client explicitly needs embedded artwork data.
- For scrobbling and ListenBrainz-style integrations, prefer `currentTrack.artists` over splitting `currentTrack.artist`.
