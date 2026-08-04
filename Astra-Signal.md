# Astra Signal

Astra Signal turns a track into a provider-neutral link or scannable image. The Signal carries the artist, title, and duration needed to identify the recording without embedding an Apple Music, Spotify, or other catalog ID.

The recipient does not need an Astra account. Signals open at [astramusic.dev/signal](https://astramusic.dev/signal/), where the browser decodes them and offers service searches.

## Create a Signal

You can open **Create Astra Signal…** from a track's context menu. For the current track, open the Now Playing information panel and select the Signal icon in its header.

Review the preview, then choose:

- **Copy Link** to copy a web URL containing the Signal data;
- **Copy Image** to put the scannable card on the clipboard;
- **Save PNG** to save the card as an image file.

Keep the complete light card visible when somebody needs to scan it. Cropping the edges, covering cells, applying filters, or heavily recompressing a screenshot can make the data harder to recover.

## What a Signal contains

A Signal contains only:

- track title;
- artist;
- rounded duration.

It does not include the audio, cover art, local file path, library ID, playlists, ratings, or listening history. It is a description of a recording, not a playable copy and not proof that one catalog result is the exact master you heard.

Long title or artist text may be shortened to fit the Signal format. Astra warns when this happens and shows the encoded version below the preview.

## Open or scan a Signal

At the Signal page, a recipient can:

- follow a shared Signal link;
- paste a raw Signal link;
- choose a saved PNG, screenshot, or camera photo;
- use service-search links based on the decoded metadata;
- optionally ask for an exact Apple catalog lookup that also checks duration.

Image and link decoding happens in the browser. Choosing a music-service search or the optional catalog lookup then contacts that external service.

If several catalog editions share the same artist, title, and similar duration, the recipient still needs to choose the recording they recognize.

## Troubleshooting

- **The card will not scan:** use the original PNG when possible, keep the whole light card visible, and avoid blur, glare, perspective distortion, or dark filters.
- **Metadata was shortened:** this is expected when the original artist/title does not fit the available Signal tier. Use the copied link when exact long text matters more than the image.
- **A service opens the wrong recording:** Signals are provider-neutral metadata. Choose a more specific result, or verify the edition manually.
- **Copy Image fails:** use **Save PNG**, then attach the saved image.
- **The web page cannot decode a screenshot:** upload the original image instead of a messaging-app preview or recaptured thumbnail.
