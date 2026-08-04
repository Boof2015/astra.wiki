# Queue and Playback Controls

Astra builds a queue whenever you play a track, album, artist, playlist, or other collection. The queue records where playback came from, what is playing now, what will play next, and what played earlier.

## The transport bar

The transport bar remains available throughout Astra. It includes:

- the current track and its favorite button;
- shuffle, previous, play/pause, next, and repeat;
- the seekable waveform and volume control;
- shortcuts to the mini player, lyrics, equalizer, queue, and track information;
- a readout for file format, bit depth, sample rate, and normalization.

Some controls are unavailable while this computer is acting as a Parallax receiver or while Astra is changing playback modes. See [Parallax](Parallax) and [Audio Output and Bit-Perfect Playback](Audio-Output-and-Bit-Perfect-Playback).

## Opening the queue

Select the queue button near the right side of the transport bar. The panel has three sections:

| Section | What it means |
| --- | --- |
| **Now Playing** | The track currently loaded. |
| **Up Next** | Tracks that Astra will play next. A **Shuffled** label appears when shuffle is active. |
| **Previously Played** | Playback history for the current queue. |

In **Up Next**, select a track to play it immediately, drag tracks to change their order, or use the remove button to take one out. Tracks marked **Queued by you** were added manually rather than inherited from the album, playlist, or other playback context.

The clear button removes both upcoming tracks and the visible queue history.

## Now Playing information

Select the information button below Queue to open the Now Playing sidebar. Its **Info** tab shows artwork, linked artist and album names, year, genre, track number, codec, bit depth, sample rate, bitrate, channel count, and the current file or source path when available. **Show in Folder** reveals a local file.

The **Lyrics** tab provides an expanded lyric view with refresh, line seeking, and a **Recenter** action after you scroll away from the active line. The Signal icon creates a shareable [Astra Signal](Astra-Signal) for the current track.

## Playing a collection

Selecting **Play** on a collection starts from that album, artist, playlist, or view. Selecting an individual track starts there and continues through the surrounding collection.

Manually queued tracks are kept when you start a different collection. This lets you choose what should interrupt or follow whatever you browse next. Use the clear button if you want a completely fresh queue.

## Open audio files from the file manager

Installed builds register Astra as a viewer for common audio formats. Using **Open with Astra** in Finder, File Explorer, or a Linux file manager starts the first selected file and queues the rest of the selection.

A file opened this way can play without first being added to a mapped library folder. Astra reads its metadata for the current session, but treats it as external: the favorite control is unavailable and the listen is not written into library play counts or detailed history. Map and scan its folder when you want the track to become a normal library item.

## Add to Queue and Play Next

Track rows and collection pages provide two related actions:

- **Add to Queue** appends the selection to the end of **Up Next**.
- **Play Next** inserts it at the front of **Up Next**, immediately after the current track.

You can queue a single track or a whole collection. On collection pages, the main **Queue** button appends the collection; its smaller **Play Next** side opens on hover or keyboard focus. Right-clicking a collection also opens these queue actions.

You can also drag selected library tracks directly into the queue and place them at a specific position.

## Shuffle

Shuffle changes the visible **Up Next** order without discarding the underlying collection order. Turning shuffle off restores the unshuffled order for tracks that have not played yet.

If shuffle is already enabled when you press **Play** on a collection, Astra chooses a shuffled starting track instead of always beginning at the top.

Manually reordering **Up Next** changes the order you will actually hear, including while shuffle is on.

## Repeat

The repeat button cycles through:

| Mode | Behavior |
| --- | --- |
| **Off** | Playback stops after **Up Next** is exhausted. |
| **All** | Astra rebuilds the remaining collection when it reaches the end. With shuffle enabled, the next pass is shuffled again. |
| **One** | The current track repeats. The repeat icon shows a `1`. |

## Previous and next

**Next** advances to the first playable track in **Up Next**. Unavailable remote entries are skipped.

**Previous** restarts the current track when playback is more than three seconds in. Press it again near the beginning to return to the previous queue entry.

## Seek, volume, and mute

Select or drag across the transport waveform to seek. The left time is elapsed; the right time is remaining.

Use the volume slider for Astra's playback level and the speaker button to mute. Volume changes in five-percent steps when you use the default keyboard controls.

## Fullscreen and Mini Player

Select the current artwork in the transport bar to open Astra's fullscreen player. It keeps the main playback controls, seekable waveform, favorite and volume controls, format readout, an upcoming-track cue, an ambient spectrum backdrop, and an optional synchronized-lyrics focus. Press `L` to show or hide fullscreen lyrics and `Esc` to leave fullscreen.

The Mini Player button opens a separate compact playback window. Resize it to change between its compact and expanded layouts, and use the pin button when it should stay above other windows. Its backdrop visualizer cycles through **Off**, **Oscilloscope**, and **Spectrum**; the same default can be selected under **Settings > Analyzer > Mini Player Visualizer**.

Closing the Mini Player closes only that window. Playback continues in the main Astra session.

## Sleep Timer

Open **Settings > Playback > Sleep Timer** to pause playback automatically after a countdown. Choose 15, 30, 45, or 60 minutes, or enter a whole number from 1 through 720 minutes.

A track must already be loaded and either playing or paused before the timer can start. Starting another duration replaces the active timer. The status shows the remaining time and expected end time; **Cancel** removes it. When the timer expires, Astra pauses the current playback rather than clearing the queue.

## Gapless playback

Astra prepares the next compatible local track before the current one ends. That avoids a decoding pause between tracks and permits gapless album transitions.

Gapless preparation does not apply to every situation. Repeat One, remote streams, an unavailable next track, or a playback-mode change can require a normal track load.

## Default playback shortcuts

These are the defaults. Every action can be reassigned under **Settings > Keybinds**.

| Action | Default |
| --- | --- |
| Play or pause | `Space` |
| Seek backward or forward 5 seconds | `Left Arrow` / `Right Arrow` |
| Previous or next track | `Shift` + `Left Arrow` / `Shift` + `Right Arrow`, or `P` / `N` |
| Volume down or up 5% | `Down Arrow` / `Up Arrow` |
| Mute | `M` |
| Shuffle | `S` |
| Cycle repeat | `R` |
| Jump to the playing track | `J` |

See [Keyboard and Controller Controls](Keyboard-and-Controller-Controls) for customization, global shortcuts, mouse buttons, and controller support.

When supported by the operating system, hardware media keys and system Now Playing controls can also play, pause, skip, and seek. Astra supplies the current title, artist, album, and artwork to that system surface.

## When a queued track is unavailable

A remote track may remain visible but become unavailable if its server is offline, its source was disabled, or the item was removed from that server. Astra skips unavailable upcoming tracks instead of stopping the whole queue.

Reconnect or sync the source under **Settings > Library**. If the item no longer exists, remove it from the queue or repair the source playlist. See [Remote Libraries](Remote-Libraries).
