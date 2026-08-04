# Playlist Import

Astra can turn an existing playlist file into a standard Astra playlist. It first tries to find each entry by path, then uses metadata when that can identify exactly one library track.

## Supported formats

- `.csv`
- `.m3u` and `.m3u8`
- `.xspf`
- `.wpl`
- `.asx`
- `.xml` containing XSPF, WPL, or ASX data

## Import a file

Select **Import Playlist** from Home or the Playlists browser and choose the file. Astra names the new playlist after the file and reports how many entries were imported, preserved as missing, ambiguous, unsupported, or unmatched.

Import does not copy audio files. The matching tracks must already be in an enabled local or remote library source.

## How matching works

Astra tries these routes in order:

1. the entry's path or file URL;
2. title, artist, and album;
3. title and artist;
4. title alone.

A metadata fallback is accepted only when it identifies one track. If two tracks could be the answer, Astra reports the entry as ambiguous rather than guessing.

Relative paths are resolved from the folder containing the playlist file. Absolute local paths and `file://` URLs are supported. This makes a playlist with paths relative to a nearby music folder the most portable option.

## Missing and skipped entries

An unmatched entry that contains a usable path is preserved as a **Missing** row. If you later restore or scan the file, Astra may reconnect it automatically. You can also choose the row's change-file action and associate it with an indexed track yourself.

An entry with neither a usable path nor an unambiguous metadata match cannot be preserved reliably and is skipped. The import summary tells you when that happens.

## Importing CSV

For CSV, use a header row containing `path`, with `title`, `artist`, and `album` as optional fallback metadata:

```csv
path,title,artist,album
Music/Artist/Album/01 Song.flac,Song Title,Artist Name,Album Name
Music/Artist/Album/02 Another Song.flac,Another Song,Artist Name,Album Name
```

Astra recognizes these case-insensitive header names; spaces in the header are ignored:

| Meaning | Accepted names |
| --- | --- |
| Path | `path`, `file`, `filepath`, `location`, `url`, `uri`, `src` |
| Title | `title`, `track`, `tracktitle` |
| Artist | `artist`, `creator`, `author` |
| Album | `album` |

If no recognized header is present, Astra treats the first column as a path and begins with the first row. Standard quoted CSV fields, commas inside quotes, doubled quote characters, and a UTF-8 byte-order mark are supported.

## Making portable playlists

Keep the playlist in or near its music folder and use relative paths. If the whole folder is moved to another computer, those relationships can remain valid even though the absolute drive or user folder changed.

Metadata columns are still worth including. They give Astra a safe fallback after a path changes, as long as the metadata match is unique.

## After importing

Open the new playlist and check any **Missing** count in its header. You can play all available entries immediately, repair missing rows, reorder the playlist, choose a cover, rename it, or export it as M3U/M3U8.

See [Playlists](Playlists) for playlist management.
