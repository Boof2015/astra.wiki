# Themes and Appearance

Open **Settings > Appearance** to choose a theme, control Astra's accent color, change interface scale, and simplify a few prominent text areas.

## Theme presets

Astra includes six presets:

| Theme | Character |
| --- | --- |
| **Default** | Astra's black surfaces and blue accent. |
| **Graphite** | Neutral slate surfaces with softer dark contrast. |
| **Midnight** | Deep blue-black surfaces and a cool blue accent. |
| **Studio** | Low-glare warm dark surfaces with an orange accent. |
| **Crimson** | Default black surfaces with a red accent. |
| **Light** | Bright daylight surfaces and dark text. |

The preset controls backgrounds, text contrast, panels, graph surfaces, and its default accent. Immersive fullscreen remains an intentionally dark artwork stage even when the Light theme is selected.

## Accent color

The accent appears on active controls, selections, progress, focus, visualizers, graphs, and other highlights. You can use the preset's color or enter a custom `#RRGGBB` value.

**Use Preset Accent** clears the custom color for the current theme. **Reset Theme to Default** returns to the Default preset and its normal accent.

Choose an accent with enough contrast against your theme. Very dark colors can disappear in dark themes, and very pale colors can be hard to distinguish in Light.

## Accent Source

| Source | Behavior |
| --- | --- |
| **Theme Accent** | Uses the preset or custom color consistently. |
| **Cover Art** | Derives the accent from the current track's artwork and changes it as playback changes. |

When Cover Art is selected, the color input becomes **Fallback Accent Color**. Astra uses it when no suitable artwork color is available.

Cover-driven transitions also affect scopes configured to use the Accent heat palette and other accent-aware views.

## Cover Art Method

This choice appears when Accent Source is Cover Art:

| Method | Practical result |
| --- | --- |
| **Dominant** | Uses a color that occupies much of the image. Usually stable and representative. |
| **Vibrant** | Prefers a more saturated color. More expressive, but can change the interface more dramatically. |
| **Average** | Blends the artwork into one overall color. Often subdued; contrasting covers can average toward gray or brown. |

There is no universally correct method. Dominant is a dependable start, Vibrant suits artwork-led presentation, and Average produces the calmest changes for many covers.

## UI Scale

UI Scale changes Astra's interface from `80%` to `125%` in five-percent steps. It affects the amount of information that fits on screen as well as control size.

- Lower it when a compact layout matters on a small or low-resolution display.
- Raise it for distance viewing, touch-adjacent use, or easier reading.
- Reset returns to `100%`.

The default keyboard controls are `Primary` + `+`, `Primary` + `-`, and `Primary` + `0`, where Primary is `Ctrl` on Windows/Linux and `Command` on macOS. They can be reassigned under Keybinds.

If a panel no longer fits after increasing scale, reduce the scale temporarily or enlarge the window. Some dense editor views naturally need more room.

## Home Greeting

Choose what the large Home greeting displays:

- **Messages** cycles Astra's greeting text;
- **Clock** shows the current time;
- **Off** removes the greeting text.

This changes the greeting, not the Home recommendations and library content around it.

## Transport Bar Info Line

Choose the secondary line below the current track information:

- **Output Device** shows the current playback output;
- **Album** shows the track's album and can be used to open it;
- **Hidden** removes the line for a cleaner transport.

The format, bit-depth, sample-rate, and normalization readouts on the right side are separate from this choice.

## Moving appearance settings

Theme, accent, scale, greeting, and related interface preferences can be included in [Settings Transfer](Settings-Transfer). Cover-art-derived accent colors themselves are temporary results and are recalculated from the current track.

## Troubleshooting

### The accent is not the color I entered

Accent Source is probably set to Cover Art. Switch to Theme Accent for a fixed color, or remember that the entered color is only the fallback in cover-art mode.

### A visualizer uses different colors

Some scope modes have their own palette or RGB option. Choose the Accent palette in that scope's editor when available. See [Visualizers](Visualizers).

### Reset did not change a custom scope layout

Theme reset only affects theme and accent. Analyzer profiles, scope settings, and layout are separate.
