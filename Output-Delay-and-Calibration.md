# Output Delay and Calibration

Wireless speakers, Bluetooth headphones, receivers, and some audio interfaces play sound after Astra sends it. Delay Compensation lets Astra hold the rest of its playback path so the output better matches a visual reference or another device.

Settings are saved per output profile. Switching devices restores the corresponding compensation when Astra can identify the physical output.

Open **Settings > Audio Output > Delay Compensation**. This feature requires Standard playback; bit-perfect mode bypasses it.

## What the values mean

| Value | Meaning |
| --- | --- |
| **Derived output** | Astra's stored estimate of the selected device's output latency. |
| **Fine Tune Offset** | Your adjustment added to or subtracted from the estimate in Auto Guess mode. |
| **Manual Offset** | The complete delay used in Manual mode. |
| **Effective output** | The delay Astra is currently applying. This is the value that matters during playback. |
| **Confidence** | How clearly the calibration signal was measured. A low result calls for another run, not blind trust. |

Compensation can add delay; it cannot make a slow physical device emit audio before it receives it. Use it to align Astra with another delayed path or a visual system that can tolerate audio being held back.

## Manual mode

Choose **Manual** when you already know the required delay or can tune it against a dependable visual reference.

1. Enable Compensation.
2. Select Manual.
3. Start near the device's known latency, if available.
4. Adjust in small steps while replaying a sharp event such as a clap or drum hit.

Manual delay ranges from `0` to `2500` ms. Large values are useful for testing but usually indicate that another part of the chain also needs attention.

## Auto Guess mode

Choose **Auto Guess** to use a stored calibration estimate. The fine-tune control ranges from `-2500` to `+2500` ms:

- positive values add more delay;
- negative values reduce the derived estimate, never below an effective zero.

**Reset to Auto Guess** removes your fine adjustment and returns to the stored estimate. It does not rerun calibration.

## New (Differential) calibration

The Differential method is the better choice for Bluetooth because it compares the target output with a second, faster reference output. It requires:

- the target device selected as Astra's main output;
- a different physical device as **Reference Output**;
- a microphone that can hear both outputs;
- a quiet room and sensible microphone placement.

### Run it

1. Select the Bluetooth or delayed device as Astra's output.
2. Choose **New (Differential)**.
3. Choose a reference output such as built-in speakers or a wired interface. It cannot resolve to the same physical device as the target.
4. Choose the calibration microphone.
5. Place the microphone where it hears both sources clearly and at reasonably similar acoustic distances.
6. Select **Run New Method Calibration** and keep the room quiet.

The result estimates the target's additional output delay relative to the reference. Microphone placement still matters: if one speaker is much farther away, acoustic travel time becomes part of the measurement.

## Old (Legacy) calibration

The Legacy method needs only the target output and a microphone. It measures a round trip and subtracts a stored or estimated input baseline.

This is easier to arrange, but microphone and Bluetooth capture latency make it less dependable for wireless devices. It remains useful when a separate reference output is unavailable.

1. Choose **Old (Legacy)**.
2. Select the calibration microphone.
3. Place it close enough to hear the output cleanly.
4. Run calibration in a quiet room.

The panel shows the measured round trip, input baseline, derived output estimate, and confidence so you can judge the result instead of treating it as exact.

## Fine-tune by ear and eye

Calibration produces a starting point. For final alignment:

1. Use material with a visible, abrupt event.
2. Change the fine offset by 20–50 ms until you know which direction improves it.
3. Reduce the step to 5–10 ms near the best point.
4. Test more than one event before accepting the profile.

Human perception is more tolerant when audio arrives slightly after an image than noticeably before it, but the best target depends on the material and viewing setup.

## When to recalibrate

Recheck a profile after:

- a Bluetooth codec or connection mode changes;
- device firmware, drivers, or the operating system updates;
- a receiver adds or removes processing;
- you change the calibration microphone or reference output;
- the result no longer feels synchronized.

## Troubleshooting

### Calibration cannot hear the signal

- Confirm the selected microphone has permission and is not muted.
- Move it closer and reduce background noise.
- For Differential calibration, make sure both target and reference outputs are audible.
- Do not select two entries that resolve to the same physical output.

### Confidence is low or results vary widely

- Keep the microphone still.
- Put it at similar distances from both outputs for Differential calibration.
- Reduce echoes, fan noise, conversation, and automatic microphone processing if possible.
- Repeat several times; reject an obvious outlier instead of averaging it mentally.

### Audio is still early or late

Confirm Compensation is enabled and inspect **Effective output**, not only Derived output. Use the fine-tune control, verify that the expected per-device profile is active, and check whether the receiver or video application adds its own delay.

### The controls are disabled

Switch **Playback Path** from Bit-Perfect to Standard.

For synchronizing multiple Astra computers in Parallax, use each receiver's separate timing trim instead. See [Parallax](Parallax#tune-speaker-timing).
