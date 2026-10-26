# Blocking and pausing

## Block today (one player)

<img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/console-today.jpg" alt="Block for today and Turn off time limits until 0:00">

Stops the player now and blocks them until 00:00.

- **App:** *Today → (player) → Block for today* (confirm, PIN).
- **Home Assistant:** *Block today* button on the card, the switch *Block (player) today*, or the action
  `nx_control.block_profile` (optionally for N minutes).

The game on screen is sent to HOME. Unblock the same way, or by approving a time request.
*Also when blocked for today* decides whether the player may still ask for time.

## Lock the console (everyone)

Nobody can play until it is unlocked. Requests are not allowed while locked.

- **Home Assistant:** *Lock console* on the card, or the switch *Console lock*.
- **API:** `POST /console/lock` and `/console/unlock`.

## No time limits until 0:00

For special days: turns off **all** limits (daily time, hours, blocks and lock) until midnight. Play time
is still counted for the reports.

- **App:** *Today → Turn off time limits until 0:00* → PIN → "Time limits have been temporarily turned off."
- To end it earlier: *Turn time limits back on*. At midnight limits come back on their own.
- The time bar shows "No time limits until 0:00" in the HOME menu.
- **API:** `POST /console/pause` with `{"until": "midnight"}` or `{"seconds": 3600}`; `{"seconds": 0}` ends it.
