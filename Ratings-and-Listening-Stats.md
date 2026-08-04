# Ratings and Listening Stats

Astra can store personal star ratings, favorites, play counts, recent plays, and detailed listening history. These stay local to this Astra installation unless you explicitly export or transfer them.

## Favorites and ratings

The heart button adds a track to the built-in **Favorites** collection. Favorites are a simple yes-or-no marker and remain available even if star ratings are disabled.

Star ratings are optional. Enable them under **Settings > Library > Track Ratings**. Rating controls then appear in supported track lists and metadata views, and the Rating column can be used for sorting and dynamic-playlist rules.

Ratings support half-star steps. Clear a rating to return a track to **unrated**; zero stars and unrated are not treated as two different ratings.

Use favorites for a broad “keep this” collection and ratings when you want a scale. Dynamic playlists can combine both.

## What counts as a play

For tracks 15 seconds or longer, a play qualifies after 15 seconds of actual listening. A track shorter than 15 seconds must finish naturally; seeking near its end or skipping it early does not count as a completed play.

Pausing does not manufacture listening time, and one listening session qualifies at most once. This keeps repeated seeking or app events from inflating the count.

A qualified play updates the track's play count, last-played value, Recent Plays, and the originating playlist's last-played value when applicable.

## Enable Listening Stats

Listening Stats is an Experimental feature in the v0.7 series. Enable **Settings > Experimental > Listening Stats**. A **Stats** destination then appears in the sidebar.

The Stats page begins its detailed-history baseline when Astra first records a listening session after the feature exists. Older play-count totals are intentionally not converted into guessed listening time.

## Read the Stats page

Choose **7D**, **30D**, **1Y**, or **All**. The summary shows:

- total listening time;
- qualified plays;
- distinct tracks played;
- active listening days.

The activity chart shows listening time over the selected range. Hover or focus a bar for its exact duration and play count.

Top Tracks, Top Artists, and Top Albums can be ranked by **Plays** or by **Time**. Selecting an available result opens or plays it. A result can remain in historical rankings after its track has been removed from the current library; Astra marks it unavailable instead of erasing the history.

Use **Share** to create a PNG from the current range and ranking mode. Choose an **Overview**, **Track**, or **Album** card, then **Copy Image** or **Save PNG**. Track and Album are unavailable when the selected range has no corresponding result.

The preview is frozen from the Stats page when you open it, so later playback does not change the image behind the dialog. It includes listening summaries and relevant artwork, but no file paths or output-device information.

## Play counts and detailed history are different

Play count is a compact total attached to a track. Detailed history keeps the sessions and listened time required for charts, date ranges, and rankings.

That distinction matters when moving or clearing data:

- clearing detailed listening history preserves play counts, Recent Plays, last-played values, and dynamic-playlist behavior;
- importing older play counts does not invent detailed sessions;
- Settings Transfer treats detailed history as a separate, opt-in category because it can be much larger.

## Imported listening data

Under **Settings > Info**, **Imported Listening Data** accepts supported third-party history formats. A [Settings Transfer](Settings-Transfer) file is the separate path for restoring data exported by Astra. The import summary explains how many play counts, favorites, ratings, and sessions changed.

Each imported source is tracked so it can be removed again without blindly deleting unrelated local listening. Review the result before relying on imported totals: services differ in how they define a play and what history they expose.

## Use listening data in the library

Under **Settings > Library**, enable the **Play Count** column if you want totals visible in track lists. You can sort by play count, date added, or rating when their columns are enabled.

Dynamic playlists can filter or sort by play count, last played, rating, rated/unrated state, favorites, and date added. Examples include:

- unplayed tracks;
- highly rated tracks not heard in 30 days;
- recently added favorites;
- the 100 most-played tracks.

See [Playlists](Playlists) for building these rules.

## Resetting data

The Danger Zone contains separate destructive actions. Read the confirmation carefully:

- resetting detailed listening history removes Stats sessions, time totals, rankings, and the Stats baseline, but preserves play counts and recency fields;
- broader library or application resets may remove more.

Export a [Settings Transfer](Settings-Transfer) file first if you may want the data again, and explicitly include detailed listening history when selecting categories.
