# Equalizer

Astra includes a 10-band parametric equalizer with AutoEQ support, custom presets, and real-time visualization.

## Accessing the EQ

**Quick Access** - Click the **EQ button** on the right side of the transport bar. This opens a popover where you can:
- Toggle EQ on/off
- Switch between presets
- See the frequency response preview
- All without leaving your current view

**Full Editor** - For detailed adjustments, open the EQ menu to access the complete interface with sliders, spectrum overlay, and preset management.

## Enabling the EQ

Toggle the switch in the EQ popover or editor to enable/disable. When disabled, all filters are bypassed with zero CPU overhead.

## Basic Controls

**Preamp** - Global volume adjustment (-12 to +12 dB). Use this to prevent clipping when boosting frequencies. For example, if you boost bass by +6 dB, set preamp to -6 dB to compensate.

**Bands** - Up to 10 individual filter bands. Each band has:
- **Type** - Low Shelf, Peaking, or High Shelf
- **Frequency** - Center frequency (20-20000 Hz)
- **Gain** - Boost or cut (-12 to +12 dB)
- **Q** - Bandwidth/sharpness (0.1-18). Lower Q = wider, higher Q = narrower

## Filter Types

**Peaking (PK)** - Bell curve centered at the frequency. Use for boosting or cutting specific ranges (e.g., reducing harshness at 3kHz).

**Low Shelf (LS)** - Affects all frequencies below the cutoff. Use for bass adjustments (e.g., boost everything below 100 Hz).

**High Shelf (HS)** - Affects all frequencies above the cutoff. Use for treble adjustments (e.g., brighten everything above 8kHz).

## Visual Editing

The frequency response curve shows the combined effect of all bands. You can:
- **Click and drag bands** on the curve to adjust frequency and gain simultaneously
- **See the real-time spectrum** overlaid on the curve (if playing audio)
- **Select a band** by clicking it to highlight the corresponding slider

The spectrum overlay shows what frequencies are actually present in your music, helping you identify problem areas.

## Presets

Astra includes built-in presets:
- **Flat** - No EQ (all gains at 0 dB)
- **Bass Boost** - Enhanced low end
- **Treble Boost** - Enhanced highs
- **Vocal** - Midrange emphasis for spoken word
- **Loudness** - V-curve for low-volume listening (boosts bass and treble)

To load a preset, select it from the dropdown in the EQ popover or full editor. You can switch between profiles on the fly while music is playing to hear the difference immediately.

## Creating Custom Presets

1. Adjust the bands to your liking
2. Click the **Save** button (floppy disk icon)
3. Enter a name and press Enter

Your preset appears in the "My Presets" section of the dropdown. Custom presets persist across sessions.

To delete a custom preset, select it and click the **Delete** button (trash icon).

## AutoEQ Support

AutoEQ provides headphone frequency response corrections based on measurements. Astra can import these profiles directly.

### Where to Get AutoEQ Profiles

**graph.hangout.audio** - Works out of the box
1. Search for your headphones
2. Download the **ParametricEQ.txt** file
3. Import into Astra (see below)

**autoeq.app** - Requires export step
1. Search for your headphones
2. Click "Export" and choose **"Custom Parametric EQ"**
3. Save the .txt file
4. Import into Astra

### Importing AutoEQ

1. Click the **menu button** (three dots)
2. Select **"Import AutoEQ"**
3. Choose your .txt file
4. Astra creates a custom preset with the profile name

The imported preset is automatically applied and saved to your library.

### AutoEQ Format

AutoEQ files use this format:
```
Preamp: -6.2 dB
Filter 1: ON PK Fc 31 Hz Gain 4.5 dB Q 1.41
Filter 2: ON LS Fc 105 Hz Gain -2.1 dB Q 0.71
Filter 3: ON HS Fc 8000 Hz Gain 3.0 dB Q 0.707
```

Astra parses these lines and converts them to EQ bands. If a profile has more than 10 filters, only the first 10 are used.

## Import/Export

### Exporting Presets

1. Select the preset you want to export
2. Click the **menu button** → **"Export Current"**
3. Save as a .json file

Share these files with friends or back them up for later.

### Importing Presets

1. Click the **menu button** → **"Import Preset"**
2. Select a .json file
3. Astra adds it to your custom presets

Astra's JSON format:
```json
{
  "version": 1,
  "name": "My Custom EQ",
  "preamp": -3,
  "bands": [
    { "type": "lowshelf", "frequency": 60, "gain": 4, "Q": 0.707 },
    { "type": "peaking", "frequency": 1000, "gain": -2, "Q": 1.0 },
    { "type": "highshelf", "frequency": 10000, "gain": 3, "Q": 0.707 }
  ]
}
```

## Tips

**Start with a preset** - Use an AutoEQ profile for your headphones as a baseline, then tweak to taste.

**Watch the preamp** - If you're boosting multiple bands, lower the preamp to prevent distortion.

**Use spectrum overlay** - Play a reference track and see which frequencies are prominent. Cut problem frequencies rather than boosting what you want.

**Narrow Q for surgical cuts** - Use high Q (3-5) to remove specific resonances or harsh peaks.

**Wide Q for tonal balance** - Use low Q (0.5-1.0) for gentle bass/treble adjustments.

**Don't overdo it** - Small changes (±3 dB) often sound better than dramatic boosts. If you need more than ±6 dB, check your headphone choice or room acoustics.

**Reset if lost** - Click the **Reset** button (circular arrow) to return to flat response.

**A/B comparison** - Use the transport bar EQ button to quickly toggle between presets or turn EQ on/off to hear before/after.