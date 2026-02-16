# Visualizers

Astra includes three real-time audio visualizers: **Spectrum Analyzer**, **Oscilloscope**, and **Vectorscope**. These are displayed in the **Analyzer Deck** at the top of the application.

They look cool. That's the main reason they're here.

## The Three Visualizers

### Spectrum Analyzer
Displays **frequency content** of your audio in real-time. Bass frequencies on the left, treble on the right (20 Hz - 20 kHz on a log scale).

Watch it pulse and bounce with your music. Bass drums and sub-bass light up the left side, cymbals and hi-hats spike on the right. The gradient fill makes it easy to see which frequencies dominate your mix.

**Also useful for:**
- Guiding EQ adjustments (see which frequencies need boosting or cutting)
- Comparing audio sources or formats
- Identifying resonances or problem frequencies

### Oscilloscope
Displays the **audio waveform** over time.

**Pitch Lock Mode**:
- **Enabled** (default) - Locks the display to the fundamental pitch of the audio, creating a stable waveform.
- **Disabled** (Free-Run) - Scrolls continuously without pitch locking.

The mode is shown in the top-right corner: **PITCH-LOCK** or **FREE-RUN**.

**Also useful for:**
- Spotting clipping or distortion
- Monitoring dynamics and transients
- Checking overall loudness

### Vectorscope
Displays **stereo correlation and phase**. Shows the relationship between left and right channels as geometric patterns.

Mono tracks form a straight diagonal line. Stereo tracks create a blob. Wide stereo or spatial effects produce wild circular patterns.

**What you're seeing:**
- **Straight diagonal line** - Mono signal
- **Thick diagonal blob** - Typical stereo mix
- **Horizontal/vertical spread** - Wide stereo or spatial effects
- **Circular patterns** - Extreme stereo width, reverb, or phase effects

**Also useful for:**
- Identifying phase issues
- Verifying stereo width

## Settings

Settings > Analyzer

### FFT Size
Controls the frequency resolution for the **Spectrum Analyzer**.

Options: **1024**, **2048**, **4096** (default), **8192**, **16384**

**Higher FFT = more detail**:
- Better frequency resolution (can distinguish closer frequencies)
- Shows finer harmonic detail
- Slightly slower updates

**Lower FFT = faster response**:
- Smoother, more fluid motion
- Faster updates
- Lower CPU usage

**Recommendation**: **4096** is the sweet spot for balanced detail and performance. Use **8192** or **16384** if you want to see fine frequency detail. Drop to **2048** or **1024** for snappier, more fluid motion.

The current FFT size is shown in the top-right of the Spectrum Analyzer display.

### Pitch Lock
Toggles the oscilloscope's pitch-locking behavior.

**Enabled** - Waveform locks to the pitch of the music, creating a stable display. Best for tonal music (vocals, instruments with clear pitch).

**Disabled** - Free-running oscilloscope that scrolls continuously. Better for drums, noise, or experimental music.

### Visualizer
Master on/off toggle for all three visualizers.

**Enabled** - Visualizers run in real-time (status shows **LIVE**)  
**Disabled** - Visualizers pause to save CPU (status shows **PAUSED**)

Turn this off if you need to conserve CPU resources or don't use the visualizers.

## Performance

The visualizers use **native C++ DSP code** for efficiency. Even with all three running at high FFT sizes, CPU usage is minimal (<2% on most systems).

If you experience performance issues:
1. Lower the FFT size incrementally (4096 → 2048 → 1024)
2. Disable the visualizers entirely

## Grid Overlays

All three visualizers include subtle grid overlays for reference:
- **Spectrum**: Frequency markers (log scale) and dB levels
- **Oscilloscope**: Amplitude reference lines
- **Vectorscope**: Stereo correlation grid (center = mono)

## Color Customization

The visualizer line color is tied to your **theme accent color** (Settings > Appearance). Change your accent color to customize the visualizer appearance.

## Tips

**Match FFT to your preference** - Low FFT (1024-2048) gives smooth, flowing motion. High FFT (8192-16384) shows intricate detail but updates slower.

**Use the Spectrum to guide EQ** - Play a reference track and see which frequencies are prominent. Compare to your own mixes to identify imbalances.