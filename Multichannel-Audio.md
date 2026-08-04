# Spatial and Multichannel Audio

Under **Settings > Audio Output > Channel Routing**, Astra can send channels directly to speakers or render them binaurally for headphones. The page is organized as **Input → Render → Output**, so you can see what the playing track contains and what the selected device will receive.

These controls require the Standard playback path. Bit-perfect mode bypasses them.

## Direct or Binaural

| Render mode | Use it for | Result |
| --- | --- | --- |
| **Direct** | Stereo speakers, multichannel interfaces, receivers, and manual hardware routing | Sends a stereo mix or mapped channels to physical outputs. |
| **Binaural** | Headphones | Places virtual speakers around the listener and renders the result to two-channel stereo. |

Binaural output is still stereo at the physical headphone jack. The spatial impression comes from HRTF processing, not from needing multichannel headphones. Astra's **HRTF** status chip refers to its MIT KEMAR reference model; it is a general-purpose headphone render, so the apparent direction and room size can vary from person to person.

## Understanding the Input card

Play a track to see its channel count and named layout. Common channel labels include:

- `FL` and `FR`: front left and right;
- `FC`: front center;
- `LFE`: low-frequency effects;
- `SL` and `SR`: side surrounds;
- `BL` and `BR`: back surrounds;
- `TFL`, `TFR`, `TBL`, `TBR`: top/height channels.

Astra identifies standard stereo, quad, 5.1, 7.1, and 7.1.4 arrangements when the channel count is unambiguous. A file with an unusual or ambiguous channel count may use generic channel names; verify those before manual routing.

## Direct mode

### Stereo Safe

**Stereo Safe** is the compatible default. Astra mixes the source to at most two device channels, which is appropriate for normal speakers and headphones.

If a multichannel source is playing, the Output card shows that a downmix is active.

### Multichannel On

Enable **Multichannel On** when the chosen device exposes the physical outputs you intend to use. Astra then targets those device channels instead of forcing a stereo mix.

This switch cannot create outputs that the operating system or device driver does not expose. If Astra sees only two device channels, check the interface, receiver, HDMI route, and operating-system speaker configuration.

### LFE Fold

**LFE Fold On** includes the LFE channel when Astra must downmix. Turn it off if your source's LFE contribution makes the stereo result too heavy or if bass management elsewhere already handles it.

LFE is an effects channel, not a complete copy of all bass in the mix. Folding it into stereo is a preference, not a requirement for retaining every low frequency.

### Ambient Upmix

For a stereo source and an output with more than two channels, **Ambient Upmix** keeps the main stereo image in front and derives lower-level ambience for surrounding channels.

Use it when you want stereo music to occupy a larger speaker layout. Leave it off for strict two-channel reproduction. The **Upmix Active** chip appears only when the current source and output can actually use it.

### Manual channel routing

With Multichannel On and a track playing, select a speaker on the stage and choose which source channel should feed that physical output. You can also mute an output.

Use manual routing to correct a driver whose channel order does not match your speakers, to adapt an unusual interface, or to test one output at a time. **Reset Routing** returns to Astra's automatic map.

Manual routing is saved while Stereo Safe is selected but is not active until multichannel output returns. Ambient Upmix owns the generated routes while it is active.

## Binaural mode and the Virtual Speaker Room

Choose **Binaural** for a headphone render. Astra maps source channels to virtual speakers and processes them using an HRTF so direction is conveyed over two ears.

Select a starting layout:

- Stereo
- Quad
- 5.1
- Wide 5.1
- 5.1.2
- 7.1
- 7.1.4

Choose a layout that matches the material or the room you want to simulate. More speakers do not automatically mean a better stereo track; for two-channel music, start with Stereo or enable Ambient Upmix intentionally.

### Move virtual speakers

Drag a speaker around the listener to change its azimuth. Hold `Shift` while dragging for five-degree steps. Select it to adjust elevation with the detail control.

Editing a preset creates a **Custom** layout so the original preset remains reusable.

The LFE virtual speaker is non-positional and is mixed equally into both ears. Moving it would not create a meaningful direction, so it has no azimuth or elevation control.

### If the binaural renderer is unavailable

The status chip shows whether the HRTF renderer is ready and at what sample rate. If it cannot run at the active rate, Astra reports the reason and falls back to Direct rendering rather than pretending the spatial stage is active.

Try Standard playback, a conventional device sample rate, or a different output device. An unofficial package may also be missing the required native resources.

## Atmos JOC

Astra marks detected Dolby Atmos JOC sources in the library and Input card. The badge identifies the source format; it does not promise passthrough to an Atmos receiver or full object-metadata rendering.

Astra works with the decoded channel result available to it. In Direct mode, route that result like other multichannel audio. In Binaural mode, Astra spatializes the available channels as virtual speakers.

If you specifically need certified Atmos object rendering or AVR bitstream passthrough, use a playback chain designed for that purpose.

## Eclipsa Audio and IAMF

Astra supports IAMF/Eclipsa sources, including `.iamf` files and compatible IAMF audio in `.mp4`. The library and Input card show an **Eclipsa** badge.

Astra decodes Eclipsa to a 7.1.4 channel target. You can then:

- render it binaurally over headphones using a 7.1.4 virtual room;
- send or fold its channels through Direct mode according to the device's available outputs.

IAMF playback uses the Standard path even when Bit-Perfect is selected because it must be decoded and rendered.

## Practical setup examples

### Ordinary headphones

1. Select Standard playback and the headphone device.
2. Choose Binaural.
3. Start with the source-matching layout, or Stereo for stereo music.
4. Leave Ambient Upmix off until you specifically want a larger virtual room.

### 5.1 receiver or interface

1. Configure the device as 5.1 in its driver or operating-system settings.
2. Select it in Astra and confirm the Output card reports six channels.
3. Choose Direct and enable Multichannel On.
4. Play a known channel-identification track.
5. Remap only if the labeled outputs reach the wrong speakers.

### Stereo speakers with surround files

Choose Direct and Stereo Safe. Decide whether you want LFE Fold based on the recording and your downstream bass management.

## Troubleshooting

### Only stereo outputs appear

The device currently exposes two channels. Check the physical connection, HDMI/USB driver, interface control panel, and operating-system speaker layout before changing Astra's map.

### Speakers are swapped

Select each physical speaker in Direct mode and assign the correct source channel. Save a known channel-test file for verification, then avoid remapping based only on a music mix whose placement is uncertain.

### Surrounds play on a stereo song

Ambient Upmix is enabled. Turn it off for strict stereo.

### Spatial audio sounds inside-out or exaggerated

Reset to a standard virtual layout, verify the source channel order, and move one speaker at a time. HRTF perception varies between listeners; a simpler or narrower room may sound more natural.

See [Audio Pipeline Shelf](Audio-Pipeline-Shelf) to confirm which render stages are active.
