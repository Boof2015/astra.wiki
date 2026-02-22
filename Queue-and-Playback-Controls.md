# Queue & Playback Controls

Astra's queue system manages playback order with shuffle, repeat, and drag-and-drop reordering.

## Queue Panel

**Toggle with the queue button** in the transport bar (stacked with the info button on the right side).

The queue displays three sections:

### Now Playing
The currently playing track. Non-interactive.

### Up Next
Tracks queued for playback. Shows **(Shuffled)** badge when shuffle is enabled.

- **Click a track** to jump to it
- **Drag-and-drop** to reorder
- **X button** to remove from queue

### Previously Played
Tracks you've already heard in this session. Non-interactive, just for reference.

## Adding Tracks to Queue

- **Play a track** - Replaces the queue with the current context (album, playlist, etc.)
- **Add to Queue** - Adds to the end of the queue
- **Play Next** - Inserts after the current track

## Playback Controls

### Play/Pause
**Spacebar** or click the play button.

Shows a loading spinner while decoding audio.

### Skip Previous/Next
**Previous** - Restarts the current track if you're more than 3 seconds in. Otherwise, skips to the previous track.

**Next** - Advances to the next track in queue.

### Shuffle
**Off** (default) - Plays tracks in sequential order.

**On** - Generates a randomized playback order. The current track stays first, then the rest of the queue is shuffled. When you reach the end, a new shuffle order is generated (if Repeat All is on).

**Note**: The original queue order is preserved. Disabling shuffle returns to sequential playback.

### Repeat
Cycles through three modes:

**None** - Play through the queue once, then stop.

**All** - Loop the entire queue. When shuffle is on, generates a new shuffle order at the end of each cycle.

**One** - Repeat the current track indefinitely.

The icon shows a **"1"** overlay when Repeat One is active.

### Volume
**Slider** - Drag to adjust volume (0-100%).

**Mute button** - Click the speaker icon to mute/unmute.

### Seek
Click or drag the **waveform** to jump to any position in the track.

Time labels show **elapsed time** (left) and **remaining time** (right, with minus sign).

### Favorite
**Heart icon** next to track info. Adds/removes the current track from Favorites.

## Queue Management

**Clear Queue** - Button in the queue header. Removes all tracks.

**Remove Track** - **X button** on individual tracks in "Up Next".

**Reorder** - **Drag-and-drop** tracks in "Up Next". Works in both shuffle and sequential modes.

## Gapless Playback

Astra pre-buffers the next track for seamless transitions. No gaps between tracks when moving through the queue.

**Repeat One** disables pre-buffering (since the same track repeats).

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Play/Pause | **Spacebar** |
| Next Track | **Shift + →** or **N** |
| Previous Track | **Shift + ←** or **P** |
| Seek Forward | **→** |
| Seek Backward | **←** |
| Volume Up | **↑** |
| Volume Down | **↓** |
| Mute | **M** |
| Toggle Shuffle | **S** |
| Toggle Repeat | **R** |
| Jump to search | **/** |
| Jump to currently playing track | **J** |
| Global search | **CTRL + K** or **CMD + K** |

## Tips

**Shuffle + Repeat All for endless listening** - Astra re-shuffles at the end of each cycle, so you won't hear the same order twice.

**Drag tracks in shuffle mode** - Reordering works even when shuffle is on. You're reordering the *shuffle playback order*, not the original queue.

**Previous button behavior** - If you're more than 3 seconds into a track, Previous restarts the track. Press it again to go back further.

**Queue persists until cleared** - The queue stays intact across playback sessions until you explicitly clear it or load a new context.