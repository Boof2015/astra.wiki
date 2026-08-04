# Settings Transfer

Settings Transfer creates a portable Astra JSON file and imports selected categories into another installation. Open **Settings > Info > Settings Transfer > Open Settings Transfer Wizard**.

It is useful for moving preferences or merging listening data. It is not a complete backup: music files, remote-server accounts, secrets, and machine-specific audio choices are intentionally excluded.

## Export settings

1. Choose **Export from this Astra**.
2. Select the categories to include.
3. Select **Export** and save the `.json` file somewhere you control.

Most portable categories are selected by default. **Detailed Listening History** is opt-in because it can be much larger than ordinary preferences.

Available categories include:

| Category | Examples |
|---|---|
| Appearance | Theme and accent behavior |
| Interface | UI scale, analyzer layout, navigation, and transport preferences |
| Library View | Artist, album, and track-list display preferences |
| Analyzer Profiles | Scope order, widths, visibility, profiles, and scope options |
| EQ Presets | Custom presets, without output-device assignments |
| Playback Audio | Volume, normalization, normalization target, and ReplayGain mode |
| Keybinds | Local keyboard and mouse overrides |
| Non-secret Integrations | Discord display, lyrics lookup/display, and update preferences |
| Experiments | Portable experimental toggles |
| Listening Counts & Ratings | Play counts, last played dates, ratings, and favorites |
| Detailed Listening History | Individual sessions used by the Stats view |

The wizard shows counts and estimated sizes for listening categories. Exports have a 250 MB limit; if history makes the file too large, export it separately or leave it out. The completion message tells you if only the most recent portion of a very large history was included.

## Import settings

1. Choose **Import to this Astra** and select a JSON file created by Astra's transfer wizard.
2. Review the categories actually present in the file.
3. Untick anything you do not want to change.
4. Select **Import and Reload**.

Selected preference categories replace their corresponding settings on this installation. Unselected categories remain untouched.

When listening data is included, Astra shows how many track identities matched before asking you to reload. Listening information is merged rather than blindly replacing the local database:

- counts from different machines are combined;
- importing the same transfer twice does not double-count it;
- a newer local rating is kept over an older imported rating;
- detailed sessions are inserted or merged;
- tracks that do not exist in the current library remain unmatched.

Matching uses portable track identity information, not a promise that both computers have the same file paths. Scan the receiving library before importing listening data for the best match rate.

## What is not included

Settings Transfer deliberately excludes:

- local or remote music files;
- library folder locations;
- remote Subsonic, Navidrome, and Jellyfin server configurations;
- scrobbling profiles;
- passwords, tokens, Local API keys, and paired-device credentials;
- selected output devices and other machine-specific assignments;
- per-device EQ assignments, although the custom EQ presets themselves can transfer.

Reconfigure those items on the receiving computer. Never assume a settings export contains your music or can restore a deleted library.

## Imported listening data from other services

The adjacent **Imported Listening Data** card is a different workflow. It accepts the open `astra-listening-import` format produced by compatible third-party tools. Those imports are tagged by source, so a source can later be removed without deleting Astra-recorded listening, ratings, or favorites.

See [Ratings and Listening Stats](Ratings-and-Listening-Stats) for play qualification, history, and external listening imports.

## Safety and troubleshooting

- Keep an untouched copy of the export until the receiving installation has reloaded and looks correct.
- Do not hand-edit the JSON unless you are prepared for Astra to reject an invalid schema.
- If a category is unavailable during import, it was not present in that file.
- If few listening tracks match, scan the destination music first and check that title, artist, album, and duration metadata agree.
- An export contains personal preferences and may contain detailed listening history. Share it only when you are comfortable sharing that data.
