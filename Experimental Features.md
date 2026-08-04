# Experimental Features

Experimental features are usable previews whose behavior, layout, or data format may still change during the v0.7 series. They are off by default and enabled individually under **Settings > Experimental**.

Turning a feature off normally hides or stops that surface; it is not a general-purpose reset button. If a feature manages devices, connections, or data, use that feature's own remove, revoke, clear, or disconnect controls when you want to discard them.

## Available experiments

| Feature | What enabling it adds | Guide |
|---|---|---|
| **Controller Support** | Navigation and playback control from a standard Xbox- or PlayStation-style gamepad. | [Keyboard and Controller Controls](Keyboard-and-Controller-Controls) |
| **Activity Indicator** | Replaces the scope-rail dot with an animated 5×5 view of Astra's current activity. | [Activity Indicator](#activity-indicator) |
| **Library Graph** | An interactive map of shared artist credits and collaborations. | [Library Graph](Library-Graph) |
| **Listening Stats** | The Stats view for listening time, plays, history, and rankings. | [Ratings and Listening Stats](Ratings-and-Listening-Stats) |
| **Library Integrity Check** | Quick, Deep, and duplicate scans for local files. | [Library Integrity Scanner](Library-Integrity-Scanner) |
| **Phone Remote** | A paired LAN controller for a phone. | [Phone Remote and Library Sync](Phone-Remote-and-Library-Sync) |
| **Library Sync** | Two-way favorites and playlist sync with paired Astra Mobile devices. | [Phone Remote and Library Sync](Phone-Remote-and-Library-Sync#library-sync) |
| **Parallax** | Multi-device playback roles, pairing, and timing controls. | [Parallax](Parallax) |

Listening history continues recording on the installation even while the optional Stats view is hidden. The toggle controls access to the view, not whether already qualified plays exist.

## Activity Indicator

The Scope Rail Activity Indicator replaces the normal rail dot with a 5×5 animated grid. It is a glanceable answer to “what is Astra doing?” rather than a progress meter.

Its continuing states include:

| State | Meaning |
|---|---|
| Idle | No current playback or background work |
| Playing / Paused | Current playback state |
| Loading track | Fetching or decoding the next file |
| Library scan | Indexing local files |
| Remote streaming | Buffering audio from a remote source |
| Remote sync | Synchronizing a Subsonic or Jellyfin source |
| Integrity scan | Checking local library files |
| Internet lookup | Fetching lyrics or other enabled lookup data |
| Parallax connected | An active Parallax connection exists |

Short overlay animations can also report metadata being saved, an external companion connecting, or an item that needs attention. Because higher-priority work replaces lower-priority states, the indicator may change directly from one pattern to another during busy operations.

The indicator is informational. Open the relevant panel—Library, remote source, Integrity Check, or Parallax—for detailed progress and errors.

## Before relying on an experiment

- Keep a copy of important playlists and settings. [Settings Transfer](Settings-Transfer) can export portable categories, but it is not a complete installation backup.
- Expect names or controls to move between beta builds.
- When reporting a problem, include the Astra version, operating system, which experiment was enabled, and the shortest sequence that reproduces it.
