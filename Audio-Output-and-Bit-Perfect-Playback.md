# Audio Output and Bit-Perfect Playback

Astra has two playback paths. **Standard** is the normal choice: it works with shared system audio and enables Astra's processing features. **Bit-Perfect (Exclusive)** sends compatible local tracks directly to the selected device and deliberately bypasses that processing.

Open **Settings > Audio Output** to choose the path and output device.

## Standard playback

Use Standard for everyday listening, headphones, Bluetooth, Parallax, remote libraries, and any setup that uses Astra's sound controls.

Standard playback supports:

- app volume and mute;
- loudness normalization and ReplayGain;
- equalizer;
- stereo and multichannel routing;
- ambient upmix and binaural spatial rendering;
- output delay compensation;
- Parallax playback.

The device is shared with the operating system, so other applications can normally use it at the same time. If the track and device are running at different sample rates, the operating system or playback path may resample the audio.

## Bit-Perfect (Exclusive)

Bit-perfect mode is experimental. It requests exclusive or direct access to the output device and sends the track without Astra's normal DSP chain. Astra uses WASAPI Exclusive on Windows, CoreAudio HAL on macOS, and direct ALSA hardware output on Linux.

Choose it when all of these matter:

- the source is a compatible local file;
- you want the device to receive the track's native rate and sample format;
- the device supports that exact format;
- you are willing to give up Astra's processing controls and shared-device behavior.

It is not inherently the best mode for every listener. Standard playback is more flexible, and a well-configured shared path can already be transparent for ordinary listening.

### What exclusive mode disables

While bit-perfect mode is selected, Astra bypasses:

- app volume and mute processing;
- normalization and ReplayGain;
- equalizer;
- channel routing and downmix controls;
- binaural spatial rendering and ambient upmix;
- delay compensation;
- Parallax playback.

System volume controls may also stop affecting the selected device, and other applications may lose audio while Astra owns it. Adjust listening level using downstream hardware when required.

### Format changes and device support

Exclusive playback succeeds only when the selected device accepts the track's sample rate, bit depth/sample format, and channel arrangement. The **Device accepts in exclusive mode** note lists the formats Astra could verify for the selected stereo output.

Some interfaces expose only the rate chosen in their own control panel. Change that device setting if necessary, then let Astra probe it again.

Astra does not silently resample, re-quantize, or fall back to Standard after an exclusive-format failure. The error explains the rejected format and offers diagnostics; switch to Standard yourself if you want the track to play through the shared path.

Remote streams and Eclipsa/IAMF playback use the Standard path even if exclusive mode is selected, because they require a different playback route.

## Reading Native Status

Native Status separates a request from a verified result:

| Status | Meaning |
| --- | --- |
| **Exclusive requested** | Bit-perfect is the selected playback path. |
| **Exclusive reserved** | Astra acquired exclusive/direct control of the device. |
| **Stream initialized** | A native stream opened successfully. |
| **Bit-perfect active** | The currently running stream was verified on the direct path. |
| **Wire format** | The sample rate and sample format sent to the device. |

Selecting the mode alone is not proof that a particular track is playing bit-perfect. Check **Bit-perfect active** while that track is running.

Use **Copy Native Audio Report** when reporting an output problem. It includes the backend, device, requested format, and stream status needed to distinguish a device limitation from a playback failure.

## Choose an output device

Open the output selector under Audio Output and choose a named device or the system default.

Named devices are more predictable when you maintain separate EQ or delay profiles. The system-default entry follows the operating system's current route; Astra attempts to associate its settings with the resolved physical device when possible.

Linux bit-perfect playback requires a direct ALSA hardware device rather than the shared default route.

## Normalization

Normalization reduces distracting loudness jumps between tracks. Enable it under **Settings > Library > Normalization** and choose a target from `-30` to `0` LUFS. The default is `-14` LUFS.

A less-negative target is louder; a more-negative target is quieter and leaves more headroom. Raising the target cannot restore dynamics already removed from a recording, and aggressive positive gain is limited to avoid clipping.

The first time Astra encounters a track without usable ReplayGain data, it may analyze and cache its loudness. The pipeline shelf marks an approximate gain with `~` while the final value is not yet available.

### ReplayGain preference

ReplayGain lets Astra use gain values already stored in track metadata:

| Setting | Behavior |
| --- | --- |
| **Disabled** | Do not scan for ReplayGain values; use Astra's loudness analysis when normalization is enabled. |
| **Auto** | Prefer track gain, then album gain if track gain is absent. |
| **Track** | Use track gain when present. This evens out tracks independently and is useful for shuffled listening. |
| **Album** | Use album gain when present. This better preserves intentional level differences within one album. |

When the selected ReplayGain value is missing, enabled normalization can still use Astra's own loudness analysis. If normalization itself is disabled, configured ReplayGain gain is bypassed.

## Common problems

### Another app becomes silent

That is expected when Astra reserves a device exclusively. Stop playback, switch to Standard, or choose a different device for the other application.

### Exclusive playback cannot start

- Close other software using the device.
- Check that the device remains connected.
- Compare the track format with the device's accepted formats.
- Set the interface's rate in its hardware control panel if it exposes only one.
- On Linux, select a direct ALSA hardware device.
- Copy the native report before changing settings if you plan to file an issue.

### EQ, volume, routing, or Parallax is disabled

Switch the playback path to Standard. Those controls are intentionally unavailable in bit-perfect mode.

### A high-resolution track shows resampling in Standard

The track and active shared output rate differ. If avoiding resampling matters for this session, align the device's shared rate with the track or use compatible exclusive playback. Do not assume that changing rates always produces an audible improvement.

See [Audio Pipeline Shelf](Audio-Pipeline-Shelf) to inspect the active path and [Spatial and Multichannel Audio](Multichannel-Audio) for channel behavior.
