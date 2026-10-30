# Diagnostics and troubleshooting

## The Diagnostics screen

**Settings → Diagnostics and tests** shows:

| Item | Good value |
|---|---|
| Service | Running |
| Started with the console | Yes (N s after power on) |
| Service version | Same as the app |
| Game on screen detection / Send to HOME / Game names | OK |
| Local network | IP:8460 |
| Last send to HOME | Time and result |
| Time bar status | on · input ok |

Tests: *send to HOME in 10 s*, *send an event to Home Assistant*, *time warning*, *warning sound*.
*Save diagnostics file* writes `config/nxcontrol/diagnostics.txt` – attach it to bug reports.

## Common problems

**"The NX Control service is not running"**
Reboot. Check that `atmosphere/contents/4200000000004E58/exefs.nsp` and `flags/boot2.flag` exist. Update
Atmosphère if it is very old.

**Home Assistant says "Console off" but the console is on**
- Open `http://<console-ip>:8460/api/v1/info` from a PC on the same network.
- *Connection refused*: restart the console (recent versions recover on their own after sleep mode).
- *Times out*: different network / VLAN, or the console's IP changed → *Reconfigure* in Home Assistant.
- Check *Local network access* is on.

**Home Assistant does not discover the console**
Some networks block mDNS. Add it by IP (*Add integration → NX Control*).

**No game icons or avatars in Home Assistant**
They are downloaded while the console is on; wait about 5 minutes with the console on.

**The time bar does not appear**
Check **Settings → Time bar** and *Time bar status* in Diagnostics. It waits a few seconds after boot.
If the console misbehaves, create an empty file `config/nxcontrol/overlay.off` on a PC.

**No chime**
Check that **Settings → Time bar → Warning sound** is on, use *Test the warning sound* and check the
console volume.

**The bar stays on "Sending request…"**
Update: fixed in recent versions. The request is kept on the console anyway.

**Forgot the PIN**
See [[PIN and security|PIN-and-Security]].

**Time looks wrong after changing the clock**
The day is based on the console clock. Keep automatic time on.

## Reporting a bug

Open an issue with: NX Control version, Atmosphère and firmware version, what happened, and
`diagnostics.txt`.

**The Home Assistant card looks old, or shows "Custom element doesn't exist: nx-control-card"**
Reload the page (Ctrl+F5, or pull down in the Home Assistant app). Since 0.2.5 NX Control keeps its own
entry in **Settings → Dashboards → ⋮ → Resources** (`/local/nx_control/nx-control-card.js`) and a copy of
the card in `config/www/nx_control/`: do not add or edit them by hand. After the first install, restart
Home Assistant once more so `/local` is available from the start. When a newer version is installed than
the one the page is running, the card says so and offers a **Reload** button. In the browser console (F12)
the card shows its version, e.g. `NX CONTROL CARD 0.2.5`.
