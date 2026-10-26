# Time requests

Players can ask for more time; a parent (or the player themselves, with the PIN) approves or denies it.

## How to ask

| From | How |
|---|---|
| **On-screen time bar** | Tap the orange bar with "+" → choose +15, +30 or +1h |
| **Shortcut** | Hold **ZL + ZR** for one second → +15 min |
| **Quick panel** | Open the Tesla overlay → *Need more time?* |

Only one request per player can be pending. Requests are kept on the console, even without network.

## How to answer

| Where | How |
|---|---|
| **NX Control app** | *Today* shows **Time requests** at the top → choose one → Approve / Deny (PIN) |
| **Home Assistant card** | *Approve* / *Deny* buttons |
| **Phone notification** | With the blueprint, Approve / Deny right from the notification ([[guide|Home-Assistant-Automations]]) |
| **Local API** | `POST /requests/{id}/approve` or `/deny` ([[Local API|Local-API]]) |

Approving adds the time **for today** and also removes a "Block today". Home Assistant is optional:
everything works from the app on the console.

## Settings

In the profile: **Can ask for more time** and **Also when blocked for today**. A locked console never
accepts requests.
