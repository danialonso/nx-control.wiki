# First steps

## 1. Create the PIN

<img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/console-today.jpg" alt="The Today tab">

The first time you open **NX Control** it asks you to create a **PIN of 4 to 8 digits**. The PIN
protects the settings, approving requests and turning limits off.

The PIN screen works like the console's own: tilt a control stick (1–8, X = 0, Y = 9) or hold **+** to
switch to the keypad. See [[PIN and security|PIN-and-Security]].

## 2. Choose a profile

Go to **Profiles**. NX Control lists the **users of the console** (with their avatars). Choose one and
pick a [[mode|Profiles-and-Modes]]:

| Mode | For |
|---|---|
| **Supervised** | Children: limits apply, extra time needs approval |
| **Self-managed** | Teens and adults who set their own limits |
| **Analytics only** | Track play time without any limit |
| **Not managed** | NX Control ignores this user |

## 3. Set the rules

For *Supervised* and *Self-managed* profiles:

- **Daily play time**, per day of the week (tip: *Apply Monday's time to every day*).
- **Allowed hours** for weekdays and weekends.
- **Per-game limits** (for example 30 min of a specific game, counted inside the daily total).
- **When time is up**: grace period and whether to close the game after a while.
- **Time requests**: whether the player may ask for more time, even when blocked.

Everything is saved immediately and the service applies it within two seconds. Details in [[Rules]].

## 4. Optional extras

- The [[on-screen time bar|Time-Bar]] and its sound are on by default; you can turn them off in Settings → Time bar.
- Connect [[Home Assistant|Home-Assistant-Integration]] for phone notifications and a dashboard card.

## What players see

- At **15, 10 and 5 minutes** left: a short notice at the top of the screen with a chime.
- In the **last minute**: the notice stays on screen.
- When time is up: a grace period to save, then the game is **sent to HOME and paused** (never closed by
  default). In HOME, an orange notice with **+** lets them ask for more time.
