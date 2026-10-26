# Rules

Rules are set per profile in **NX Control → Profiles → (user)**. They only apply to *Supervised* and
*Self-managed* profiles.

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/console-daily-time.jpg" alt="Daily play time"> | <img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/console-allowed-hours.jpg" alt="Allowed hours"> |
| Daily play time per day | Per-game limits and allowed hours |

## Daily play time

A budget for each day of the week (Monday to Sunday), from *No play* to several hours, or unlimited.
*Apply Monday's time to every day* copies Monday to the rest.

The day starts at **00:00** console time.

## Allowed hours

*Limit play to certain hours*, with one window for **weekdays** and one for **weekends** (for example
17:00–20:30 on weekdays, 09:00–21:00 at weekends). Outside the window the profile cannot play, even
with time left.

## Per-game limits

*Set limits for each game* lists the installed games. Give a game its own daily time (for example 30 min).
It **also counts** towards the daily total: whichever runs out first stops the game.

## Warnings

Players are warned at **15, 10 and 5 minutes** left and during the **last minute**. With the
[[on-screen time bar|Time-Bar]] they appear at the top of the screen with a chime. Warnings are also sent
to Home Assistant as events.

## When time is up

| Setting | Options | Default |
|---|---|---|
| **Grace period** | 0 s, 30 s, 1 min, 2 min, 5 min | 1 min |
| **Close the game after** | Never (keep it suspended), 5, 10, 15, 30, 60 min | Never |

1. Time runs out → **grace period** ("Save your game · N s").
2. The game is **sent to HOME** and paused. Progress is safe.
3. If the player opens the game again, it is sent back to HOME.
4. Only if *Close the game after* is set, the suspended game is closed after that time.

## Time requests

| Setting | Meaning | Default |
|---|---|---|
| **Can ask for more time** | The player can ask from the time bar, the quick panel or ZL+ZR | On |
| **Also when blocked for today** | Requests are allowed after "Block today" | On |

See [[Time requests|Time-Requests]].

## Priority

1. **No limits until 0:00** (paused) → nothing is enforced, time is still counted.
2. **Console locked** or **profile blocked today** → cannot play.
3. **Outside allowed hours** → cannot play.
4. **Daily time / per-game time** used up → cannot play (extra time granted today is added on top).

The full list of rule fields is in [[Configuration file|Configuration-File]].
