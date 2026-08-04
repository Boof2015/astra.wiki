# Parallax

Parallax plays the same music in sync across multiple computers on your local network. You control playback from one Astra machine, while the other machines act as speakers.

The speaker can be another computer running Astra, the standalone Parallax Receiver, or a Raspberry Pi running **Parallax OS**. Parallax OS has its own installation and first-boot instructions in the [Parallax OS README](https://github.com/Boof2015/parallax-os); once the receiver is running, pairing and controlling it from Astra works as described on this page.

Parallax is experimental and disabled by default. It works locally: there is no Parallax account or cloud service.

## Terms

**Host** — The machine where you browse your library and control playback. In Astra's setup flow, this is the machine that **Plays music**. It sends synchronized audio to the paired speakers.

**Speaker** — A machine that receives audio from the host and plays it locally. Astra's interface calls this role **Is a speaker**. The terms *receiver*, *sink*, and *node* may also be used for the same role.

**Zone** — A speaker or listening location that the host can include in or exclude from playback.

One Astra machine cannot be a host and a speaker at the same time. Use **Change role** if you want to switch it.

## Before You Start

- Put the host and speakers on the same local network.
- Install compatible Astra, Parallax Receiver, or Parallax OS versions on each machine.
- Keep Astra open on every machine you want to use.
- Use Astra's **Standard** playback path. Bit-perfect exclusive playback bypasses the processing and routing Parallax needs.
- Allow Astra through the operating-system firewall if prompted.

Wi-Fi works, but wired Ethernet is generally more stable. Guest networks, isolated Wi-Fi clients, VPNs, and separate VLANs can prevent automatic discovery even when both machines have internet access.

## Enable Parallax

On every Astra machine that will participate:

1. Open **Settings > Experimental**.
2. Enable **Parallax**.
3. Open the new **Parallax** settings section.

The first-run setup asks **What is this machine?** Choose **Plays music** on the host and **Is a speaker** on every receiver.

Turning off the master Parallax switch stops Parallax networking on that machine and hides the dedicated settings section. Existing configuration is retained unless you explicitly forget or remove a pairing.

## Pair a Speaker

Prepare the receiver first:

1. Enable Parallax on the receiver.
2. Choose **Is a speaker**.
3. Leave its Parallax setup open. The receiver shows the name and network addresses that identify it.

Then use the host:

1. Open **Settings > Parallax**.
2. Choose **Add speaker**.
3. Select the receiver under **On this network**.
4. A six-digit PIN appears on the receiver. Enter it on the host.
5. Approve the connection on the receiver when prompted.

The PIN expires, so restart pairing if the countdown reaches zero. After repeated incorrect PINs, close the pairing flow and start it again.

### Add by Address

If automatic discovery does not find the receiver, enter its address manually in the host's **Add a speaker** window. The receiver's setup screen lists its LAN addresses.

You can enter a hostname or IP address. If you do not include a port, Astra uses the default receiver port. Manual pairing still uses the same PIN confirmation.

## Speaker Status and Playback Selection

The host lists paired speakers with a status dot and a short status line.

**Playing** means the zone is selected and will receive the host's stream while it is online. Choose it to exclude that speaker without removing its pairing.

**Play here** means the speaker is paired but currently excluded. Choose it to include that zone again.

**Play all** and **Play none** change the selection for every paired speaker. Offline speakers remember the selection and follow it when they reconnect.

An offline row includes the last time the host saw that speaker. A speaker can remain paired while offline; it does not need to be paired again after every restart or temporary network interruption.

## Rename a Speaker

Open the speaker's **More actions** menu and choose **Rename**.

The new name is used by the host and is also sent to the receiver's Zone Display. Renaming does not change the computer's operating-system hostname, network address, or pairing identity.

Names are useful when several identical devices are paired—for example, `Kitchen`, `Office`, and `Living Room`.

## Tune Speaker Timing

Parallax performs its own synchronization automatically: it keeps each receiver following the host's playback timeline and continuously corrects clock drift. That gets the audio streams to the receivers together, but it cannot measure every delay that happens afterward.

The receiver's audio buffer, DAC, Bluetooth link, HDMI receiver, soundbar processing, amplifier, and even the distance from a speaker to your listening position can each add a small, mostly fixed delay. Different output paths therefore can sound slightly apart even while Parallax reports them as synchronized.

**Timing trim** is the saved correction for that remaining real-world delay. It is applied on top of automatic synchronization; it does not replace or disable it. A simple wired setup may need no trim, while Bluetooth, televisions, and DSP-heavy receivers commonly need more.

1. On the host, open **Settings > Parallax**.
2. Find an online speaker and choose **Tune**.
3. Stop normal playback, then choose **Test sound**. The host and selected speaker play a synchronized reference.
4. Stand where you can hear both outputs.
5. If the speaker sounds early, use **-1** or **-5** to move it later.
6. If the speaker sounds late, use **+1** or **+5** to move it earlier.
7. Repeat until the two sounds line up.

The readout describes what Astra is applying, such as `+12 ms earlier` or `-8 ms later`. Choose **Reset** to return the speaker to **On time**.

Timing trim is saved for the receiver's active output device. If the receiver switches to a different audio device, tune that device separately. The adjustment range is intentionally limited to fine correction; a large or unstable timing error usually indicates a connection or device problem instead.

## Zone Display

A machine in speaker mode can show a receiver-focused now-playing screen. Enable **Open Zone Display on launch** on the receiver if it is attached to a television or dedicated display.

The Zone Display follows the host's current track and artwork. Renaming the speaker on the host updates the Zone Display heading.

## Disconnecting, Forgetting, and Removing

These actions are intentionally different:

| Action | Where | Result |
| --- | --- | --- |
| **Disconnect** | Receiver | Ends the current connection but preserves the pairing. Use **Reconnect** later. |
| **Forget host** | Receiver | Removes the saved host relationship. The receiver must be paired again. |
| **Remove speaker** | Host | Revokes that receiver's pairing. It must be paired again before it can reconnect. |
| **Clear cached status** | Host | Removes a stale status row while preserving pairing credentials. Use this for display cleanup, not as a normal disconnect command. |

If a Parallax security update says previous pairings were removed, pair each speaker again once. This is expected after a pairing-security migration.

## Advanced Settings

The **Advanced** section exposes the underlying role switches, port, and host address.

Most users should leave these settings alone. The guided role chooser manages the host and speaker switches automatically, and the default port works on ordinary home networks.

The host address is useful for manual setup and network troubleshooting. Changing the port can require new firewall rules and may prevent previously configured manual addresses from working.

## Troubleshooting

### A Speaker Does Not Appear During Pairing

Check the following:

1. Parallax is enabled on both machines.
2. The receiver is set to **Is a speaker**, not **Plays music**.
3. Both machines are on the same LAN and neither is on an isolated guest network.
4. Astra is allowed through the firewall on the receiver.
5. A VPN or virtual network adapter is not taking priority over the real LAN connection.
6. Both devices are running compatible versions.

If discovery still fails, use **Add by address** with one of the LAN addresses shown by the receiver.

### A Paired Speaker Keeps Going Offline or Disappearing

Common reasons include:

- The receiver went to sleep, closed Astra, or changed networks.
- Parallax or speaker mode was disabled on the receiver.
- The receiver's IP address changed and local discovery is blocked.
- A firewall, VPN, guest network, VLAN, or Wi-Fi client-isolation setting interrupts local traffic.
- The receiver changed to bit-perfect playback instead of Standard playback.
- The host is showing an old cached status after a network or power change.

A normal paired speaker remains listed as **Offline** and reconnects when it becomes reachable. If the visible row is clearly stale, choose **Clear cached status**; this keeps the pairing. Use **Remove speaker** only when you intend to pair it again.

On the receiver, use **Reconnect** if automatic reconnection has not completed. If the receiver says it was removed by the host, pair it again.

### The Speaker Is Online but Silent

- Make sure the speaker says **Playing**, not **Play here**.
- Start playback on the host; an online speaker does not produce sound until the host has an active stream or test sound.
- Check the receiver's selected output device and local hardware volume.
- Confirm the receiver is using Standard playback.
- Try **Test sound** from the host's Tune panel.

### The Speaker Is Consistently Early or Late

Use **Tune** and adjust the per-device timing trim. If the amount changes constantly rather than remaining consistently early or late, investigate the network connection, receiver load, or output device before applying a large trim.

### Pairing Fails

- Confirm that the six-digit PIN is still visible and has not expired.
- Enter the PIN shown by the intended receiver, especially when pairing several devices.
- If the wrong PIN was entered repeatedly, close both prompts and begin again.
- An **Update required** badge means the host and receiver versions are not compatible enough to pair.
