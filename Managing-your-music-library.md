# Managing Your Music Library

Astra scans your music folders and organizes everything based on the metadata tags in your files.

## Adding Music

Settings > Library > Add Folder

Point Astra at folders containing your music. It scans recursively through all subdirectories and indexes what it finds. You can add multiple folders.

## Supported Formats

FLAC, MP3, AAC, M4A, WAV, AIFF, ALAC, OGG, Opus, WMA, APE, WavPack

## How It Organizes Your Music

Astra reads the tags embedded in your audio files (artist, album, title, year, etc.) and uses those to build your library. If files don't have tags, it falls back to the filename.

**Tracks view** - Every file in your library

**Albums view** - Groups tracks by album. Needs at least 2 tracks with the same album name to show up here. Uses the album artist tag when available.

**Artists view** - Every artist in your library. Automatically handles collaborations and features by splitting artist names.

## Artwork

Album art is pulled from embedded tags in your files. Astra caches it locally so it loads faster.

## Search

Type in the search bar to filter by song title, artist, or album name.

## Playlist Import

Astra can import playlists from CSV and common playlist file formats. For CSV files, use `path,title,artist,album` when possible so Astra can match by file path first and fall back to metadata when needed. See [Playlist Import](Playlist-Import) for the full CSV column list and matching behavior.

## Rescanning

Settings > Library > Rescan Library

Use this when you've added new files to folders already in your library, or if metadata has changed. Astra checks modification dates and only re-processes files that changed.

## Favorites and Recently Played

Click the star icon on any track to add it to Favorites. Astra automatically tracks your last 50 played songs in Recently Played.

## Removing Folders

Settings > Library > remove a folder

This removes the folder's tracks from your library database. Your actual audio files stay untouched on disk.