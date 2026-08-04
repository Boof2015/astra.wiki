# Playlists

Astra supports ordinary playlists that you arrange yourself and dynamic playlists that rebuild themselves from rules. **Favorites** is a built-in collection backed by the heart button rather than a playlist you can rename or delete.

## Create a playlist

Open **Playlists** from the sidebar and select **New Playlist**. Choose:

- **Standard Playlist** for a hand-picked, manually ordered list;
- **Dynamic Playlist** for a live collection generated from filters.

Give the playlist a name. You can also choose a custom cover; otherwise Astra derives one from the playlist's music.

## Add tracks

Use a track's playlist action to add it to a standard playlist. Multi-select first to add several tracks together.

Adding a track to a playlist does not move or copy the audio file. The playlist points to the track in Astra's library.

## Play and queue a playlist

Open a playlist, then use:

- **Play** to make it the active playback context;
- **Shuffle** to choose whether playback starts in order or at a random entry;
- **Queue** to append it to the current queue;
- **Play Next** to put it directly after the current track.

Sorting a playlist view changes what you see and the order used to start playback. It does not rewrite a standard playlist's saved order.

## Reorder a standard playlist

Select the reorder button in the playlist header, drag entries into the order you want, then save. Reorder mode is separate from column sorting so an accidental header click cannot silently replace your manual order.

If you leave with unsaved changes, Astra asks before discarding them.

Dynamic playlists and Favorites cannot be manually reordered: their order comes from rules or from the underlying collection.

## Rename, cover, export, or delete

Use the playlist's cover edit button to change or remove a custom image. The more-actions menu contains **Rename**, **Export M3U**, and **Delete**.

Favorites cannot be renamed or deleted. Deleting an ordinary playlist does not delete any audio files.

Export supports `.m3u` and `.m3u8`. Missing entries are retained in an exported playlist when Astra has a path to write for them.

## Dynamic playlists

A dynamic playlist is a saved question about your library. Astra evaluates it when you open or use the playlist, so newly scanned music, ratings, favorites, and play history can change the result without manual editing.

### Start with a preset

The rule editor includes useful starting points:

- Unplayed
- Recently added
- Favorites
- Most played
- Not played recently
- Local only

A starter replaces the current rule draft. You can then edit it like any other rule set.

### Build filters

Each filter narrows the result, and multiple filters are joined with **and**. For example:

> Genre contains Ambient **and** Rating is at least 4 **and** Last played is not within 30 days

Available fields include title, artist, album, album artist, genre, format, key, play count, year, duration, BPM, rating, last played, date added, favorite status, rated status, and source.

Text fields can contain, equal, or exclude text. Numeric fields can equal, be at least, or be at most a value. Date filters use relative days, so a “within 30 days” playlist continues to move with time.

**Rated is false** is the direct way to find unrated music. A numeric rating rule only compares tracks that have a rating.

The source filter distinguishes local, Subsonic, and Jellyfin tracks.

### Choose result order and limit

After filtering, choose the field used to sort matches, ascending or descending direction, and an optional result limit. A limit is useful for lists such as “100 most played” or “25 newest additions.” The maximum is 5,000 tracks.

The preview updates as you edit and shows the match count plus the first few results. Check it before saving, especially when several rules interact.

### Edit rules later

Open the dynamic playlist's more-actions menu and select **Edit Rules**. The playlist updates after the revised rules are saved.

## Import a playlist

Select **Import Playlist** from the playlist browser, or use Import from Home. Astra supports common playlist formats and preserves many unmatched path-based entries so you can repair them later.

See [Playlist Import](Playlist-Import) for matching rules and recovery steps.

## Missing entries

A standard imported playlist may show an entry as **Missing** when its saved path no longer resolves to an indexed track. This is different from a track merely being offline on a remote server.

To repair it, use the missing entry's change-file action and select the corresponding audio file. The replacement must already be indexed in Astra, and Astra will not create a duplicate occurrence pointing to the same track.

A library rescan may also repair an entry automatically after a file is moved or renamed, provided its captured metadata identifies one unambiguous match.

## Playlists and play history

When a listen qualifies as a play, Astra records that the source playlist was used. This powers playlist recency and dynamic rules without changing the playlist's track order. See [Ratings and Listening Stats](Ratings-and-Listening-Stats).
