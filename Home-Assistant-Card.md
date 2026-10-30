# Home Assistant dashboard card

The integration installs the **NX Control card** automatically – it adds and updates its own dashboard resource (and a copy in `config/www/nx_control/`), so there is nothing to add by hand. When NX Control is updated, the card offers a **Reload** button if the page still runs the previous version. In a dashboard:
*Edit → Add card → NX Control*.

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/ha-card.png" alt="Card" width="320"> | <img src="https://raw.githubusercontent.com/danialonso/nx-control/main/docs/images/screenshots/ha-card-week.png" alt="Card with the last 7 days" width="320"> |
| Full layout with a time request | "Last 7 days" open |

## What it shows

- Header with the NX Control icon, the console name and **Lock console**.
- For each player: avatar, name, mode, state or game being played, progress bar, time left and played.
- **Today's games** with icons, and **Last 7 days** (a bar per day plus the games of the week).
- Buttons: **+15 / +30 / +1 h** (configurable) and **Block today / Unblock**.
- **Time requests** with Approve / Deny.
- When the console is off: "Console off · last data 5 minutes ago", buttons greyed out, reports still visible.

## Visual editor

Everything can be set from the editor:

| Section | Options |
|---|---|
| **General** | Title (empty = console name), show header, "Lock console" button, also show users without rules |
| **Players** | Show or hide each player, and the **name shown on the card** |
| **Layout** | Full or **Compact** (one line per player); time shown: left and played / left / played; avatar, mode chip, status, progress bar |
| **Reports** | Today's games; Last 7 days: collapsed, always open or hidden; number of games listed (1–10) |
| **Actions** | Extra time buttons and which ones (5 min to 2 h), "Block today", time requests |

## YAML

Every key is optional:

```yaml
type: custom:nx-control-card
title: Nintendo Switch         # empty: console name
show_header: true
show_lock: true
console_id: a1b2c3d4           # only with several consoles
profiles: [Lucas, Daniel]      # which players and in which order (default: all with rules)
names: { Lucas: "Lucas 🦖" }   # name shown on the card
show_all: false                # also users without rules
layout: full                   # full | compact
time_display: both             # both | remaining | used
show_avatar: true
show_mode: true
show_status: true
show_progress: true
show_today_games: true
max_games: 6
week_report: collapsed         # collapsed | expanded | hidden
show_grant: true
grant_minutes: [15, 30, 60]
show_block: true
show_requests: true
```

## Examples

A compact card for the kitchen tablet:

```yaml
type: custom:nx-control-card
layout: compact
time_display: remaining
show_today_games: false
week_report: hidden
grant_minutes: [15, 30]
```

One player, full report always open:

```yaml
type: custom:nx-control-card
title: Lucas
profiles: [Lucas]
week_report: expanded
max_games: 10
```

If the card does not update after an upgrade, reload the browser with Ctrl + F5.
