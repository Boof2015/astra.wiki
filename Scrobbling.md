# Scrobbling

Astra can send **Now Playing** updates and completed listens to one or more scrobbling services. Open **Settings > Integrations > Scrobbling**.

The main **Scrobbling** switch controls the integration as a whole. Each destination also has its own checkbox, so you can temporarily stop one service without removing it.

## Add a destination

The built-in Last.fm destination uses Last.fm's browser authorization:

1. Select **Connect** beside the official Last.fm destination.
2. Sign in and approve Astra in the browser.
3. Return to Astra and confirm that the destination says **Connected as** your username.
4. Enable its checkbox and the main Scrobbling switch.

If an unofficial build reports that Last.fm API credentials are missing, that build cannot complete the official authorization flow. A custom destination can still be used if you already have the credentials required by that server.

Select **Add Destination** to configure another service. Astra supports:

| Protocol | Typical use | Credentials |
|---|---|---|
| **Last.fm 2.0** | A compatible Last.fm-style API | API base URL, username, and session key |
| **AudioScrobbler** | A legacy-compatible scrobble endpoint | Base URL, username, and password or token |
| **ListenBrainz** | A ListenBrainz-compatible endpoint | Base URL and user token |

The exact URL and credential format come from the service you are connecting. Giving the destination a clear name is especially useful when multiscrobbling to several servers.

## When a listen becomes a scrobble

Now Playing is sent when playback begins. A scrobble is submitted only after enough audio was actually played:

- Tracks shorter than 30 seconds are not scrobbled.
- For other tracks, Astra waits for half the track, with a minimum of 30 seconds and a maximum of 4 minutes.
- If the duration is unknown, the threshold is 4 minutes.
- Time spent paused does not count.

Examples: a 50-second track qualifies after 30 seconds; a 6-minute track after 3 minutes; a 20-minute track after 4 minutes.

These service rules are separate from Astra's own [listening statistics](Ratings-and-Listening-Stats), which use a different play-qualification rule.

## Multiple destinations and pending scrobbles

Every enabled, connected destination receives its own copy of a qualifying listen. One service failing does not prevent the others from working.

If a destination is temporarily unreachable, Astra queues the scrobble and retries it. The destination row shows its pending count and latest error. Leave Astra running with the service enabled once connectivity returns so the queue can drain.

Disconnecting a destination removes its active authorization. Deleting a custom destination removes that configured target; use this deliberately if it still has pending submissions.

## Troubleshooting

- **Now Playing works but no scrobble appears:** make sure the track is at least 30 seconds long and that you played it past the threshold without only seeking ahead.
- **Not connected:** reconnect the official Last.fm profile, or recheck the URL, username, and token for a custom destination.
- **Pending count keeps rising:** the service may be offline, rejecting credentials, or rate-limiting requests. The error shown on that destination is the best starting point.
- **Only one service updates:** verify both the destination checkbox and the main Scrobbling switch.
- **Wrong metadata was submitted:** fix the track's artist/title tags, rescan or save the metadata, then play it again. Scrobbling uses the metadata available during playback.
