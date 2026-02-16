# Bluetooth Calibration

Bluetooth audio introduces latency—the time between when Astra sends audio and when your headphones actually play it. This delay can range from 30ms (barely noticeable) to 300ms+ (unusable for video sync).

Astra's calibration system automatically measures this delay and compensates for it so your audio stays in sync.

## How to Calibrate

Settings > Audio > Delay Compensation

1. **Connect your Bluetooth device** and select it as your audio output
2. **Choose a calibration method** (see below)
3. **Click "Run Calibration"** and follow the on-screen prompts
4. Astra plays test tones and measures the delay automatically

Your calibration is saved per-device, so you only need to do this once per Bluetooth headset/speaker.

## Calibration Methods

### New (Differential) - Recommended for Bluetooth

**More accurate** but requires additional setup:

- **You need a reference output** - A second audio device (like your laptop speakers or wired headphones) to play simultaneously
- **You need a microphone** - Built-in laptop mic works fine
- **Microphone placement matters** - Position it where it can hear both the Bluetooth device and reference output clearly

How it works: Astra plays a test signal through both your Bluetooth device and the reference output. The microphone records both, and Astra calculates the time difference. This directly measures Bluetooth delay without assumptions about your hardware.

**Setup**:
1. Select your Bluetooth device as the main output
2. Set "Calibration Method" to **New (Differential)**
3. Choose a **Reference Output** (your laptop speakers, wired headphones, etc.)
4. Select your **Calibration Input** (microphone)
5. Position the mic so it can hear both outputs
6. Run calibration

### Old (Legacy)

**Simpler setup** but less accurate on Bluetooth:

- Only requires a microphone (no reference output)
- Measures round-trip time (output → speaker → mic → input)
- Subtracts a baseline input latency to estimate output delay
- Works well for wired/low-latency devices, but Bluetooth adds complexity

How it works: Astra plays a chirp tone through your Bluetooth device, records it with the mic, measures the round-trip time, then subtracts the estimated microphone latency to get the output delay.

**Setup**:
1. Select your Bluetooth device as the main output
2. Set "Calibration Method" to **Old (Legacy)**
3. Select your **Calibration Input** (microphone)
4. Run calibration

## Compensation Modes

**Auto Guess** - Astra uses the calibrated delay value automatically. You can fine-tune it with the offset slider if needed (±2500ms range).

**Manual** - Ignore calibration and set the delay manually (0-2500ms). Useful if you know the exact latency from manufacturer specs or testing.

## Using Calibration

Once calibrated:
- Set **Compensation** to **Enabled**
- Choose **Auto Guess** mode
- Astra automatically delays playback by the measured amount

The "Effective output" value shows the total applied delay (calibrated value + any manual fine-tuning).

## Fine-Tuning

If audio/video sync is still slightly off after calibration:

1. Keep **Mode** on **Auto Guess**
2. Adjust the **Fine Tune Offset** slider in small increments (±20-50ms)
3. Positive values add more delay, negative values reduce it

The offset is added to the calibrated value, so you're just tweaking the result rather than starting from scratch.

## Per-Device Profiles

Astra remembers calibration settings for each device. When you switch between Bluetooth headphones, speakers, or wired outputs, Astra automatically loads the correct profile.

The panel shows:
- **Profile**: Which device's settings are active
- **Calibration**: Which method was used
- **Derived output**: The measured delay
- **Effective output**: Final applied delay (after manual adjustments)

## When to Recalibrate

- **After a firmware update** on your Bluetooth device
- **If the codec changes** (AAC vs. SBC vs. aptX can have different latencies)
- **If sync feels off** after switching devices or OS updates

## Troubleshooting

**Calibration fails or gives weird results**:
- Make sure your mic can clearly hear the test tones
- Reduce background noise (turn off fans, music, etc.)
- For differential method: Confirm both the Bluetooth device and reference output are playing sound
- Try the other calibration method

**Confidence too low** (shown after calibration):
- Astra reports a confidence score after calibration
- Low confidence (<30%) means the measurement might be inaccurate
- Run calibration again in a quieter environment or adjust mic placement

**Audio is out of sync**:
- Check that **Compensation** is **Enabled**
- Verify the effective delay makes sense (typical Bluetooth: 100-250ms)
- Use the fine-tune slider to adjust ±20-50ms and test video playback