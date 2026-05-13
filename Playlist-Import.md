# Playlist Import

Astra can import playlists from `.csv`, `.m3u`, `.m3u8`, `.xspf`, `.wpl`, and `.asx` files. CSV imports work best when each row includes a track path and optional metadata that can be used as a fallback match.

## Importing a Playlist

Home > Import Playlist or Playlists > Import

Choose the playlist file from disk. Astra creates a new playlist using the file name, then imports the entries it can match to tracks in your library.

## Recommended CSV Format

Use a header row with `path`, `title`, `artist`, and `album` columns.

```csv
path,title,artist,album
/Users/me/Music/Artist/Album/01 Song.flac,Song Title,Artist Name,Album Name
Music/Artist/Album/02 Another Song.flac,Another Song,Artist Name,Album Name
```

`path` is the most important column. `title`, `artist`, and `album` are optional, but they help Astra match an entry if the path no longer points to the same file.

## Supported CSV Columns

Astra recognizes these column names:

| Field | Accepted column names |
| --- | --- |
| Path | `path`, `file`, `filepath`, `location`, `url`, `uri`, `src` |
| Title | `title`, `track`, `tracktitle` |
| Artist | `artist`, `creator`, `author` |
| Album | `album` |

Header names are case-insensitive and spaces are ignored. For example, `File Path`, `filepath`, and `FILEPATH` are treated the same.

If Astra does not recognize a header row, it treats the first column as the path field and imports from the first row.

## CSV Parsing Rules

- CSV files are comma-delimited.
- Quoted fields are supported.
- Escaped quotes inside quoted fields use doubled quotes, such as `""`.
- Blank rows are ignored.
- A UTF-8 byte order mark is ignored if present.

Example with quoted fields:

```csv
file,title,artist,album
"Music/Artist/Album/01, Song.flac","Song, Part 1","Artist Name","Album Name"
"Music/Artist/Album/02 ""Quoted"" Song.flac","Quoted Song","Artist Name","Album Name"
```

## Path Handling

Astra first tries to match entries by path.

- Relative paths are resolved relative to the playlist file location.
- Absolute paths are supported.
- `file://` URLs are supported.
- Plain local paths with percent-encoded characters may be decoded for matching.
- Windows absolute paths are preserved when importing on non-Windows systems.

For portable playlist files, keep the CSV next to the music folder and use relative paths:

```csv
path,title,artist,album
Music/Artist/Album/01 Song.flac,Song Title,Artist Name,Album Name
```

## Metadata Fallback

If a path does not match a library track, Astra tries to match by metadata:

1. Title, artist, and album
2. Title and artist
3. Title only

A metadata match must identify one library track. If the metadata points to multiple possible tracks, the entry is treated as ambiguous and is not imported by metadata.

## Unmatched Entries

Rows with an unmatched path are preserved as missing playlist entries. They still appear in the playlist as missing tracks and can be recovered later if the matching files are added to the library.

Rows without a usable path can still import through metadata fallback. If metadata-only rows cannot be matched, they are skipped.

## Other Supported Playlist Formats

Astra also supports common playlist formats:

- `.m3u` and `.m3u8`
- `.xspf`
- `.wpl`
- `.asx`
- `.xml` files that contain XSPF, WPL, or ASX playlist data

For all formats, Astra imports tracks that can be matched to the local library and reports entries that were missing, ambiguous, unsupported, or unmatched.
