# Files on the SD card

## Program files (replaced by updates)

| Path | |
|---|---|
| `atmosphere/contents/4200000000004E58/exefs.nsp` | Background service |
| `atmosphere/contents/4200000000004E58/flags/boot2.flag` | Starts the service with the console |
| `atmosphere/contents/4200000000004E58/toolbox.json` | For sysmodule managers |
| `switch/nxcontrol/nxcontrol.nro` | App |
| `switch/.overlays/nxcontrol.ovl` | Quick panel |

## Your data – `config/nxcontrol/` (never replaced)

| File / folder | What it holds |
|---|---|
| `config.json` | Settings, profiles, rules, PIN hash – see [[Configuration file|Configuration-File]] |
| `control.json` | Console lock, "Block today", paused until, time requests |
| `state.json` | Live state for the app and the quick panel (rewritten all the time) |
| `usage/history.csv` | Play time history: `date,user,program_id,seconds` |
| `usage/today.json` | Today so far |
| `titles.json` | Game names |
| `icons/<program id>.jpg` | Game icons |
| `avatars/<user id>.jpg` | User avatars |
| `identity.json` | Console id and name used on the network |
| `tokens.json` | Paired devices (Home Assistant…). Delete to unlink all |
| `pairing.json` | Current pairing code (temporary) |
| `overlay.off` | Present = on-screen time bar off (it is on by default) |
| `chime.off` | Present = warning sound off (it is on by default) |
| `inbox/` | Commands from the app and quick panel (processed in a second) |
| `events.log` | Recent activity (human readable) |
| `log.txt` | Technical log |
| `diagnostics.txt` | Created by *Save diagnostics file* |

### Backing up

Copy `config/nxcontrol/` to your PC. To restore, copy it back and reboot.
