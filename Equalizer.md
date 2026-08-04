# Equalizer

Astra's parametric equalizer can shape broad tonal balance, correct a headphone response, or target a narrow problem frequency. It starts with five bands and supports up to twenty, plus a global preamp and reusable presets.

The EQ is available in Standard playback. Bit-perfect mode bypasses it.

## Open and enable the EQ

Select **EQ** on the right side of the transport bar. The popover lets you enable or bypass EQ, choose a preset, and preview its curve without leaving the current view. Select **Open Full EQ** for band editing and preset tools.

Bypassing EQ preserves the settings so you can compare processed and unprocessed sound.

## Read the editor

The large graph shows the combined frequency response:

- left to right is low to high frequency;
- the center line is no level change;
- above the line is boost;
- below the line is cut.

The live spectrum behind the response shows energy in the playing audio. It is useful context, but do not chase every moving peak: a spectrum changes from moment to moment, while an EQ curve remains applied to everything.

Select a band to highlight it. Drag its point on the graph to change frequency and gain together, or edit the controls below for exact values.

## Preamp

Preamp changes the level before the filters. Its range is `-12` to `+12` dB.

The main reason to lower it is headroom. If your strongest band boosts by about `+6` dB, begin with roughly `-6` dB of preamp and listen for clipping or harshness. Several overlapping boosts can require more reduction than any one band's value suggests; the combined curve is the better guide.

A positive preamp raises everything and can clip more easily. Use output volume for ordinary loudness adjustment instead.

## Band controls

Each band has a type, frequency, gain where applicable, and Q.

### Frequency

Frequency ranges from `20` to `20,000` Hz. It is the center of a Peaking band, the transition area of a shelf, or the cutoff area of a pass filter.

A practical map:

| Range | Often perceived as |
| --- | --- |
| 20–80 Hz | Sub-bass, rumble, physical weight |
| 80–250 Hz | Bass body and warmth |
| 250–1,000 Hz | Low mids, fullness, boxiness |
| 1–4 kHz | Presence, speech clarity, bite |
| 4–8 kHz | Detail, attack, sibilance |
| 8–20 kHz | Air and brightness |

These are listening landmarks, not hard borders.

### Gain

Peaking and shelf bands can cut or boost from `-12` to `+12` dB. Small moves of one to three decibels are often enough for tonal adjustment. Large boosts consume headroom quickly; cutting an excessive region is often cleaner than boosting everything around it.

High Pass and Low Pass do not use gain, so their gain readout is unavailable.

### Q

Q ranges from `0.1` to `18` and controls how concentrated a filter is around its frequency.

- Low Q is broad and smooth: useful for overall tonal balance.
- Around `0.7–1.4` is a practical general-purpose range.
- High Q is narrow: useful for a specific resonance, but easy to overfit or make unnatural.

For pass filters, Q also changes the shape near the cutoff. The default `0.707` gives a conventional smooth transition; raising it can create a stronger edge or resonance.

## Filter types

| Type | What it does | Common use |
| --- | --- | --- |
| **Peaking** | Boosts or cuts a region around the chosen frequency. | Reduce a harsh resonance or adjust a midrange area. |
| **Low Shelf** | Raises or lowers the range below its transition. | Add bass weight or reduce excessive warmth. |
| **High Shelf** | Raises or lowers the range above its transition. | Add air or tame a bright headphone. |
| **High Pass** | Attenuates frequencies below the cutoff. | Remove subsonic rumble or unwanted deep bass. |
| **Low Pass** | Attenuates frequencies above the cutoff. | Remove high-frequency noise or create a deliberate dark roll-off. |

Pass filters are destructive by design: content past the cutoff is progressively removed. Use them intentionally rather than as ordinary tone controls.

## Add and remove bands

Select the add button at the end of the band strip. Astra places a new Peaking band in a large open frequency gap so it is easy to find. You can keep adding until the twenty-band limit.

Remove a band from its band control. At least one band remains in the editor. More bands do not mean a better correction; use only enough to describe the change you can justify.

## Built-in presets

Astra includes:

- **Flat**
- **Bass Boost**
- **Treble Boost**
- **Vocal**
- **Loudness**

These are starting points, not calibration standards. Select one, listen at a consistent level, and edit from there.

## Save custom presets

After editing, select **Save as preset**, enter a name, and confirm. Custom presets appear under **My Presets** and can be deleted when selected.

Selecting a saved preset also associates that preset and its enabled state with the current output profile. Astra can therefore restore a headphone correction for one device and a different preset for speakers. Use a named output device when you need the most predictable profile matching.

Changing bands creates an unsaved Custom state. Save it as a preset if you want that exact curve to remain selectable or attached reliably to a device.

## Import and export Astra presets

Open the three-dot menu:

- **Import Preset** loads an Astra `.json` preset;
- **Export Current** saves the selected preset as `.json`;
- **Import AutoEQ** reads a compatible text profile.

Imported presets are copied into **My Presets**. Astra accepts up to twenty bands and clamps values to the editor's supported frequency, gain, and Q ranges.

## Import AutoEQ

AutoEQ-style files are useful for headphone correction. Choose a parametric EQ text export, not a graphic-EQ table or convolution impulse response.

Astra recognizes enabled `PK`, `LS`, and `HS` filters in lines such as:

```text
Preamp: -6.2 dB
Filter 1: ON PK Fc 31 Hz Gain 4.5 dB Q 1.41
Filter 2: ON LS Fc 105 Hz Gain -2.1 dB Q 0.71
Filter 3: ON HS Fc 8000 Hz Gain 3.0 dB Q 0.707
```

Disabled filters are ignored. Unsupported filter types or differently formatted lines are not imported. If the file has more than twenty supported enabled filters, Astra keeps the first twenty after parsing and orders the resulting bands by frequency.

After import, compare the band's count and curve with the source profile. The file's preamp is important: a correction with several boosts may distort if you copy the bands without its negative preamp.

## Reset

**Reset EQ** returns the working editor to the default flat five-band layout and removes the current output's saved preset association. It does not delete custom presets from **My Presets**.

## A practical tuning method

1. Match listening volume before comparing; louder often sounds better even when the curve is not.
2. Start from Flat or a trusted headphone correction.
3. Describe the problem in plain language: too boomy, voice recessed, cymbals sharp.
4. Make one broad, small change and compare with bypass.
5. Use a narrower band only after you can repeatedly identify a specific resonance.
6. Lower preamp to cover positive peaks in the combined response.
7. Test several familiar tracks, not only the one that inspired the edit.

## Troubleshooting

### EQ has no audible effect

Confirm the EQ switch is enabled and the playback path is Standard. A Flat preset with zero-gain bands also produces no tonal change even though the stage is enabled.

### Audio distorts after boosting

Lower the preamp, reduce overlapping boosts, and compare at the same perceived volume. If normalization is also adding gain, inspect the [Audio Pipeline Shelf](Audio-Pipeline-Shelf).

### An AutoEQ file imports too few or no bands

Check that it is a parametric text export using enabled `PK`, `LS`, or `HS` lines with frequency, gain, and Q. Other syntax is not silently translated.

### The wrong preset appears after changing devices

Astra remembers saved preset associations per output profile. Select the intended device, choose the desired saved preset, and set its enabled state again. Avoid relying on the system-default alias when the operating system frequently changes its physical target.
