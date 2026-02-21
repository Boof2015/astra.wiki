# Astra Local Integration API

This API lets local tools (for example, a VS Code extension) read Astra's current playback state and optionally send basic transport commands.

It is designed to be local-only, explicit opt-in, and minimal.

## What this API is for

- Showing "Now Playing" inside another app
- Reacting to playback changes in real time
- Optionally sending basic playback controls (`play`, `pause`, `next`, `previous`)

## What this API is not

- Not a remote/network API
- Not an in-app plugin framework
- Not a full library or file browser API
- Not a write API for Astra data/settings

## Security model

- Disabled by default
- Listens on loopback only: `127.0.0.1`
- Requires a bearer token on every endpoint
- No raw file paths in payloads
- No artwork payload in v1
- Controls are disabled unless separately enabled

## Enable it in Astra

1. Open `Settings -> Integrations -> Local API`
2. Enable `Local Integration API`
3. Copy:
   - `Local API Endpoint` (for example `http://127.0.0.1:38401`)
   - `Local API Key`
4. If needed, enable `External Playback Controls`

Top bar indicator:
- `API` = API active
- `API+CTL` = API active and controls enabled

## Base URL and auth

- Default base URL: `http://127.0.0.1:38401`
- Port is user-editable in settings
- Auth header (required):

```http
Authorization: Bearer <your_api_key>
```

## Endpoint summary

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/v1/now-playing` | Read latest now-playing snapshot |
| `GET` | `/v1/events` | Subscribe to real-time now-playing updates (SSE) |
| `POST` | `/v1/control` | Send optional transport controls |

## `GET /v1/now-playing`

Returns the latest snapshot as JSON.

### Example request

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
    "id": "12345",
    "title": "Running Up That Hill",
    "artist": "Kate Bush",
    "album": "Hounds of Love",
    "isFavorite": false
  },
  "updatedAt": 1730000000000
}
```

### Field reference

- `playbackState`: one of `stopped | playing | paused | loading`
- `currentTime`: seconds (number)
- `duration`: seconds (number)
- `queueLength`: queued track count (integer)
- `outputDeviceLabel`: string or `null`
- `visualizerLineColor`: current accent/line color (hex string)
- `currentTrack`: object or `null`
  - `id`, `title`, `artist`, `album`, `isFavorite`
- `updatedAt`: Unix timestamp in milliseconds

When nothing is playing, `currentTrack` is `null`, and playback fields reflect an idle state.

## `GET /v1/events` (SSE)

Streams real-time updates as Server-Sent Events.

- Event name: `now-playing`
- Data: same JSON shape as `GET /v1/now-playing`
- Sends an initial snapshot immediately after connect
- Heartbeat comments are sent periodically to keep the stream alive

### Example request

```bash
curl -N \
  -H "Authorization: Bearer $TOKEN" \
  "$BASE/v1/events"
```

You will see lines in this format:

```text
event: now-playing
data: {...json...}
```

## `POST /v1/control`

Sends an optional transport command.

This endpoint is only available when `External Playback Controls` is enabled in Astra settings.

### Request body

```json
{ "command": "play" }
```

Valid commands:

- `play`
- `pause`
- `next`
- `previous`

### Example request

```bash
curl -s -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"command":"next"}' \
  "$BASE/v1/control"
```

### Success response

```json
{ "ok": true, "command": "next" }
```

## Error handling

Common responses:

- `401 Unauthorized`
  - Missing/invalid bearer token
- `403 Forbidden`
  - Controls endpoint called while controls are disabled
- `404 Not found`
  - Wrong path
- `413 Request body too large`
  - Control request body exceeded limit
- `429 Control rate limit exceeded`
  - Too many control requests in a short window
- `503 Too many active stream clients`
  - SSE client limit reached

Errors are returned as JSON:

```json
{ "error": "Unauthorized" }
```

## Practical limits

- SSE client cap: `8` concurrent clients
- Control rate limit: `120` requests per minute

## Quick test script

```bash
BASE="http://127.0.0.1:38401"
TOKEN="paste_key_here"

echo "Now playing:"
curl -s -H "Authorization: Bearer $TOKEN" "$BASE/v1/now-playing"
echo

echo "Try controls (requires controls enabled):"
curl -s -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"command":"play"}' \
  "$BASE/v1/control"
echo
```

## Notes for extension authors

- This API does not expose a discovery endpoint by design.
  - Your extension should let the user provide endpoint + API key.
- Keep credentials in secure extension storage.
- Reconnect logic should handle:
  - Astra closed/reopened
  - Port changes
  - Key regeneration
- Prefer SSE for live UI, and `GET /v1/now-playing` for startup/resync.
