# Home Assistant integration

Optional. Adds phone notifications, a dashboard card, sensors, switches and actions for automations.
Everything stays on your local network – no cloud, no MQTT broker.

<img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/ha-device.png" alt="The NX Control device in Home Assistant">

## Install

The easiest way: on the console open **NX Control → Settings → Set up Home Assistant** and follow the
three steps with the QR codes.

Manually:

1. [![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=danialonso&repository=nx-control&category=integration)
   or add `https://github.com/danialonso/nx-control` as a **custom repository** (type *Integration*) in HACS.
2. Download **NX Control** and restart Home Assistant.
3. The console is usually discovered automatically. If not:
   [![Add integration](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=nx_control)
   and enter the console IP (shown in *Diagnostics → Local network*) and port **8460**.
4. On the console, **Create pairing code** and type it in Home Assistant (valid 5 minutes).
5. Home Assistant then guides you through the rest:
   - **Phone notifications**: choose the phones that get time requests with *Approve* and *Deny*
     (they need the Home Assistant app). A test notification is sent so you can check it arrives.
   - **NX Control page**: what the sidebar page is, and whether to show it.
   - **Done**: a summary with the page, the phones, and how to add the card to any dashboard
     (*Edit dashboard → Add card → NX Control*).

   Everything can be changed later in **NX Control → Configure**, which can also send a test
   notification.

The console must have *Local network access* turned on.

## Entities

Per console:

| Entity | Type | |
|---|---|---|
| Current game | Sensor | Title of the game on screen |
| Pending time requests | Sensor | Number, with the list in its attributes |
| Console lock | Switch | Lock / unlock everyone |
| Console on | Binary sensor | Whether Home Assistant can reach the console |

Per player:

| Entity | Type | |
|---|---|---|
| (player) played today | Sensor | Minutes |
| (player) time remaining | Sensor | Minutes (unknown if unlimited) |
| (player) state | Sensor | idle, playing, warning, grace, exhausted, outside_window, blocked, offline |
| (player) playing | Binary sensor | |
| Block (player) today | Switch | |
| (player) +15 min, +30 min | Buttons | Give extra time |

The *state* sensor carries attributes used by the card: mode, limits, today's and this week's games,
daily totals, avatar and game icons.

## Actions

| Action | Fields |
|---|---|
| `nx_control.grant_time` | `profile_id`, `minutes`, `console_id` (optional) |
| `nx_control.approve_request` | `request_id`, `minutes` (optional), `console_id` |
| `nx_control.deny_request` | `request_id`, `message` (optional), `console_id` |
| `nx_control.block_profile` | `profile_id`, `minutes` (optional: until the end of the day), `console_id` |
| `nx_control.unblock_profile` | `profile_id`, `console_id` |

`console_id` is only needed with more than one console.

## Events

| Event | Data |
|---|---|
| `nx_control_time_request` | `request_id`, `profile_id`, `profile_name`, `minutes`, `message`, `console_id` |
| `nx_control_session_started` | `profile_id`, `profile_name`, `game`, `console_id` |
| `nx_control_session_ended` | `profile_id`, `profile_name`, `console_id` |
| `nx_control_test` | Sent by *Diagnostics → Test: send an event to Home Assistant* |

## NX Control in the sidebar

NX Control adds its own page to the Home Assistant sidebar, with the family icon: the card, full
screen, for every user (so anyone can answer a time request from their phone). Phone notifications
open this page. To hide it, turn off *Show NX Control in the sidebar* in **NX Control → Configure**;
each user can also hide it with the usual sidebar customization.

## When the console is off or asleep

Home Assistant keeps the **last known data**: the card says *Console off*, actions are disabled, and
reports, game icons and avatars are still shown. It reconnects by itself.

If the console stays off past midnight, Home Assistant starts the new day by itself, as the console
would: played time goes back to zero, the time left follows the weekly schedule and the allowed hours,
and "Blocked for today" and "No time limits until 0:00" end (the console lock stays). As soon as the
console is on again, its own data takes over.

## The console got a new IP address

*Settings → Devices & services → NX Control → ⋮ → Reconfigure* and enter the new IP. Better: reserve the
console's IP in your router.

## Next

- [[Dashboard card|Home-Assistant-Card]]
- [[Automations and notifications|Home-Assistant-Automations]]
