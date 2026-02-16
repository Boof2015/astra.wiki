# Multichannel Audio

Astra supports playback of multichannel audio including 5.1, 7.1, and files containing Dolby Atmos metadata. By default, multichannel files play in stereo for compatibility. You need to enable multichannel mode to use your full speaker setup.

## Enabling Multichannel

Settings > Audio > Channel Routing > Multichannel On

**Important**: Multichannel support is experimental. Start in "Stereo Safe" mode and only enable multichannel if you have a compatible audio interface or receiver.

## What Happens in Each Mode

**Stereo Safe (default)** - All audio is downmixed to stereo (2 channels). Use this if you're on headphones or standard stereo speakers.

**Multichannel On** - Astra outputs to all available hardware channels on your audio device. Required for surround sound playback.

## Supported Channel Layouts

- 2.0 - Stereo
- 4.0 - Quad (Front L/R, Rear L/R)
- 5.1 - Surround (Front L/R, Center, LFE/Sub, Side L/R)
- 7.1 - Surround (Front L/R, Center, LFE/Sub, Side L/R, Back L/R)
- Up to 32 channels (hardware dependent)

The Channel Routing panel shows how many channels your current track has and how many your output device supports.

## Atmos Compatibility Mode

Astra detects files with Dolby Atmos (JOC) metadata and marks them in the library. When you play these files, Astra outputs the decoded PCM channels without spatial processing. This typically results in a 5.1 multichannel audio output.

**This is not true Atmos rendering** - there's no object-based spatial audio or height channel virtualization. Astra simply plays back the channel bed that your decoder provides. For proper Atmos playback, use a compatible AVR or processor.

Unfortunately I do not have the Atmos SDK, so I'm doing as much as I can to make it work.

## Channel Remapping

With multichannel enabled, you can manually remap which decoded channel goes to which speaker. Useful for:
- Fixing incorrect channel layouts
- Testing individual channels
- Custom speaker configurations

Each output channel has a dropdown where you can select which file channel to route, or mute it entirely.

Click "Reset Routing" to restore default 1:1 mapping (Channel 1 → Speaker 1, Channel 2 → Speaker 2, etc.).

## Downmixing

If your file has more channels than your output device, Astra automatically downmixes. For example, a 7.1 file on a stereo device gets mixed down to 2 channels.

The routing panel shows a "Downmix" indicator when this happens.

## File Support

Multichannel metadata is read during library scanning. Supported formats include:
- FLAC (up to 8 channels)
- M4A/AAC (Dolby Digital Plus, Atmos JOC)
- Other lossless formats with embedded channel layouts

Atmos-capable files are marked with an indicator in the track list.