# Installation

NX Control installs like any popular homebrew (DBI, MissionControl, sys-clk): **download, copy to the SD card, reboot**.

## Requirements

| | |
|---|---|
| Console | Nintendo Switch running **Atmosphère** (custom firmware). Tested versions: see [[Compatibility]] |
| SD card | Any card already used with Atmosphère |
| Optional | [Ultrahand / Tesla overlay loader](https://github.com/ppkantorski/Ultrahand-Overlay) for the [[quick panel|Quick-Panel]] |
| Optional | Home Assistant with HACS for the [[integration|Home-Assistant-Integration]] |

## Steps

1. Download the latest `NX-Control-x.y.z.zip` from **[Releases](https://github.com/danialonso/nx-control/releases)**.
2. Extract the zip to the **root of the SD card**, merging folders when asked.
3. Put the card back and **reboot** the console.
4. Open **NX Control** from the Homebrew Menu.
5. Create your **PIN** and set up the first profile (see [[First steps|First-Steps]]).

That's it. The background service starts on its own with every boot.

## What gets copied

```
SD card
├── atmosphere/contents/4200000000004E58/
│   ├── exefs.nsp          ← background service (rules, tracking, local network)
│   ├── toolbox.json
│   └── flags/boot2.flag   ← start with the console
└── switch/
    ├── nxcontrol/nxcontrol.nro   ← the NX Control app
    └── .overlays/nxcontrol.ovl   ← quick panel (needs Tesla / Ultrahand)
```

Your settings and statistics live in `/config/nxcontrol/` and are created the first time the service
starts. Releases **never** include that folder, so updating never overwrites your settings. See
[[Files on the SD card|Files-on-the-SD-Card]].

## Check that it works

Open **NX Control → Settings → Diagnostics and tests**. *Service* must show **Running** and
*Started with the console* must say **Yes**. If not, see [[Troubleshooting]].

## Next

- [[First steps|First-Steps]]
- [[Home Assistant integration|Home-Assistant-Integration]] (optional)
