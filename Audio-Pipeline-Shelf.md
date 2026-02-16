# Audio Pipeline Shelf

The **Audio Pipeline Shelf** displays the real-time audio signal chain from source to output. It shows every processing stage your audio passes through.

**Toggle it** with the **up-arrow button** on the left side of the transport bar.

## What It Shows

The shelf displays a visual flow diagram with arrows (→) connecting each processing stage:

```
Source → Decoder → [Resampler] → [Routing] → [Normalization] → [EQ] → [Delay Comp.] → Output
```

Stages in brackets **only appear when active**.

## Pipeline Stages

### Source
The original audio file format and specifications.

**Lossless formats** (FLAC, WAV, ALAC, etc.):
- Shows format, bit depth, and sample rate
- Example: `FLAC 24/96.0`

**Lossy formats** (MP3, AAC, OGG, Opus):
- Shows format and bitrate
- Example: `MP3 320k`

### Decoder
Always shows **Web Audio API** (Electron's native audio decoder).

### Resampler
**Only appears when the track sample rate differs from output sample rate.**

Shows the conversion:
- Example: `96.0 → 48.0 kHz`

If sample rates match, this stage is skipped entirely.

### Routing
**Only appears when multichannel routing is active** (Settings > Audio Output > Channel Routing).

Shows channel conversion:
- Example: `5ch → 2ch` (downmixing 5.1 to stereo)
- Example: `2ch → 8ch` (upmixing stereo to 8 channels)

### Normalization
**Only appears when normalization is enabled.**

Shows the applied gain adjustment:
- Example: `+2.3 dB` (boosting volume)
- Example: `-1.8 dB` (reducing volume)
- Example: `+0.0 dB` (no adjustment needed)

Normalization balances loudness across tracks with different recording levels.

### EQ
**Only appears when the equalizer is enabled.**

Shows the number of active EQ bands:
- Example: `10 bands`

### Delay Comp.
**Only appears when output delay compensation is active** (Settings > Audio Output > Delay Compensation).

Shows the applied delay:
- Example: `120 ms`

Delay compensation syncs audio with video or external hardware that introduces latency.

### Output
Always present. Shows the selected output device and sample rate.

- Example: `System Default @ 48.0 kHz`
- Example: `Focusrite Scarlett @ 96.0 kHz`

## Why Use It?

**Verify audio quality** - See if your high-res files are being resampled or processed.

**Understand what's happening** - Every processing stage is visible. No hidden conversions.

**Troubleshoot issues** - If audio sounds wrong, check the pipeline to see where processing is applied.

**Check normalization** - See how much gain is being applied to match loudness across tracks.

**Monitor multichannel routing** - Verify your surround sound or custom routing is active.

## Tips

**No resampler is best** - If you see a resampler stage, your audio is being converted. Match your output sample rate to your music library for bit-perfect playback (Settings > Audio Output).

**Minimal pipeline = less processing** - Fewer stages means less CPU usage and less potential for artifacts. Disable stages you don't need.

**FLAC 24/96 resampled to 48 kHz?** - Set your output device to 96 kHz (or 192 kHz) to avoid resampling high-res files.

**The shelf updates in real-time** - Change settings (EQ, routing, etc.) and watch the pipeline update instantly.