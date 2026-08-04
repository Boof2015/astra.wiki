# Keyboard and Controller Controls

Astra's Keybinds page lets you customize app, playback, and navigation actions. Experimental controller support adds full interface navigation for standard-mapped Xbox and PlayStation-style controllers.

## Customize keyboard and mouse bindings

Open **Settings > Keybinds**. Each action has up to two binding slots.

1. Select a slot.
2. Press a keyboard combination or Mouse 4/5.
3. If the binding is already assigned elsewhere, confirm whether to reassign it.

`Esc` cancels capture. `Esc` and `Tab` are reserved and cannot become bindings. Clear a slot with its remove button, reset one action, or use **Restore Defaults** for the full list.

Mouse back and forward buttons can be assigned inside Astra, but they are available only while the app is focused; they cannot be registered as global shortcuts.

## Default bindings

### App

| Action | Default |
| --- | --- |
| Open Quick Launch | `Primary` + `K` |
| Open Keybind Settings | `?` or `Primary` + `/` |
| Increase / decrease / reset UI scale | `Primary` + `+` / `Primary` + `-` / `Primary` + `0` |

### Playback

| Action | Default |
| --- | --- |
| Play / Pause | `Space` |
| Seek backward / forward 5 seconds | `Left Arrow` / `Right Arrow` |
| Previous track | `Shift` + `Left Arrow` or `P` |
| Next track | `Shift` + `Right Arrow` or `N` |
| Volume down / up 5% | `Down Arrow` / `Up Arrow` |
| Mute | `M` |
| Shuffle | `S` |
| Cycle repeat | `R` |

### Navigation

| Action | Default |
| --- | --- |
| Jump to Now Playing | `J` |
| Focus the visible Library search | `/` |
| Navigate back / forward | Mouse Back / Mouse Forward |

`Primary` means `Command` on macOS and `Ctrl` on Windows/Linux.

Shortcuts are ignored when an editable text field needs the keystroke. Quick Launch also suspends most other app shortcuts while it is open.

## Quick Launch and search

Quick Launch searches navigation destinations, settings, tracks, albums, artists, and playlists from one palette. Use arrow keys to move, `Enter` to open, and `Esc` to close.

The plain `/` binding is different: it focuses the search field in the Library view you are already using.

## Jump to Now Playing

The `J` action reveals the current track using the destination chosen under **Settings > Playback > Jump to Playing opens**:

- **Smart Source** follows the context that started playback when possible;
- **Library Tracks** reveals it in the complete track list;
- **Album** opens its album;
- **Artist** opens its artist;
- **Queue** reveals Now Playing in the queue.

If a source is no longer available, Astra falls back to a destination that can still identify the track.

## Global shortcuts

Enable **Global** beside a keyboard slot when you want it to work while Astra is running in the background.

Global registration is controlled by the operating system. A slot can show unavailable when another application or system shortcut already owns the combination. Choose a different binding in that case.

A global shortcut with no modifier can interfere with normal typing in other applications. Prefer combinations such as `Ctrl`/`Command` + a key for app and navigation actions. Media-like playback keys are the usual exception.

## Controller support

Enable **Settings > Experimental > Controller Support**. Astra reads controllers that expose the standard browser gamepad mapping and changes its prompts for detected Xbox or PlayStation families.

Controller input is active only while Astra is focused and visible. Moving the mouse or pressing a keyboard key returns to normal pointer/keyboard presentation.

### Main controls

| Xbox | PlayStation | Action |
| --- | --- | --- |
| D-pad / Left Stick | D-pad / Left Stick | Move focus |
| `A` | Cross | Activate the focused control |
| `B` | Circle | Close the top overlay or navigate back |
| `X` | Square | Play / Pause |
| `Y` | Triangle | Open or close Queue |
| `LB` / `RB` | `L1` / `R1` | Previous / Next track |
| `LT` / `RT` | `L2` / `R2` | Seek backward / forward in repeating five-second steps |
| Right Stick left/right | Right Stick left/right | Previous / next tab or section |
| Right Stick vertical | Right Stick vertical | Scroll the active region |
| `L3` | `L3` | Jump focus to the sidebar |
| `R3` | `R3` | Jump focus to Now Playing controls |
| Menu | Options | Open the controller radial menu |

The floating focus highlight shows which control will receive Activate. On long virtualized lists, holding a direction repeats after a short pause.

### Radial menu

Press Menu/Options and aim with the Left Stick or D-pad. Activate with A/Cross and go back with B/Circle.

The wheel exposes:

- playback, seek, shuffle, and repeat;
- volume and mute;
- queue;
- search, Quick Launch, tabs, back/forward, sidebar, and Now Playing;
- **More** for the focused item's context menu when that item supports one.

Volume actions stay open so you can repeat them. Press Menu/Options again to close the wheel immediately.

## Controller troubleshooting

### Astra does not react

- Confirm Controller Support is enabled.
- Focus the Astra window and press a button.
- Check that the controller is connected before testing.
- Some remapping tools expose a non-standard mapping; switch them to a normal Xbox/PlayStation-compatible gamepad profile.

### Prompts show the wrong family

Astra identifies PlayStation controllers by the name reported by the operating system and treats other standard mappings as Xbox-style. A wrapper or remapper may deliberately report a different identity; the physical button positions still work.

### Focus seems trapped

Press B/Circle to close an overlay, use L3 to return to the sidebar, or open the radial menu and choose a navigation destination. Mouse or keyboard input exits controller presentation without disabling the feature.
