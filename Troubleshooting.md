# Troubleshooting

Common issues and how to fix them.

## Playback Problems

### No Audio / Won't Play

**Problem:** You press play but no sound comes out.

**Try this:**

1. **Check volume**
   - Astra's volume slider
   - System volume
   - Output device volume (if you have an audio interface)

2. **Check output device**
   - Settings > Audio Output
   - Make sure the right device is selected
   - Try switching to a different output

3. **Restart Astra**
   - Close completely and reopen
   - This will reset the audio engine

4. **Check the file**
   - Try playing a different track
   - If the file won't play after Astra attempts conversion, it might be corrupted

**Note:** Astra automatically converts formats it can't decode directly. If a file still won't play after conversion attempts, the file itself is likely damaged. Astra will try very hard to play your files if it's not natively supported. Please report formats that don't work.

### Audio Stuttering / Crackling

**Problem:** Audio plays but skips, crackles, or cuts out.

**Try this:**

1. **Close other programs**
   - Free up CPU and RAM
   - Especially close other audio apps

2. **Check if files are on a network drive**
   - Network/remote files can stutter
   - Copy to local drive if possible

3. **Disable heavy features**
   - Turn off visualizer if running
   - Turn off spectrum analyzer
   - Turn off EQ if you don't need it

### Gapless Playback Has Gaps

**Problem:** Silence or clicks between tracks that should flow seamlessly.

**Try this:**

1. **Check the files**
   - Some MP3s have encoding padding that creates gaps
   - FLAC and WAV are naturally gapless
   - Try re-encoding MP3s with LAME encoder if needed
   - The song may just have silence at the end of it

---

## Library & Files

### Files Not Showing Up

**Problem:** Added a folder but files don't appear in library.

**Try this:**

1. **Wait for scan to finish**
   - Large folders take time
   - Check for a scanning indicator in the UI

2. **Check file permissions**
   - Make sure Astra can read the folder
   - Try opening the folder in your file manager
   - Astra will warn you if it doesn't have proper permissions for a directory, or if a directory is missing

3. **Rescan the library**
   - Settings > Library > Rescan
   - Forces a fresh scan

4. **Try removing and re-adding the folder**
   - Settings > Library > Remove folder
   - Then add it again

### Wrong or Missing Metadata

**Problem:** Song titles show as filenames, artist/album info is missing or wrong.

**Try this:**

1. **Check the file's tags**
   - Use a tag editor (like Mp3tag or MusicBrainz Picard)
   - Some files just don't have tags embedded

2. **Re-tag the files**
   - Add proper ID3 tags (for MP3) or Vorbis comments (for FLAC)
   - Save as UTF-8 to avoid encoding issues

3. **Rescan after fixing tags**
   - Settings > Library > Rescan
   - Astra will re-read the metadata

### No Album Art

**Problem:** Album art doesn't show.

**Try this:**

1. **Embed art in the files**
   - Use a tag editor to add album art
   - JPEG or PNG, 500x500 to 1000x1000 pixels works best

2. **Don't make images too big**
   - Very large images (over 5 MB) may fail
   - Resize to reasonable dimensions

3. **Rescan**
   - Settings > Library > Rescan
   - Astra will re-extract artwork

---

## Performance Issues

### Slow or Laggy UI

**Problem:** Interface is sluggish, clicks are delayed, scrolling is choppy.

**Try this:**

1. **Turn off heavy features**
   - Disable visualizer
   - Disable spectrum analyzer
   - These use a lot of CPU/GPU

2. **Restart Astra**
   - Long-running sessions can accumulate issues
   - Fresh start often helps

3. **Close other apps**
   - Free up system resources
   - Check Task Manager / Activity Monitor for hogs

4. **Large library?**
   - 100k+ tracks can slow things down. Theoretically, this shouldn't be an issue, but I don't have that many songs, so it is untested.
   - Use search/filters instead of scrolling through everything

### High CPU Usage

**Problem:** CPU usage is very high, fans spin up.

**Try this:**

1. **Turn off visualizer**
   - It's GPU/CPU intensive
   - Settings > Visualizer > Disable

2. **Turn off spectrum analyzer**
   - Also uses significant resources

3. **Wait for library scan to finish**
   - Scanning uses CPU
   - It'll calm down when done

4. **Check DSP settings**
   - Heavy EQ or resampling uses CPU
   - Disable if not needed

---

## Visual Problems

### Waveform Not Showing

**Problem:** Track waveform is blank or stuck loading.

**Try this:**

1. **Wait a bit**
   - Long files take time to analyze

2. **Try a different file**
   - See if it's file-specific or all files

3. **Restart Astra**
   - Clears any stuck processing

### Visualizer Issues

**Problem:** Visualizer is frozen, glitching, or blank.

**Try this:**

1. **Toggle it off and on**
   - Settings > Visualizer > Disable
   - Wait a few seconds, then re-enable

2. **Try a different preset**
   - Some may be more GPU-intensive
   - Settings > Visualizer > Preset

3. **Update graphics drivers**
   - Old drivers may cause rendering issues

4. **Restart Astra**
   - Fresh start often fixes GPU state issues

If this still doesn't work, there is a possibility that your install is corrupt, please reinstall Astra if this is the case. Your data will not be lost.

---

## Settings & Configuration

### Settings Not Saving

**Problem:** Changed a setting but it reverts after restarting.

**Try this:**

1. **Close Astra properly**
   - Use File > Quit (not just close button)
   - Ensures settings are saved to disk

2. **Check only one instance is running**
   - Multiple instances can conflict
   - Check Task Manager / Activity Monitor

3. **Check file permissions**
   - Astra needs write access to its config folder
   - Location varies by OS (usually in user app data)

### Keyboard Shortcuts Not Working

**Problem:** Hotkeys don't do anything.

**Try this:**

1. **Make sure focus is on Astra**
   - Click the main window (not a text input)
   - Some shortcuts only work with main window focus

2. **Check for OS conflicts**
   - Your OS may be intercepting the shortcut
   - Try a different key combination

3. **Restart Astra**
   - Resets keyboard handling

---

## General Troubleshooting

### First Steps for Any Issue

1. **Restart Astra** - Usually fixes most issues
2. **Update to latest version** - Check Settings > Update or download from official site
3. **Try with default settings** - Disable custom themes, plugins, etc.
There are reset buttons at the bottom of settings, this may be helpful for troubleshooting.

### If That Doesn't Work

**Check the developer console:**
- Windows/Linux: Ctrl+Shift+I
- Mac: Cmd+Option+I
- Look for red error messages
- Note any errors when reporting bugs

**Try a clean restart:**
- Quit Astra completely
- Check Task Manager / Activity Monitor to confirm it's closed
- Start it again

### Still Stuck?

Check the community first and see if someone has the same issue

**Report a bug with:**
- Astra version (Shown at the top of Astra, and in Settings > Update)
- Operating system and version
- What you were doing when the issue happened
- Steps to reproduce the problem
- Any error messages from the console
- Screenshots if it's a visual issue

The more details you provide, the easier it is to fix!

---

## OS-Specific Notes

**Windows:**
- Make sure Windows Audio service is running
- Disable audio enhancements (Sound settings > Properties > Enhancements tab)
- Update audio drivers from manufacturer (not Windows Update)

**Mac:**
- Grant file access permissions if asked
- Check System Preferences > Security & Privacy
- If audio is broken, try: `sudo killall coreaudiod` in Terminal

**Linux:**
- Check audio backend (PulseAudio, PipeWire, JACK)
- Make sure you're in the `audio` group: `groups $USER`
- Restart audio: `pulseaudio -k && pulseaudio --start`