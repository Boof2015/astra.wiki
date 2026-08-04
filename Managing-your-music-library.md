# Managing Your Music Library

Astra builds its library by scanning folders you choose and reading the metadata stored in each supported audio file. Your audio files remain in their existing folders; Astra keeps an index so they can be searched, grouped, and played quickly.

## Library Folders

Open **Settings > Library > Manage Folders**.

### Add a Folder

1. Choose **Add Folder**.
2. Select the folder that contains your music.
3. Review its subfolders and exclusions.
4. Choose **Save & Scan**.

Astra scans recursively, so selecting a main music folder is usually enough. You can add multiple unrelated folders.

### Exclude Subfolders

Expand a library folder to browse its subfolders. Exclude folders you do not want indexed, then choose **Save & Scan**.

Exclusions are useful for alternate masters, DJ exports, temporary downloads, podcasts, or any other audio stored beneath a larger music folder. Tracks previously indexed from a newly excluded folder are removed from Astra's library during the scan; files on disk are not deleted.

### Hide a Library Folder

Use the visibility control beside a mapped folder to hide or show it. A hidden folder remains mapped and indexed, but its tracks are excluded from normal library browsing.

Hidden-folder state can affect the counts and groups shown in Albums, Artists, Genres, Years, Folders, and the root tracklist.

### Remove a Folder

Choose the remove button beside a mapped folder. Astra removes that folder's entries from its index. It does **not** delete or move the audio files themselves.

## Scanning for Changes

The Library settings page provides two scan actions.

**Scan for Changes** checks the mapped folders and processes new, changed, moved, or missing files. Use this for normal library maintenance.

**Force Rescan All** reprocesses the entire mapped library even when files do not appear to have changed. Use it after a tagging change Astra did not detect, when rebuilding derived metadata, or when troubleshooting incorrect library information.

The scan overlay shows the current stage and progress. Press `Esc` or use the cancel button to stop. Folders already completed remain scanned; unfinished folders can be scanned again later.

### Scan Errors

The **Scan Errors** panel lists files Astra skipped and the phase where each failure occurred. Common causes include:

- Missing read permission
- A file disappearing during the scan
- Unreadable or malformed metadata
- A damaged or unsupported audio file
- An inaccessible removable or network drive

Fix the underlying file or permission issue, then run **Scan for Changes** again.

## Supported Library Formats

Astra indexes these extensions:

- MP3
- FLAC
- WAV
- OGG
- AAC and M4A
- Opus
- WMA
- AIFF
- ALAC
- APE
- WavPack (`.wv`)
- Standalone IAMF (`.iamf`)
- MP4 files that contain an IAMF/Eclipsa audio track

An ordinary video or non-IAMF MP4 is not added merely because it uses the `.mp4` extension.

## Library Views

### Tracks

Shows all visible tracks in a sortable list. Under **Settings > Library > Tracklist Columns**, you can show or hide BPM/Key, Genre, Added Date, and Play Count. Enabling Track Ratings adds the optional Rating column.

Selecting a column heading changes the sort. Search narrows the list without changing the underlying library.

### Albums

Groups tracks using album, album artist, disc, and related identity information. By default, a release needs at least two matching tracks to appear as an album, and `Unknown Album` is not treated as a release.

Enable **Singles** in the Albums view to include one-track releases. Albums can be sorted by title or artist.

### Artists

Shows artists as a list or artwork grid. The result depends on **Settings > Library > Artist Parsing**:

- **File tags** follows the stored Artist and Album Artist tags as written.
- **Astra grouping** uses Astra's primary-artist and collaboration parsing so featured and shared credits can be explored more naturally.

When Astra grouping is active, **Include collab-only artists** adds artists who appear only as collaborators.

Artist pages separate releases such as albums and singles where the library has enough metadata to do so. You can also assign a custom artist image from the artist page.

### Genres

Groups tracks by their genre metadata. Files with multiple parsed genres can participate in more than one genre view.

### Years

Groups releases and tracks by year. Open a year to browse its albums and tracks together. Tracks without a usable year appear under the unknown-year group.

### Folders

Shows the indexed library using its on-disk folder hierarchy. This view does not change how Astra groups albums or artists; it provides a location-based way to browse the same indexed tracks.

## Search and Quick Launch

The Library search field filters the active library context by available track metadata.

**Quick Launch** searches more broadly across tracks, albums, artists, playlists, navigation targets, and settings. Open it with `Ctrl+K` on Windows or Linux, or `Cmd+K` on macOS. Track results can be played immediately or queued next.

## Metadata Editing

Open a track's menu and choose the metadata editor. Multiple selected tracks can be edited together for fields they share.

Astra supports two save modes:

**Virtual (DB override)** stores the correction in Astra without modifying the audio file. This is safer when files are read-only or when you want Astra-specific organization. A future rescan continues to use the override until you clear it.

**Write file tags** updates the tags in the audio file itself. Use this when you want the correction to travel with the file to other players. Ensure the file is writable and consider keeping a backup before bulk changes.

The editor covers title, artist, album, album artist, genre, year, track number, disc number, and artwork. It reports per-track failures when a bulk file write cannot be completed.

## Artwork

Astra can use embedded artwork and common folder images such as `cover`, `folder`, `front`, `album`, `artwork`, or `albumart` in JPEG, PNG, WebP, GIF, or BMP form.

Artwork is cached locally for faster browsing. Changing tags or folder art may require **Scan for Changes**. Use **Force Rescan All** if an unchanged file needs to be reprocessed.

The metadata editor can assign or clear track/album artwork. Artist pages provide a separate custom artist-image control.

### Artist images

During a library scan, Astra looks for artist images beside each local track in two places:

1. The track's own folder
2. That folder's parent, one level up

For example, given `Music/AC DC/Back in Black/01 track.mp3`, Astra checks both `Music/AC DC/Back in Black/` and `Music/AC DC/`. It does not continue searching farther up the folder tree.

In either location, Astra recognizes an image whose filename is:

- the artist's name, such as `AC DC.jpg`;
- `artist`, such as `artist.png`;
- `poster`, such as `poster.webp`.

JPEG, PNG, WebP, GIF, and BMP images are supported. An exact artist-name match is preferred over `artist`, which is preferred over `poster`. If more than one image has the same priority, Astra uses the most recently modified one.

The scan considers the folders associated with all of that artist's local tracks, so an artist-level image can be shared across multiple album folders. A manually selected image from the artist page takes priority over automatically detected artwork; resetting the manual image returns the artist to the detected image or track-artwork fallback.

## Favorites, Ratings, and Recent Activity

Favoriting a track adds it to Astra's system Favorites playlist. Favorites persist between sessions.

Recently played tracks, artists, and albums appear on Home as you listen. Listening Stats and play counts use a qualified-play system rather than counting every accidental start; see **[Ratings and Listening Stats](Ratings-and-Listening-Stats)**.

Track ratings are optional. Enable them under **Settings > Library > Track Ratings** to add half-star ratings, a tracklist column, menu actions, and rating rules for dynamic playlists. Turning the feature off hides the controls but keeps the saved ratings.

## Remote Sources

Jellyfin and Subsonic-compatible servers can add remote tracks to the same library experience. Source filters distinguish local and configured remote libraries where relevant.

Remote content is synchronized from its server and may behave differently when the server is unavailable. See **[Remote Libraries](Remote-Libraries)** for setup and sync behavior.
