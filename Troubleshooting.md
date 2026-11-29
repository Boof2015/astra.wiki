# Troubleshooting

Start with the status Astra is already showing. A disabled control, source-card error, scan report, native output status, or Parallax node state is usually more useful than a generic restart.

For any problem:

1. Note the action that failed and the exact message Astra displayed.
2. Try the same action with one simple, known-good local track.
3. Check **Settings > Info** for your Astra version and **Check Now** for an update.
4. Quit Astra completely and open it again if a device or service appears stuck.
5. Use a targeted reset only after recording your current settings. Danger Zone explains what each reset preserves.

## A local track is missing

1. Open **Settings > Library > Manage Folders** and confirm its parent folder is mapped, visible, and not excluded.
2. Run **Scan for Changes**. Wait for the scan overlay to finish and read **Scan Errors**.
3. Confirm the file still exists and that your user account can read it. Reconnect removable or network storage.
4. Run **Force Rescan All** after changing tags or artwork when a normal change scan does not pick it up.
5. For a suspicious file, enable and run a Quick [Library Integrity Check](Library-Integrity-Scanner).

Astra removes only index entries when you unmap a folder; it does not delete the music on disk. See [Managing Your Music Library](Managing-your-music-library).

## Metadata or artwork is wrong

- Open the metadata editor to see whether Astra is using a virtual database override or the file's tags.
- Save a virtual correction for Astra-only organization, or write file tags when the change should travel with the audio file.
- Check for embedded art and recognized folder images, then rescan.
- Use **Force Rescan All** when the file timestamp did not change or cached derived metadata needs rebuilding.

If a Discord cover is wrong while Astra's own artwork is correct, reset the separate Discord internet-lookup cache under **Settings > Danger Zone**. See [Discord Rich Presence](Discord-Rich-Presence#cover-art).

## Playback starts but there is no sound

1. Check Astra's volume and mute state, the operating-system volume, and any interface or receiver volume.
2. Open **Settings > Audio Output** and select the intended device.
3. Switch to **Standard** playback for the broadest compatibility.
4. Try another local stereo file to separate a file problem from an output problem.
5. If this computer is a Parallax receiver, playback is controlled by its host; check the Parallax connection and enabled-node state.

For exclusive output failures, use the format dialog and **Copy Native Audio Report** rather than assuming silence is bit-perfect playback. See [Audio Output and Bit-Perfect Playback](Audio-Output-and-Bit-Perfect-Playback).

## Other applications become very quiet while Astra is playing

If other applications become significantly quieter while Astra is playing audio, and their volume returns to normal after playback stops, Windows may be applying **communications audio ducking**.

This is a Windows setting and is not caused by Astra changing the volume of other applications.

To disable it:

1. Open **Settings**
2. Go to **System → Sound**
3. Scroll down and select **More sound settings**
4. Open the **Communications** tab
5. Under **When Windows detects communications activity**, select **Do nothing**
6. Click **Apply**

Windows can automatically reduce the volume of other applications when it believes communications audio is active.

## Playback volume is extremely low on Linux

On some Linux systems using PipeWire, Astra may play at an extremely low volume even when Astra and the system volume controls are set to 100%.

This can occur when PipeWire's internal playback stream volume is incorrectly reduced, independently of the volume reported by the system mixer.

To check and reset it:

1. Start playing a track in Astra.
2. Open a terminal and run:

   ```bash
   wpctl status
   ```

3. Under **Audio → Streams**, find Astra's playback stream (it may appear as `Chromium`) and note its ID.
4. Inspect the stream's volume properties:

   ```bash
   pw-cli enum-params <stream-id> Props
   ```

5. Check the `volume` value. Normally, `1.0` represents full volume. If it is significantly lower (such as `0.003906`), the stream may be incorrectly attenuated.
6. **Lower your output volume first**, then reset the stream volume:

   ```bash
   pw-cli set-param <stream-id> Props '{ volume: 1.0 }'
   ```

7. Restart Astra and check whether the volume remains normal.

This issue has also been [reported in other Chromium/Electron applications](https://github.com/brave/brave-browser/issues/60323). If the volume drops again after restarting Astra, the underlying audio-stack issue may still be present.

See [Astra issue #245](https://github.com/Boof2015/astra/issues/245).

## Exclusive or bit-perfect playback fails

Exclusive playback deliberately refuses an incompatible format instead of silently resampling or falling back.

- Confirm that **Exclusive reserved**, **Stream initialized**, and **Bit-perfect active** all say **Yes** during playback.
- Check the selected device's accepted formats against the current track.
- Close other applications that may already hold exclusive access.
- On Linux, select a direct ALSA hardware device rather than the shared default route.
- Switch to Standard for remote tracks, Eclipsa/IAMF, DSP, Bluetooth, Parallax, or when compatibility matters more than a native path.

## Playback stutters, crackles, or uses too much CPU

- Try a local file. A remote stream can expose network buffering that is unrelated to decoding or output.
- Pause the analyzer under **Settings > Analyzer**. If that helps, reduce the number of visible scopes, use smaller FFT sizes, disable multiband modes, or reduce scope widths.
- Stop a Deep integrity scan or large library/remote sync and retry after it finishes.
- Temporarily disable EQ, spatial rendering, and ambient upmix to isolate the expensive stage.
- Confirm the output device and channel layout; a driver repeatedly opening an unavailable format can look like a playback problem.

The [Audio Pipeline Shelf](Audio-Pipeline-Shelf) shows which processing stages are active, while [Visualizers](Visualizers#performance-and-troubleshooting) explains the practical analyzer tradeoffs.

## The queue behaves unexpectedly

- New playback contexts keep tracks you manually queued. Clear the queue if you want a completely fresh context.
- **Play Next** inserts at the front of Up Next; **Add to Queue** appends.
- Shuffle changes upcoming order, and manual reordering remains authoritative.
- Previous restarts the current track after three seconds; press it near the beginning to go to queue history.
- Offline remote entries remain visible but are skipped when Astra advances.

See [Queue and Playback Controls](Queue-and-Playback-Controls) for the complete model.

## A remote library will not connect or play

Read the error on its source card, then check the server URL, credentials, server availability, and TLS certificate. Use manual server-type selection if Astra cannot auto-detect Jellyfin versus Subsonic/Navidrome.

Metadata can remain indexed while the server is unreachable. Enable the source and sync again; this is why an item can appear in the library but still be unavailable for playback. See [Remote Libraries](Remote-Libraries#troubleshooting).

## A remote library says secure credential storage is unavailable

Astra shows "Secure credential storage is unavailable. Unlock your OS keychain and restart Astra, then retry." when it cannot reach the operating system's credential store. Jellyfin and Subsonic/Navidrome sources keep their passwords there, so Astra refuses to add or sync them rather than store the password unprotected.

1. Unlock your keychain or keyring, quit Astra completely, and open it again.
2. On Linux, confirm a Secret Service keyring such as GNOME Keyring (`gnome-keyring-daemon`) or KWallet is running and unlocked.
3. If the keyring is running and unlocked but the error remains, quit Astra and start it from a terminal with `--password-store=gnome-libsecret`. On KDE, use `--password-store=kwallet6` instead.

Step 3 is usually needed on window managers or sessions that do not identify as GNOME or KDE, such as Hyprland or Sway, and when Astra is started through a launcher such as rofi or UWSM. In those environments the keyring works, but Astra does not select it automatically.

If the flag fixes it, add it to the `Exec` line of Astra's `.desktop` file so app launchers use it too. Edit a copy in `~/.local/share/applications/` rather than the packaged file, which an update can overwrite.

## Phone Remote cannot reach Astra

- Put both devices on the same normal LAN; guest Wi-Fi and client isolation often block peers.
- Choose the LAN address that belongs to the phone's network.
- Refresh an expired two-minute pairing ticket.
- Change the Phone Remote port if Astra reports that it is unavailable.
- For the browser controller, compare the private-certificate fingerprint before accepting the browser warning.
- Open Astra Mobile when Library Sync says **Waiting for phone…**.

Do not try to reach the Local API's `127.0.0.1` endpoint from a phone. See [Phone Remote and Library Sync](Phone-Remote-and-Library-Sync).

## A Parallax node disappears

Check the quick causes first:

- host and receiver are no longer on the same reachable LAN;
- Astra or the receiving computer went to sleep;
- the receiver role, Parallax experiment, or Standard playback path was turned off;
- a firewall or VPN began blocking discovery or the configured port;
- the receiver's address changed and automatic discovery cannot see the new one;
- the host forgot the receiver, or the receiver cleared its pairing.

The host's saved node name and the receiver's network identity are separate. A rename does not fix reachability. See [Parallax](Parallax#a-paired-speaker-keeps-going-offline-or-disappearing).

## Lyrics are missing or mistimed

- Confirm online lookup is enabled if the file has no manual or embedded lyrics.
- Search results depend on usable title, artist, album, and duration metadata.
- Try an imported local `.lrc`/`.xlrc` file when no online match exists.
- Use a positive offset when lyrics appear too early and a negative offset when they appear too late.
- Reopen a lyrics popout if it was left on a disconnected display.

See [Lyrics](Lyrics#troubleshooting) for source and timing details.

## A shortcut or controller does not work

- Click outside text fields; Astra leaves ordinary typing to the active editor.
- Check both shortcut slots and resolve any conflict shown in **Settings > Keybinds**.
- Global shortcuts are keyboard-only and may be reserved by the operating system or another application.
- For a controller, enable the experiment, use a standard mapped gamepad, focus Astra, and press a button so it becomes the active controller.

See [Keyboard and Controller Controls](Keyboard-and-Controller-Controls#controller-troubleshooting).

## A visualizer is blank or frozen

1. Confirm a track is playing and **Settings > Analyzer > Visualizer** says **Running**.
2. Restore the scope from the stash if it was hidden, or use **Recall** if it was popped out.
3. Try the scope's reset/default controls or a new analyzer profile.
4. Reduce expensive settings and retry.
5. Restart Astra if a removed display or graphics-device change left a popout off-screen.

For what each of the seven scopes needs and displays, see [Visualizers](Visualizers).

## Settings appear wrong after a move or reset

Settings Transfer replaces only the categories selected during import. It does not move library folders, servers, secrets, output-device choices, or device assignments. Reconfigure those on the receiving computer.

Danger Zone is divided into safe preference resets and destructive library resets. Read the confirmation carefully.

| Safe reset | What it changes |
| --- | --- |
| **Reset Theme** | Restores the default theme and accent. |
| **Reset Audio Settings** | Clears the chosen output, routing, delay and calibration profiles, and saved volume. |
| **Reset Integrations** | Disables Discord, scrobbling, online lyrics lookup, and the Local API, then clears their preferences. |
| **Reset Discord Cover Art Cache** | Forgets saved artwork lookup successes and failures so Discord can look again. |
| **Reset EQ Presets** | Removes custom presets and restores the default EQ curve. |
| **Reset All Settings** | Resets theme, audio, integrations, EQ, and visualizer preferences while keeping library data and mapped folders. |

| Destructive reset | What it removes |
| --- | --- |
| **Reset Track Ratings** | Deletes every star rating. Favorites, playlists, and other library data remain. |
| **Clear Listening History** | Deletes detailed Stats sessions, listening time, rankings, and the Stats baseline. Play counts, recents, last-played values, and dynamic-playlist behavior remain. |
| **Reset Mapped Folders** | Removes folder mappings, indexed tracks, favorites, and recent-play data while preserving playlists. It does not delete the music files. |
| **Factory Reset** | Removes all settings and all library-side data, including playlists, then reloads Astra. |

Destructive resets require a typed confirmation, and folder or factory resets are unavailable during a library scan.

Export portable data first when recovery may matter. See [Settings Transfer](Settings-Transfer).

## Report a problem

Include:

- the Astra version and build shown under **Settings > Info**;
- operating system and output device, when relevant;
- whether the track was local, Jellyfin/Subsonic, IAMF/Eclipsa, or Parallax;
- exact steps to reproduce the behavior;
- the complete user-visible error and a screenshot when layout matters;
- a copied Native Audio Report for exclusive-output problems;
- a copied Integrity finding for file-check problems.

Do not include passwords, scrobbling tokens, pairing links, Local API keys, or private library paths unless you deliberately redact them.

Report issues at the [Astra GitHub repository](https://github.com/Boof2015/astra/issues) or ask in the [Astra Discord](https://discord.gg/hsKK8Kr9Nj).
