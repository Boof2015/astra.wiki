# Library Integrity Scanner

Library Integrity Check examines local files already indexed by Astra. It can report unreadable or suspicious files, perform deeper FLAC verification, and find duplicate groups. Scanning is read-only; duplicate cleanup changes files only after a separate review and confirmation.

Enable **Settings > Experimental > Integrity Check**, then select **Open Integrity Check**. The folder tree lets you scan the whole local library or one folder. A track's context menu can also run a track-specific check.

Remote server tracks are not local files and are outside this scanner's scope.

## Choose a mode

### Quick

Quick scans read file and metadata structures without decoding every audio sample. Use it for routine checks or a first pass across a large library. It can identify missing, empty, unreadable, unusually small, or malformed files and inconsistencies visible from their headers.

### Deep

Deep scans decode FLAC audio and compare the result with its FLAC metadata. They can find decode failures and sample-count mismatches, then add quality-signal hints such as a possible lossy source or upsample.

Deep scans are disk- and CPU-heavy, so Astra asks for confirmation. In the current version, a library-wide Deep pass is FLAC-only and reports non-FLAC tracks as skipped. Run Quick separately when you also want those files checked.

### Duplicates

Duplicates groups likely copies and labels the evidence:

- **Exact file match:** the files are byte-identical.
- **Possible duplicate:** their identity and audio metadata make them plausible copies, but you should compare them.
- **Mixed evidence:** a group contains more than one evidence type.

Each copy shows its path, format, duration, size, and available quality information. **Reveal** opens its location so you can inspect it outside Astra.

To clean a group, choose one copy to keep. Astra stages the others and shows the full plan under **Review cleanup**. Nothing moves until you confirm. Cleanup asks the operating system to move files to Trash or the Recycle Bin and never falls back to permanent deletion. Astra then redirects supported library references to the kept copy.

Stop an affected track before cleanup; Astra will not move a copy while that group includes the active track. Because possible duplicates are not proof, audition or compare their tags before deciding.

## Read a scan report

Normal findings are sorted by severity and then confidence:

- **Error:** the file or required structure could not be read or verified; investigate before trusting playback.
- **Warning:** something unusual or inconsistent needs attention but may still be playable.
- **Info:** a quality signal or format fact worth reviewing, not proof of a bad file.

Use **All**, **Errors**, **Warnings**, and **Info** to filter the report. **Reveal** locates the file; **Copy** copies the message, explanation, confidence, and path for notes or a bug report.

Common findings include:

| Finding | Practical meaning |
|---|---|
| Possible lossy source | The spectrum resembles MP3/AAC sourcing, but mastering or noise reduction can look similar. |
| Possible upsample | A high-rate file may have been converted from lower-rate audio. |
| Padded bit depth | Audio that behaves like 16-bit is stored in a 24-bit container. |
| FLAC checksum/sample-count warning | The header cannot provide normal verification, or its length disagrees with decoded audio. |
| FLAC decode failed | FFmpeg could not decode the complete stream. |
| Metadata/header unreadable | Astra could not read enough structure to inspect the file normally. |
| File unreadable, empty, or not a file | The indexed path is missing, inaccessible, empty, or no longer a normal file. |
| Implausibly small file | Its size is unexpectedly low for the reported duration. |

Quality hints deliberately include confidence. They are evidence for inspection, not a reason to delete a track automatically.

## During and after a scan

The panel shows the current file, progress, scanned and skipped counts, and whether a run completed or was canceled. You may cancel an active scan. **Clear** removes the visible report after the scan; it does not repair or delete anything.

If Deep reports that FFmpeg is unavailable, repair or reinstall the Astra installation before retrying. If a single file fails, reveal it, verify that it opens elsewhere, and replace or re-encode it from a trusted source if necessary.
