# Profiles and modes

Each NX Control profile is linked to a **user of the console** (same name and avatar). There is nothing
to create: NX Control reads the console users.

<img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/console-profile-mode.jpg" alt="Choosing the mode">

## Modes

| Mode | Limits | Extra time | Statistics | Typical use |
|---|---|---|---|---|
| **Supervised** | Yes | Requests need approval (PIN or Home Assistant) | Yes | Children |
| **Self-managed** | Yes | The player can ask; approval is still required | Yes | Teens, adults building habits |
| **Analytics only** | No | – | Yes | Just knowing how much you play |
| **Not managed** | No | – | No | Guests, test users |

> NX Control is not only parental control: an adult can set *Self-managed* on their own user to keep a
> healthy routine.

## Who is playing?

The service watches which user launched the game on screen. Time is counted for that user and for
that game, and rules of that user are applied. Time in the HOME menu, with the game suspended, is
**not** counted.

The Homebrew Menu and NX Control itself are never counted as games.

## Changing a profile

Open **Profiles**, select the user, change anything. The PIN is required if the app is locked.

Removing limits from a user: set the mode to **Analytics only** (keeps statistics) or **Not managed**.
