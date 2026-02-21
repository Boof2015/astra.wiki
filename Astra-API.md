# Astra Local Integration API

The Local Integration API lets local tools (for example, a VS Code extension) read Astra playback state and optionally send basic transport commands.

## Scope

What this API is for:
- Read now-playing state
- Subscribe to now-playing updates in real time
- Optionally send basic controls

What this API is not:
- Not a remote/public API
- Not an in-app plugin framework
- Not a general library/file-management API

## Security model

- Disabled by default
- Loopback only (`127.0.0.1`)
- Bearer token required on all endpoints
- No raw file paths in API payloads
- No artwork payload in v1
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
| `POST` | `/v1/control` | Send optional playback control commands |

## GET /v1/now-playing

Returns the latest playback snapshot as JSON.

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
  "outputDeviceLabel": "output device name",
  "visualizerLineColor": "#000000",
  "currentTrack": {
    "id": "12345",
    "title": "song name",
    "artist": "artist name",
    "album": "album name",
    "isFavorite": false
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
  - `id`, `title`, `artist`, `album`, `isFavorite`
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
- `404 Not found`: invalid path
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

## Quick test

```bash
BASE="http://127.0.0.1:38401"
TOKEN="paste_key_here"

echo "Now playing:"
curl -s -H "Authorization: Bearer $TOKEN" "$BASE/v1/now-playing"
echo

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
