# Experimental Features

These features are opt-in and under active development. Enable them individually under **Settings > Experimental**.

## 1. Activity Indicator (5×5 Grid)

The Activity Indicator replaces the dot on the scope rail with an adaptive 5×5 grid that reflects what Astra is currently doing. Each state has a distinct animation pattern so you can tell at a glance what's happening without opening any panel.

Enable it under **Settings > Experimental > Activity Indicator**.

### What they mean

| State | Pattern | Description |
|---|---|---|
| `idle` | ![idle](assets/indicators/idle.svg) | Astra is not actively doing anything |
| `playing` | ![idle](assets/indicators/playing.svg) | Astra is currently playing audio |
| `loading-track` | ![idle](assets/indicators/loading-track.svg) | Astra is currently loading a track |
| `library-scan` | ![idle](assets/indicators/library-scan.svg) | Astra is currently scanning the library |
| `remote-streaming` | ![idle](assets/indicators/remote-streaming.svg) | Astra is currently buffering from an external source |
| `remote-sync` | ![idle](assets/indicators/remote-sync.svg) | Astra is currently indexing a remote source |
| `integrity-scan` | ![idle](assets/indicators/integrity-scan.svg) | Astra is currently performing an integrity scan |
| `internet-ping` | ![idle](assets/indicators/lyrics-lookup.svg) | Astra is currently accessing the internet, for lyrics or Discord RPC cover art |

### Transient Event Overlays

| Event | Duration | Pattern |
|---|---|---|
| `metadata-saving` | ![idle](assets/indicators/metadata-saving.svg) | Astra is currently saving metadata |
| `external-connected` | ![idle](assets/indicators/external-connected.svg) | An external device has connected to Astra's API |
| `attention` | ![idle](assets/indicators/attention.svg) | Something went wrong |


---

## 2. Library Graph

The Library Graph is a visual map of artist collaborations in your library. Every node is an artist; lines between them mean they share credits on at least one track. The more tracks they share, the stronger the connection.

Enable it under **Settings > Experimental > Library Graph**, then open it from the **Quick Launch Palette** or the **Open Full Map** button in settings.

The graph only appears if your library has tracks with multi-artist credits — features, collaborations, or albums with multiple credited artists.

### Two Modes

**Global Graph** — shows your entire library's collaboration network at once. Use this to get a bird's-eye view of how artists in your collection connect.

**Local Graph** — centers on a single artist and shows only their immediate connections. Useful for exploring one artist's collaborators in detail. The focused artist is pinned to the center.

Switch between them using the **Local Graph** and **Show Full Graph** buttons in the settings panel, or by clicking a node and selecting **Local Graph**.

### Navigating the Graph

- **Drag** to pan
- **Scroll** to zoom
- **Hover** a node to highlight its connections
- **Click** a node to open the inspector panel
- **Double-click** a node to jump to that artist in the library

When zoomed out far enough, cluster labels appear to help you identify groups of connected artists.

### Edge Strength Filter

Controls the minimum number of shared tracks required to draw a connection. Default is 2.

Options: 1, 2, 3, or 4+ shared tracks. If the current filter would hide everything, the graph automatically relaxes it to 1 and shows a notice at the bottom.

### Inspector Panel

Click any node to open the inspector:

- Track count and number of visible connections
- **Open In Library** — navigates to that artist in the library view
- **Local Graph** — switches to focus mode for that artist
- A list of their visible connections, sorted by how many tracks they share
- Click any connection to compare: shared track count, shared release count, and a list of the tracks and releases they have in common

### Search

Use the **Find artist** box in the settings panel. Matches by exact name first, then by prefix, then by partial match. If the artist isn't visible in the current graph, it switches to Local Graph mode for them.

---

## 3. Library Integrity Scanner

The Integrity Scanner checks your local music files for corruption, encoding issues, and quality anomalies. It doesn't modify any files — it only reads and reports.

Enable it under **Settings > Experimental > Library Integrity Check**, then open it with the **Open Integrity Check** button.

### Scan Modes

**Quick** — checks that files are readable, headers are valid, metadata can be parsed, and file sizes are plausible for their reported duration. Fast enough to run on large libraries.

**Deep** — everything in Quick, plus a full FLAC decode to verify the audio stream and check for quality signals. Currently FLAC-only — non-FLAC files in a deep scan get Quick checks instead. Deep scans are CPU and disk heavy; Astra will ask you to confirm before starting.

### Scopes

- **All Library** — every local file in your library
- **Folder** — pick a specific folder from the tree on the left
- **Single track** — available from a track's context menu

### Reading the Results

Findings are sorted by severity, then by confidence. You can filter by **Errors**, **Warnings**, or **Info** using the buttons at the top of the results list.

Each finding shows the severity, a confidence level where relevant, a plain-language message, and the file path. Use **Reveal** to open the file's location in Explorer or Finder. Use **Copy** to copy the full finding detail to your clipboard.

| Code | Severity | What It Means |
|---|---|---|
| `quality_possible_lossy_source` | info | Spectral cutoff hints at MP3/AAC sourcing — mastering/noise reduction can also cause this |
| `quality_possible_upsample` | info | Suggests a high-rate file converted from a lower-rate source |
| `quality_padded_bit_depth` | info | 16-bit audio stored in a 24-bit container |
| `flac_zero_md5` | warning | STREAMINFO can't verify the decoded audio checksum |
| `flac_zero_total_samples` | warning | FLAC header missing sample count (valid but unusual) |
| `flac_sample_count_mismatch` | error | Decoded length disagrees with FLAC header — corrupted file |
| `flac_decode_failed` | error | FFmpeg couldn't fully decode the audio stream |
| `flac_streaminfo_unreadable` | error | Required FLAC STREAMINFO block unreadable |
| `implausibly_small_file` | warning | File much smaller than expected for its duration |
| `metadata_unreadable` | warning | Couldn't read enough metadata to inspect the file |
| `file_unreadable` | error | File couldn't be opened from disk |
| `empty_file` | error | File exists but has zero bytes |
| `not_a_file` | error | Indexed path exists but isn't a normal file |
| `ffmpeg_unavailable` | error | Deep checks need FFmpeg but it couldn't be found |
| `track_not_found` | error | Not a local indexed library file |
| `deep_scan_flac_only` | info | Non-FLAC file received quick checks during a deep scan |

Scans can be canceled at any time. The result summary shows how many files were scanned, how many were skipped, and whether the scan completed or was canceled.

---

## 4. Phone Remote

The Phone Remote lets you control Astra from your phone using a web app served directly from the desktop over your local network. No cloud, no account — your phone just needs to be on the same Wi-Fi.

Enable it under **Settings > Experimental > Phone Remote**.

### Setup

1. Choose a port (default 38402) and make sure Phone Remote is enabled
2. Click **Generate Pairing Ticket** — a QR code will appear
3. Scan the QR code with your phone. It opens the remote controller in your browser
4. Astra shows a pairing request in settings — tap **Approve** to confirm
5. Your phone is now paired and can control playback

Pairing tickets expire after 2 minutes if not used.

### Using the Remote

Once paired, open the controller URL on your phone at any time — no need to re-pair. The remote shows the current track, artwork, and playback controls and stays in sync in real time.

### Managing Paired Devices

Paired devices are listed in **Settings > Experimental > Phone Remote**. Each entry shows the device name and when it was last seen.

**Revoke** removes a device's access immediately. You can also **Revoke All** to disconnect everything at once.


### Troubleshooting

If the remote isn't reachable, check that your phone and computer are on the same network. If Astra shows an error next to the port number, the port is likely in use — try a different one.
