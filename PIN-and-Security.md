# PIN and security

## The PIN

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/console-pin-stick.jpg" alt="Control stick input"> | <img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/console-pin-keypad.jpg" alt="Keypad input"> |
| Control stick input | Keypad input (hold **+** to switch) |

A **4 to 8 digit** PIN protects:

- changing settings and rules,
- approving and denying requests in the app,
- blocking / unblocking,
- turning limits off until 0:00 (always asks, even if the app is unlocked).

Change it in **Settings → Security → Change PIN**.

## The PIN screen

Modelled on the console's own parental controls screen:

| Control stick input | Keypad input |
|---|---|
| Tilt a stick: **1 to 8** (1 is up, clockwise) | Move with the D-pad or stick, press **A** |
| **X** = 0, **Y** = 9 | Or touch the numbers |
| **B** deletes; with nothing typed, closes | **B** deletes, **X** closes |

- **Hold +** to switch between control stick and keypad.
- **+** (short press) shows help.
- **R** shows or hides the digits (hidden by default).
- The screen closes by itself when the PIN is right.
- After **5 wrong attempts**, wait 30 seconds.

## Forgot the PIN?

The PIN is stored as a hash in `/config/nxcontrol/config.json` (`pin_hash`). On a PC, open that file
and set `"pin_hash": ""`. The next time the app opens it asks for a new PIN. Rules and statistics are kept.

> This is deliberate: whoever has the SD card in a PC can already uninstall homebrew. Keep the console
> and the SD card where children cannot reach them if that matters to you.

## Network security

- The [[Local API|Local-API]] is only on your local network and can be turned off
  (*Settings → Network and Home Assistant → Local network access*).
- Devices must be **paired** with a 6-digit code shown on the console (valid 5 minutes); they get a
  token. *Unlink all devices* revokes every token.
- 5 wrong pairing codes in a row block pairing for a minute.
