# Compatibility

## Console firmware and Atmosphère

| Console firmware | Status |
|---|---|
| 22.x | ✅ Tested |
| 21.x | ✅ Tested |
| 23.x | ⚠️ Should work, not tested yet |
| 20.x · 19.x · 18.x | ⚠️ Should work, not tested yet |
| Before 17.x | ❓ Not tested |

| Atmosphère | Status |
|---|---|
| 1.11.x | ✅ Tested |
| 1.12.x | ⚠️ Should work, not tested yet |

✅ Tested: used daily on these versions · ⚠️ Should work: nothing NX Control uses changed, but not
confirmed yet · ❓ Not tested: may work, no guarantee.

> After a firmware update, update **Atmosphère first**. If the console does not boot after an update,
> it is almost always an outdated Atmosphère, not NX Control.

**Tested it on another version?** Open an [issue](https://github.com/danialonso/nx-control/issues)
with your firmware and Atmosphère versions and whether everything worked. You find both in
**System Settings → System**: the version line reads, for example, `21.0.1|AMS 1.11.0|S`. The table will be updated.

## Consoles

Any Nintendo Switch able to run Atmosphère (original, Lite, OLED) with enough free space on the SD card.

## Other homebrew

| | |
|---|---|
| Quick panel | Needs [Ultrahand](https://github.com/ppkantorski/Ultrahand-Overlay) or another Tesla overlay loader |
| sys-clk, MissionControl, DBI, NX Shell… | No known conflicts |
| Other overlays | Work together with the time bar |

## Home Assistant

A recent Home Assistant with [HACS](https://hacs.xyz). See [[Home Assistant integration|Home-Assistant-Integration]].
