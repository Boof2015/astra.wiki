# Audio Pipeline Shelf

The Audio Pipeline Shelf shows the signal path Astra is using for the current track. It is a live explanation of the result, not a list of every feature Astra could enable.

Open it with the upward shelf button on the left side of the transport bar. Start playback first; the shelf is empty when no track is loaded.

## How to read it

Read the cards from left to right. **Source**, **Decoder**, and **Output** normally appear for every track. Processing cards appear only when that stage is active.

A short pipeline is not automatically better than a longer one. The useful question is whether each visible stage matches what you intended.

## Source

Source summarizes the file presented to playback.

- Lossless files show format, bit depth, and sample rate, such as `FLAC 24/96.0`.
- Lossy files show format and bitrate when known, such as `MP3 320k`.

This describes the source file, not the final wire format sent to the device.

## Decoder

The Decoder card shows the active playback path:

- **Web Audio API** for Standard playback;
- **FFmpeg PCM** for compatible native bit-perfect playback.

Seeing FFmpeg PCM does not by itself prove exclusive output succeeded. Confirm the **Bit-perfect active** status under Audio Output or the corresponding output indicator.

## Resampler

The Resampler card appears in Standard mode when the track sample rate and active output context differ, for example `96.0 → 48.0 kHz`.

Resampling is normal in a shared audio system and is not automatically audible degradation. If native-rate delivery is important for a particular setup, align the device's shared rate or use a verified compatible bit-perfect path.

## Routing

Routing appears when a manual multichannel map is active. Its channel counts show the source-to-output transformation, such as `6ch → 8ch`.

Automatic stereo downmix does not always need a separate Routing card. Use the Channel Routing panel's Input, Render, and Output cards for the full channel picture.

## Upmix

Upmix appears when a stereo source is actively using Ambient Upmix on a device or virtual layout with more than two channels.

If you expected strict stereo, turn Ambient Upmix off. If you enabled it but the card is absent, confirm that the source is actually stereo, multichannel output is available, and Standard playback is active.

## Spatial

Spatial appears when Binaural mode is selected and the Astra Spatial Engine is ready. It means the virtual-speaker room is being rendered to stereo headphones.

If Binaural is selected but this card is absent, check the renderer status under Channel Routing. Astra may have fallen back to Direct because the renderer cannot run at the active sample rate.

## Normalization or ReplayGain

This card shows the gain Astra applies for loudness matching.

- **ReplayGain** means a selected ReplayGain tag supplied the value.
- **Normalization** means Astra used its loudness analysis and target.
- A positive value raises level; a negative value lowers it.
- A `~` prefix means the displayed value is approximate while analysis is incomplete.

If the card is absent, normalization is off, the current playback path bypasses it, or there is no active track result yet.

## EQ

EQ appears while the equalizer is enabled and reports the number of active bands. The card confirms that the EQ stage is in the path; it does not summarize the curve or preamp.

Open the [Equalizer](Equalizer) to inspect the actual response.

## Delay Comp.

Delay Compensation appears when the selected output profile applies a positive effective delay. The value is the delay currently added to playback.

If you expected a calibrated delay but do not see it, confirm Compensation is enabled, the intended device profile is active, and Standard playback is selected. See [Output Delay and Calibration](Output-Delay-and-Calibration).

## Output

Output shows the selected device and active sample rate. In bit-perfect playback, it uses the verified native wire format when available; in Standard playback, it shows the shared audio context rate.

Compare Source and Output to see whether the sample rate changed, but use the Resampler and Native Status information to interpret why.

## Example paths

An ordinary normalized headphone session might show:

```text
Source → Decoder → Normalization → EQ → Output
```

A spatial Eclipsa session may show:

```text
Source → Decoder → Spatial → Output
```

A verified exclusive local file normally has a deliberately short path:

```text
Source → Decoder → Output
```

The missing DSP cards in that last example are expected: bit-perfect mode bypasses them.

## Troubleshooting with the shelf

### The sound is louder or quieter than expected

Check for Normalization/ReplayGain and EQ. Then inspect the transport's normalization readout and EQ preamp.

### Surround or headphone spatial playback sounds wrong

Look for Upmix, Routing, and Spatial. Then open Channel Routing to verify the input layout, render mode, speaker positions, and output count.

### A video is out of sync

Check the Delay Comp. value and confirm the active device profile.

### A file is not bit-perfect

Do not infer from the short shelf alone. Open **Settings > Audio Output**, check that exclusive access and the native stream are active, compare the wire format with the source, and read any format-failure dialog.
