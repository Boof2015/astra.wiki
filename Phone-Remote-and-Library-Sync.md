# Phone Remote and Library Sync

Phone Remote lets a phone control Astra over the same local network. Library Sync can additionally exchange favorites and playlists with Astra Mobile. Both are experimental and opt-in.

Phone Remote is not the loopback [Local Integration API](Astra-API): it uses a LAN address, HTTPS, a short-lived pairing flow, and a separate credential that can be revoked for each device.

## Pair a phone

1. Connect the computer and phone to the same local network.
2. Open **Settings > Experimental > Phone Remote** and enable it. The default port is `38402`; you can choose another available port from 1024 through 65535.
3. Select **Pair Phone**. If supporting services are off, the setup step enables them for you.
4. Scan the QR code in **Astra Mobile**. You can instead choose **Browser Controller** to open the web remote.
5. Review the connection request in Astra. For a normal request, review the requested permissions and choose **Approve**. Some clients use a PIN shown by Astra instead.

The pairing code expires after two minutes. Refresh it if the countdown reaches zero. If the computer has several network addresses, choose the one belonging to the same network as the phone.

### Mobile versus browser controller

- **Astra Mobile** supports secure playback control and Library Sync.
- **Browser Controller** is for playback control only. The phone's browser may warn about Astra's private certificate; compare the SHA-256 fingerprint shown in Astra before accepting it.

Astra Mobile availability may vary during the beta. If you do not have the mobile app, use **Browser Controller**; Library Sync requires Astra Mobile.

## Pairing permissions

A pairing request names the access it wants:

- **Observe playback** is required for a controller to show current state.
- **Control playback** permits transport actions.
- **Search the library** permits the supported remote search surface.
- **Change favorites and playlists** permits supported library changes.

For a normal approval request, you can remove optional scopes before approving. Reject any request you did not just initiate.

## Use and manage the remote

After pairing, the device remains listed under Phone Remote. **Open on Phone** shows a reusable controller link; no new pairing is needed for an already paired browser. Each entry shows its device name and last-seen time.

Select **Revoke** to invalidate one device immediately, or **Revoke All** to remove every paired phone. A revoked phone must complete pairing again.

Changing networks can change the controller URL without revoking the phone. Reopen the QR/link from the current network if an old bookmark points to an address the phone can no longer reach.

## Library Sync

Library Sync is a separate switch beneath Phone Remote. It synchronizes favorites and playlists in both directions with paired Astra Mobile devices; playback control can remain enabled without it.

Enable **Library Sync**, then select **Sync Now**. The phone performs the exchange, so Astra may show **Waiting for phone…** until Astra Mobile is open and can reach the desktop. **Last Synced** confirms the last completed exchange.

### Resolve playlist conflicts

A conflict appears when matching playlists differ before their first sync, or when both devices edited a playlist since their last common version. Select **Review conflicts** to compare the desktop and phone copies and preview an outcome:

- **Use desktop:** the desktop version becomes the synced result.
- **Use phone:** the phone version becomes the synced result.
- **Keep both:** preserve two separate playlists.
- **Combine songs:** merge the entries of two normal playlists. Dynamic playlists cannot use this option because their contents come from rules.

For normal playlists, the preview identifies songs found only on one side and songs in a different order. Confirming records the choice on the desktop; the UI can continue to say **Waiting for phone** until the phone collects and applies it.

## Troubleshooting

- **Waiting for a LAN address:** make sure the computer has an active network connection, then reopen the pairing window.
- **The QR opens nothing:** choose another LAN address in the pairing window and confirm both devices are on the same network. Guest Wi-Fi and client isolation can block device-to-device traffic.
- **Port error:** another program may be using the port. Choose another value and save it.
- **Browser certificate warning:** use the fingerprint Astra shows. Do not continue if it does not match.
- **Request never appears:** refresh the ticket and scan again before its two-minute expiry.
- **A previously paired phone stopped working:** verify Phone Remote is enabled, open the current controller link, and check that the device was not revoked.
- **Sync Now waits indefinitely:** open Astra Mobile on the paired phone and keep both devices on the same network.
- **A conflict choice has not applied:** the resolution is pending until the phone next reaches the desktop.
