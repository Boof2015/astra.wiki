# Discord Rich Presence

Discord Rich Presence can show what Astra is playing on your Discord profile. Open **Settings > Integrations > Discord** to turn it on and choose how the activity is presented.

Discord must be running on the same computer as Astra. If it is closed, Astra keeps your preference and reconnects when Discord becomes available.

## What Astra can show

While a track is playing, the activity can include its title, artist, playback time, and either album or file information. Pausing keeps the current activity visible unless you set **Clear When Paused**.

The visible layout depends on where Discord displays the activity, so Astra provides separate choices for its compact and expanded forms:

- **Compact Status — Title / Artist:** chooses the most prominent text in Discord's compact activity view.
- **Profile Info Line — File Info / Album:** shows either the album or a concise audio description such as codec, bit depth, and sample rate. A Dolby Atmos JOC track is identified as such.
- **Title & Artist Links — YT Music / Last.fm / Off:** makes the displayed title and artist useful as links to the selected service. These are discovery links, not proof that the exact recording came from that service.
- **Clear When Paused — Off / 1m / 5m / 15m / 30m:** removes the activity after that amount of continuous pause time. Playing again restores it.

## Cover art

**Discord Cover Art (Internet Lookup)** asks an online service for artwork that Discord can display. It does not upload the cover embedded in your local file. A lookup can therefore return a different edition, find nothing, or take a moment to appear.

Astra tries these sources in order and uses the first suitable match:

1. **iTunes Search**
2. **MusicBrainz**, with the image supplied by the **Cover Art Archive**
3. **TheAudioDB**

If one source has no acceptable match, Astra continues to the next. Because the search is based on the track's album and artist metadata, incomplete tags, alternate release names, and region-specific editions can affect the result.

**Astra Icon on Cover Art** adds a small Astra badge when internet cover art is enabled.

Successful matches and misses are cached. If Astra has saved a bad match or an old miss, use **Settings > Danger Zone > Reset Discord Cover Art Cache**. The next play can then try the providers again in the same order.

## Privacy

Enabling Rich Presence sends current-track metadata to Discord. Enabling cover-art lookup also sends enough title, artist, and album information to search for an image online. Astra does not put your playlists or listening history in the presence.

Turn off **Discord Rich Presence** whenever you do not want Astra to publish activity.

## If it does not appear

1. Make sure the desktop Discord client is open and signed in.
2. Check that **Discord Rich Presence** is enabled in Astra.
3. Play a track; a paused or stopped player may have no presence, depending on **Clear When Paused**.
4. Check Discord's own activity-privacy settings.
5. Restart Discord, then toggle the integration off and on in Astra.

The status line under the Discord settings reports whether Astra connected successfully.
