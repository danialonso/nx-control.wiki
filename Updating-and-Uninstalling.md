# Updating and uninstalling

## Updating

Each release lists its changes; all of them are in the
[changelog](https://github.com/danialonso/nx-control/blob/main/CHANGELOG.md).

1. Download the new zip from Releases.
2. Extract it over the SD card (merge and replace files).
3. Reboot, or, if you copied the files without taking out the SD card (FTP, USB), open
   **NX Control → Settings → Diagnostics and tests → Restart the NX Control service**.

Profiles, rules, PIN, statistics, linked Home Assistant devices and the time bar setting are kept: they
live in `/config/nxcontrol/`, which releases never contain.

The version is shown in **NX Control → Settings → About** and in **Diagnostics → Service version**.

### Home Assistant

Update the integration from HACS and restart Home Assistant. Reload the browser (Ctrl + F5) so the
dashboard card is refreshed.

## Turning NX Control off temporarily

- **For today:** in the app, *Today → Turn off time limits until 0:00* (asks for the PIN). Time is still
  counted for the reports. See [[Blocking and pausing|Blocking-and-Pausing]].
- **The on-screen bar only:** *Settings → Diagnostics and tests → On-screen time bar*.

## Uninstalling

Delete from the SD card:

| Path | What it is |
|---|---|
| `atmosphere/contents/4200000000004E58/` | Background service |
| `switch/nxcontrol/` | App |
| `switch/.overlays/nxcontrol.ovl` | Quick panel |
| `config/nxcontrol/` | Settings and statistics (delete only if you do not want to keep them) |

Reboot the console. In Home Assistant, remove the *NX Control* integration and, if you like, the HACS
download.
