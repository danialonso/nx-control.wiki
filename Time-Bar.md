# On-screen time bar

A small notice at the **top centre** of the screen, over games and the HOME menu, in the style of the
console's own play-timer messages: a rounded pill with an alarm-clock icon.

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/time-bar-warning.jpg" alt="5 minutes left"> | <img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/time-bar-home.jpg" alt="In HOME: time left and +"> |
| While playing: a short warning with a chime | In the HOME menu: time left; tap **+** for more time |
| <img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/time-bar-waiting.jpg" alt="Waiting for approval"> | <img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/time-bar-times-up.jpg" alt="Time is up"> |
| After asking: waiting for approval | When time is up |

> The time bar is drawn in its own layer over the screen, so it does not appear in the console's own screenshots. These images show exactly how it looks.

The bar and its warning sound are **on by default**. Turn either of them off in **Settings → Time bar**
(*Show the time bar on screen* and *Warning sound*). The settings are remembered across reboots.

## What it shows

| Situation | Bar | Sound |
|---|---|---|
| 15, 10 or 5 minutes left | "15 minutes left", for 10 seconds | Chime |
| Last minute | "1 minute left", stays on screen | Chime |
| Grace period | "Save your game · 42 s" (red clock) | – |
| Time is up | "Time's up for now!" | – |
| Blocked | "Blocked for today" | – |
| In the HOME menu with a game suspended | Time left, or time played today | – |
| A request is waiting | "Waiting for approval · +30 min" | – |
| Limits paused | "No time limits until 0:00" (in HOME) | – |

The clock is white normally, **amber** from 5 minutes and **red** when time is up.

## Asking for more time from the bar

When the player is allowed to ask (see [[Rules]]), the bar turns **orange with a small "+" badge**:
in the HOME menu with time left, and when time is up or the profile is blocked.

1. Tap the bar → it opens **"More time?"** with **+15**, **+30** and **+1h**.
2. Tap one → "Sending request…" → "Waiting for approval · +30 min".
3. If nothing is chosen, it closes after 8 seconds.

Shortcut without touching the screen: **hold ZL + ZR for one second** to ask for 15 minutes.

## Test the sound

*Diagnostics and tests → Test the warning sound* plays the chime (the bar must be on, even if the sound is off).

## If something goes wrong

If the console ever misbehaves, take the SD card to a PC, create an empty file
`config/nxcontrol/overlay.off` and restart: the bar stays off until you turn it on again in Settings. *Time bar status* in Diagnostics shows `on · input ok`,
`waiting`, `off` or an error.
