# Lyrics

Astra can display plain, line-synced LRC, and word-synced XLRC lyrics. Lyrics may come from the audio file, a manual override, or optional online lookup.

## Open lyrics

Start a track and select the lyrics button beside the mini-player button in the transport bar. The lyrics shelf follows the current track and highlights timed lyrics as playback moves.

You can expand the shelf or pop lyrics into a separate window. Fullscreen playback also has its own lyrics view.

Plain lyrics scroll as text. LRC lyrics follow line timestamps. XLRC can additionally animate individual words and show annotations such as furigana, translations, and voice labels when the file provides them.

## Where Astra looks

Astra chooses the best available result for the current track from:

1. a manual lyric override saved in Astra;
2. a matching `.xlrc` or `.lrc` file beside a local audio file;
3. supported lyrics embedded in the track;
4. optional XLRCDB or LRCLIB online lookup.

If an online result is wrong or missing, a manual override gives you deterministic lyrics for that track.

For an automatic sidecar, give the lyric file the same base name as the audio file and keep it in the same folder—for example, `Song.flac` with `Song.lrc`. When both exist, Astra prefers `.xlrc` over `.lrc`. Sidecars apply to local files; remote tracks use their available embedded, manual, cached, or online result.

## Enable online lookup

Open **Settings > Integrations > Lyrics** and enable **Online Lyrics Lookup**.

The lookup uses the track's title, artist, album, and duration. Clean metadata improves the chance of finding the right recording, especially when several versions of a song exist.

The **LRCLIB Base URL** normally points to the public service. Change it only when you use a compatible mirror; Astra adds the lookup paths itself. HTTP is allowed for a mirror running on your local network.

## Display settings

The Lyrics integration includes:

| Setting | What it changes |
| --- | --- |
| **Word Timing** | Uses per-word XLRC timing. Disable it for simpler line-by-line highlighting. |
| **XLRC Furigana** | Shows pronunciation annotations when the XLRC result includes them. |
| **XLRC Translations** | Shows an available translated line. |
| **XLRC Voice Labels** | Shows singer or voice labels encoded in XLRC. Useful for duets; unnecessary for most songs. |
| **Translation Priority** | A comma-separated language preference such as `en, ja-Latn`. Astra checks from left to right and shows the first available match. |

These settings change presentation, not the saved lyric content.

## Add or edit lyrics manually

Open the track's lyrics action from the track list or metadata tools. For one track, you can:

- paste or edit lyrics in the panel;
- choose Plain, LRC, or XLRC format;
- import an `.lrc` or `.xlrc` file, including by dropping it into the panel;
- save the override or clear it to return to embedded/online results.

Manual lyric text can be imported for only one track at a time. Clearing manual lyrics and applying a sync offset can be done across multiple selected tracks.

Importing through the editor saves a manual Astra override; it does not move the chosen file beside the audio. Use a same-name sidecar instead when you want Astra to read the external file automatically.

### Plain, LRC, or XLRC?

- **Plain** is best when you only need readable text.
- **LRC** timestamps each line and is widely supported.
- **XLRC** adds finer word timing and optional annotations.

Do not label untimed text as LRC or XLRC merely because you want synchronized display; the content itself must contain valid timestamps.

## Correct lyrics that appear early or late

Use **Sync Offset** in the lyrics editor. The offset is stored per track and shifts the displayed timing without rewriting every timestamp.

- If the words appear too early, move them later with a positive offset.
- If the words appear too late, move them earlier with a negative offset.

Use the 50 ms nudge controls for fine adjustment, replay a recognizable consonant or beat, and repeat until the highlight lands naturally. You can reset the offset to zero without removing the lyrics.

## Troubleshooting

### No lyrics are found

- Confirm online lookup is enabled.
- Check the track title, artist, album, and duration.
- Try refresh after correcting metadata.
- Add manual lyrics if no matching result exists.

### The wrong version is shown

Live, remastered, clean, explicit, and radio versions may share similar metadata. Make the title or album more specific, refresh the result, or save a manual override.

### XLRC extras do not appear

The selected result must actually contain those annotations. Also check that Word Timing, Furigana, Translations, or Voice Labels are enabled as needed.

### The lyrics window is not visible

Toggle lyrics off and on. If a popped-out window was left on another display, close it from the transport button and reopen it after your display layout is stable.
